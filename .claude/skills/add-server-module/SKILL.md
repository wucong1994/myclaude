---
name: add-server-module
description: 添加新的 C++ 游戏功能服务器模块（含数据持久化、战力集成和 Lua 导出）
version: 2.1.0
author: Claude Code
tags:
  - cpp
  - server
  - architecture
  - module
  - power
  - lua
---

# 添加新的游戏功能服务器模块

根据 LONGWU 项目的标准架构，添加一个新的功能服务器模块。本技能覆盖从 C++ 模块创建到战力系统集成、Lua 导出的完整流程。

## 输入参数

- `feature_name`: 功能名称（英文，PascalCase，如 Badge、Manual、CustomBroadcast）
- `feature_desc`: 功能描述（中文，如 "定制广播"）
- `module_id`: 模块ID（如果不提供，在 `MSG_MODULEID_MAXID` 之前自动分配）
- `part_id`: 部件ID（如果不提供，在 `ENTITYPART_PERSON_MAXID` 之前自动分配）
- `has_power`: 是否需要战力系统（默认 true）
- `has_lua`: 是否需要 Lua 脚本接口（默认 true）

## 执行步骤

### 第一阶段：C++ 模块基础

#### 1.1 定义模块标识

**文件：`CommonMsg/DGlobalGameMsg.h`**

在 `MSG_MODULEID_MAXID` 之前添加模块ID：
```cpp
MSG_MODULEID_<FEATURE_NAME_UPPER>,  // <功能描述>
```

**文件：`CommonMsg/DEntityProp.h`**

在 `ENTITYPART_PERSON_MAXID` 之前添加部件ID：
```cpp
ENTITYPART_PERSON_<FEATURE_NAME_UPPER>,  // <功能描述>部件
```

> **查找方法**：搜索 `ENTITYPART_PERSON_` 前缀定位添加位置。

#### 1.2 创建数据定义文件

**文件：`CommonMsg/<FeatureName>Def.h`**

```cpp
#ifndef __<FEATURE_NAME_UPPER>DEF_H__
#define __<FEATURE_NAME_UPPER>DEF_H__

#include "Common.h"
#include "DGlobalMacro.h"
#include "DEntityBuildMsg.h"

#pragma pack(push, 1)

// tolua_begin
// ... 导出到 Lua 的枚举和常量放在 tolua_begin/tolua_end 之间
// tolua_end

struct S<FeatureName>DBData
{
    // 数据库持久化字段
    S<FeatureName>DBData() { memset(this, 0, sizeof(*this)); }
};

struct SMsg Build<FeatureName>Part_ZC
{
    // 客户端构建消息结构
    SMsgBuild<FeatureName>Part_ZC() { memset(this, 0, sizeof(*this)); }
};

// 配置表结构
struct S<FeatureName>Scheme
{
    // 对应 CSV/XML 配置表的字段
    S<FeatureName>Scheme() { memset(this, 0, sizeof(*this)); }
};

#pragma pack(pop)

#endif
```

> **关键**：网络传输和数据库结构必须使用 `#pragma pack(push, 1)` / `#pragma pack(pop)`。

#### 1.3 创建目录结构

```
Server/<FeatureName>Server/
├── Build/
│   ├── <FeatureName>Server.vcxproj
│   └── <FeatureName>Server.vcxproj.filters
├── Include/
│   └── I<FeatureName>Server.h
└── Src/
    ├── stdafx.h
    ├── stdafx.cpp
    ├── <FeatureName>Server.h
    ├── <FeatureName>Server.cpp
    ├── <FeatureName>Part.h
    ├── <FeatureName>Part.cpp
    ├── <FeatureName>Scheme.h
    └── <FeatureName>Scheme.cpp
```

#### 1.4 实现接口文件

**文件：`Server/<FeatureName>Server/Include/I<FeatureName>Server.h`**

