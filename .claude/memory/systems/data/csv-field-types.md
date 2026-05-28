---
name: CSV 字段增量知识
description: csv-fields skill 未覆盖的踩坑记录和边界情况
type: reference
---

# CSV 字段（L3 增量）

> 完整字段类型、GetSchemeInfo 用法、多键缓存 → 调用 `csv-fields` skill
> 本文件仅记录 skill 未覆盖的增量知识

## 常见陷阱（已验证）

1. **字段名大小写**：必须与 CSV 第一行完全一致，不能凭记忆
2. **空字段**：CSV 中空单元格读出来可能是 "" 或 nil，需要防空
3. **数字字符串**：有些字段虽然内容是数字但类型是 string，需要 tonumber

## 字段命名约定速查

| 前缀 | 类型 | 示例 |
|------|------|------|
| `l` | 主键/长整型 | `lId` |
| `n` | 整数 | `nLevel`, `nCount` |
| `sz` | 字符串 | `szName`, `szDesc` |
| `f` | 浮点数 | `fRate` |

## 更多边界情况

_(工作中发现时追加)_
