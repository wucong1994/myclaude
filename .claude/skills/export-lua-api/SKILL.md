---
name: export-lua-api
description: 将 C++ 接口导出到 Lua（通过 GameEntityAPI/GameEngineAPI + tolua++ 自动绑定）
version: 1.0.0
author: Claude Code
tags:
  - lua
  - binding
  - export
  - api
---

# 导出 C++ 接口到 Lua

将 C++ 函数导出供 Lua 脚本调用。本项目使用 **tolua++ 自动绑定**机制，不手动写 `lua_*` 函数。

## 核心原理

```
GameEntityAPI.h / GameEngineAPI.h (声明函数)
         ↓
GameEntityAPI.cpp (实现函数，通过 gZoneServiceProvider 调用底层服务)
         ↓
Server.pkg 中 $cfile "..\Src\GameEntityAPI.h" (tolua++ 扫描头文件)
         ↓
编译 LuaServer → tolua++ 自动生成 lua_ServerAPI.cpp 中的绑定代码
         ↓
Lua 脚本直接调用函数名
```

## 适用场景

- 将某个 Part/Server 的接口导出到 Lua（查询、GM 设置、调试工具等）
- 新增全可调用的游戏系统 API

## 执行步骤

### 1. 在 GameEntityAPI.h 中声明函数

文件：`Server/LuaServer/Src/GameEntityAPI.h`

命名规则：`系统名 + 动作名`，参数第一个必须是 `int nActor`（玩家服务器序号）

```cpp
//////////////////////////////////////////////古宝系统相关的API开始//////////////////////////////////////////

// 查询：古宝星级（未激活返回 0）
int GubaoGetStarLevel(int nActor, int nGubaoID);

// GM 设置：直接设置古宝星级
void GubaoSetStarLevel(int nActor, int nGubaoID, int nLevel);

//////////////////////////////////////////////古宝系统相关的API结束//////////////////////////////////////////
```

**注意：**
- 用注释块头尾标记区域（`// XXX 开始` / `// XXX 结束`），便于查找
- 函数参数使用 `int` 类型，tolua++ 对基本类型绑定最稳定
- 返回值也使用 `int` / `bool` / `const tchar*` 等基本类型
- **禁止** 在 `lua_GameExternAPI.h` 中手动写 `luaA_*` 函数（那是给不依赖 tolua++ 的特殊场景用的）

### 2. 在 GameEntityAPI.cpp 中实现

文件：`Server/LuaServer/Src/GameEntityAPI.cpp`

标准模板：通过 `nActor` 获取 `IPerson*`，再 `GetEntityPart` 获取对应 Part 指针调用

```cpp
//////////////////////////////////////////////古宝系统相关的API开始//////////////////////////////////////////

// 获取古宝星级
int GubaoGetStarLevel(int nActor, int nGubaoID)
{
    IPerson* pPerson = (IPerson*)gZoneServiceProvider->GetZoneManager()->GetEntityWorld()->Get((DWORD)nActor, tEntity_Class_Person);
    if (pPerson == nullptr) return 0;

    IGubaoPart* pGubaoPart = (IGubaoPart*)pPerson->GetEntityPart(ENTITYPART_PERSON_GUBAO);
    if (pGubaoPart == nullptr) return 0;

    return (int)pGubaoPart->GetGubaoStarLevel((WORD)nGubaoID);
}

// GM 设置古宝星级
void GubaoSetStarLevel(int nActor, int nGubaoID, int nLevel)
{
    IPerson* pPerson = (IPerson*)gZoneServiceProvider->GetZoneManager()->GetEntityWorld()->Get((DWORD)nActor, tEntity_Class_Person);
    if (pPerson == nullptr) return;

    IGubaoPart* pGubaoPart = (IGubaoPart*)pPerson->GetEntityPart(ENTITYPART_PERSON_GUBAO);
    if (pGubaoPart == nullptr) return;

    pGubaoPart->SetGubaoStarLevel((WORD)nGubaoID, (BYTE)nLevel);
}

//////////////////////////////////////////////古宝系统相关的API结束//////////////////////////////////////////
```

**注意：**
- 空指针检查不能省，直接 return 默认值
- 类型转换用 C 风格强转 `(IPerson*)` / `(WORD)` / `(BYTE)`（与项目现有代码一致）
- 不需要额外 include 头文件——`GameEntityAPI.h` 已经通过前向声明和已有 include 覆盖了大部分场景；如果需要新的 Part 接口，在 `GameEntityAPI.h` 顶部 `#include` 对应的 `IXXXServer.h`

### 3. 确认 Server.pkg 已包含 GameEntityAPI.h

文件：`Server/LuaServer/package/Server.pkg`

确认存在这一行（默认已有）：
```
$cfile "..\Src\GameEntityAPI.h"
```

不需要修改此文件，除非要新增引用其他头文件。

### 4. 编译 LuaServer

```cmd
cd Bat
_buildserver.bat Release
```

或者单独编译 LuaServer：
```cmd
cd Server/LuaServer/Build
devenv LuaServer.vcxproj /build Release
```

tolua++ 会在编译时自动扫描 `GameEntityAPI.h`，生成绑定代码到 `lua_ServerAPI.cpp`。

### 5. 验证

在 Lua 脚本中直接调用函数名（不需要前缀）：
```lua
-- 查询古宝星级
local starLv = GubaoGetStarLevel(actor, gubaoID)

-- GM 设置星级
GubaoSetStarLevel(actor, gubaoID, 10)
```

## 已有示例

- **古宝系统**：`GubaoGetStarLevel`、`GubaoGetEnchantLevel`、`GubaoGetAchieveCount`、`GubaoIsActivated`、`GetGubaoPower`、`GubaoAddAchieveCount`
- 参考位置：`GameEntityAPI.h` 末尾的"古宝系统相关的API"区块
