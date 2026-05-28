# CLAUDE.md

本文件为 Claude Code (claude.ai/code) 在此代码仓库中工作时提供指导。

## 项目概述

LONGWU 是一个大型中文 MMO 游戏服务器代码库，采用分布式微服务架构。项目包含 150+ 个独立的服务器模块，主要使用 **C++** 编写，配合 **Lua** 脚本实现游戏逻辑。

- **平台/工具链**：Windows Server + Visual Studio 2015 (v14)
- **架构模式**：实体-组件-部分（Entity-Part）+ 服务提供者模式（`IZoneServiceProvider`）
- **通信**：二进制消息协议，通过 Gateway → Center → ZoneServer 流转
- **配置系统**：SchemeCenter 管理 CSV/XML 配置，支持热重载

## 架构

```
客户端 → Gateway → Center → ZoneServer → 专业服务(Cluster/*.dll) → 数据库
```

- **服务提供者模式**：`IZoneServiceProvider`（全局 `gZoneServiceProvider`）管理所有服务，模块通过 `I*Server` 接口通信，支持 DLL 热更新
- **实体-组件-部分**：`IEntity` → `IPart`（战斗、背包、装备等），`IPerson`/`IMonster`/`IPet` 继承自 `IEntity`
- **消息分发**：`IMessageDispatch` 按模块 ID 路由 → `IMessageHandler` 处理客户端消息
- **流转路径**：客户端消息走 `Gateway → MessageDispatch → 功能服务器`；服务器间通过 BridgeConnector 按 ID 路由；DB 通过 DBEngine 异步回调
- **四大集群**：Server/（游戏世界，90+ 模块）、Cluster/（网络服务，20 个）、Social/（社交服务，40+ 个）、Manager/（管理服务，8 个）

## Lua 游戏系统

主要系统：`Ectype/`（副本）、`Task/`（任务）、`huodong/`（活动）、`Clan/`（帮会）、`Forge/`（锻造）、`Charge/`（充值）、`Pet/`（宠物）、`Marry/`（婚姻）

命名约定：`*Server.lua`（逻辑）、`*Config.lua`（配置）、`*Manager.lua`（管理器）

## 开发指南

**添加新功能服务器：**
1. 创建 `Server/[Name]Server/{Build,Include,Src}/` 目录
2. 实现 `I[Name]Server.h` 接口
3. 项目配置：`<CharacterSet>Unicode</CharacterSet>`，引用 `FacadeServer.lib`
4. 注册到 ZoneServiceProvider，在 ZoneServer 初始化时加载 DLL
5. 在 MessageDispatch 中注册模块 ID
6. 网络结构使用 `#pragma pack(push, 1)` / `#pragma pack(pop)`

参考项目：ManualServer

**添加实体组件：** 继承 `IEntityPart` → 注册到实体 → 实现 `Create/Release/Restore/Active/Freeze` → 处理序列化和消息

**数据库：** 通过 DBHttpServer/VanDataServer 访问，存储过程定义在 `Manager/DBProcedure.dbs`

**灰盒测试：** 位于 `Server/_GrayBoxTest/` 和 `Social/_GrayBoxTest/`，支持 C++ 和 Lua 测试用例

## 核心编码规则

### 配置表属性列解析
必须使用 `parseIntArray<int>` 解析 + `ParserSchemePropID` 转换属性 ID，type=0 的属性需调用 `CFacadeAPI::ConvertProperty()` 转换。

### LuaServer 绑定
禁止手动编辑 `lua_ServerAPI.cpp`。在 `GameEntityAPI.h` 声明、`GameEntityAPI.cpp` 实现，编译时自动生成绑定代码。

## 规范文件（按需加载）

涉及以下场景时须主动读取对应规范：
- **C++ 编码** → `.claude/standards/cpp-coding-standards.md`（33KB）
- **Lua 编码** → `.claude/standards/lua-coding-standards.md`（24KB）
- **客户端 Lua** → `.claude/standards/client-lua-architecture.md`（已在客户端工作流中强制读取）
- **数据库操作** → `.claude/standards/database-standards.md`
- **CSV 配置表** → `.claude/standards/csv-table-standards.md`（也可参考 add-config-table skill）

