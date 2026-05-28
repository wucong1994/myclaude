# 灵兽改名重置 + 禁止改名时间功能

## Context

运营需要一个程序接口，支持两个功能：
1. **重置灵兽名字**：将某玩家所有灵兽名字重置回配置表中的默认名字
2. **禁止改灵兽名时间**：设置一段时间内禁止该玩家修改灵兽名，点击修改按钮时飘字提示剩余时间

接口形式：**Lua 可调用的 C++ API**（tolua++ 导出函数）
禁止时间存储级别：**玩家级别**（所有灵兽共享此限制）

---

## 现有代码关键路径

| 组件 | 文件 | 说明 |
|------|------|------|
| 改名消息处理 | [PetServer.cpp:519](Server/PetServer/Src/PetServer.cpp#L519) | `OnClientSetPetName()` 处理客户端改名请求 |
| 改名消息定义 | [DPetMessage.h:101-123](CommonMsg/DPetMessage.h#L101) | `stMsgPetRequestSetName` / `stMsgPetReturnSetName` |
| 宠物名字设置 | [Pet.cpp:1026](Server/EntityServer/Src/Pet.cpp#L1026) | `CPet::SetPetName()` → `CPetPropBank::SetPetName()` |
| 宠物默认名字 | [Pet.cpp:635-643](Server/EntityServer/Src/Pet.cpp#L635) | `CPet::GetName()` 当未开放改名时返回 `m_pSchemeInfo->szName` |
| 默认名字来源 | [DPetCommon.h:902](CommonMsg/DPetCommon.h#L902) | `stPetScheme::szName` 和 `stPetTemplateScheme::szName` |
| PetPart 数据 | [DPetCommon.h:1035-1056](CommonMsg/DPetCommon.h#L1035) | `SPetPartLoadData` 有 `m_byRestData[121]` 扩展区 |
| Lua API 模式 | [GameEngineAPI.cpp:10928](Server/LuaServer/Src/GameEngineAPI.cpp#L10928) | `DelPet(int actor, ...)` 等宠物 Lua API 模式 |
| API 声明 | [GameEngineAPI.h:3291](Server/LuaServer/Src/GameEngineAPI.h#L3291) | 宠物相关 API 声明位置 |
| 宠物遍历 | [PetPart.h:44,623](Server/PetServer/Src/PetPart.h#L44) | `m_PetUidList` (vector<LONGLONG>) 存储所有宠物 UID |
| DB 持久化 | [PetPart.cpp:455](Server/PetServer/Src/PetPart.cpp#L455) | `ExportDBContext()` 直接 memcpy `m_PetPartData` |
| 客户端改名入口 | `Bin/LWClient/LuaScript/Lua/GuiSystem/WindowList/Pet/PetDisplayWidget.lua:443` | `OnClickChangeNameBtn()` |
| 客户端确认逻辑 | `Bin/LWClient/LuaScript/Lua/GuiSystem/WindowList/Pet/PetDisplayWidget.lua:454` | `ChangeNameConfirm()` |
| 飘字提示 | `Bin/LWClient/LuaScript/Lua/Client/ChatClient/ChatClient.lua:479` | `addSystemTips(TipType_Operate, InfoPos_ActorUnder, text)` |

---

## 实现方案

### 第 1 步：在 SPetPartLoadData 扩展区定义禁止改名截止时间

**文件**: [DPetCommon.h](CommonMsg/DPetCommon.h) (行 1047)

从 `m_byRestData[121]` 借用前 4 个字节存储禁止改名截止时间戳：

```cpp
// 修改前:
BYTE m_byRestData[121];  // 剩余扩展数据（121个字节）

// 修改后:
DWORD m_dwForbidRenamePetEndTime;  // 禁止改灵兽名截止时间戳（UTC秒，4字节）
BYTE  m_byRestData[117];           // 剩余扩展数据（117个字节）
```

> 不改变 `SPetPartLoadData` 的总大小（仍为 1152 字节），不影响 `static_assert`，也不影响已有数据的前面字段的偏移。由于 `m_byRestData` 此前未被使用（默认全0），旧数据加载后 `m_dwForbidRenamePetEndTime` 值为 0，表示无禁止，兼容已有存档。

### 第 2 步：在 IPetPart 接口添加新方法

**文件**: [IPetServer.h](Server/PetServer/Include/IPetServer.h) (IPetPart 接口中)

```cpp
// 重置所有灵兽名字为默认名字
virtual void ResetAllPetName() = 0;

// 设置禁止改灵兽名的截止时间
virtual void SetForbidRenamePetEndTime(DWORD dwEndTime) = 0;

// 获取禁止改灵兽名的截止时间
virtual DWORD GetForbidRenamePetEndTime() = 0;
```

### 第 3 步：在 CPetPart 实现这些方法

**文件**: [PetPart.h](Server/PetServer/Src/PetPart.h) + [PetPart.cpp](Server/PetServer/Src/PetPart.cpp)

`ResetAllPetName()` 实现逻辑：
1. 遍历 `m_PetUidList`
2. 对每只宠物，通过 `CFacadeAPI::GetPet(uid)` 获取 `IPet*`
3. 通过 `pet->GetPetID()` 获取宠物 ID
4. 通过 `gZoneServiceProvider->GetPetServer()->GetPetScheme(petID)` 获取配置
5. 调用 `pet->SetPetName(pScheme->szName)` 重置为默认名字
6. 调用 `UpdatePetDataToDB()` 持久化
7. 发送 `stMsgPetReturnSetName` 通知客户端更新名字显示

`SetForbidRenamePetEndTime()` 实现：直接设置 `m_PetPartData.m_dwForbidRenamePetEndTime = dwEndTime`

`GetForbidRenamePetEndTime()` 实现：直接返回 `m_PetPartData.m_dwForbidRenamePetEndTime`

### 第 4 步：在 OnClientSetPetName 中增加禁止改名时间检查

**文件**: [PetServer.cpp:519](Server/PetServer/Src/PetServer.cpp#L519)

在 `OnClientSetPetName()` 函数中，名字长度检查之前添加：

```cpp
// 检查是否处于禁止改名期间
DWORD dwForbidEndTime = pPetPart->GetForbidRenamePetEndTime();
if (dwForbidEndTime > 0)
{
    DWORD dwNow = (DWORD)time(NULL);
    if (dwNow < dwForbidEndTime)
    {
        // 计算剩余时间并发送提示
        DWORD dwRemain = dwForbidEndTime - dwNow;
        int nDays = dwRemain / 86400;
        int nHours = (dwRemain % 86400) / 3600;
        int nMins = (dwRemain % 3600) / 60;
        int nSecs = dwRemain % 60;
        tchar szTips[128] = {0};
        _stprintf_s(szTips, _countof(szTips), _GT("禁止改名中，%d天%d时%d分%d秒后可修改！"), nDays, nHours, nMins, nSecs);
        CFacadeAPI::SendSystemTips(pPerson, TipType_Operate, InfoPos_ActorUnder, szTips);
        return;
    }
    else
    {
        // 禁止时间已过，清除标记
        pPetPart->SetForbidRenamePetEndTime(0);
    }
}
```

### 第 5 步：新增 Lua 可调用的 C++ API

**文件**: [GameEngineAPI.h](Server/LuaServer/Src/GameEngineAPI.h) + [GameEngineAPI.cpp](Server/LuaServer/Src/GameEngineAPI.cpp)

在宠物 API 区域（`DelPet` 等函数附近）添加三个新函数：

```cpp
// ---- GameEngineAPI.h ----

/** 重置玩家所有灵兽名字为默认名字
@param actor : 玩家序号
@return bool : 是否成功
*/
bool ResetAllPetName(int actor);

/** 设置玩家禁止改灵兽名的时间
@param actor    : 玩家序号
@param nHours   : 禁止时间（单位小时），0表示解除禁止
@return bool    : 是否成功
*/
bool ForbidRenamePet(int actor, int nHours);

/** 获取玩家禁止改灵兽名的剩余秒数
@param actor : 玩家序号
@return int  : 剩余秒数，0表示无禁止
*/
int GetForbidRenamePetRemainTime(int actor);
```

```cpp
// ---- GameEngineAPI.cpp ----

bool ResetAllPetName(int actor)
{
    IPerson* pPerson = (IPerson*)gZoneServiceProvider->GetZoneManager()
        ->GetEntityWorld()->Get((DWORD)actor, tEntity_Class_Person);
    if (pPerson == NULL) return false;

    IPetPart* pPetPart = (IPetPart*)pPerson->GetEntityPart(ENTITYPART_PERSON_PET);
    if (pPetPart == NULL) return false;

    pPetPart->ResetAllPetName();
    return true;
}

bool ForbidRenamePet(int actor, int nHours)
{
    IPerson* pPerson = (IPerson*)gZoneServiceProvider->GetZoneManager()
        ->GetEntityWorld()->Get((DWORD)actor, tEntity_Class_Person);
    if (pPerson == NULL) return false;

    IPetPart* pPetPart = (IPetPart*)pPerson->GetEntityPart(ENTITYPART_PERSON_PET);
    if (pPetPart == NULL) return false;

    if (nHours <= 0)
    {
        pPetPart->SetForbidRenamePetEndTime(0);
    }
    else
    {
        DWORD dwEndTime = (DWORD)time(NULL) + (DWORD)(nHours * 3600);
        pPetPart->SetForbidRenamePetEndTime(dwEndTime);
    }
    return true;
}

int GetForbidRenamePetRemainTime(int actor)
{
    IPerson* pPerson = (IPerson*)gZoneServiceProvider->GetZoneManager()
        ->GetEntityWorld()->Get((DWORD)actor, tEntity_Class_Person);
    if (pPerson == NULL) return 0;

    IPetPart* pPetPart = (IPetPart*)pPerson->GetEntityPart(ENTITYPART_PERSON_PET);
    if (pPetPart == NULL) return 0;

    DWORD dwEndTime = pPetPart->GetForbidRenamePetEndTime();
    if (dwEndTime == 0) return 0;

    DWORD dwNow = (DWORD)time(NULL);
    if (dwNow >= dwEndTime) return 0;

    return (int)(dwEndTime - dwNow);
}
```

### 第 6 步：重新生成 tolua++ 绑定代码

运行 tolua++ 工具重新生成 `lua_ServerAPI.cpp`，使新 API 可被 Lua 调用。
> `GameEngineAPI.h` 已通过 `$cfile` 被 `Server.pkg` 引用，新增函数会被 tolua++ 自动识别，无需手动修改 `Server.pkg`。

### 第 7 步：客户端 Lua 增加禁止改名时间检查（可选）

**文件**: `Bin/LWClient/LuaScript/Lua/GuiSystem/WindowList/Pet/PetDisplayWidget.lua`

> 说明：由于服务器端已在第 4 步做了拦截（`OnClientSetPetName` 中检查），客户端可以不做额外修改。服务器拒绝改名时会发送飘字提示到客户端。但如果需要在客户端提前检查（避免无意义的网络请求），可以在 `OnClickChangeNameBtn` 中增加前置检查。这取决于运营需求，暂不实现。

---

## 修改文件清单

| # | 文件 | 操作 | 说明 |
|---|------|------|------|
| 1 | `CommonMsg/DPetCommon.h` | 修改 | `SPetPartLoadData` 扩展区借用 4 字节 |
| 2 | `Server/PetServer/Include/IPetServer.h` | 修改 | `IPetPart` 添加 3 个虚函数 |
| 3 | `Server/PetServer/Src/PetPart.h` | 修改 | `CPetPart` 添加 3 个方法声明 |
| 4 | `Server/PetServer/Src/PetPart.cpp` | 修改 | 实现 3 个方法 |
| 5 | `Server/PetServer/Src/PetServer.cpp` | 修改 | `OnClientSetPetName` 增加禁止检查 |
| 6 | `Server/LuaServer/Src/GameEngineAPI.h` | 修改 | 添加 3 个 API 声明 |
| 7 | `Server/LuaServer/Src/GameEngineAPI.cpp` | 修改 | 实现 3 个 API |
| 8 | `Server/LuaServer/Src/lua_ServerAPI.cpp` | 自动生成 | tolua++ 重新生成 |

---

## 验证方案

1. **编译验证**：
   - 编译 PetServer 模块：`/build-with-vs2022`
   - 编译 LuaServer 模块：`/build-with-vs2022`
   - 编译 EntityServer 模块（因修改了 DPetCommon.h 被引用）

2. **功能验证**（通过 Lua 脚本或 GM 调用）：
   - 调用 `ResetAllPetName(actor)` 验证所有灵兽名字是否被重置为配置默认名
   - 调用 `ForbidRenamePet(actor, 24)` 设置 24 小时禁止
   - 客户端尝试改名，验证飘字提示格式："禁止改名中，0天23时59分xx秒后可修改！"
   - 调用 `GetForbidRenamePetRemainTime(actor)` 查看剩余秒数
   - 调用 `ForbidRenamePet(actor, 0)` 解除禁止
   - 验证解除后可以正常改名

3. **数据持久化验证**：
   - 设置禁止时间后，下线重新上线，验证禁止时间仍然有效（通过 `SPetPartLoadData` 自动持久化）

4. **兼容性验证**：
   - `SPetPartLoadData` 总大小仍为 1152 字节
   - 旧角色（`m_dwForbidRenamePetEndTime` 初始为 0）正常工作无影响
