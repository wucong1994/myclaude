---
name: new-feature-workflow
description: 新增游戏功能模块的完整端到端工作流（从需求分析到验证上线）
version: 1.0.0
author: Claude Code
tags:
  - workflow
  - feature
  - cpp
  - lua
  - end-to-end
---

# 新增游戏功能模块 - 完整工作流

本技能是 LONGWU 项目新增功能模块的**端到端工作流**，将所有相关技能（add-server-module、add-config-table、add-message-handler、create-lua-system、build-with-vs2022）和规范（development-rules、cpp-coding-standards、lua-coding-standards、architecture-standards、database-standards、csv-table-standards）串联为一个完整的执行流程。

**使用场景**：当需要添加一个完整的游戏功能（如新的玩法系统、新的玩家属性、新的活动等）时，按此工作流依次执行。

## 输入参数

| 参数 | 说明 | 示例 |
|------|------|------|
| `feature_name` | 功能名称（英文 PascalCase） | `Badge`、`Manual`、`Arena` |
| `feature_desc` | 功能描述（中文） | "徽章"、"图鉴"、"竞技场" |
| `has_part` | 是否需要玩家部件 | `true`（大多数情况） |
| `has_power` | 是否需要战力系统 | `true` / `false` |
| `has_lua` | 是否需要 Lua 脚本层 | `true`（大多数情况） |
| `has_config` | 是否需要 CSV 配置表 | `true`（大多数情况） |
| `has_client_msg` | 是否需要客户端消息交互 | `true`（大多数情况） |
| `lua_system_type` | Lua 系统类型 | `server` / `task` / `activity` / `manager` |

## 工作流总览

```
阶段 0: 需求分析与前置检查
    ↓
阶段 1: C++ 模块基础搭建           ← add-server-module 第一阶段
    ↓
阶段 2: 数据定义与配置表            ← add-config-table
    ↓
阶段 3: 部件数据持久化              ← add-server-module 第 1.8 阶段
    ↓
阶段 4: 客户端消息处理              ← add-message-handler
    ↓
阶段 5: 战力系统集成                ← add-server-module 第二阶段（可选）
    ↓
阶段 6: Lua 脚本层                  ← create-lua-system + add-server-module 第三阶段
    ↓
阶段 7: 编译验证                    ← build-with-vs2022
    ↓
阶段 8: 完整性自查
```

---

## 阶段 0：需求分析与前置检查

### 0.1 强制前置检查（development-rules.md）

**绝对禁止臆测任何代码元素！** 在编写任何新代码前：

```
[ ] 每个要使用的类型/函数/常量都通过 Grep 搜索确认存在
[ ] 至少参考了 2-3 个相似的现有模块实现
[ ] 确认命名空间、包含文件、构造方式
```

### 0.2 参考模块选择

根据功能特点选择参考模块：

| 参考模块 | 适用场景 |
|----------|----------|
| `ManualServer` | 通用模板，标准 Server/Part/Scheme 模式 |
| `CustomBroadcastServer` | 带战力 + Lua 完整集成 |
| `MilitaryExploitServer` | 战力系统集成参考 |
| `BadgeServer` | 自定义战力方法名参考 |

### 0.3 搜索与确认

```bash
# 1. 搜索类似功能模块的目录结构
ls Server/*Server/

# 2. 搜索参考模块的接口定义
Grep: "I<参考模块>Server" in Server/<参考模块>/Include/

# 3. 搜索参考模块的部件实现
Grep: "C<参考模块>Part" in Server/<参考模块>/Src/

# 4. 确认最新的模块 ID 和部件 ID
Grep: "MSG_MODULEID_" in CommonMsg/DGlobalGameMsg.h
Grep: "ENTITYPART_PERSON_" in CommonMsg/DEntityProp.h

# 5. 确认最新的战力枚举（如需要）
Grep: "emPersonPower_" in CommonMsg/DGlobalMacro.h
```

### 0.4 确定功能范围

明确以下内容后再进入编码阶段：

```
[ ] 功能需要哪些数据字段（确定 DB 结构体大小）
[ ] 功能需要哪些配置表（CSV 表名、字段）
[ ] 功能需要哪些客户端消息（请求/响应对）
[ ] 功能是否影响其他玩家可见（决定广播设置：1=广播 / 2=不广播）
[ ] 功能是否需要战力贡献
[ ] 功能是否需要 Lua 脚本逻辑
```

