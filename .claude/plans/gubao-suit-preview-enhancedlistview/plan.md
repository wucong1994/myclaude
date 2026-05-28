# GubaoSuitPreviewWindow 套装列表重构为 EnhancedListView

## Context

套装预览窗口当前使用手动对象池（InstantiateGameObject + SetActive 显隐），30 套预期数据下需要实例化全部 30 个 `GubaoSuitItemWidget`（每个含 ~11 控件 + 5 内嵌成员格，共约 480 GameObject），占用全量内存且在筛选切换时仅做 SetActive 隐藏而不释放。

当前窗口使用普通 ScrollRect + HorizontalLayoutGroup + ContentSizeFitter 做自动布局，改为 `EnhancedListView` 后实现虚拟化，只创建可见区（~8 个）cell，性能不随套数线性增长。

## 改动文件

| 文件 | 改动类型 | 说明 |
|------|----------|------|
| `Bin/LWClient/ClientProject/Assets/AssetFolder/GUIAsset/Prefabs/Gubao/GubaoSuitItem_Cell.prefab` | 修改(prefab YAML) | Root 加 `EnhancedListViewCell` 组件 |
| `Bin/LWClient/ClientProject/Assets/AssetFolder/GUIAsset/Prefabs/Gubao/GubaoSuitPreview_Window.prefab` | 修改(prefab YAML) | m_SuitListRoot 加 EnhancedScroller + EnhancedListView；m_SuitItemContent 移除布局组件和模板子节点 |
| `Bin/LWClient/LuaScript/Lua/GuiSystem/WindowList/Gubao/GubaoSuitPreviewWindow.lua` | 重写 | 改为 EnhancedListView 回调模式，移除对象池 |
| `Bin/LWClient/LuaScript/Lua/GuiSystem/WindowList/Gubao/GubaoSuitItemWidget.lua` | 不变 | 成员格子池保持不动 |

## 步骤

### Step 0: 确认组件序列化 GUID（从参考 prefab 提取）

从 `Assets/AssetFolder/GUIAsset/Prefabs/Artifact/ArtifactSkinWidget.prefab` 的 `Drag_RideList` 节点（该节点同时有 EnhancedListView + EnhancedScroller）提取：

| 组件 | Script GUID | YAML 参考 |
|------|-------------|-----------|
| `EnhancedListView` | `24ecff5ea0f2b4d408cad1364ce28351` | ArtifactSkinWidget.prefab:3324 `m_Script: {fileID: 11500000, guid: ..., type: 3}` |
| `EnhancedScroller` | `4b457636290a21e45bbf6cbb700046ad` | ArtifactSkinWidget.prefab:3588 |
| `EnhancedListViewCell` | `78b852633db623b4084b9f4467690bcb` | 多处 Cell prefab 使用 |
| `ScrollRect(uGUI)` | `1367256648`（在 `f70555f1...` 程序集内） | 内置组件，不需要动 |

EnhancedListView 的序列化字段：
```
m_Scroller: {fileID: <EnhancedScroller的fileID>}
m_CellViewSize: 225              → Cell 固定高度
m_CellCount: 0                   → 运行时设置
m_CellViewPrefab: {fileID: ..., guid: ..., type: 2}  → 指向 GubaoSuitItem_Cell.prefab
onGetCellView: ...               → 空事件，Lua 端 AddListener
onCellViewVisiable: ...          → 空事件，Lua 端 AddListener
onReloadData: ...                → 空事件
```

EnhancedScroller 的序列化字段：
```
scrollDirection: 0               → 垂直
spacing: 0                       → cell 间距
padding: {m_Top: 5, ...}        → 内边距
snapTweenType: 0
```

### Step 1: GubaoSuitItem_Cell.prefab 加 EnhancedListViewCell

Root GameObject（fileID `1000001000001`）：
- 在 m_Component 列表末尾追加 `- component: {fileID: 114888888888800001}`
- 在文件末尾新增 YAML 块（fileID 用不与已有 ID 冲突的随机大整数）：