```cpp
#ifndef _I<FEATURE_NAME_UPPER>SERVER_H_
#define _I<FEATURE_NAME_UPPER>SERVER_H_

#include "<FeatureName>Def.h"

struct I<FeatureName>Part : public IEntityPart
{
    // 如果有战力系统
    virtual int GetTotalPower() = 0;
    // 其他业务接口...
};

struct I<FeatureName>Server
{
    virtual void Release() = 0;
    virtual I<FeatureName>Part* Create<FeatureName>Part() = 0;
};

// DLL 导出方式（二选一）
#if defined (_lib) || defined (<FEATURE_NAME_UPPER>SERVER_STATIC_LIB)
#pragma comment (lib, MAKE_LIB_NAME (<FeatureName>Server))
extern "C" I<FeatureName>Server* Create<FeatureName>Server(void);
#else
typedef I<FeatureName>Server* (RKT_CDECL *proc<FeatureName>Server) (void);
#define Create<FeatureName>ServerProc DllApi<proc<FeatureName>Server>::load(MAKE_DLL_NAME(<FeatureName>Server), "Create<FeatureName>Server")
#endif

#endif
```

#### 1.5 实现服务器类

**文件：`Server/<FeatureName>Server/Src/<FeatureName>Server.cpp`**

关键模式：
```cpp
class C<FeatureName>Server : public I<FeatureName>Server,
                              public IMessageHandler,
                              public IEventExecuteSink
{
    bool Create()
    {
        // 1. 加载配置
        if (!C<FeatureName>Scheme::getInstance().LoadScheme()) return false;

        // 2. 注册消息处理器
        IMessageDispatch* pMsgDispatch = gZoneServiceProvider->GetMessageDispatch();
        pMsgDispatch->registerMessageHandler(MSG_MODULEID_<FEATURE_NAME>, this);

        // 3. 订阅事件
        IEventEngine* pEventEngine = gZoneServiceProvider->GetEventEngine();
        pEventEngine->Subscibe(this, EVENT_ENTITY_CREATEENTITY, SOURCE_TYPE_PERSON, 0, ...);

        return true;
    }

    void onMessage(IPerson* pPerson, ulong actionId, SGameMsgHead* head, PCBUF data, size_t len) override
    {
        if (head->wKeyModule != MSG_MODULEID_<FEATURE_NAME>) return;
        I<FeatureName>Part* pPart = static_cast<I<FeatureName>Part*>(
            pPerson->GetEntityPart(ENTITYPART_PERSON_<FEATURE_NAME>));
        if (pPart) pPart->OnMessage(actionId, data, len);
    }
};

// DLL 导出函数
API_EXPORT I<FeatureName>Server* Create<FeatureName>Server()
{
    if (g_p<FeatureName>Server != nullptr) return g_p<FeatureName>Server;
    C<FeatureName>Server* pServer = new C<FeatureName>Server();
    if (!pServer->Create()) return NULL;
    g_p<FeatureName>Server = pServer;
    return g_p<FeatureName>Server;
}
```

#### 1.6 注册到 ZoneServiceProvider

修改以下 3 个文件：

**文件 1：`Server/ZoneServer/Include/IZoneServiceProvider.h`**
- 添加前向声明：`struct I<FeatureName>Server;`（在已有声明附近，约 line 200+）
- 添加虚方法：`virtual I<FeatureName>Server* Get<FeatureName>Server(void) = 0;`（在已有方法附近，约 line 1190+）

**文件 2：`Server/ZoneServer/Src/ZoneServiceProvider.h`**
- 添加成员变量和方法声明

**文件 3：`Server/ZoneServer/Src/ZoneServiceProvider.cpp`**
- 实现 Get 方法，返回服务实例

#### 1.7 项目配置

**vcxproj 关键设置**：
- `<CharacterSet>Unicode</CharacterSet>`（必须！）
- 包含目录：`Common/`、`CommonMsg/`、`Base/`
- 引用库：`FacadeServer.lib`

**添加到解决方案**：在 `Server/Server.sln` 中添加项目引用。

---

### 第 1.8 阶段：部件数据存取（数据库持久化）

新模块如果有 Part（部件），其数据需要存入数据库并在登录时加载。这涉及 **4 个关键文件** 的修改和 Part 类中 **3 个核心方法** 的实现。

#### 数据流概览

