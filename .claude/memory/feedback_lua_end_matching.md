---
name: Lua 代码结构严格校验（end 匹配 + 复合条件语义）
description: 生成 Lua 代码时必须校验 end 配对和复合条件语义拆分，已写入 CLAUDE.md 和 code-review skill
type: feedback
originSessionId: 87f99946-edef-4c25-98d4-178e4d5cff25
---
## 1. End 匹配

生成 Lua 代码后，必须逐层检查每个 `if`/`for`/`while`/`function` 与其对应的 `end` 是否一一匹配，尤其是嵌套 3 层以上时。

**Why:** 在生成 CustomBroadcastSpeakerWindow.lua 的 OnTick 方法时，内层 if 关闭后多写了一个 end，导致外层 if-else 结构断裂、Lua 解析报错。

**How to apply:** 从最内层开始逐个标注每个 end 对应的开头语句。超过 30 行或嵌套 3 层的函数必须做 end-matching 走读。

## 2. 复合条件语义分解

复合 `if` 条件中包含多个独立触发原因时，必须先拆解出每个原因的业务语义，分别定义条件变量，再用 `or` 组合。禁止把不相关的触发原因嵌套进同一个 `and` 表达式。

**Why:** OnTick 中写了 `nRemain <= 0 and (bScrollDone or bHasQueue)`，把"滚动完成→结束"和"时间到期+有后续→打断"两个独立原因混在一起，导致遗漏"滚动提前完成但时间未到"的场景。用户指出后才发现逻辑不清晰。

**How to apply:** 每个条件分支必须能用一句业务语言解释（如"滚动完成→结束"）。已补充到 CLAUDE.md 的"禁止假设，必须验证"表格和 code-review skill 第 6 项。