```yaml
--- !u!114 &114888888888800001
MonoBehaviour:
  m_ObjectHideFlags: 0
  m_CorrespondingSourceObject: {fileID: 0}
  m_PrefabInstance: {fileID: 0}
  m_PrefabAsset: {fileID: 0}
  m_GameObject: {fileID: 1000001000001}
  m_Enabled: 1
  m_EditorHideFlags: 0
  m_Script: {fileID: 11500000, guid: 78b852633db623b4084b9f4467690bcb, type: 3}
  m_Name: 
  m_EditorClassIdentifier: 
```

### Step 2: GubaoSuitPreview_Window.prefab 改造

**2a: m_SuitListRoot（GameObject fileID `1000001000014`）加组件**

当前组件列表：
```yaml
  m_Component:
  - component: {fileID: 224001000015}   # RectTransform
  - component: {fileID: 222001000016}   # CanvasRenderer
  - component: {fileID: 114001000017}   # Image
  - component: {fileID: 114001000018}   # ScrollRect（保留不动！）
```

在末尾追加 2 个组件引用：
```yaml
  - component: {fileID: 114888888888800002}   # EnhancedListView
  - component: {fileID: 114888888888800003}   # EnhancedScroller
```

**2a-i: EnhancedListView 块**
```yaml
--- !u!114 &114888888888800002
MonoBehaviour:
  m_ObjectHideFlags: 1
  m_CorrespondingSourceObject: {fileID: 0}
  m_PrefabInstance: {fileID: 0}
  m_PrefabAsset: {fileID: 0}
  m_GameObject: {fileID: 1000001000014}
  m_Enabled: 1
  m_EditorHideFlags: 0
  m_Script: {fileID: 11500000, guid: 24ecff5ea0f2b4d408cad1364ce28351, type: 3}
  m_Name: 
  m_EditorClassIdentifier: 
  m_Scroller: {fileID: 114888888888800003}
  m_CellViewSize: 225
  m_CellCount: 0
  m_CellViewPrefab: {fileID: <Step1新增的fileID>, guid: 61156425ea2046945aac12fbbc397547, type: 2}
  onGetCellView:
    m_PersistentCalls:
      m_Calls: []
    m_TypeName: GameObjectEvent, Base, Version=1.0.0.0, Culture=neutral, PublicKeyToken=null
  onCellViewVisiable:
    m_PersistentCalls:
      m_Calls: []
    m_TypeName: GameObjectEvent, Base, Version=1.0.0.0, Culture=neutral, PublicKeyToken=null
  onReloadData:
    m_PersistentCalls:
      m_Calls: []
    m_TypeName: UnityEngine.Events.UnityEvent, UnityEngine.CoreModule, Version=0.0.0.0, Culture=neutral, PublicKeyToken=null
```

**2a-ii: EnhancedScroller 块**
```yaml
--- !u!114 &114888888888800003
MonoBehaviour:
  m_ObjectHideFlags: 1
  m_CorrespondingSourceObject: {fileID: 0}
  m_PrefabInstance: {fileID: 0}
  m_PrefabAsset: {fileID: 0}
  m_GameObject: {fileID: 1000001000014}
  m_Enabled: 1
  m_EditorHideFlags: 0
  m_Script: {fileID: 11500000, guid: 4b457636290a21e45bbf6cbb700046ad, type: 3}
  m_Name: 
  m_EditorClassIdentifier: 
  scrollDirection: 0
  spacing: 0
  padding:
    m_Left: 0
    m_Right: 0
    m_Top: 5
    m_Bottom: 0
  loop: 0
  scrollbarVisibility: 0
  snapping: 0
  snapVelocityThreshold: 0
  snapWatchOffset: 0
  snapJumpToOffset: 0
  snapCellCenterOffset: 0
  snapOffsetToNextIndex: 0
  snapUseCellSpacing: 0
  snapTweenType: 0
  snapTweenTime: 0
  PreBuiltContainer: {fileID: 0}
```