```
[登录加载]
  DB → DBREQ_RESULT_SELECTACTOR.by<FeatureName>Data
     → EntityServer.cpp FiltPersonContext() 按 ENTITYPART_ID 映射到对应 buffer
     → Part->Create(pszData, nLen) → ParseXxxPartInfo() 反序列化

[下线保存]
  Part->ExportDBContext() 序列化到 buffer
     → SaveActorToVan.cpp 存入 DBREQ_PARAM_SAVEACTOR.by<FeatureName>Data
     → DB

[跨进程传送]
  Part->ExportMapContext() 序列化到 buffer
     → SaveActorToVan.cpp 存入 STransMapPersonContext.by<FeatureName>Data
     → 目标进程 EntityServer.cpp FiltPersonContext() (ShootZone 分支)
     → Part->Create(pszData, nLen) 反序列化
```

#### 1.8.1 定义数据长度宏

**文件：`CommonMsg/DGlobalMacro.h`**

在其他 `MAX_*_DATALEN` 宏附近添加：
```cpp
#define MAX_<FEATURE_NAME_UPPER>_DATALEN      <计算所需字节数>
```

> **计算方法**：根据 `S<FeatureName>DBData` 结构体大小 + 变长数据预留。例如 CustomBroadcast 是 1268 字节。

#### 1.8.2 添加数据字段到 DB 结构体

需要在 **4 个结构体** 中添加同名字段（它们在同一文件中）：

**文件：`Common/IGameDatabaseDef.h`**

**结构体 1** - `DBREQ_RESULT_SELECTACTOR`（DB 查询结果，登录时读取）：
```cpp
BYTE by<FeatureName>Data[MAX_<FEATURE_NAME_UPPER>_DATALEN]; // <功能描述>数据
```
> 搜索锚点：`short nGoodsQty;` 之前（约 line 1874 附近）

**结构体 2** - `DBREQ_PARAM_SAVEACTOR`（DB 保存请求，下线时写入）：
```cpp
BYTE by<FeatureName>Data[MAX_<FEATURE_NAME_UPPER>_DATALEN]; // <功能描述>数据
```
> 搜索锚点：`DBREQ_PARAM_SAVEACTOR(void)` 之前（约 line 2002 附近）

**结构体 3** - 第二个 `DBREQ_RESULT_SELECTACTOR` 变体（约 line 3915 附近，同文件有两处）

**结构体 4** - 扩展保存结构（约 line 8372 附近）

> **重要**：搜索 `byPerfectSuitData`（当前最后一个字段），在其后面统一添加即可。四个结构体保持一致的字段名和大小。

**文件：`Common/DEntityBuild.h`**

**结构体** - `STransMapPersonContext`（跨进程传送数据）：
```cpp
BYTE by<FeatureName>Data[MAX_<FEATURE_NAME_UPPER>_DATALEN]; // <功能描述>数据
```
> 搜索锚点：`short lGoodsQty;` 之前（约 line 452 附近）

#### 1.8.3 注册 EntityServer 数据映射

**文件：`Server/EntityServer/Src/EntityServer.cpp`**

在 `FiltPersonContext()` 函数中有 **两处** switch-case 需要添加（一处处理普通登录，一处处理跨进程传送）：

**分支 1** - 普通登录（`loginXlogout_Mode_Offline` 分支，约 line 5864）：
```cpp
case ENTITYPART_PERSON_<FEATURE_NAME_UPPER>:
{
    pszDest = (PBUF)(&(pSrc->by<FeatureName>Data));
    nDestLen = sizeof(pSrc->by<FeatureName>Data);
}break;
```
> 搜索锚点：`default: return false;` 之前。此函数内有两个 switch，分别对应两种登录模式。

**分支 2** - 跨进程传送（`loginXlogout_Mode_ShootZone` 分支，约 line 6228）：
```cpp
case ENTITYPART_PERSON_<FEATURE_NAME_UPPER>:
{
    pszDest = (PBUF)(&(pSrc->by<FeatureName>Data));
    nDestLen = sizeof(pSrc->by<FeatureName>Data);
}break;
```

> **关键**：两处 switch 都要添加，否则跨进程传送时数据丢失。

#### 1.8.4 在 EntityServer CreatePerson 中创建并添加部件

**文件：`Server/EntityServer/Src/EntityServer.cpp`**

EntityServer 中有 **两个** 创建人物的函数（`new + 创建人物` 和 `reuse + 创建人物`），两处都需要添加部件创建代码，否则运行时玩家实体上不会有该部件，所有 `GetEntityPart()` 调用都会返回 `nullptr`。