---

## 阶段 1：C++ 模块基础搭建

> **对应技能**：`add-server-module.md` 第一阶段

### 1.1 定义模块标识

**文件 1**：`CommonMsg/DGlobalGameMsg.h`
- 在 `MSG_MODULEID_MAXID` 之前添加 `MSG_MODULEID_<FEATURE_NAME_UPPER>`

**文件 2**：`CommonMsg/DEntityProp.h`（如果 has_part = true）
- 在 `ENTITYPART_PERSON_MAXID` 之前添加 `ENTITYPART_PERSON_<FEATURE_NAME_UPPER>`

### 1.2 创建数据定义文件

**新建文件**：`CommonMsg/<FeatureName>Def.h`

必须包含：
- `#pragma pack(push, 1)` / `#pragma pack(pop)` 包裹所有网络和 DB 结构
- `tolua_begin` / `tolua_end` 标记需要导出到 Lua 的枚举和常量
- `S<FeatureName>DBData` 结构体（DB 持久化字段）
- `SMsgBuild<FeatureName>Part_ZC` 结构体（客户端构建消息）
- `S<FeatureName>Scheme` 结构体（配置表字段，如果 has_config = true）

### 1.3 创建目录结构

```
Server/<FeatureName>Server/
├── Build/
│   ├── <FeatureName>Server.vcxproj          ← 必须 Unicode 字符集
│   └── <FeatureName>Server.vcxproj.filters
├── Include/
│   └── I<FeatureName>Server.h               ← 接口定义
└── Src/
    ├── stdafx.h                              ← 必须包含
    ├── stdafx.cpp
    ├── <FeatureName>Server.h
    ├── <FeatureName>Server.cpp               ← 服务器实现
    ├── <FeatureName>Part.h                   ← 部件实现（如果 has_part）
    ├── <FeatureName>Part.cpp
    ├── <FeatureName>Scheme.h                 ← 配置管理（如果 has_config）
    └── <FeatureName>Scheme.cpp
```

### 1.4 实现接口文件

**文件**：`Server/<FeatureName>Server/Include/I<FeatureName>Server.h`

关键模式：
```cpp
struct I<FeatureName>Part : public IEntityPart
{
    // 如果 has_power = true
    virtual int GetTotalPower() = 0;
    // 业务接口...
};

struct I<FeatureName>Server
{
    virtual void Release() = 0;
    virtual I<FeatureName>Part* Create<FeatureName>Part() = 0;
};
```

> **规范检查（cpp-coding-standards.md）**：
> - 接口类 `I` 前缀，实现类 `C` 前缀
> - 成员变量 `m_` 前缀 + 类型前缀（`n`/`sz`/`f`/`b`/`dw`/`p`）
> - 头文件使用 `#pragma once` 或 `#ifndef` 保护

### 1.5 实现服务器类

**文件**：`Server/<FeatureName>Server/Src/<FeatureName>Server.cpp`

关键实现点：
1. 继承 `I<FeatureName>Server` + `IMessageHandler` + `IEventExecuteSink`
2. `Create()` 中：加载配置 → 注册消息处理器 → 订阅事件
3. `onMessage()` 中：按 `wKeyModule` 过滤 → 获取 Part → 转发
4. DLL 导出函数：`API_EXPORT I<FeatureName>Server* Create<FeatureName>Server()`

### 1.6 注册到 ZoneServiceProvider

**修改 3 个文件**：

| 文件 | 修改内容 |
|------|----------|
| `Server/ZoneServer/Include/IZoneServiceProvider.h` | 前向声明 + `Get<FeatureName>Server()` 虚方法 |
| `Server/ZoneServer/Src/ZoneServiceProvider.h` | 成员变量 + 方法声明 |
| `Server/ZoneServer/Src/ZoneServiceProvider.cpp` | 方法实现 |

> **规范检查（architecture-standards.md）**：
> - 通过 `IServer` 纯虚接口通信，禁止直接依赖实现类
> - 新服务必须注册到 `IZoneServiceProvider`

### 1.7 项目配置

**vcxproj 关键设置**：
- `<CharacterSet>Unicode</CharacterSet>`（**必须！**）
- 包含目录：`Common/`、`CommonMsg/`、`Base/`
- 引用库：`FacadeServer.lib`

**添加到解决方案**：在 `Server/Server.sln` 中添加项目引用