> **注意**：ScrollRect 组件（114001000018）保留不动。EnhancedScroller 内部持有对 ScrollRect 的引用，ScrollRect 本身继续负责视口裁剪。

**2b: m_SuitItemContent 移除布局组件**

m_SuitItemContent（GameObject fileID `1000001000023`，RectTransform `224001000024`）：
- 从 m_Component 数组中移除 HorizontalLayoutGroup 和 ContentSizeFitter 的引用行
- 找到它们对应的 YAML 块并删除（HorizontalLayoutGroup script GUID: `1297475563`，ContentSizeFitter: `1741964061`）

**2c: 移除 m_SuitItemTemplate 子节点**

从 `224001000024`（m_SuitItemContent 的 RectTransform）的 `m_Children` 数组中移除 `{fileID: 406785923581314927}`（m_SuitItemTemplate）。

EnhancedScroller 通过 `m_CellViewPrefab` 引用克隆 cell，不再需要模板作为 Content 的子节点。

**关于 cellViewPrefab 引用 fileID 的说明**：

Step 1 中新增的 EnhancedListViewCell 组件的 fileID 是手写的，Unity 重新导入时会保留手写的 fileID（只要不与已有 ID 冲突且格式正确）。将 Step 1 生成的 fileID 填入 Step 2a-i 的 `m_CellViewPrefab` 的 `{fileID: ...}` 中即可。

如果 Unity 打开 prefab 后引用断裂，手动在 Inspector 中将 GubaoSuitItem_Cell.prefab 拖到 EnhancedListView 组件的 CellViewPrefab 字段即可修复。

### Step 3: 重写 GubaoSuitPreviewWindow.lua

替换手动对象池 + `_RenderSuits` 为 EnhancedListView 标准回调模式：

```lua
-- GubaoSuitPreviewWindow.lua 核心改动

-- 类定义移除 m_tSuitWidgets，新增 m_SortedList
local GubaoSuitPreviewWindow = UIWindow:new {
    windowName = "GubaoSuitPreviewWindow",
    m_FilterMode = FILTER_ALL,
    m_SortedList = {},  -- 新增：排序后的列表数据
}

function GubaoSuitPreviewWindow:OnAttach(obj)
    UIWindow.OnAttach(self, obj)
    self:AddListener(self.Controls.m_CloseBtn, "onClick", self.OnClickClose, self)
    self:AddListener(self.Controls.m_FilterTab_All,       "onValueChanged", self.OnFilterChanged, self)
    self:AddListener(self.Controls.m_FilterTab_Activated, "onValueChanged", self.OnFilterChanged, self)
    self:AddListener(self.Controls.m_FilterTab_Inactive,  "onValueChanged", self.OnFilterChanged, self)

    -- EnhancedListView 初始化（用 AddListener 替代 AddListener，生命周期自动管理）
    self.m_ListView = self.Controls.m_SuitListRoot:GetComponent(typeof(EnhancedListView))
    self.m_Scroller = self.Controls.m_SuitListRoot:GetComponent(typeof(EnhancedScroller))
    self:AddListener(self.m_ListView, "onGetCellView", self.OnGetCellView, self)
    self:AddListener(self.m_ListView, "onCellViewVisiable", self.OnCellViewVisiable, self)

    self:RefreshAll()
end

-- Cell 创建回调
function GubaoSuitPreviewWindow:OnGetCellView(goCell)
    local enhancedCell = goCell:GetComponent(typeof(EnhancedListViewCell))
    enhancedCell.onRefreshCellView = handler(self, self.OnCellViewVisiable)
    local item = GubaoSuitItemWidget:new()
    item:Attach(goCell)
end

-- Cell 可见回调
function GubaoSuitPreviewWindow:OnCellViewVisiable(goCell)
    local viewCell = goCell.transform:GetComponent(typeof(EnhancedListViewCell))
    local behav = goCell:GetComponent(typeof(UIWindowBehaviour))
    if behav and behav.LuaObject then
        local item = behav.LuaObject
        local idx = viewCell.cellIndex + 1  -- 0-based → 1-based
        if self.m_SortedList and self.m_SortedList[idx] then
            item:SetData({ wSuitID = self.m_SortedList[idx].wSuitID })
        end
    end
end

-- 刷新列表（替换 _RenderSuits）
function GubaoSuitPreviewWindow:RefreshList()
    local suitIDs = IGame.GubaoClient:GetAllSuitIDs()
    if not suitIDs or table_count(suitIDs) <= 0 then return end

    local part = IGame.GubaoClient:GetPart()
    local list = {}
    for _, wSuitID in ipairs(suitIDs) do
        local levels = IGame.GubaoClient:GetSuitAllLevels(wSuitID)
        local repCfg
        for _, c in pairs(levels) do repCfg = c; break end
        local sortOrder = (repCfg and repCfg.nSortOrder) or 9999
        local activated = part and (part:GetSuitActiveLevel(wSuitID) > 0) or false
        if self:_PassFilter(activated) then
            table.insert(list, { wSuitID = wSuitID, sortOrder = sortOrder, activated = activated })
        end
    end

    table.sort(list, function(a, b)
        if a.activated ~= b.activated then return a.activated and not b.activated end
        return a.sortOrder < b.sortOrder
    end)

    self.m_SortedList = list
    if self.m_ListView then
        self.m_ListView:SetCellCount(#list, true)
    end
end

-- 移除整个 _RenderSuits 方法和 m_tSuitWidgets 相关代码
-- OnDestroy 简化：不再需要遍历 m_tSuitWidgets
```