**位置**：在最后一个部件（当前是 PerfectSuitPart）的 `AddEntityPart` 之后、`BuildInitBuff` 注释之前。

**函数 1** - `new + 创建人物`（新建对象，约 line 1880 附近）：
```cpp
// <功能描述>部件
I<FeatureName>Part* p<FeatureName>Part = gZoneServiceProvider->Get<FeatureName>Server()->Create<FeatureName>Part();
FiltPersonContext(nLoginMode, ENTITYPART_PERSON_<FEATURE_NAME_UPPER>, pszContext, nLen, pszDest, nDestLen);
if (!p<FeatureName>Part->Create(pPerson, pszDest, nDestLen, nLoginMode))
{
    TRACE_NEWPERSON_FAILED(_NGT("构建<功能描述>部件"));
    pPerson->Clean();
    SAFE_RELEASE(p<FeatureName>Part);
    SAFE_RELEASE(pPerson);
    return NULL;
}
pPerson->AddEntityPart(p<FeatureName>Part);
```

**函数 2** - `reuse + 创建人物`（复用对象，约 line 2925 附近）：
```cpp
// <功能描述>部件
IEntityPart* p<FeatureName>Part = pPerson->GetEntityPart(ENTITYPART_PERSON_<FEATURE_NAME_UPPER>);
FiltPersonContext(nLoginMode, ENTITYPART_PERSON_<FEATURE_NAME_UPPER>, pszContext, nLen, pszDest, nDestLen);
if (!p<FeatureName>Part->Create(pPerson, pszDest, nDestLen, nLoginMode))
{
    TRACE_REUSERPERSON_FAILED(_NGT("构建<功能描述>部件"));
    pPerson->Restore();
    return NULL;
}
```

> **关键区别**：
> - **new 函数**：通过 `Server->CreatePart()` 新建部件 → `AddEntityPart()` 添加到实体，失败时 `Clean + SAFE_RELEASE`
> - **reuse 函数**：通过 `pPerson->GetEntityPart()` 获取已有部件再 `Create`，无需 `AddEntityPart`，失败时只需 `Restore`
> - **两处都必须添加**，否则部件不可用

#### 1.8.5 注册保存逻辑

**文件：`Server/EnterManager/Src/SaveActorToVan.cpp`**

在 `CSaveActorHelper::SaveToVan()` 函数中添加 **两处** 导出：

**处 1** - DB 保存（`ExportDBContext`，约 line 622 附近）：
```cpp
// <功能描述>数据
IEntityPart* p<FeatureName>Part = pMaster->GetEntityPart(ENTITYPART_PERSON_<FEATURE_NAME_UPPER>);
nSaveLen = sizeof(reqsaveactor.by<FeatureName>Data);
if (!p<FeatureName>Part->ExportDBContext((PBUF)reqsaveactor.by<FeatureName>Data, nSaveLen))
{
    return 0;
}
```

**处 2** - 跨进程传送（`ExportMapContext`，约 line 1922 附近）：
```cpp
// <功能描述>数据
IEntityPart* p<FeatureName>Part = pPerson->GetEntityPart(ENTITYPART_PERSON_<FEATURE_NAME_UPPER>);
nTransLen = sizeof(pTransContext->by<FeatureName>Data);
if (!p<FeatureName>Part->ExportMapContext((PBUF)pTransContext->by<FeatureName>Data, nTransLen))
{
    return 0;
}
```

> **注意**：第一处用 `pMaster` + `reqsaveactor` + `nSaveLen` + `ExportDBContext`；第二处用 `pPerson` + `pTransContext` + `nTransLen` + `ExportMapContext`。变量名不同！

#### 1.8.6 Part 类核心数据方法实现

Part 类需要实现以下 IEntityPart 虚方法：

**`Create()` - 创建并导入数据**：
```cpp
bool C<FeatureName>Part::Create(ICreature* pMaster, PCBUF pszData, int nLen, int nLoginMode)
{
    m_pMaster = pMaster;
    // 解析 DB 数据
    if (!Parse<FeatureName>PartInfo(pszData, nLen, nLoginMode == loginXlogout_Mode_Offline))
        return false;
    // 应用属性效果
    Set<FeatureName>Pro();
    return true;
}
```

