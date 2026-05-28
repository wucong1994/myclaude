---
name: localization
description: 在 Lua 代码中需要写中文字符串时使用——提供 _GT/_NGT/StrsCat/SPrintf 的正确用法和决策速查表。
---

# 字符串本地化规范

> 定义文件：`Lua/Common/Localization.lua`

## 决策速查

| 场景 | 使用方式 |
|------|---------|
| 纯中文文本，直接显示 | `_GT("文本")` |
| 中文 + 变量拼接（无格式要求） | `StrsCat(_GT("前缀%1后缀"), tostring(val))` |
| 中文 + 变量拼接（优先选择） | **优先用 `StrsCat`**，仅需补零等格式化时才用 `SPrintf` |
| 中文 + 数字（需格式化，如补零） | `SPrintf(_GT("格式%1"), val, "%02d")` |
| 多变量格式化显示 | `SPrintf(_GT("%1/%2"), val1, "%d", val2, "%d")` |
| 日志/调试/非UI中文字符串 | `_NGT("字符串")` |
| 纯英文/数字/符号（无需翻译） | 裸字符串（不需要标记） |

## 四个接口

**`_GT(s)`** — 所有玩家可见中文字符串必须包裹。翻译工具扫描提取。

**`_NGT(s)`** — 明确标记不需翻译：日志、协议字段名、配置键名等。

**`StrsCat(fmt, arg1, arg2, ...)`** — 简单拼接，`%1`/`%2` 占位符原样插入，数字需手动 `tostring()`。

**`SPrintf(fmt, val1, "%fmt1", val2, "%fmt2", ...)`** — 格式化输出，参数与格式说明符**成对出现**，替代 `string.format`。

## 示例

```lua
-- 纯文本
self.Controls.m_TitleTxt.text = _GT("广播定制")

-- 变量拼接（无格式）
StrsCat(_GT("主题%1"), tostring(nThemeID))

-- 格式化数字
SPrintf(_GT("剩余次数：%1次"), nRemain, "%d")
SPrintf(_GT("时间：%1-%2"), nMonth, "%02d", nDay, "%02d")

-- 多变量
SPrintf(_GT("收集%1个：%2"), nThreshold, "%d", szAttrDesc, "%s")

-- 日志
print(_NGT("BroadcastCustomClient Initialize"))
```

## 禁止事项

- UI 文本裸中文字符串（不加任何标记）
- 用 `..` 直接拼接含 `_GT` 的字符串
- 用 `string.format` 格式化玩家可见字符串（改用 `SPrintf`）