**需移除的旧代码**：
- 类定义中的 `m_tSuitWidgets = {}`
- 整个 `_RenderSuits` 方法
- `OnDestroy` 中遍历 `m_tSuitWidgets` 逐个 Destroy 的循环

### Step 4: 自检

参照 `.claude/skills/client/enhanced-listview/SKILL.md` §8 检查清单核验：

1. ✅ `OnAttach` 中注册了 `onGetCellView` + `onCellViewVisiable`（通过 `self:AddListener`）
2. ✅ `OnGetCellView` 中设置了 `onRefreshCellView`，创建了 Item 并 `Attach`
3. ✅ `OnCellViewVisiable` 中通过 `cellIndex + 1` 取数据，通过 `behav.LuaObject` 取控件
4. ✅ `m_SuitListRoot` 节点有 EnhancedScroller + EnhancedListView + ScrollRect 三个组件
5. ✅ Cell prefab `GubaoSuitItem_Cell.prefab` 根节点有 EnhancedListViewCell + UIWindowBehaviour
6. ✅ 筛选切换时调 `SetCellCount`，无需手动隐藏/显

## 验证

1. **Prefab YAML 格式验证**：修改后保留 `%YAML 1.1` / `%TAG` 头，缩进层级正确，fileID 不重复
2. **Lua 语法检查**：`require` 路径正确、函数签名匹配、end 配对
3. **功能验证（Unity Editor）**：打开窗口 → 加载 30 套数据 → 只创建可见区约 8 个 cell → 滚动时触发 `onCellViewVisiable` 回调复用 → 筛选切换调 `SetCellCount` 刷新
4. **清理验证**：`OnDestroy` 不再需要手动遍历 Destroy（EnhancedScroller 管理 cell 生命周期）
5. **Prefab 引用验证**：在 Unity Editor 打开 GubaoSuitPreview_Window.prefab，确认 ScrollRect 节点的 EnhancedListView.CellViewPrefab 字段正确引用 GubaoSuitItem_Cell.prefab