**`ExportDBContext()` - 导出到 DB 保存**：
```cpp
bool C<FeatureName>Part::ExportDBContext(PBUF pszContext, int& nLen)
{
    if (m_pMaster == nullptr) { nLen = 0; return true; }
    if (pszContext == nullptr) return false;

    // 计算所需长度
    size_t nNeedLen = sizeof(DWORD) + m_vecData.size() * sizeof(SDataItem);
    if (nLen < (int)nNeedLen) return false;

    // 写入头部（计数等）
    *((DWORD*)pszContext) = (DWORD)m_vecData.size();
    nLen = sizeof(DWORD);

    // 写入数据
    for (auto& item : m_vecData)
    {
        memcpy(pszContext + nLen, &item, sizeof(SDataItem));
        nLen += sizeof(SDataItem);
    }
    return true;
}
```

**`ExportMapContext()` - 导出到跨进程传送**：
```cpp
bool C<FeatureName>Part::ExportMapContext(PBUF pszContext, int& nLen)
{
    // 通常与 ExportDBContext 相同
    return ExportDBContext(pszContext, nLen);
}
```

**`Parse<FeatureName>PartInfo()` - 解析导入数据（私有方法）**：
```cpp
bool C<FeatureName>Part::Parse<FeatureName>PartInfo(PCBUF pszData, int nLen, bool bLogin)
{
    // 首次创建（无存档数据）
    if (pszData == nullptr || nLen == 0)
    {
        memset(&m_DBData, 0, sizeof(m_DBData));
        return true;
    }
    // 解析头部计数
    if (nLen < (int)sizeof(DWORD)) return false;
    DWORD dwCount = *((DWORD*)pszData);
    // 校验总长度
    size_t nExpected = sizeof(DWORD) + dwCount * sizeof(SDataItem);
    if ((size_t)nLen < nExpected) return false;
    // 逐条读取数据
    const SDataItem* pItems = (const SDataItem*)(pszData + sizeof(DWORD));
    for (DWORD i = 0; i < dwCount; ++i)
    {
        m_mapData[pItems[i].dwID] = pItems[i];
    }
    return true;
}
```

> **序列化格式**：项目统一使用二进制序列化（`memcpy` + 手动偏移），不用 protobuf 等工具。头部通常是计数 DWORD，后面紧跟定长结构体数组。

#### 1.9 注册广播控制

**文件：`Server/EntityServer/Src/BroadcastConsole.cpp`**

每个新增的部件 ID 必须在 `CBroadcastConsole` 构造函数的 `g_BuildPartToOtherClient` 数组中初始化，控制该部件的数据是否广播给其他客户端。

在构造函数中（约 line 121 附近，当前最后一个初始化项之后、`m_reuseTickDiff1` 之前）添加：
```cpp
g_BuildPartToOtherClient[ENTITYPART_PERSON_<FEATURE_NAME_UPPER>] = 2;  // <功能描述>部件
```

> **值含义**：
> - `0` = 未初始化（**不允许**，运行时会导致广播行为不确定）
> - `1` = 需要广播给其他客户端（如装备、骑乘、外观等其他玩家需要看到的部件）
> - `2` = 不需要广播（如背包、仓库、任务等仅自己可见的部件）
>
> **判断依据**：如果部件数据仅影响自身（如个人数据、系统配置），设为 2；如果其他玩家也需要看到该部件的状态变化（如外观、称号），设为 1。
>
> **查找方法**：搜索 `g_BuildPartToOtherClient` 定位添加位置。

---

### 第二阶段：战力系统集成（如果 has_power = true）

这是新模块最容易遗漏的部分。需要修改 **5 个文件**，缺一不可。

#### 2.1 添加战力枚举

**文件：`CommonMsg/DGlobalMacro.h`**

在 `emPersonPower` 枚举的 `emPersonPower_Max` 之前、`// 在上面添加` 注释之前添加：
```cpp
emPersonPower_<FeatureName>Power,    // <功能描述>战力
```