---

## 阶段 2：数据定义与配置表

> **对应技能**：`add-config-table.md`

### 2.1 创建 CSV 配置文件

**新建文件**：`Bin/Server/Data/Scp/<FeatureName>.csv`

> **规范检查（csv-table-standards.md）**：
> - 第1行：中文列名
> - 第2行：英文字段名，主键用 `#$(key)` 标记
> - 第3行：数据类型（int/string/float/bool）
> - 最后一列必须是"删除"列
> - **严禁单元格内使用英文逗号**，用中文逗号 `，` 或分号 `；` 替代

```csv
主键ID,名称,等级,数值,描述,删除
#$nID(key),szName,nLevel,nValue,szDesc,[]
int,string,int,int,string,string
1,配置项1,1,100,说明文字,删除
```

### 2.2 创建 Scheme 管理类

**头文件**：`Server/<FeatureName>Server/Src/<FeatureName>Scheme.h`
**实现文件**：`Server/<FeatureName>Server/Src/<FeatureName>Scheme.cpp`

关键模式：
- 继承 `ISchemeUpdateSink` + `Singleton<CScheme<FeatureName>>`
- `LoadScheme()` → `pSchemeEngine->LoadScheme("Scp/<FeatureName>.csv", this, true)`
- `OnSchemeLoad()` → `OnRead<FeatureName>(pCSVReader)` 按列索引递增读取
- `GetScheme(DWORD dwID)` → 通过 map 查询

> **规范检查**：
> - 配置管理使用 `ISchemeEngine` + `ISchemeUpdateSink` + Singleton 模式
> - 列索引递增读取（`nCol++`），支持热更新

### 2.3 在服务器初始化时加载

在 `C<FeatureName>Server::Create()` 中调用：
```cpp
if (!CScheme<FeatureName>::getInstance().LoadScheme()) return false;
```

---

## 阶段 3：部件数据持久化

> **对应技能**：`add-server-module.md` 第 1.8 阶段
> **前提**：`has_part = true`

### 3.1 定义数据长度宏

**文件**：`CommonMsg/DGlobalMacro.h`
```cpp
#define MAX_<FEATURE_NAME_UPPER>_DATALEN      <计算所需字节数>
```

### 3.2 添加 DB 结构体字段（4 处）

**文件**：`Common/IGameDatabaseDef.h`

在以下 **4 个结构体** 中添加同名字段 `by<FeatureName>Data[MAX_<FEATURE_NAME_UPPER>_DATALEN]`：

1. `DBREQ_RESULT_SELECTACTOR`（登录读取，约 line 1874）
2. `DBREQ_PARAM_SAVEACTOR`（下线保存，约 line 2002）
3. 第二个 `DBREQ_RESULT_SELECTACTOR` 变体（约 line 3915）
4. 扩展保存结构（约 line 8372）

> **搜索锚点**：搜索 `byPerfectSuitData`（当前最后一个字段），在其后统一添加。

### 3.3 添加跨进程传送字段

**文件**：`Common/DEntityBuild.h`
- `STransMapPersonContext` 中添加 `by<FeatureName>Data` 字段
- 搜索锚点：`short lGoodsQty;` 之前

### 3.4 注册 EntityServer 数据映射（2 处 switch）

**文件**：`Server/EntityServer/Src/EntityServer.cpp`

在 `FiltPersonContext()` 函数的 **两处** switch-case 中添加：
- **分支 1**：普通登录（`loginXlogout_Mode_Offline`，约 line 5864）
- **分支 2**：跨进程传送（`loginXlogout_Mode_ShootZone`，约 line 6228）

> **关键**：两处都要添加，否则跨进程传送时数据丢失！

### 3.5 CreatePerson 中创建部件（2 处函数）

**文件**：`Server/EntityServer/Src/EntityServer.cpp`

| 函数 | 方式 | 失败处理 |
|------|------|----------|
| new + 创建人物（约 line 1880） | `Server->CreatePart()` → `AddEntityPart()` | `Clean + SAFE_RELEASE` |
| reuse + 创建人物（约 line 2925） | `GetEntityPart()` → `Create()` | `Restore` |

> **关键**：两处都必须添加，否则 `GetEntityPart()` 返回 `nullptr`！

### 3.6 注册广播控制

**文件**：`Server/EntityServer/Src/BroadcastConsole.cpp`

