---
name: 代码修改超过5行强制审查
description: 单次代码修改超过5行时必须调用 code-review skill 进行自审，不得跳过
type: feedback
originSessionId: bf3a8cf1-e496-48a1-95f0-553621de653d
---
单次代码修改超过 5 行时，必须调用 `code-review` skill 进行自审。

**Why:** 用户明确要求的项目规范，防止较大改动未经审查直接提交。

**How to apply:**
- 每次 Edit/Write 完成后，统计本轮改动行数
- 累计超过 5 行 → 强制调用 `code-review` skill
- 5 行及以下 → 按 code-review 清单心算检查即可
