# 技能与规范索引

> **说明**：服务器与客户端技能现已统一为 `<skill-name>/SKILL.md` 目录形式，符合 Anthropic Agent Skills 规范，由 `Skill` 工具自动发现。
> 本文件保留作为**人类可读的速查表**和**编码规范索引**，不再是 Claude 调用技能的必经入口。技能的发现与加载已由 `Skill` 工具直接完成；本文件只用于查阅"哪个场景用哪个技能名"。

## 操作类技能（按触发条件匹配，调用方式：`skill="<name>"`）

| 触发条件 | 技能名称 | 要点 |
|---------|---------|------|
| 修改了 `.h`/`.cpp`/`.vcxproj` 文件后 | `build-with-vs2022` | 必须编译，编译失败则修复后重编，即使只改一行也不跳过 |
| C++ 导出函数给 Lua、新增 Lua 可调用 API | `export-lua-api` | GameEntityAPI.h/cpp 声明+实现 → Server.pkg $cfile 引用 → tolua++ 自动绑定 → 编译 LuaServer；禁止手动改 lua_GameExternAPI.h |
| 创建新的 C++ 功能服务器模块 | `add-server-module` | 技能中已列出所有需要修改的文件和位置，直接按步骤执行 |
| 创建新的 Lua 游戏逻辑模块 | `create-lua-system` | 支持 server/task/activity/manager 四种类型 |
| 添加新的 CSV 配置表 + Scheme 管理类 | `add-config-table` | CSV 三行头格式 + Singleton + ISchemeUpdateSink |
| 为现有模块添加客户端消息处理 | `add-message-handler` | 7 步标准流程：参数解析→验证→获取部件→业务检查→执行→日志→响应 |
| 客户端 C→S/S→C 二进制协议对接 | `standards/client-cpp-protocol-guide.md` | C→S 用 IGame.Network:Send，S→C 需 RegHandler + ProtocolModuleActionMap + post_field 三件套 |
| 重构遗留代码 | `refactor-legacy-code` | 按检查项和优先级执行 |
| 添加完整游戏功能模块（C++ + 配置 + 消息 + 持久化 + Lua） | `new-feature-workflow` | 8 阶段端到端工作流，不可跳过或调整顺序 |
| 为新外显系统添加进阶装备功能（EquipEx） | `equipex-expansion` | 6 阶段 54 文件模板替换，覆盖 CommonMsg → ForgeServer → EntityServer → Lua → 客户端 |
| 修复代码问题后 | `record-coding-standard` | 主动评估是否需要记录为编码规范，无需用户提醒 |
| 读取 `.xlsx` Excel 文件 | `read-xlsx` | 必须用 Python + openpyxl，禁止 Read 工具直接读取 |
| 分析/理解项目代码 | `analyze-code` | 搜索定义、追踪调用、分析继承 |
| 服务端新增 DB 字段但 dbs 滞后导致登录尺寸校验失败 | `db-field-compat-shim` | wire 层字节剪裁 shim（读扩展+写剔除）；宏开关控制，DB 就绪后重编回滚 |
| 创建/修改 LWClient UI 预设（.prefab） | `create-ui-prefab` | Window 根挂 UIWindowBehaviour（GUID 27c4d489...）；控件按类登记到 Controls/Labels/Images/Buttons/Toggles/ScrollRects/Objects；字体仅用 msyhbd；按钮 m_Calls 留空交 Lua AddListener |

## 客户端技能（Lua / UI / 协议 / 数据，按触发条件匹配）

客户端技能源文件位于 `.claude/skills/client/<name>/SKILL.md`，调用方式与服务器技能一致：`skill="<name>"`。