> **注意**：枚举值的顺序决定了 `GetEmPersonPower` 函数表中 lambda 的顺序。新增枚举必须追加在 `emPersonPower_Max` 之前，且对应的 lambda 也必须在函数表末尾（`emPersonPower_Max` 关闭花括号之前）追加。

#### 2.2 添加 Person.cpp 战力查询

**文件：`Server/EntityServer/Src/Person.cpp`**

**步骤 1**：添加头文件引用（在已有 `#include "I*Server.h"` 列表末尾）：
```cpp
#include "I<FeatureName>Server.h"
```

**步骤 2**：在 `CPerson::GetEmPersonPower()` 函数的 `static GetEmPersonPowerFunc func[emPersonPower_Max]` 数组末尾（最后一个 lambda 之后、`};` 之前）追加：
```cpp
//emPersonPower_<FeatureName>Power
[](CPerson* pThis)->int {
    auto p<FeatureName>Part = (I<FeatureName>Part*)pThis->GetEntityPart(ENTITYPART_PERSON_<FEATURE_NAME>);
    return (nullptr == p<FeatureName>Part ? 0 : p<FeatureName>Part->GetTotalPower());
},
```

> **关键**：lambda 在数组中的位置必须与枚举值的序号一一对应！数组是按枚举值索引的，顺序错误会导致战力计算串位。

#### 2.3 添加战力汇总

**文件：`Server/EntityServer/Src/PersonPropBank.cpp`**

在 `//ErrorLn(0, _NGT("后面增加战力在此行上面添加 计算战斗力 ") );` 这行注释之前添加：
```cpp
// <功能描述>战力
nPropPower += m_pMaster->GetEmPersonPower(emPersonPower_<FeatureName>Power);
```

> **查找锚点**：搜索 `后面增加战力在此行上面添加`，在其上方插入新的战力行。

#### 2.4 导出 Lua 常量

**文件：`Server/LuaServer/Src/lua_ServerAPI.cpp`**

在 `emPersonPower_Max` 的 tolua_constant 之前添加：
```cpp
tolua_constant(tolua_S,_T("emPersonPower_<FeatureName>Power"),emPersonPower_<FeatureName>Power);
```

> **查找方法**：搜索 `emPersonPower_Max`，在其上方一行添加。

#### 2.5 更新战力验证（Lua）

**文件：`Bin/Server/Data/Lua/Entity/TransManager.lua`**

`GetActorAllZhanLiPowerText` 函数中需要修改 **4 处**：

**修改 1** - 获取战力值（在装备类注释 `-- 装备类` 之前）：
```lua
local n<FeatureName>Power = LuaGetEmPersonPower(actor, emPersonPower_<FeatureName>Power) -- <功能描述>战力
```

**修改 2** - 格式化文本（szNote 拼接，添加新的 `%N` 占位符）：
```lua
szNote = szNote .. _NGT("..., <功能描述>:%N")
```
注意：N 为当前最后一个占位符编号 +1。

**修改 3** - StrsCat 调用（在参数列表末尾添加）：
```lua
n<FeatureName>Power
```

**修改 4** - nAllPower 求和（在所有战力加法的最后追加）：
```lua
+ n<FeatureName>Power
```

> **重要**：`nAllPower` 求和必须包含所有战力项。如果遗漏，服务器启动后会输出 `"导出战力值不匹配，请程序检查是否新增某块战力"` 错误日志。

---

### 第三阶段：Lua 脚本接口（如果 has_lua = true）

#### 3.1 创建 Lua 脚本文件

**文件：`Bin/Server/Data/Lua/<FeatureName>/<FeatureName>Server.lua`**

```lua
---------------------------------------------------------------------
-- 文件名:   <FeatureName>Server.lua
-- 描  述:   <功能描述>Lua接口
---------------------------------------------------------------------

-- 注册消息处理函数（普通区 + 公共区）
gNormalRequestFun["Request<FeatureName>xxx"] = 1
gPublicRequestFun["Request<FeatureName>xxx"] = 1

-- 请求处理函数
function Request<FeatureName>xxx(param1, param2)
    local nActor = GetRequestSerialNo()
    if nActor == nil or nActor == 0 then
        return
    end
    -- 参数验证
    -- 调用 C++ 导出函数
    -- 通知客户端结果
end
```

> **注册模式**：`gNormalRequestFun` 和 `gPublicRequestFun` 表分别控制普通区和公共区的消息处理。