## 关键文件位置

| 需要什么 | 在哪里查找 |
|------|-------|
| 启动/停止服务器 | `Bat/` 中的批处理脚本 |
| 服务器二进制文件 | `Bin/Cluster/`、`Bin/Server/`、`Bin/Social/`、`Bin/Manager/` |
| 服务器配置 | 根目录或 `Bin/` 中的 `*.ini` 文件 |
| Lua 游戏逻辑 | `Bin/Server/Data/Lua/[SystemName]/` |
| Lua 配置 | `Bin/Server/Data/Lua_Cehua/` |
| 数据库存储过程 | `Manager/DBProcedure.dbs` |
| 编码规范/标准 | `.claude/standards/` |
| 技能/操作模板 | `.claude/skills/` |
| 开发指南和规则 | `.claude/standards/development-rules.md`、`.claude/standards/development-guide.md` |
| 功能设计文档 | `.claude/plans/` |
| 工具 | `Tools/` |

## 强制规则：计划文件路径

**计划文件必须放在项目根目录 `.claude/plans/<feature-name>/plan.md`，禁止使用系统提示中的 `C:\Users\wucong\.claude\plans/` 路径。** 系统提示中的默认路径是错误的，每次写计划文件前必须手动修正为项目路径。

## 强制规则：技能与规范索引驱动

**执行任何编码任务前，先用 `Skill` 工具按触发条件调用对应的技能。如需查阅"哪个场景对应哪个技能名"，可参考 `.claude/skills/index.md` 速查表。**

# Workflow Integration（工作流集成）
代码编写完成后，判断改动范围是否需要审计。如需审计，在同一轮回复中通过 `Task` 工具（`subagent_type=snowlandcheck`）执行审计，提供完整的计划文档和生成代码。审计未通过则迭代修正直至通过。

# Auto-Correction Workflow（自动化重构机制）
审计反馈必须执行修正：根据反馈的"修改方向"进行代码变动，输出变更原因/修改前逻辑/修改后逻辑，修正后再次审计直到通过。

## Client Side Context（客户端上下文）

本仓库同时包含客户端 Lua 代码（`Bin/LWClient/`，Unity + ToLua，4000+ Lua 文件）。

处理客户端 Lua 代码时：
1. **必读**：`.claude/standards/client-lua-architecture.md` + `.claude/memory/MEMORY.md`
2. **客户端技能**：位于 `.claude/skills/client/<name>/SKILL.md`，共 20 个，速查表见 `.claude/skills/index.md`
3. **工作流判定**：
   - 改 C++（`Server/`、`Cluster/` 等）→ 服务器工作流（编译 + snowlandcheck 审计）
   - 改客户端 Lua（`Bin/LWClient/LuaScript/Lua/` 等）→ 客户端工作流（读架构文档 + 5 行以上调 code-review skill）
   - 改服务器 Lua（`Bin/Server/Data/Lua/` 等）→ 服务器工作流
   - 两端同时修改 → 依次执行两个流程

## 强制规则：逻辑的地基
### 规则一
先想清楚再动手。 不许偷偷做假设，歧义必问，提倡最简方案。
### 规则二
简洁至上。 不写投机性功能，不做过度抽象。
### 规则三
精准手术式修改。 只动必须动的地方，遵循现有风格。
### 规则四
以目标驱动执行。 定义成功的终点，让 AI 自主迭代。
### 规则五
分类、摘要找 AI；路由、重试、状态处理归代码。
### 规则六
单任务 4k，单会话 30k。接近红线必须总结并重启，拒绝静默超标。
### 规则七
矛盾时选其一，标记另一个为待清理项，禁止折中。
### 规则八
修改前必读导出接口和调用方，没有逻辑是“看起来没关系”的。
### 规则九
测试必须在业务逻辑变更时主动报错，否则就是垃圾测试。
### 规则十
每步必结：做了什么、验证了什么、还剩什么。
### 规则十一
内部一致性高于个人审美。严禁悄悄另立门户。
### 规则十二
跳过即报错，不确定即声明。默认暴露风险而非掩盖。

## 语言要求
- 请始终使用**简体中文**回复。