在 `CBroadcastConsole` 构造函数中添加：
```cpp
g_BuildPartToOtherClient[ENTITYPART_PERSON_<FEATURE_NAME_UPPER>] = 2;  // 或 1
```

- `1` = 广播给其他客户端（外观、骑乘等可见部件）
- `2` = 不广播（背包、任务等私有部件）

### 3.7 注册保存逻辑（2 处导出）

**文件**：`Server/EnterManager/Src/SaveActorToVan.cpp`

| 处 | 函数 | 变量名 |
|----|------|--------|
| 处 1（约 line 622） | `ExportDBContext` | `pMaster` + `reqsaveactor` + `nSaveLen` |
| 处 2（约 line 1922） | `ExportMapContext` | `pPerson` + `pTransContext` + `nTransLen` |

### 3.8 Part 类核心数据方法

实现以下 `IEntityPart` 虚方法：

| 方法 | 用途 |
|------|------|
| `Create(pMaster, pszData, nLen, nLoginMode)` | 创建并导入数据 |
| `ExportDBContext(pszContext, nLen)` | 导出到 DB（下线保存） |
| `ExportMapContext(pszContext, nLen)` | 导出到跨进程传送 |
| `Parse<FeatureName>PartInfo(pszData, nLen, bLogin)` | 私有：解析二进制数据 |

> **关键**：`Parse` 必须处理 `pszData == nullptr` 的情况（新角色无存档）。
> **序列化格式**：头部 DWORD 计数 + 定长结构体数组（`memcpy` + 手动偏移）。

---

## 阶段 4：客户端消息处理

> **对应技能**：`add-message-handler.md`
> **前提**：`has_client_msg = true`

### 4.1 定义消息结构和动作 ID

**文件**：`CommonMsg/<FeatureName>Msg.h`（或在 `<FeatureName>Def.h` 中）

```cpp
#pragma pack(push, 1)

struct SMsg_<ActionName>_Req { ... };
struct SMsg_<ActionName>_Resp { ... };

#pragma pack(pop)

enum <FeatureName>ActionID
{
    <FEATURE_NAME>_ACTION_<ACTION1> = 1,
    <FEATURE_NAME>_ACTION_<ACTION2> = 2,
    // ...
};
```

### 4.2 实现消息处理（7 步标准流程）

在 `C<FeatureName>Server::onMessage()` 或 `C<FeatureName>Part::OnMessage()` 中：

```
步骤 1: 参数解析    → 检查消息长度，解析请求结构
步骤 2: 参数验证    → 验证参数有效性
步骤 3: 获取部件    → pPerson->GetEntityPart()
步骤 4: 业务检查    → 前置条件（等级、物品、状态）
步骤 5: 执行操作    → 调用部件方法
步骤 6: 记录日志    → TraceLn / OSS 日志
步骤 7: 返回响应    → SendMessage 到客户端
```

### 4.3 定义错误码

在 `CommonMsg/<FeatureName>Def.h` 中定义 `<FeatureName>ErrorCode` 枚举。

---

## 阶段 5：战力系统集成

> **对应技能**：`add-server-module.md` 第二阶段
> **前提**：`has_power = true`

### 需要修改的 5 个文件

| # | 文件 | 修改内容 |
|---|------|----------|
| 1 | `CommonMsg/DGlobalMacro.h` | `emPersonPower_<FeatureName>Power` 枚举（在 `emPersonPower_Max` 之前） |
| 2 | `Server/EntityServer/Src/Person.cpp` | `#include` + GetEmPersonPower lambda（数组末尾，**顺序必须与枚举一致**） |
| 3 | `Server/EntityServer/Src/PersonPropBank.cpp` | `nPropPower += m_pMaster->GetEmPersonPower(emPersonPower_<FeatureName>Power);`（在"后面增加战力在此行上面添加"之前） |
| 4 | `Server/LuaServer/Src/lua_ServerAPI.cpp` | `tolua_constant` 导出（在 `emPersonPower_Max` 之前） |
| 5 | `Bin/Server/Data/Lua/Entity/TransManager.lua` | **4 处修改**（获取值、格式文本、StrsCat、nAllPower 求和） |

> **关键陷阱**：
> - lambda 数组顺序必须与枚举值序号一一对应，否则战力串位
> - TransManager.lua 4 处都改，否则触发"导出战力值不匹配"错误
> - 忘记 tolua 导出会导致 Lua 中常量为 nil

