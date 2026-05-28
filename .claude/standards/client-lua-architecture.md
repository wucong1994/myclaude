# 客户端 Lua 架构与编码规范

本文档描述龙武手游客户端 Lua 脚本系统的架构、编码规范和开发规则。处理客户端 Lua 代码时，Claude Code 必须先读取本文档。

## 项目概述

龙武手游客户端 Lua 脚本系统，基于 Unity + ToLua 框架。共 4000+ Lua 文件，运行于 ToLua 环境（与 C# 通过绑定交互）。
**技术栈**: Unity (C#) + Lua 5.3 + Protobuf
**入口**: `Lua/Main.lua`

---

## 架构

### 分层结构

```
应用层:    Main.lua → GameStateManager (状态机: Login/Loading/Running)
业务层:    Lua/Client/ (120+ 模块，按功能分目录)
通信层:    Lua/Protocol/ + Lua/Client/Network/
数据层:    Lua/Lua_CeHua/ (200+ CSV配置表) + rktScheme
表现层:    Lua/GuiSystem/ + Lua/Render/
引擎层:    Lua/Common/ (OOP、事件、定时器、工具)
```

### OOP 基础（Common/class.lua）

所有类通过 `CObject:new()` / `CObject:delete()` 创建销毁，用 Metatable 实现继承：

```lua
local MyClass = CObject:new()
function MyClass:Initialize() end
function MyClass:Uninitialize() end
```

### 事件系统（EventEngine.lua）

全局事件总线 `rktEventEngine`，三级寻址：事件ID → 源类型 → 源ID：

```lua
rktEventEngine:SubscribeExecute(EventID.XXX, handler, self)
rktEventEngine:UnSubscribeExecute(EventID.XXX, handler)
-- 投票事件（可否决）
rktEventEngine:SubscribeVote(EventID.XXX, handler, self)
rktEventEngine:FireVote(EventID.XXX, ...)
```

**EventID 规范：** 所有客户端事件ID统一定义在 `Lua/Common/EventDef.lua`，按模块分段预留（每段10个），禁止在模块文件内定义全局 EventID。

### UI 系统（GuiSystem/）

通过 `UIManager` 全局表 + Metatable 实现按需 require
窗口UIWindow由UIManager管理动态加载，GuiWindowList 配置继承UIWindow脚本，GuiAssetList 配置相关窗口
三层基类：`UIEventContainer` → `UIWindow`（异步）/ `UIControl`（同步）/ `UISubPanel`（异步）

相关Unity组件defines.lua中没有定义，加上命名空间

UI层级从低到高：BackgroundLayer → InputEventLayer → MainHUDLayer → WindowLayer → SpecialTopLayer → OperaLayer → NameLayer → MiniGameUILayer

**关键规则：**
- `isLoaded()` 仅表示 prefab 是否已加载，与窗口是否可见无关。`Show()` 既触发加载也控制可见，已加载的窗口 Hide 后 `isLoaded()` 仍为 true
- **`Show()` 必须每次调用，不得用 `isLoaded()` 跳过**。Hide 后的窗口 `isLoaded()` 仍为 true，但不可见，必须再次 `Show()` 才能显示。正确模式：先 `Show()`，再用 `isLoaded()` 判断是否能立即操作 UI（未加载时等 `OnAttach`）
- 外部驱动型窗口（如广播队列）：先入队数据，再调 `Show()` 触发显示/加载；`OnAttach` 末尾检查队列启动播放
- `Show()` 调用时 prefab 可能未加载，必须用 `self:isLoaded()` 判断；未加载的逻辑移到 `OnAttach` 末尾执行
- UISubPanel 使用前必须调用 `SetSubPanelAssetPath` 和 `SetSubPanelParentNode`，再调用 `ShowOrFetchSubPanel`
- Cell 需独立 UIControl 脚本；父窗口克隆 GameObject 后调用 Attach，通过 SetData 传数据，禁止直接操作 Cell 内部组件
- UI事件用 `self:AddListener(组件, "onClick", self.OnXxx, self)` 绑定，第一个参数是**组件本身**（不是 `.gameObject`），销毁时自动清理
- **异步加载时序：禁止在异步加载组件上直接调用业务方法**。UIWindow/UISubPanel 的 prefab 是异步加载的，`Show()`/`ShowOrFetchSubPanel()` 后 `isLoaded()` 可能仍为 false。需要传递数据时必须通过 `SetData()` + `m_pendingData` 模式：未加载时存入 pending，`Attach` 完成后取出处理。禁止在 `ShowOrFetchSubPanel()` 后直接调用子面板方法（如 `SelectGroup`）

### Controls 组件序列化规范

UI 预设组件序列化到 `self.Controls`，命名格式 `m_` + 功能描述 + 类型后缀（`Btn`/`Txt`/`Img`/`Tog`/`Scroll`/`Node|Panel|Grid|List`/`Item|Cell`）。开发新UI时调用 `ui-controls-spec` skill 查看完整类型表和组件清单格式。

### 网络协议

消息流：`Network:Send(module, action, data)` → TCP → `NetMessageDispatcher:Dispatch(module, action, body)` → 各模块 Handler

协议定义在 `Lua/Protocol/AllProtocol.lua`（自动生成，勿手改），协议中心 `rktProtocolCenter` 处理序列化。

### 配置表系统

1. lua配置：`Lua/Lua_CeHua/` 下，定义为全局table，CeHuaInit require加载
2. csv配置：`DSchemeNameDef` 中定义文件名，rktScheme 按需动态加载；`GetSchemeInfoDBC` 加载二进制csv，`GetSchemeInfo` 加载csv转lua table

**新建 CSV 时**（包含在新功能编码中）：调用 `new-csv` skill，同步生成文件并在 `DSchemeNameDef.lua` 注册常量。

### 模块加载机制

通过 `IGame` 全局表 + Metatable 实现按需 require，访问 `IGame.ModuleName` 时自动加载并调用 `Initialize()`。模块注册在 `Lua/Client/ModuleList.lua`。

初始化顺序（Main.lua）：Protocol → Common → Render → Client → GuiSystem → SDK → Login

### 模块数据管理

模块负责持有并维护与服务器对接的客户端数据，分两类：

**1. 静态配置数据**（csv/lua配置表，初始化时加载，不变）
- 在 `Initalize()` 中读取，存入模块成员变量
- 用 `IGame.rktScheme:GetSchemeTable(CSV_NAME)` 加载并转换为结构化 table
- 对外提供 `GetXxxConfig(id)` 类 getter，禁止外部直接访问原始配置 table

**2. 动态服务器数据**（协议同步，随游戏状态变化）
- 在 `Initalize()` 中通过 `IGame.Network:RegHandler(MODULE_ID, ACTION_ID, handler)` 注册消息处理
- 在 `Destroy()` 中调用 `IGame.Network:UnRegHandler` 全部反注册（防泄漏）
- 收到协议后更新成员数据，再 `rktEventEngine.FireEvent` 通知 UI 刷新
- 对外提供 `GetXxxData()` / `SetXxxData()` getter/setter，禁止外部直接写模块数据
- `ExitCleanData()` 退出登录时清空动态数据；`SwitchAreaCleanData()` 切换大区时清空

**发送协议：**
```lua
local msg = { field = value }
IGame.Network:Send(msg, MSG_MODULEID_XXX, MSG_XXX_ACTION, MSG_ENDPOINT_GAME)
-- 跨服协议用 MSG_ENDPOINT_SOCIAL
```

**数据命名约定：**
- 配置缓存：`m_tXxxCfg` / `m_tXxxConfig`
- 服务器同步数据：`m_tXxxData` / `m_tXxxList`
- 状态标记：`m_bXxx`（bool）、`m_nXxx`（number）

---

## 主要目录

| 目录 | 内容 |
|------|------|
| `Lua/Client/` | 120+ 业务模块（战斗、背包、社交、副本等） |
| `Lua/GuiSystem/WindowList/` | 所有UI窗口实现 |
| `Lua/Common/` | OOP基类、工具函数（helpfunc、rktTimer、EventEngine等） |
| `Lua/Protocol/` | 网络协议（自动生成） |
| `Lua/Lua_CeHua/` | 策划配置表 |
| `Lua/Render/` | 场景、摄像机、渲染质量管理 |
| `Lua/Guide/` | 新手引导 |

---

## 需求分析规范

分析新功能需求时，**动手写代码前**调用 `analyze-requirements` skill，依次输出客户端数据清单和配置文件草稿，确认后再进入编码阶段。

## 禁止假设，必须验证

**凡是不能从当前上下文直接确认的信息，必须验证，不得假设。** 适用于以下所有场景：

| 场景 | 要求 |
|------|------|
| **条件分支/状态机** | 写码前提取所有变量维度，列出**完整状态组合表**（当前状态 × 输入类型 × 队列状态 等），每个格子填期望行为。有歧义的格子标出来与用户确认，不得自行假设。写码后逐条走读验证，每个 if/elseif 必须能对应到表中某一行 |
| **复合条件语义分解** | 当一个 `if` 需要多个条件组合时，**先列出每个独立的触发原因及其业务语义**，再分别写条件，最后用 `or` 组合。禁止把不相关的条件嵌套进同一个 `and` 表达式凑覆盖率。每个条件分支必须能用一句业务语言解释（如"滚动完成→结束"、"时间到期+有后续→打断"），不能解释的说明语义混乱需拆分 |
| **接口调用** | 调用函数前 grep 确认函数存在、参数顺序正确，不凭记忆 |
| **数据字段** | 协议/CSV 字段名必须查定义文件核对，不凭记忆拼写 |
| **时序依赖** | 涉及异步/定时器/多步骤时序时，画时间线推演，标注每个时刻的状态变化 |
| **边界值** | nil、空表、0、负数、首条/末条 等边界必须显式考虑 |
| **nil 防空语义** | 写 `data and X` 防空判断前，必须先确认 nil 在该业务场景下的含义（异常？未初始化？合法空状态？）。服务端 Part 数据字段为 nil 通常表示"未开启/未激活"，属于正常业务状态，不得用 `data and X` 跳过。必须列出变量的完整取值空间（nil / 默认值 / 正常值），逐个标注期望行为 |
| **生命周期** | 对象/窗口可能未创建或已销毁，必须判空后再操作 |

**执行方式：**
1. 需求分析输出状态表或时间线后，等用户确认再编码
2. 编码完成后用测试场景逐行走读，覆盖表中每种组合
3. **每次改动后，必须重新验证所有被改动代码调用或依赖的函数**，不得将旧代码视为"已正确"而跳过。改动引入新状态/新条件时，所有读取这些状态的代码都要重新走读

## 开发规范

- **最小改动原则**：改动前先问"现有机制能否用最简单的方式解决"，优先调参数 > 加字段 > 改已有函数 > 加新函数 > 加新机制。每一层都要先确认上一层不可行才往下走，禁止在简单需求上引入不必要的复杂度
- **注释语言**：与现有文件保持一致（该项目为中文注释）
- **协议文件**：`AllProtocol.lua`、`ProtocolModuleActionMap.lua` 为自动生成，禁止手动修改
- **配置表**：lua配置`Lua_CeHua/`，csv配置`../../Server/Data/Scp`；新建 CSV 调用 `new-csv` skill（4行头格式 + DSchemeNameDef 注册）
- **UI窗口**：继承 `UIWindow`，在 `GuiSystem/WindowList/` 对应功能目录下创建
- **列表 Cell**：继承 `UIControl`，与父窗口同目录，命名加 `Widget`/`Item` 后缀（如 `EquipItem.lua`）
- **模块**：新业务模块在 `Client/` 下创建，注册到 `ModuleList.lua`
- **数据封装**：有 Part 的模块，Client 层禁止直接读写 Part 内部数据字段，必须通过 Part 提供的 Update/Get 方法操作；无 Part 的模块，数据由 Client 自身成员变量持有，对外通过 getter/setter 访问，UI 层禁止直接写 Client 内部数据
- **代码自审**：单次代码修改超过 5 行时必须调用 `code-review` skill 审核；5 行及以下按 `code-review` 清单心算检查即可

## 三级记忆系统

项目共享记忆库位于 `.claude/memory/`，完整索引见 `.claude/memory/MEMORY.md`。
工作中遇到对应系统时，读取 `systems/` 下的速查卡（L2），需要深度信息时读取子目录的 L3 文件。
铁律（feedback_*.md）为团队编码红线，所有人必须遵守。

| L2 速查 | 路径 | 覆盖范围 |
|---------|------|----------|
| UI 系统 | `.claude/memory/systems/ui.md` | UIWindow/UISubPanel/UIControl 生命周期、异步加载、Controls |
| 事件系统 | `.claude/memory/systems/event.md` | rktEventEngine 订阅/投票/FireEvent、EventID 规范 |
| 网络协议 | `.claude/memory/systems/network.md` | Send/RegHandler/Dispatch、跨服通信 |
| 数据系统 | `.claude/memory/systems/data.md` | CSV/Lua 配置加载、rktScheme、模块数据管理 |
| 模块系统 | `.claude/memory/systems/module.md` | IGame 按需加载、ModuleList、生命周期 |
| OOP 基础 | `.claude/memory/systems/oop.md` | CObject 继承、Metatable、Initialize/Uninitialize |
| Lua 陷阱 | `.claude/memory/systems/lua-pitfalls.md` | end 匹配、nil 语义、数学推演、条件拆分 |

知识库为增量维护：工作中验证过的新知识追加到对应文件，过时内容及时修正。

## 与服务器端的交叉引用

- 当涉及客户端-服务器协议对接时，还需读取 `.claude/standards/client-cpp-protocol-guide.md`
- 当涉及 CSV 配置表时，还需参考 `.claude/standards/csv-table-standards.md` 和 `.claude/standards/csv-configuration-guide.md`
- 当涉及服务器端数据库操作时，参考 `.claude/standards/database-standards.md`