#### 3.2 事件触发器模式

常用触发器创建函数：
- `CreateLoginTrigger("FuncName", 0)` - 登录触发
- `CreateLogoutTrigger("FuncName", 0)` - 下线触发
- `CreateEnterZoneTrigger("FuncName")` - 进图触发
- `CreateTransToTrigger("VoteFunc", "OKFunc")` - 传送触发
- `CreateActorReliveTrigger("FuncName", 0, false)` - 复活触发

触发器生命周期：
```lua
-- 防止刷脚本时重复创建
if gMyTrigger ~= nil then
    DeleteTrigger(gMyTrigger)
    gMyTrigger = nil
end
gMyTrigger = CreateXxxTrigger("MyCallback")
```

---

### 第四阶段：验证

#### 4.1 构建验证
```cmd
cd Bat
_buildserver.bat Release
```

#### 4.2 数据持久化验证清单

- [ ] `MAX_<NAME>_DATALEN` 宏已定义，大小足够存放所有部件数据
- [ ] `IGameDatabaseDef.h` 中 4 个结构体都添加了 `by<Name>Data` 字段
- [ ] `DEntityBuild.h` 中 `STransMapPersonContext` 已添加字段
- [ ] `EntityServer.cpp` `FiltPersonContext()` 两处 switch 都添加了 case
- [ ] `EntityServer.cpp` `CreatePerson` 两处函数（new + reuse）都创建并添加了部件
- [ ] `SaveActorToVan.cpp` 两处导出（DB + 跨进程）都已添加
- [ ] Part 类实现了 `ExportDBContext()`、`ExportMapContext()`
- [ ] Part 类 `Create()` / `Parse()` 能处理空数据（新角色）
- [ ] `BroadcastConsole.cpp` 中 `g_BuildPartToOtherClient` 已初始化新部件 ID（值为 1 或 2）

#### 4.3 战力验证清单

- [ ] `emPersonPower_<FeatureName>Power` 枚举值已在 `DGlobalMacro.h` 中添加
- [ ] `Person.cpp` GetEmPersonPower lambda 数组已添加且位置正确
- [ ] `PersonPropBank.cpp` 战力汇总已添加
- [ ] `lua_ServerAPI.cpp` tolua_constant 已导出
- [ ] `TransManager.lua` 四处修改完成（获取值、格式文本、StrsCat、nAllPower）
- [ ] 确认 Part 类实现了 `GetTotalPower()` 方法

---

## 文件修改清单模板

### C++ 文件（必改）

| 文件 | 修改内容 |
|------|----------|
| `CommonMsg/DGlobalGameMsg.h` | 添加 `MSG_MODULEID_` |
| `CommonMsg/DEntityProp.h` | 添加 `ENTITYPART_PERSON_` |
| `CommonMsg/<FeatureName>Def.h` | 新建数据定义（`#pragma pack`） |
| `Server/<FeatureName>Server/Include/I<FeatureName>Server.h` | 新建接口 |
| `Server/<FeatureName>Server/Src/*` | 新建实现（含 `ExportDBContext`/`ExportMapContext`/`Create` 数据存取） |
| `Server/ZoneServer/Include/IZoneServiceProvider.h` | 前向声明 + 虚方法 |
| `Server/ZoneServer/Src/ZoneServiceProvider.h` | 成员变量 + 方法声明 |
| `Server/ZoneServer/Src/ZoneServiceProvider.cpp` | 方法实现 |
| `Server/Server.sln` | 添加项目 |

### 部件数据持久化（有 Part 时必改）

| 文件 | 修改内容 |
|------|----------|
| `CommonMsg/DGlobalMacro.h` | 添加 `MAX_<NAME>_DATALEN` 宏 |
| `Common/IGameDatabaseDef.h` | 4 处结构体添加 `by<Name>Data` 字段 |
| `Common/DEntityBuild.h` | `STransMapPersonContext` 添加 `by<Name>Data` |
| `Server/EntityServer/Src/EntityServer.cpp` | `FiltPersonContext()` 2 处 switch-case |
| `Server/EntityServer/Src/EntityServer.cpp` | `CreatePerson` 2 处函数（new + reuse）创建并添加部件 |
| `Server/EnterManager/Src/SaveActorToVan.cpp` | `SaveToVan()` + 跨进程传送共 2 处导出 |
| `Server/EntityServer/Src/BroadcastConsole.cpp` | `g_BuildPartToOtherClient` 初始化新部件 ID |

