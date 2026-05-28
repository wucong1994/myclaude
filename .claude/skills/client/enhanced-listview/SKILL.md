---
name: enhanced-listview
description: 在客户端 Lua 中使用 EnhancedListView / EnhancedScroller 实现可复用的虚拟列表、网格、单选列表和动态大小列表，包含 UIWindow/UIControl/UISubPanel 完整集成模式
version: 1.0.0
author: Claude Code
tags:
  - client
  - lua
  - ui
  - list
  - scroll
---

# 客户端 EnhancedListView / EnhancedScroller 使用指南

适用于在 UIWindow / UIControl / UISubPanel 中使用 EnhancedListView（固定行高）和 EnhanceDynamicSizeListView（动态行高）实现虚拟列表。

## 1. 类型映射（在 defines.lua 中已定义）

```lua
-- 在 Lua 代码中直接使用以下名称，无需额外 require
EnhancedScroller           = EnhancedUI.EnhancedScroller.EnhancedScroller
EnhancedScrollerCellView   = EnhancedUI.EnhancedScroller.EnhancedScrollerCellView
EnhancedListView           = EnhancedUI.EnhancedScroller.Extension.EnhancedListView
EnhanceDynamicSizeListView = EnhancedUI.EnhancedScroller.Extension.EnhanceDynamicSizeListView
EnhancedListViewCell       = EnhancedUI.EnhancedScroller.Extension.EnhancedListViewCell
```

## 2. 组件选型

| 需求 | 使用组件 | 适用场景 |
|------|----------|----------|
| 固定行高/网格列表 | `EnhancedListView` | 奖励列表、皮肤列表、常规列表 |
| 动态行高列表（每项高度不同） | `EnhanceDynamicSizeListView` | 聊天消息、不定高文本列表 |
| 滚动控制（跳转、刷新） | `EnhancedScroller` | 需要 `JumpToDataIndex` / `Resize` 时 |
| Cell 数据索引 | `EnhancedListViewCell` | 在 cell 创建/可见回调中获取 dataIndex |
| 单选组 | `ToggleGroup` | 列表中只能选中一项时 |

> 同一个 ScrollRect 可以同时获取 EnhancedListView/EnhanceDynamicSizeListView 和 EnhancedScroller 两个组件，互不冲突。

## 3. 核心 API

### EnhancedListView API

| 成员 | 类型 | 说明 |
|------|------|------|
| `onGetCellView` | 事件 | Cell GameObject 首次创建时触发。参数: `goCell` |
| `onCellViewVisiable` | 事件 | Cell 进入可见区域时触发。参数: `goCell` |
| `onReloadData` | 事件 | 数据重载时触发。参数: 无（不常用） |
| `CellCount` | 属性 | 当前 cell 总数（只读） |
| `SetCellCount(count, scrollToTop)` | 方法 | 设置 cell 数量并刷新。`scrollToTop` 为 true 则回滚到顶部 |

### EnhancedScroller API

| 方法 | 签名 | 说明 |
|------|------|------|
| `JumpToDataIndex` | `(dataIndex, scrollOffset, offset, animated, tweenType, tweenTime, callback)` | 跳转到指定索引 |
| `Resize` | `(keepPosition)` | 刷新所有可见 cell 的布局 |
| `RefreshActiveCellViews` | `()` | 刷新当前可见 cell 的内容 |
| `scrollerScrolled` | 回调 | 滚动时触发（直接赋值，非 AddListener） |

### EnhancedListViewCell API

| 成员 | 类型 | 说明 |
|------|------|------|
| `dataIndex` | 属性 | 当前 cell 的索引（从 0 开始） |
| `cellIndex` | 属性 | 与 dataIndex 相同，通常也用此属性 |
| `onRefreshCellView` | 回调 | 需要刷新时的回调，在 `onGetCellView` 内部赋值 |

## 4. 标准使用模式

### 模式 A：简单列表（UIControl/UIWindow/UIWindow + Cell）

适用于奖励列表、物品列表等只展示数据的场景。

**步骤 1：在 `Attach` 中获取 EnhancedListView 并注册回调**

```lua
-- 从 Controls 中的 ScrollRect 节点获取组件
local scrollView = self.Controls.m_RewardList  -- ScrollRect 节点
self.m_Scroller = scrollView:GetComponent(typeof(EnhancedListView))
self.m_Scroller.onGetCellView:AddListener(function(goCell) self:OnGetCellView(goCell) end)
self.m_Scroller.onCellViewVisiable:AddListener(function(goCell) self:OnCellViewVisiable(goCell) end)
```

**步骤 2：实现三个回调**

