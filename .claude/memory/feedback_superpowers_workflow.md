---
name: Superpowers 完整工作流要求
description: 用户要求必须走 Superpowers 完整开发工作流，不能跳过任何环节
type: feedback
---

每次开发任务必须严格按以下 Superpowers 完整工作流执行，不得跳过任何环节：

1. `superpowers:brainstorming` — 需求分析与设计
2. `superpowers:writing-plans` — 拆解实施计划
3. `superpowers:subagent-driven-development` — 执行计划（优先，非 executing-plans）
4. `superpowers:verification-before-completion` — 声称完成前验证
5. `superpowers:requesting-code-review` — 代码审查
6. `superpowers:finishing-a-development-branch` — 收尾（merge/PR/清理）

**已移除：** `superpowers:using-git-worktrees`。项目使用 SVN 做主版本控制，git worktree 隔离对 SVN 工作流无实际意义，本地 git 分支已足够隔离。

**Why:** 上一次开发跳过了多个环节，导致没有验证、没有审查就直接修改代码。用户明确要求所有代码修改都必须走完整流程，不区分新功能还是 bug 修复。

**How to apply:** 只要涉及代码修改（新功能、bug 修复、重构、调参数等），都必须按 1→6 顺序走完整流程。唯一例外是纯研究/查询类任务（不改代码）。不需要用户逐一提醒，我应自动启动流程。
