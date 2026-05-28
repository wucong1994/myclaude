---
name: text-usage
description: 设置 Text 组件内容、显隐、颜色时使用——列出正确的操作方式，避免直接操作 gameObject 显隐
---

# Text 组件使用规范

## 隐藏 Text 内容

**用设置空文本替代隐藏 gameObject**：

```lua
-- 正确：设置空文本
self.Controls.m_NameTxt.text = ""

-- 避免：操作 gameObject 显隐
-- self.Controls.m_NameTxt.gameObject:SetActive(false)
```

**原因**：Text 隐藏后再显示可能触发 Layout 重建，设置空文本更轻量，且不影响布局占位。

## 显示 Text 内容

直接赋值即可：

```lua
self.Controls.m_NameTxt.text = _GT("文本内容")
self.Controls.m_NameTxt.text = StrsCat(_GT("%1级"), nLevel)
```

## 颜色设置

**优先使用富文本标签**，不修改 `.color` 属性：

```lua
-- 正确：富文本局部着色
txt.text = string.format("<color=#55ff3e>%s</color>", szText)

-- 避免：修改 color 属性（影响整个组件，刷新时需还原）
-- txt.color = UnityEngine.Color(0.3, 0.8, 0.3, 1)
```

## 常用富文本标签

```lua
"<color=#ff5e44>红色</color>"     -- 不足/未激活
"<color=#55ff3e>绿色</color>"     -- 已收集/已激活
"<color=#999999>灰色</color>"     -- 未达成
"<b>粗体</b>"
"<size=24>大字</size>"
```
