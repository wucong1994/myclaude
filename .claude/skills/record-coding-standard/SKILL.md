---
name: record-coding-standard
description: 修复代码问题后自动记录规范，防止同类问题再次发生
version: 1.0.0
author: Claude Code
tags:
  - standard
  - rule
  - convention
  - auto-record
---

# 修复后自动记录编码规范

**触发规则：当用户指出代码存在问题并修复后，必须自动评估是否需要将此问题记录为编码规范。如果该问题具有通用性（可能在其他地方再犯），则必须执行本技能，无需用户提醒。**

## 触发条件

满足以下**任一**条件时，必须执行本技能：

1. **模式不一致**：代码的写法与项目中其他模块的标准做法不同（如本次属性解析方式与 PerfectSuitScheme 不一致）
2. **遗漏必要步骤**：代码缺少某个必要的处理步骤（如配置属性ID未做转换）
3. **使用了非标准API**：手动实现了项目已有工具函数的功能（如手动查分隔符而不用 `parseIntArray`）
4. **架构违规**：代码违反了项目的架构约定或设计模式
5. **重复性错误**：同类问题之前已经出现过，或者可预见会在其他模块出现

## 不触发条件

以下情况**不需要**记录规范：

1. 纯粹的笔误或拼写错误
2. 仅在当前文件内有效的局部修复
3. 已有明确规范覆盖的问题（只需在修复时引用已有规范）

## 执行步骤

### 第 1 步：分析问题本质

修复代码后，立即回答以下问题：

- 这个问题的**根本原因**是什么？（如：不知道项目有标准做法、不知道需要做属性转换等）
- 这个问题**是否有通用性**？（如：其他模块的配置表读取也可能犯同样错误）
- 项目中**正确的做法**是什么？（如：参考 PerfectSuitScheme 使用 parseIntArray + ParserSchemePropID）
- **参考实现**在哪里？（列出 2-3 个标准实现的文件路径）

### 第 2 步：确定需要更新的规范文件

根据问题类型，确定需要更新哪些文件（可能同时更新多个）：

| 问题类型 | 需要更新的文件 |
|---------|--------------|
| C++ 编码模式 | `.claude/standards/cpp-coding-standards.md` |
| Lua 编码模式 | `.claude/standards/lua-coding-standards.md` |
| 配置表相关 | `.claude/skills/add-config-table/SKILL.md` |
| 消息处理相关 | `.claude/skills/add-message-handler/SKILL.md` |
| 模块创建相关 | `.claude/skills/add-server-module/SKILL.md` |
| 架构设计相关 | `.claude/standards/architecture-standards.md` |
| 数据库操作相关 | `.claude/standards/database-standards.md` |
| 通用开发规则 | `.claude/development-rules.md` |
| CSV 格式相关 | `.claude/standards/csv-table-standards.md` |

**原则**：宁多勿少。如果不确定是否应该更新某个文件，就更新它。

### 第 3 步：编写规范内容

规范内容必须包含以下要素：

```markdown
### [规范标题]

[一句话说明什么场景下适用]

**正确做法（✅）：**
```代码
// 标准代码示例，带注释说明关键点
```

**禁止的做法（❌）：**
```代码
// 错误代码示例，说明为什么是错的
```

**参考实现**：`文件A.cpp`、`文件B.cpp`
```

### 第 4 步：更新规范文件

将规范内容写入对应文件的合适位置：

1. **standards/ 文件**：找到最相关的章节，在该章节内追加
2. **skills/ 文件**：在执行步骤的对应位置添加，或新增一个步骤
3. **development-rules.md**：在自查清单中添加对应的检查项

### 第 5 步：更新自查清单

**必须**在 `.claude/development-rules.md` 的"自查问题清单"中添加对应的检查项：

```markdown
- [ ] [新的检查项描述]？
```

### 第 6 步：通知用户

更新完成后，向用户简要说明：
- 更新了哪些规范文件
- 新增了什么规则
- 以后遇到同类场景会自动遵循

## 示例

### 示例 1：配置属性ID未转换

**问题**：CustomBroadcastScheme 直接使用配置表中的原始属性ID，未调用 `CFacadeAPI::ConvertProperty()` 转换。

**分析**：
- 根本原因：不知道配置属性ID和程序属性ID不同，需要转换
- 通用性：所有读取 CSV 属性列的 Scheme 类都可能犯此错误
- 正确做法：参考 PerfectSuitScheme 使用 `ParserSchemePropID`
- 参考实现：`PerfectSuitScheme.cpp`

**更新文件**：
1. `.claude/skills/add-config-table/SKILL.md` — 新增第 6 节属性列标准模式
2. `.claude/standards/cpp-coding-standards.md` — 新增配置表属性解析规范
3. `.claude/development-rules.md` — 新增强制规则 + 自查清单项

### 示例 2：手动解析分隔符而非使用工具函数

**问题**：手动使用 `_tcschr` 查找分号来解析属性三元组，而项目有现成的 `parseIntArray`。

**分析**：
- 根本原因：不知道项目已有 `parseIntArray` 工具函数
- 通用性：任何需要解析分号分隔数据的地方都可能犯此错误
- 正确做法：使用 `parseIntArray<int>` 一次解析
- 参考实现：`PerfectSuitScheme.cpp`、`FashionScheme.cpp` 等

**更新文件**：
1. `.claude/standards/cpp-coding-standards.md` — 在属性解析规范中明确禁止手动解析
2. `.claude/development-rules.md` — 自查清单增加检查项

## 判断流程图

```
用户指出问题 → 修复代码
        ↓
是否可能在其他地方再犯？
        ↓
   是 → 执行本技能（第1-6步）
   否 → 不需要记录规范
```

## 注意事项

1. **主动执行**：修复完代码后，不要等用户提醒，主动评估是否需要记录规范
2. **尽早记录**：在修复代码的同一次对话中完成规范记录，不要拖延
3. **具体明确**：规范描述要足够具体，包含代码示例和参考文件路径
4. **避免重复**：更新前先检查现有规范是否已覆盖该问题
5. **保持一致**：新增规范的格式和语气与已有规范保持一致
