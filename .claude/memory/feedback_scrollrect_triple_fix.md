---
name: ScrollRect 滑动问题三件套修复
description: 客户端 Lua 中 ScrollRect 滑不动/首行偏移，必须同时检查 sizeDelta + anchoredPosition + raycastTarget
type: feedback
---

ScrollRect 滑不动或首行不在顶部时，必须一次性检查以下三项，不要遗漏：

1. **Content.sizeDelta** — ScrollRect 靠 Content 与 Viewport 的尺寸差判断是否需要滚动。动态添加子物体后必须重新计算并设置 `content.sizeDelta.y = 内容总高度`。
2. **Content.anchoredPosition** — 如果 Content 的 pivot=(0.5,0.5)，高度增大后向上下双向扩展，首行会跑出视口上方。需计算 `anchoredPosition.y = (viewHeight - contentHeight) / 2` 将顶部对齐。
3. **ScrollRect 所在 GameObject 的 Image.raycastTarget** — 如果 Image 的 RaycastTarget = false，ScrollRect 无法接收拖拽和滚轮事件（这是最常见的"滑不动但显示正确"的原因）。必须设为 true。

**Why:** 前两次修复迭代中遗漏了 raycastTarget 的判断，导致多花了一轮修改。ScrollRect 的三个必要条件（尺寸差、位置对齐、事件接收）缺一不可。

**How to apply:** 以后任何涉及 ScrollRect 的修改，一次性检查并修复以上三项，不要分开排查。
