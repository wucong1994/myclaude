---
name: plan-file-location
description: 计划文件必须放在项目根目录的 .claude/plans/ 下，使用子目录分类
type: feedback
---

计划文件必须放在项目根目录 `d:\LW20170101\.claude\plans/<feature-name>/plan.md`，不能放在用户目录 `C:\Users\wucong\.claude\plans/` 下。

**Why:** 用户多次纠正此错误，计划文件属于项目而非用户，应放在仓库的 `.claude/plans/` 中分目录存储。

**How to apply:** 使用 Write 工具写计划文件时，路径统一为 `d:\LW20170101\.claude\plans/<feature-dir>/plan.md`。