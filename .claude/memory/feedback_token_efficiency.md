---
name: 节省 Token — 减少 Grep 开销
description: 分析代码时 Grep 调用过多浪费 token，优先用 Glob+Read，Grep 必须加过滤条件，复杂搜索用 Agent(Explore)
type: feedback
originSessionId: c0a5714f-4f00-4e60-b886-fda6f9d16849
---
分析代码时减少 Grep 工具的 token 消耗。

**Why:** 用户反馈 Grep 输出量大，在对话上下文中占用过多 token。

**How to apply:**
1. 优先 Glob 定位文件路径 → Read 精准阅读目标段落
2. Grep 必须加 `glob` 过滤（如 `"*.lua"`）+ `head_limit` 限制条数
3. 默认用 `files_with_matches` 模式，仅在需要上下文时才用 `content`
4. 多轮/开放式搜索交给 Agent(Explore) 子代理，结果不进主上下文
5. 已知文件路径时直接 Read，不做多余搜索