---

## 阶段 6：Lua 脚本层

> **对应技能**：`create-lua-system.md` + `add-server-module.md` 第三阶段
> **前提**：`has_lua = true`

### 6.1 创建 Lua 文件结构

```
Bin/Server/Data/Lua/<FeatureName>/
├── <FeatureName>Server.lua       # 主逻辑（请求处理、事件响应）
├── <FeatureName>Config.lua       # 配置访问层
└── <FeatureName>UI.lua           # UI 交互（可选）

Bin/Server/Data/Lua_Cehua/
└── <FeatureName>Cfg.lua          # 策划配置数据
```

### 6.2 主逻辑文件模板

> **规范检查（lua-coding-standards.md）**：
> - 变量前缀：`n`/`sz`/`b`/`t`/`f`
> - 函数 `CamelCase`，常量 `UPPER_SNAKE_CASE`
> - 请求处理注册到 `gNormalRequestFun` 和 `gPublicRequestFun`
> - 事件订阅使用 `Publisher:Subscribe()`
> - 配置加载使用 `RequireVersionFile()`

```lua
-- 请求注册
gNormalRequestFun["Request<FeatureName>Action"] = 1
gPublicRequestFun["Request<FeatureName>Action"] = 1

-- 请求处理（14 步标准模板）
function Request<FeatureName>Action(param1, param2)
    -- 1. 功能开关
    if not LuaFuncIsOpen(VersionFuncID_<FeatureName>) then return end
    -- 2. 参数验证
    -- 3. 获取玩家
    local nActor = GetRequestSerialNo()
    if not nActor or nActor == 0 then return end
    -- 4-14. 业务逻辑...
end
```

### 6.3 事件触发器

常用触发器：
- `CreateLoginTrigger("FuncName", 0)` - 登录触发
- `CreateLogoutTrigger("FuncName", 0)` - 下线触发
- `CreateEnterZoneTrigger("FuncName")` - 进图触发

防重复创建模式：
```lua
if gMyTrigger ~= nil then
    DeleteTrigger(gMyTrigger)
    gMyTrigger = nil
end
gMyTrigger = CreateXxxTrigger("MyCallback")
```

### 6.4 注册到初始化脚本

在 `initcommon.lua` 或对应初始化脚本中添加：
```lua
RequireVersionFile("<FeatureName>/<FeatureName>Server.lua")
```

---

## 阶段 7：编译验证

> **对应技能**：`build-with-vs2022.md`

### 7.1 编译命令

**编译单个项目（推荐）**：
```powershell
powershell -Command "& 'H:\Program Files (x86)\vs2022\Common7\IDE\devenv.com' 'd:\LW20170101\Server\Server.sln' /Build Release /Project <FeatureName>Server /out 'd:\LW20170101\Bat\buildlog\<FeatureName>_vs2022.log'; Write-Output \"EXIT: $LASTEXITCODE\""
```

**编译整个 Server 解决方案**：
```powershell
powershell -Command "& 'H:\Program Files (x86)\vs2022\Common7\IDE\devenv.com' 'd:\LW20170101\Server\Server.sln' /Build Release /out 'd:\LW20170101\Bat\buildlog\Server_vs2022.log'; Write-Output \"EXIT: $LASTEXITCODE\""
```

### 7.2 编译失败处理

```
1. 读取日志文件，搜索 error 行
2. 分析错误原因
3. 修复代码
4. 重新编译
5. 循环直到 0 个错误
```

> **强制规则**：修改任何 `.h`、`.cpp`、`.vcxproj` 文件后，必须编译！

---

## 阶段 8：完整性自查

### 8.1 模块基础自查

```
[ ] MSG_MODULEID_<FEATURE_NAME> 已定义
[ ] ENTITYPART_PERSON_<FEATURE_NAME> 已定义（如果 has_part）
[ ] <FeatureName>Def.h 使用了 #pragma pack(push, 1)
[ ] I<FeatureName>Server.h 接口定义完整
[ ] C<FeatureName>Server 实现了 IMessageHandler
[ ] ZoneServiceProvider 3 个文件都已修改
[ ] vcxproj 使用 Unicode 字符集
[ ] 项目已添加到 Server.sln
```

### 8.2 数据持久化自查（has_part = true）

