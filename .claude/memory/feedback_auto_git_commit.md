---
name: 改完代码必须自动 git 提交
description: 审计通过后立即 git add + git commit，不等用户确认
type: feedback
---

编码任务审计（snowlandcheck）通过后，**不要等用户提示**，立即执行 git add + git commit。

**Why:** 用户明确提醒过"怎么改完没有提交 git"，表明默认系统提示里的"只在被要求时提交"在本项目被用户指令覆盖。

**How to apply:**
- 触发时机：审计 Agent 返回 Approved 后的同一轮回复里就完成 add + commit。
- 先 `git status` 核对，避免带入敏感文件（.env、密钥、产物文件等），再 git add 具体路径。
- commit message 使用描述性中文，说明"做了什么"而非"改了什么"，结尾附 `Co-Authored-By: Claude ...`。
- 不 push，不 --amend，不 --no-verify，除非用户明确要求。
- 新建 PR、force push 等仍需用户明确授权，这条规则只覆盖本地 commit。
