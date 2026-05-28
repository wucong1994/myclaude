---
name: C++ 改完代码必须先编译再提交
description: 修改 C++ .h/.cpp/.vcxproj 后必须编译通过才能 commit，且必须通过 build-with-vs2022 技能执行编译
type: feedback
---

**规则一：改完 C++ 必须编译验证通过才能提交**
审计通过后必须先编译再 git commit，禁止跳过编译直接提交。编译通过后才允许 git add + git commit。

**规则二：编译必须通过 `build-with-vs2022` 技能执行**
不要手写 devenv/MSBuild 命令，必须走 `.claude/skills/build-with-vs2022.md` 技能的完整流程（关服→预生成→编译→检查日志→重启）。

**Why:** 多次犯过改完 C++ 后不编译直接提交导致编译失败、以及手写编译命令跳过技能遗漏步骤的问题。用户明确反馈"每次都搞错"。

**How to apply:**
- 触发：任何涉及 C++ 源码或项目文件改动的任务。
- 步骤：审计通过后 → 调用 Skill `build-with-vs2022` 技能 → 编译通过 → git commit
- 编译失败：按技能里的"编译失败自动修复"循环处理，修复后重新编译直到通过。