```
[ ] MAX_<NAME>_DATALEN 宏已定义，大小足够
[ ] IGameDatabaseDef.h 4 个结构体都添加了 by<Name>Data
[ ] DEntityBuild.h STransMapPersonContext 已添加字段
[ ] EntityServer.cpp FiltPersonContext() 两处 switch 都添加了 case
[ ] EntityServer.cpp CreatePerson 两处函数都创建并添加了部件
[ ] BroadcastConsole.cpp g_BuildPartToOtherClient 已初始化（值 1 或 2）
[ ] SaveActorToVan.cpp 两处导出（DB + 跨进程）都已添加
[ ] Part 类实现了 ExportDBContext() / ExportMapContext()
[ ] Part 类 Create() / Parse() 能处理空数据（新角色）
```

### 8.3 战力系统自查（has_power = true）

```
[ ] emPersonPower_<FeatureName>Power 枚举已添加
[ ] Person.cpp lambda 数组已添加且位置正确（与枚举顺序一致）
[ ] PersonPropBank.cpp nPropPower += 已添加
[ ] lua_ServerAPI.cpp tolua_constant 已导出
[ ] TransManager.lua 4 处修改完成
[ ] Part 类实现了 GetTotalPower() 方法
```

### 8.4 消息处理自查（has_client_msg = true）

```
[ ] 消息结构使用了 #pragma pack(push, 1)
[ ] 动作 ID 枚举已定义
[ ] onMessage() 中添加了 switch-case
[ ] 7 步标准流程完整
[ ] 错误码已定义
```

### 8.5 配置表自查（has_config = true）

```
[ ] CSV 文件格式正确（3 行头 + 数据 + 删除列）
[ ] CSV 无英文逗号
[ ] Scheme 类使用 Singleton + ISchemeUpdateSink
[ ] 列索引递增读取（nCol++）
[ ] 服务器 Create() 中调用了 LoadScheme()
```

### 8.6 Lua 脚本自查（has_lua = true）

```
[ ] 请求函数注册到 gNormalRequestFun / gPublicRequestFun
[ ] 变量命名使用前缀（n/sz/b/t/f）
[ ] 配置加载使用 RequireVersionFile()
[ ] 初始化脚本中已注册
[ ] 触发器有防重复创建逻辑
```

### 8.7 编译自查

```
[ ] 编译 0 错误 0 警告
[ ] 修改涉及的所有模块（Server、EntityServer、EnterManager 等）都已重新编译
```

---

## 文件修改总清单

### 新建文件

| 文件 | 条件 |
|------|------|
| `CommonMsg/<FeatureName>Def.h` | 始终 |
| `Server/<FeatureName>Server/` 整个目录 | 始终 |
| `Bin/Server/Data/Scp/<FeatureName>.csv` | has_config |
| `Bin/Server/Data/Lua/<FeatureName>/` 目录 | has_lua |
| `Bin/Server/Data/Lua_Cehua/<FeatureName>Cfg.lua` | has_lua + has_config |

### 修改文件（按阶段）

| 阶段 | 文件 | 修改内容 | 条件 |
|------|------|----------|------|
| 1 | `CommonMsg/DGlobalGameMsg.h` | 模块 ID | 始终 |
| 1 | `CommonMsg/DEntityProp.h` | 部件 ID | has_part |
| 1 | `Server/ZoneServer/Include/IZoneServiceProvider.h` | 前向声明 + 虚方法 | 始终 |
| 1 | `Server/ZoneServer/Src/ZoneServiceProvider.h` | 成员变量 + 声明 | 始终 |
| 1 | `Server/ZoneServer/Src/ZoneServiceProvider.cpp` | 方法实现 | 始终 |
| 1 | `Server/Server.sln` | 添加项目 | 始终 |
| 3 | `CommonMsg/DGlobalMacro.h` | 数据长度宏 | has_part |
| 3 | `Common/IGameDatabaseDef.h` | 4 处 DB 结构体 | has_part |
| 3 | `Common/DEntityBuild.h` | 跨进程传送结构 | has_part |
| 3 | `Server/EntityServer/Src/EntityServer.cpp` | FiltPersonContext 2 处 + CreatePerson 2 处 | has_part |
| 3 | `Server/EntityServer/Src/BroadcastConsole.cpp` | 广播控制 | has_part |
| 3 | `Server/EnterManager/Src/SaveActorToVan.cpp` | 保存逻辑 2 处 | has_part |
| 5 | `CommonMsg/DGlobalMacro.h` | 战力枚举 | has_power |
| 5 | `Server/EntityServer/Src/Person.cpp` | include + lambda | has_power |
| 5 | `Server/EntityServer/Src/PersonPropBank.cpp` | 战力汇总 | has_power |
| 5 | `Server/LuaServer/Src/lua_ServerAPI.cpp` | tolua 导出 | has_power |
| 5 | `Bin/Server/Data/Lua/Entity/TransManager.lua` | 4 处修改 | has_power |