```lua
-- EnhancedListView Cell 创建时的回调（每个 cell 只创建一次）
function MyWidget:OnGetCellView(goCell)
    local enhancedCell = goCell:GetComponent(typeof(EnhancedListViewCell))
    enhancedCell.onRefreshCellView = handler(self, self.OnRefreshCellView)
    -- 创建 Cell 控件并 Attach
    local item = MyItemClass:new({})
    item:Attach(goCell)
end

-- EnhancedListView Cell 强制刷新时的回调（不常用，但必须设置）
function MyWidget:OnRefreshCellView(goCell)
    local listcell = goCell:GetComponent(typeof(EnhancedListViewCell))
    self:RefreshCellItem(listcell)
end

-- EnhancedListView Cell 可见时的回调（每次显示到屏幕时触发）
function MyWidget:OnCellViewVisiable(goCell)
    local viewCell = goCell.transform:GetComponent(typeof(EnhancedListViewCell))
    local behav = goCell:GetComponent(typeof(UIWindowBehaviour))
    if behav ~= nil then
        local item = behav.LuaObject
        local dataIndex = viewCell.cellIndex + 1  -- Lua 索引从 1 开始
        item:UpdateItem(dataIndex)
    end
end
```

**步骤 3：刷新列表（设置 cell 数量）**

```lua
function MyWidget:RefreshList()
    local nCount = IGame.MyModule:GetDataCount()
    self.m_Scroller:SetCellCount(nCount, true)  -- true 表示回滚到顶部
end
```

### 模式 B：带 ToggleGroup 的单选列表（UIControl + Toggle Item）

适用于选中列表项后展示详情的场景（如皮肤列表、页签列表）。

**步骤 1：在 `Attach` 中初始化**

```lua
function MyWidget:Attach(obj)
    UIControl.Attach(self, obj)

    local controls = self.Controls

    -- ToggleGroup（单选组）
    self.Group = controls.m_ListScroller:GetComponent(typeof(ToggleGroup))

    -- EnhancedListView
    self.enhanceListView = controls.m_ListScroller:GetComponent(typeof(EnhancedListView))
    self.enhanceScroller = controls.m_ListScroller:GetComponent(typeof(EnhancedScroller))

    -- 注册回调（用成员变量持有函数，避免 GC）
    self.callBackOnGetCellView = function(objCell) self:OnGetCellView(objCell) end
    self.callBackOnCellVis = function(objCell) self:OnCellVis(objCell) end
    self.enhanceListView.onGetCellView:AddListener(self.callBackOnGetCellView)
    self.enhanceListView.onCellViewVisiable:AddListener(self.callBackOnCellVis)
end
```

**步骤 2：创建带 ToggleGroup 的 Cell**

```lua
-- Cell 创建
function MyWidget:OnGetCellView(objCell)
    local item = MyItemClass:new({m_group = self.Group})
    local enhancedCell = objCell:GetComponent(typeof(EnhancedListViewCell))
    enhancedCell.onRefreshCellView = handler(self, self.OnCellVis)
    item:Attach(objCell)
end

-- Cell 可见时刷新数据
function MyWidget:OnCellVis(objCell)
    local viewCell = objCell.transform:GetComponent(typeof(EnhancedListViewCell))
    local behav = objCell:GetComponent(typeof(UIWindowBehaviour))
    if behav ~= nil then
        local item = behav.LuaObject
        local dataIndex = viewCell.cellIndex + 1
        local data = self.m_DataList[dataIndex]
        item:UpdateItem(data)
    end
end

-- 刷新列表
function MyWidget:UpdateList()
    self.enhanceListView:SetCellCount(#self.m_DataList, true)
end
```

**Cell Item 中的 ToggleGroup 设置：**

```lua
-- MyItemClass
function MyItemClass:Attach(obj)
    UIControl.Attach(self, obj)
    self.onItemClick = function(isOn) self:OnItemClick(isOn) end
    self.Controls.m_toggle.group = self.m_group  -- 设置 ToggleGroup
    self.Controls.m_toggle.onValueChanged:AddListener(self.onItemClick)
end

function MyItemClass:OnItemClick(isOn)
    if isOn then
        -- 选中逻辑
    end
end

function MyItemClass:OnRecycle()
    self.Controls.m_toggle.onValueChanged:RemoveListener(self.onItemClick)
    self.Controls.m_toggle.group = nil
    self.Controls.m_toggle.isOn = false
    UIControl.OnRecycle(self)
end
```

### 模式 C：UISubPanel / UIWindow 中使用 `self:AddListener`（替代原生的 AddListener）

适用于 UISubPanel / UIWindow 子窗口（利用 `self:AddListener` 自动清理）。

```lua
function MySubPanel:Attach(obj)
    UISubPanel.Attach(self, obj)

    local controls = self.Controls

    -- 获取增强列表组件
    self.m_ListView = controls.m_List:GetComponent(typeof(EnhancedListView))
    self.m_Scroller = controls.m_List:GetComponent(typeof(EnhancedScroller))

    -- 用 AddListener 绑定回调（生命周期自动管理，无需手动 RemoveListener）
    self:AddListener(self.m_ListView, "onGetCellView", self.OnGetCellView, self)
    self:AddListener(self.m_ListView, "onCellViewVisiable", self.OnCellViewVisiable, self)
end
```

