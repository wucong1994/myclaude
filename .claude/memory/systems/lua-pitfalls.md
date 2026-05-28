---
name: Lua 编码陷阱速查
description: end 匹配校验、nil 防空语义分析、数学推演验证、复合条件语义拆分 — 历次踩坑总结
type: reference
originSessionId: bf3a8cf1-e496-48a1-95f0-553621de653d
---
# Lua 编码陷阱速查（L2）

## 1. End 匹配（必检）

**规则**：生成 Lua 代码后，逐层检查 `if`/`for`/`while`/`function` 与 `end` 一一匹配。

**触发条件**：嵌套 ≥3 层 或 函数 ≥30 行

**方法**：从最内层开始标注每个 `end` 对应的开头语句。

**教训**：OnTick 方法内层 if 多写一个 end → 外层 if-else 断裂 → Lua 解析报错。
→ 详见 [feedback_lua_end_matching.md](../feedback_lua_end_matching.md)

## 2. Nil 防空语义（必想）

**规则**：写 `data and X` 前必须确认 nil 的业务含义。

**三问清单**：
1. nil 时业务含义？（异常 / 未初始化 / 合法空状态）
2. nil 应跳过还是作为有效分支？
3. 完整取值空间：nil / 默认值 / 正常值 → 逐个标注行为

**关键提醒**：服务端 Part 数据字段 nil = "未开启/未激活"，是合法业务状态。
→ 详见 [feedback_nil_guard_semantics.md](../feedback_nil_guard_semantics.md)

## 3. 数学/偏移量推演（必验）

**规则**：涉及正负方向、偏移量、坐标变换的代码 → 至少两组具体数值推演。

**方法**：选不同符号的值（如 UTC-7 和 UTC+9），推演结果对比已知正确答案。

**教训**：时区偏移符号写反，看起来对实际反。
→ 详见 [feedback_math_verify.md](../feedback_math_verify.md)

## 4. 复合条件拆分（必拆）

**规则**：多个独立触发原因 → 先拆解业务语义 → 分别定义条件 → 用 `or` 组合。

**禁止**：把不相关触发原因嵌套进同一个 `and` 表达式。

**检验标准**：每个 `if` 分支必须能用一句业务语言解释。不能解释 = 语义混乱需拆分。

**教训**：`nRemain <= 0 and (bScrollDone or bHasQueue)` 混合了两个独立原因，遗漏场景。
→ 详见 [feedback_lua_end_matching.md](../feedback_lua_end_matching.md)

## 5. 条件状态组合表（必列）

**规则**：写条件分支前提取所有变量维度，列完整状态组合表。

| 当前状态 | 输入类型 | 其他维度 | 期望行为 |
|----------|----------|----------|----------|
| ... | ... | ... | ... |

歧义格子标出来与用户确认，每个 if/elseif 对应表中一行。

## 深度知识 → L3

- [End 匹配详细案例](lua-pitfalls/end-matching-cases.md)
- [Nil 语义分析模板](lua-pitfalls/nil-semantics-template.md)
