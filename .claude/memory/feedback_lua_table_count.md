---
name: Lua 表长度必须使用 table_count
description: 本项目 Lua 禁止用 # 取 table 长度，必须用 table_count(t)
type: feedback
---

本项目 Lua 代码中计算 table 的元素数量**不能使用 `#` 运算符**，必须使用 `table_count(t)`。

**Why:** 项目在 `Bin/Server/Data/Lua/common/helpfunc.lua:304` 提供了 `table_count`（注释"移值到C++去增加效率"），统一走该实现。`#` 在稀疏表（含 nil 空洞）或非整数连续键的 table 上行为不可靠，而游戏配置表里存在大量非数组形式的 table，直接用 `#` 会得到错误结果。

**How to apply:**
- 写 Lua 时，任何 `#t`、`#tXxx` 形式（用于获取数量/长度）都要替换为 `table_count(t)`。
- 包括作为循环条件 `#t <= 0`、随机索引上界 `math.random(1, #t)` 等场景。
- 如果要在循环里多次使用，可用局部变量缓存 `local n = table_count(t)` 避免重复调用。
- 仅当明确知道是严格连续数组（例如紧接着 `ipairs`/`table.insert` 生成且无 `nil`）且性能敏感时，才考虑保留 `#`，但本项目默认一律使用 `table_count`。