### 模式 D：动态行高列表（EnhanceDynamicSizeListView）

适用于每行高度不确定的场景（如聊天消息列表）。

```lua
-- 获取 DynamicSizeListView 组件（同一切口，换组件名）
self.scroller = self.Controls.m_Scroller:GetComponent(typeof(EnhanceDynamicSizeListView))
-- 其余回调（onGetCellView / onCellViewVisiable）用法与 EnhancedListView 完全一致
```

## 5. 滚动控制

### 跳转到指定位置

```lua
-- scrollToTop: 是否回滚到顶部
self.enhanceListView:SetCellCount(nCount, true)

-- JumpToDataIndex
-- 参数: dataIndex, scrollOffset, offset, animated, tweenType, tweenTime, callback
self.enhanceScroller:JumpToDataIndex(
    0,                                   -- dataIndex (0-based)
    0,                                   -- scrollOffset
    0,                                   -- offset
    true,                                -- animated
    EnhancedScroller.TweenType.immediate,-- tweenType
    0.2,                                 -- tweenTime
    function()
        self.enhanceScroller:Resize(false)
    end
)
```

### 强制刷新可见 Cell

```lua
-- 数据变化后只刷新当前可见的 cell，不重置滚动位置
self.enhanceScroller:RefreshActiveCellViews()
```

### 数据变化但数量不变时刷新

```lua
local nCnt = table_count(dataList)
if nCnt ~= self.m_ListView.CellCount then
    self.m_ListView:SetCellCount(nCnt, true)
else
    self.m_Scroller:RefreshActiveCellViews()
end
```

## 6. 预设（Prefab）约定

参考 [create-ui-prefab](.claude/skills/create-ui-prefab/SKILL.md) 技能的详细规范，要点如下：

| 项目 | 规范 |
|------|------|
| 命名 | `XxxCell.prefab`（列表 cell），`XxxItem.prefab`（物品格） |
| Cell 挂载脚本 | 根节点挂 `EnhancedListViewCell`（GUID `78b852633db623b4084b9f4467690bcb`） |
| Cell 子节点 | 挂 `UIWindowBehaviour` 用于 Lua 控件注入 |
| 列表容器 | ScrollRect 节点，在 Lua 中取 `EnhancedListView` 组件 |
| 控件登记 | Cell 内 Lua 要访问的控件必须登记到 `UIWindowBehaviour` 各数组 |

## 7. 完整示例

### 父窗口/父控件（使用列表的 Widget）

<details>
<summary>展开查看完整代码</summary>

```lua
-- MyListWidget.lua — 包含 EnhancedListView 的父控件
local MyItemClass = require("GuiSystem.WindowList.MyModule.MyItem")

local MyListWidget = UIControl:new
{
    windowName = "MyListWidget",
    m_DataList = {},
}

function MyListWidget:Attach(obj)
    UIControl.Attach(self, obj)
    local controls = self.Controls

    -- EnhancedListView 初始化
    self.enhanceListView = controls.m_ListScroller:GetComponent(typeof(EnhancedListView))
    self.enhanceScroller = controls.m_ListScroller:GetComponent(typeof(EnhancedScroller))

    self.callBackOnGetCellView = function(objCell) self:OnGetCellView(objCell) end
    self.callBackOnCellVis = function(objCell) self:OnCellVis(objCell) end
    self.enhanceListView.onGetCellView:AddListener(self.callBackOnGetCellView)
    self.enhanceListView.onCellViewVisiable:AddListener(self.callBackOnCellVis)
end

-- Cell 创建
function MyListWidget:OnGetCellView(objCell)
    local item = MyItemClass:new({})
    local enhancedCell = objCell:GetComponent(typeof(EnhancedListViewCell))
    enhancedCell.onRefreshCellView = handler(self, self.OnCellVis)
    item:Attach(objCell)
end

-- Cell 可见
function MyListWidget:OnCellVis(objCell)
    local viewCell = objCell.transform:GetComponent(typeof(EnhancedListViewCell))
    local behav = objCell:GetComponent(typeof(UIWindowBehaviour))
    if behav ~= nil then
        local item = behav.LuaObject
        local index = viewCell.cellIndex + 1
        if self.m_DataList[index] then
            item:UpdateItem(self.m_DataList[index])
        end
    end
end

-- 刷新列表
function MyListWidget:Refresh(dataList)
    self.m_DataList = dataList
    if not self:isLoaded() then
        return
    end
    self.enhanceListView:SetCellCount(#self.m_DataList, true)
end

return MyListWidget
```

</details>

