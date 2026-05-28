---
name: Part 协议解析增量知识
description: part-protocol skill 未覆盖的踩坑记录和项目实际解析案例
type: reference
---

# Part 协议解析（L3 增量）

> 完整 API 和决策矩阵 → 调用 `part-protocol` skill
> 本文件仅记录 skill 未覆盖的增量知识

## 踩坑记录

- 字段读取顺序必须与服务端写入顺序严格一致，禁止跳过或乱序
- 使用前 grep 确认接口名拼写（如 ReadInt 不是 readInt）

## 项目实际解析案例

_(工作中发现时追加)_
