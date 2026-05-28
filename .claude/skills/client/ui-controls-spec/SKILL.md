---
name: ui-controls-spec
description: 开发新UI或列举组件清单时使用——Controls 序列化支持的组件类型、命名规则和清单格式
---

# Controls 组件序列化规范

UI 预设中的组件通过工具序列化后，在 `OnAttach` / `Attach` 中自动生成绑定代码到 `self.Controls` 表。

## 序列化支持的组件类型（6种）

| 组件类型 | 唯一后缀 | 示例 |
|---------|---------|------|
| `Button` | `Btn` | `m_CloseBtn`、`m_BuyBtn` |
| `Text` | `Txt` | `m_TitleTxt`、`m_CostNumTxt` |
| `Image` | `Img` | `m_BgImg`、`m_IconImg` |
| `Toggle` | `Tog` | `m_TypeTog`、`m_CheckTog` |
| `ScrollRect` | `Scroll` | `m_ItemScroll` |
| `RectTransform`（容器） | `Node/Panel/Grid/List` | `m_ContentNode`、`m_RewardGrid` |
| `RectTransform`（克隆模板） | `Item/Cell` | `m_RewardItem`、`m_TabCell` |

## 命名规则

- 格式：`m_` + 功能描述（驼峰）+ 唯一类型后缀
- 禁止混用：`Txt`/`Text`、`Img`/`Icon` 不可并存
- 动态编号组件追加数字：`m_TypeTog1`、`m_TypeTog2`

## Toggle 使用规范

带选中状态的标签/页签**优先使用 Toggle 组件**，避免用 Button + 手动管理选中态颜色。

**Prefab 结构：**
- Toggle 组件挂在根节点，命名 `m_Tgl`（Item 内）或 `m_XxxTgl1~N`（Window 内编号式）
- 子节点 `m_OnNode`：选中态显示节点（Toggle isOn=true 时显示）
- 子节点中放 Text/Image 等展示组件

**互斥选中（ToggleGroup）：**
```lua
-- 父窗口 Attach 中获取 ToggleGroup
self.m_TglGroup = UIFunction.GetComponent(self.Controls.m_TabParent, ToggleGroup)

-- 给每个 Item 设置 group
item:SetToggleGroup(self.m_TglGroup)
```

**Item 内部标准写法：**
```lua
function MyTabItem:Attach(obj)
    UIControl.Attach(self, obj)
    -- 必须使用 self:AddListener 绑定，销毁时自动清理，无需手动 RemoveAllListeners
    self:AddListener(self.Controls.m_Tgl, "onValueChanged", self.OnTglValueChange, self)
end

function MyTabItem:SetToggleGroup(group)
    self.Controls.m_Tgl.group = group
end

function MyTabItem:SetIsOn(isOn)
    self.Controls.m_Tgl.isOn = isOn
end

function MyTabItem:OnTglValueChange(isOn)
    if self.Controls.m_OnNode then
        self.Controls.m_OnNode.gameObject:SetActive(isOn)
    end
    -- 仅选中时回调业务逻辑
    if isOn and self.m_data and self.m_data.onSelect then
        self.m_data.onSelect(self.m_data.nID)
    end
end
```

**禁止做法：**
- 用 Button + `m_BgImg.color` 切换选中/未选中颜色
- 用 Button + bool 标记手动管理选中互斥
- 直接调用 C# `onValueChanged:AddListener(function ... end)` 绑定 Toggle 事件（销毁时不会自动清理，导致监听泄漏）

## 不支持直接序列化的组件

`Slider`、`InputField`、`RawImage` 等不支持直接序列化：将父节点序列化为 `RectTransform`，在 `Attach`/`OnAttach` 中手动 `GetComponent`。

```lua
-- RawImage（命名后缀用 Node，手动 GetComponent）
-- self.Controls.m_BgNode    -- RectTransform（预设中挂 RawImage 组件的节点）
self.m_BgRawImg = self.Controls.m_BgNode:GetComponent(typeof(UnityEngine.UI.RawImage))
-- 加载图片用 UIFunction.SetRawImageSprite
UIFunction.SetRawImageSprite(self.m_BgRawImg, AssetPath.TextureGUIPath .. szPath)

-- InputField
-- self.Controls.m_InputNode  -- RectTransform
self.m_InputField = self.Controls.m_InputNode:GetComponent(typeof(UnityEngine.UI.InputField))

-- Slider
-- self.Controls.m_SliderNode -- RectTransform
self.m_Slider = self.Controls.m_SliderNode:GetComponent(typeof(UnityEngine.UI.Slider))
```

## 开发新UI时提供的组件清单格式

```
组件名称          | 组件类型       | 用途说明
m_CloseBtn        | Button         | 关闭按钮
m_TitleTxt        | Text           | 窗口标题
m_ContentPanel    | RectTransform  | 内容区域父节点
m_ItemCell        | RectTransform  | 列表单元格模板（克隆用）
m_TypeTog1~3      | Toggle         | 页签切换
```