### Cell 控件（列表中的每一项）

<details>
<summary>展开查看完整代码</summary>

```lua
-- MyItem.lua — EnhancedListView 中的 Cell 控件
local MyItem = UIControl:new
{
    windowName = "MyItem",
}

function MyItem:Attach(obj)
    UIControl.Attach(self, obj)
    local controls = self.Controls

    self.onClick = function() self:OnClick() end
    controls.m_Button.onClick:AddListener(self.onClick)
end

function MyItem:UpdateItem(data)
    if not self:isLoaded() then
        return
    end
    self.Controls.m_TextName.text = data.Name
    self.Controls.m_TextDesc.text = data.Desc
end

function MyItem:OnRecycle()
    self.Controls.m_Button.onClick:RemoveListener(self.onClick)
    UIControl.OnRecycle(self)
end

return MyItem
```

</details>

## 8. 检查清单

1. [ ] 选择正确的列表组件：固定高度用 `EnhancedListView`，动态高度用 `EnhanceDynamicSizeListView`
2. [ ] 在 `Attach` 中获取组件后，`onGetCellView` 和 `onCellViewVisiable` 两个事件必须都注册
3. [ ] `onGetCellView` 内部：获取 `EnhancedListViewCell`，设置 `onRefreshCellView`，创建 Cell 控件并 `Attach`
4. [ ] `onCellViewVisiable` 内部：`GetComponent(typeof(EnhancedListViewCell))` 取 `cellIndex`，`GetComponent(typeof(UIWindowBehaviour))` 取 `LuaObject`
5. [ ] 刷新列表时调用 `SetCellCount(count, scrollToTop)`；数据变化但数量不变时用 `RefreshActiveCellViews()`
6. [ ] Cell 的 Prefab 根节点挂了 `EnhancedListViewCell` 和 `UIWindowBehaviour`
7. [ ] UISubPanel/UIWindow 中优先使用 `self:AddListener(listView, "onGetCellView", ...)` 以自动管理生命周期
8. [ ] UIControl 中 AddListener 的闭包用成员变量持有以避免 GC 问题
9. [ ] 如果列表需要单选功能，从同节点取 `ToggleGroup` 组件

## 9. 反模式（不要这样做）

- ❌ 在 `onGetCellView` 中刷新数据（应该放在 `onCellViewVisiable` 中，因为 cell 会被复用）
- ❌ 依赖 `onRefreshCellView` 做数据刷新（它不会在每次可见时都调用，`onCellViewVisiable` 才是正确的时机）
- ❌ 忘记在 `onGetCellView` 中设置 `enhancedCell.onRefreshCellView`（不设置可能导致内部空指针）
- ❌ 用 `#t` 取表长度（应使用 `table_count(t)`）
- ❌ 在 Cell 中通过 `dataIndex` 做减法索引（dataIndex 是 0-based，Lua 表是 1-based，记得 +1）
- ❌ 直接操作 Cell 内部控件而不封装为 Item 类（每个 Cell 应该有独立的 Lua 控件脚本）

## 10. 关联文件

- 类型定义：[defines.lua](../../../Bin/LWClient/LuaScript/Lua/Common/defines.lua)（第 41-45 行）
- 参考实现 - 皮肤列表（ToggleGroup + EnhancedListView）：[RideCustomWidget.lua](../../../Bin/LWClient/LuaScript/Lua/GuiSystem/WindowList/Ride/RideCustomWidget.lua)
- 参考实现 - 奖励列表（简单列表）：[WonderlandLingDanItem.lua](../../../Bin/LWClient/LuaScript/Lua/GuiSystem/WindowList/Wonderland/WonderlandLingDanItem.lua)
- 参考实现 - 每日礼包（简单列表）：[DailyGiftPackWdt.lua](../../../Bin/LWClient/LuaScript/Lua/GuiSystem/WindowList/Rebates/DailyGiftPack/DailyGiftPackWdt.lua)
- 参考实现 - 组队平台（UISubPanel + AddListener）：[TeamplatformWidget.lua](../../../Bin/LWClient/LuaScript/Lua/GuiSystem/WindowList/Team/TeamplatformWidget.lua)
- 参考实现 - 动态行高列表（EnhanceDynamicSizeListView）：[ChatMessageWidget.lua](../../../Bin/LWClient/LuaScript/Lua/GuiSystem/WindowList/Chat/ChatMessageWidget.lua)
- 参考实现 - 通用滚动基类：[GeneralScrollBaseWdt.lua](../../../Bin/LWClient/LuaScript/Lua/GuiSystem/General/GeneralScrollBaseWdt.lua)
- Prefab 规范：[create-ui-prefab](.claude/skills/create-ui-prefab/SKILL.md)
- 新建 Cell/Item 控件：[new-ui-control](.claude/skills/client/new-ui-control/SKILL.md)