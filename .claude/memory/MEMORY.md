# L1 - 项目记忆索引

> 三级记忆系统：L1 索引 → L2 系统速查 → L3 深度知识
> 会话开始自动读取相关 L2，工作中按需读 L3

---

## 铁律（跨系统，永不违反）

- [Superpowers 完整工作流](feedback_superpowers_workflow.md) — 开发任务必须走完整 7 步工作流，不得跳过
- [节省 Token](feedback_token_efficiency.md) — Glob+Read 优先，Grep 加过滤，复杂搜索用 Agent
- [代码审查不委托子代理](feedback_no_delegate_analysis.md) — 分析判断类任务逐文件读验证，不得委托
- [EditorLua 不主动修改](feedback_editorlua_skip.md) — EditorLua/ 是编辑器脚本，正常不关注
- [End 匹配+复合条件语义](feedback_lua_end_matching.md) — end 配对校验 + 复合条件按业务语义拆分
- [数学推演验证](feedback_math_verify.md) — 偏移量/方向代码必须具体数值推演
- [Nil 防空语义分析](feedback_nil_guard_semantics.md) — nil 判断前先确认业务含义
- [代码修改超5行强制审查](feedback_mandatory_review.md) — 单次改动 >5 行必须调 code-review skill
- [Lua 表长度用 table_count](feedback_lua_table_count.md) — 禁止 `#t`，统一用 `table_count(t)`
- [C++ 文件必须 UTF-8 BOM](feedback_cpp_utf8_bom.md) — .h/.cpp/.vcxproj 等新建文件须 UTF-8 with BOM
- [C++ 改完先编译再提交](feedback_compile_workflow.md) — 改 C++ 先编译通过再 commit，编译必须走 build-with-vs2022 技能
- [协议文件编辑规则](feedback_protocol_workflow.md) — AllProtocol.txt 源输入手动追加，生成产物禁止手改，C→S 用 Send，S→C 需 RegHandler
- [改完代码自动 git 提交](feedback_auto_git_commit.md) — 审计通过后立即 git add + commit，不等用户确认

## 系统速查（L2）

- [UI 系统](systems/ui.md) — UIWindow/UISubPanel/UIControl 生命周期、异步加载、Controls 规范
- [事件系统](systems/event.md) — rktEventEngine 订阅/投票/FireEvent、EventID 分段管理 ⚠️ srcid 是路由参数≠数据参数
- [网络协议](systems/network.md) — Send/RegHandler/Dispatch 流程、协议注册、跨服通信
- [数据系统](systems/data.md) — CSV/Lua 配置加载、rktScheme 接口、模块数据管理
- [模块系统](systems/module.md) — IGame 按需加载、ModuleList 注册、初始化/销毁生命周期
- [OOP 基础](systems/oop.md) — CObject 继承、Metatable 机制、Initialize/Uninitialize
- [Lua 编码陷阱](systems/lua-pitfalls.md) — end 匹配、nil 语义、数学推演、复合条件拆分

## 实战参考

- [ScrollRect 滑不动三件套](feedback_scrollrect_triple_fix.md) — 客户端 ScrollRect 须同时检查 sizeDelta + anchoredPosition + raycastTarget
- [服务器 Lua 位运算](reference_lua_bit_operations.md) — 位移用 lua_NumberShiftR/L，位与用 lua_NumberAndValue，设 bit 段用差值加法

## 自迭代协议

### 写入规则
1. **铁律**（用户纠正）→ 即时写入铁律区 + feedback_*.md
2. **系统知识**（框架规律）→ 对应 L2 速查卡追加
3. **API 发现**（验证过的签名）→ L3 的 api-*.md
4. **陷阱记录**（踩坑后）→ L3 的 pitfall-*.md

### 去重规则（写入前必检）
1. 先检查对应 Skill 是否已覆盖该知识 → 已覆盖则不写入记忆，避免双份维护
2. 再检查 L2/L3 是否已有相同或相似内容 → 有则更新而非新增
3. L3 仅存放 Skill 未覆盖的增量知识（踩坑、边界、项目案例）

### 读取规则
1. 会话开始 → 读取任务相关的 L2 文件
2. 工作中 → 按需读 L3 深度文件
3. L3 中的函数/文件引用使用前必须 grep 验证

### 更新规则
1. 用户纠正 → 立即更新（不等会话结束）
2. 验证过的新知识 → 追加到对应 L2/L3 文件
3. 过时内容 → 标记日期并修正
4. L1 索引行不超 200 行