### 战力集成（如需要）

| 文件 | 修改内容 |
|------|----------|
| `CommonMsg/DGlobalMacro.h` | 添加 `emPersonPower_` 枚举 |
| `Server/EntityServer/Src/Person.cpp` | `#include` + lambda |
| `Server/EntityServer/Src/PersonPropBank.cpp` | `nPropPower +=` |
| `Server/LuaServer/Src/lua_ServerAPI.cpp` | `tolua_constant` |
| `Bin/Server/Data/Lua/Entity/TransManager.lua` | 四处修改 |

### Lua 脚本（如需要）

| 文件 | 修改内容 |
|------|----------|
| `Bin/Server/Data/Lua/<FeatureName>/<FeatureName>Server.lua` | 新建脚本 |

---

## 常见陷阱

1. **枚举顺序**：`emPersonPower` 枚举和 `Person.cpp` 中 lambda 数组的顺序必须完全一致，否则战力查询会串位
2. **Unicode 字符集**：vcxproj 必须设置 `<CharacterSet>Unicode</CharacterSet>`
3. **TransManager.lua 遗漏**：新增战力必须同时更新四处（获取值、格式文本、StrsCat 参数、nAllPower 求和），否则会触发 `"导出战力值不匹配"` 错误
4. **tolua 导出遗漏**：如果忘记在 `lua_ServerAPI.cpp` 中导出常量，Lua 脚本中使用 `emPersonPower_xxx` 会是 nil，导致战力计算失败
5. **#pragma pack**：网络和数据库结构必须使用 `#pragma pack(push, 1)`，否则会因内存对齐导致数据错乱
6. **Part 接口方法名**：有的模块用 `GetXxxPower()`，有的用 `GetTotalPower()`，取决于接口定义。在 Person.cpp lambda 中调用时要与接口声明一致
7. **IGameDatabaseDef.h 四处一致**：`by<Name>Data` 字段必须在 4 个 DB 结构体中都添加且大小一致，遗漏任一处会导致数据偏移错乱
8. **EntityServer.cpp 两处 switch**：`FiltPersonContext()` 内有两个 switch 分支（普通登录 + 跨进程传送），两处都要添加 case，否则跨服/跨场景时部件数据丢失
9. **SaveActorToVan.cpp 两处导出**：`ExportDBContext`（DB 保存）和 `ExportMapContext`（跨进程）是不同调用点，变量名也不同（`pMaster`/`reqsaveactor` vs `pPerson`/`pTransContext`），注意区分
10. **新角色无数据**：`Parse<Name>PartInfo()` 必须处理 `pszData == nullptr` 或 `nLen == 0` 的情况（新角色首次登录无存档），应 `memset` 初始化后返回 true
11. **CreatePerson 遗漏部件创建**：`EntityServer.cpp` 中有 `new + 创建人物` 和 `reuse + 创建人物` 两个函数，两处都必须创建并添加新部件。遗漏会导致运行时 `GetEntityPart()` 返回 `nullptr`，所有依赖该部件的功能（包括 Lua 导出接口）静默失败
12. **BroadcastConsole 遗漏初始化**：新增部件的 ID 必须在 `BroadcastConsole.cpp` 的 `g_BuildPartToOtherClient` 数组中初始化。未初始化的部件 ID 值为 0（`memset` 清零），广播系统在遍历部件时会因值既不是 1（广播）也不是 2（不广播）而导致行为不确定

## 参考模块

| 模块 | 适用场景 | 特点 |
|------|----------|------|
| ManualServer | 通用模板 | 标准的 Server/Part/Scheme 模式 |
| CustomBroadcastServer | 带战力 + Lua 完整集成 | 含 GetTotalPower、Lua 事件触发器 |
| MilitaryExploitServer | 使用 GetTotalPower 的战力模块 | emPersonPower 集成示例 |
| BadgeServer | 使用 GetBadgePower 的战力模块 | 自定义方法名示例 |