### 修改文件计数统计

| 场景 | 新建文件数 | 修改文件数 |
|------|-----------|-----------|
| 最简模块（无 part/power/lua） | ~8 | ~4 |
| 标准模块（part + config + msg） | ~12 | ~12 |
| 完整模块（part + power + lua + config + msg） | ~15 | ~17 |

---

## 常见陷阱汇总

| # | 陷阱 | 后果 | 预防 |
|---|------|------|------|
| 1 | 枚举与 lambda 数组顺序不一致 | 战力串位 | 枚举和 lambda 必须同时追加到末尾 |
| 2 | Unicode 字符集未设置 | 编译或运行时中文乱码 | vcxproj 检查 `<CharacterSet>Unicode</CharacterSet>` |
| 3 | TransManager.lua 遗漏修改 | "导出战力值不匹配"错误 | 4 处全改 |
| 4 | tolua 导出遗漏 | Lua 中常量为 nil | 搜索 `emPersonPower_Max` 确认 |
| 5 | `#pragma pack` 缺失 | 数据对齐错乱 | 所有网络和 DB 结构必须 pack(1) |
| 6 | IGameDatabaseDef.h 4 处不一致 | 数据偏移错乱 | 4 个结构体字段名和大小完全一致 |
| 7 | FiltPersonContext 只改 1 处 switch | 跨服/跨场景数据丢失 | 两处 switch 都改 |
| 8 | SaveActorToVan 变量名用错 | 编译报错或数据错乱 | 处 1 用 pMaster/reqsaveactor，处 2 用 pPerson/pTransContext |
| 9 | Parse 不处理空数据 | 新角色登录崩溃 | pszData==nullptr 时 memset 初始化返回 true |
| 10 | CreatePerson 只改 1 处 | GetEntityPart 返回 nullptr | new + reuse 两处都改 |
| 11 | BroadcastConsole 未初始化 | 广播行为不确定 | 新部件 ID 必须初始化为 1 或 2 |
| 12 | CSV 使用英文逗号 | 读表解析错误 | 用中文逗号或分号替代 |
| 13 | 臆测函数/类型名 | 编译报错或逻辑错误 | 每个元素都 Grep 搜索确认 |

---

## 快速执行命令参考

```bash
# 搜索模块 ID 添加位置
Grep: "MSG_MODULEID_MAXID" in CommonMsg/DGlobalGameMsg.h

# 搜索部件 ID 添加位置
Grep: "ENTITYPART_PERSON_MAXID" in CommonMsg/DEntityProp.h

# 搜索战力枚举添加位置
Grep: "emPersonPower_Max" in CommonMsg/DGlobalMacro.h

# 搜索 DB 结构体添加位置
Grep: "byPerfectSuitData" in Common/IGameDatabaseDef.h

# 搜索 FiltPersonContext switch 位置
Grep: "FiltPersonContext" in Server/EntityServer/Src/EntityServer.cpp

# 搜索 CreatePerson 部件添加位置
Grep: "PerfectSuitPart" in Server/EntityServer/Src/EntityServer.cpp

# 搜索 BroadcastConsole 添加位置
Grep: "g_BuildPartToOtherClient" in Server/EntityServer/Src/BroadcastConsole.cpp

# 搜索 SaveActorToVan 添加位置
Grep: "PerfectSuitPart\|byPerfectSuitData" in Server/EnterManager/Src/SaveActorToVan.cpp

# 搜索战力汇总添加位置
Grep: "后面增加战力在此行上面添加" in Server/EntityServer/Src/PersonPropBank.cpp

# 搜索 tolua 导出添加位置
Grep: "emPersonPower_Max" in Server/LuaServer/Src/lua_ServerAPI.cpp

# 搜索 TransManager.lua 修改位置
Grep: "GetActorAllZhanLiPowerText" in Bin/Server/Data/Lua/Entity/TransManager.lua
```