| 触发条件 | 技能名称 | 要点 |
|---------|---------|------|
| 收到策划案/需求文档/PRD 需要在实现前分析 | `analyze-design-doc` | 逐项确认歧义，生成结构化输入后移交 brainstorming |
| 新功能需求分析（动手写代码前） | `analyze-requirements` | 输出客户端数据清单和配置文件草稿，确认字段来源无遗漏 |
| 修改或新增代码超过 5 行后 | `code-review` | 自审函数真实性、接口调用、字段名一致性、Lua end 匹配、生命周期、nil 语义等 11 项清单 |
| 需要弹出二次确认弹窗 | `confirm-dialog` | ConfirmPopWindow / CommonConfirmWindow 的接口和选型决策 |
| 在逻辑代码中读取 CSV 字段 | `csv-fields` | 字段声明格式、类型解析规则和 GetSchemeInfo 正确用法 |
| 使用 EnhancedListView/EnhancedScroller 实现虚拟列表 | `enhanced-listview` | 固定行高/动态行高/带 ToggleGroup 单选列表/四种集成模式 |
| 在 Lua 中克隆/销毁 GameObject、异步加载预制体 | `load-resource` | rkt.GResources 接口及配对规则，避免泄漏 |
| 在 Lua 代码中写中文字符串 | `localization` | _GT/_NGT/StrsCat/SPrintf 用法和决策速查表 |
| 新建业务模块（Client） | `new-client-module` | 完整代码模板：初始化、协议注册、数据管理、事件通知 |
| 新建 UIControl 列表 Cell 或子控件 | `new-ui-control` | 完整代码模板：Attach、SetData、事件绑定 |
| 新建 UISubPanel 异步子面板 | `new-ui-subpanel` | 完整代码模板：异步加载、SetData 缓存、生命周期 |
| 新建 UIWindow 主窗口 | `new-ui-window` | 完整代码模板：生命周期方法、事件绑定、注册说明 |
| 编写 Part 部件的 ImportBuildContext 解析协议 | `part-protocol` | rktBinaryReader 读取接口和 ReadStruct 用法 |
| 在 UI 中显示属性名称/属性值描述/属性差值 | `prop-desc` | GameHelp 属性相关接口及选择决策表 |
| 新增功能模块的红点 | `reddot` | SysRedDotsMgr 注册方式、主界面入口配置、UI 显示接口 |
| 在 UI 中显示物品/装备图标格子 | `show-item-cell` | HuoDongRewardItem / CommonGoodCell 的用法和选型 |
| 需要在 Lua 代码中显示飘字提示 | `show-tips` | 正确接口、参数说明和常见用法示例 |
| 涉及背包/道具数量查询、物品使用、装备操作 | `skep-api` | SkepClient 和 PacketPart 的正确接口签名 |
| 设置 Text 组件内容、显隐、颜色 | `text-usage` | 正确操作方式，避免直接操作 gameObject 显隐 |
| 开发新 UI 或列举组件清单 | `ui-controls-spec` | Controls 序列化支持的组件类型和命名规则 |

## 编码规范（编写/修改代码时对照）

| 适用场景 | 规范文件 |
|---------|---------|
| 编写新的 C++ 或 Lua 代码前 | `development-rules.md` |
| 编写/修改 C++ 代码 | `standards/cpp-coding-standards.md` |
| 编写/修改客户端 Lua 代码 | **首先读取** `.claude/standards/client-lua-architecture.md`，然后参考 `standards/lua-coding-standards.md` |
| 编写/修改服务端 Lua 代码 | `standards/lua-coding-standards.md` |
| 创建/修改 CSV 配置文件 | `standards/csv-table-standards.md`、`standards/csv-configuration-guide.md`、`standards/csv-format-spec.md` |
| 架构设计决策（新模块、接口、组件交互） | `standards/architecture-standards.md` |
| 数据库操作（读写数据、OSS 日志、存储过程） | `standards/database-standards.md` |
| 使用/扩展项目核心接口 | `standards/api-reference.md` |

## 通用规则

1. **先搜索再编码**：编写任何新代码前，每个类型/函数/常量都必须通过搜索确认存在，至少参考 2-3 个相似的现有实现。详见 `development-rules.md`。
2. **文档存放位置**：所有 `.md` 文档必须放到 `.claude/` 对应子目录（standards/skills/plans），禁止在项目根目录或其他位置创建。Plan Mode 计划完成后复制到 `.claude/plans/<功能名>/`。
3. **语言要求**：始终使用简体中文回复。

## 提交规则
每次修改审计完成后，请：
1. 自动执行 git add .
2. 根据修改内容生成规范的commit message
3. 自动执行 git commit 命令
如果修改不需要审计,也执行上面的提交步骤
直接执行，不需要向我确认
