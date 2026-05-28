---
name: Gubao m_TypeTabGroup 重构为 ActivityWdt Toggle 样式
description: 把古宝主窗口左侧品质切页改造为与 HuoDong/ActivityWdt.prefab Toggles 一致的结构，保留纵向布局
type: design-spec
date: 2026-04-27
---

# Gubao m_TypeTabGroup 重构设计

## 1. 背景

`GubaoMain_Window.prefab` 的 `m_TypeTabGroup` 下 4 个 Tab 节点（`Tab_Normal/Tab_Fine/Tab_Epic/Tab_Legend`）当前只有 `RectTransform + Image + Toggle` 三个组件，`m_Children` 为空 —— 既无背景 Sprite、无选中态图、也无文字 Label，运行时 UI 不可见。

参考 `HuoDong/ActivityWdt.prefab` 中 `m_DailyTgl / m_LimitTimeTgl` 的 Toggle 标准样式（Toggle 自身仅挂 Toggle 组件，视觉由子节点 Background + Checkmark + Label 承担，登记在 `UIWindowBehaviour.Toggles` 数组），把 Gubao 4 个 Tab 改造成同样模式，**保持纵向布局不变**。

同时修复 prefab 里已有的两个控件登记 bug 并删除工作区残留的重复 prefab。

## 2. 现状

### 2.1 Gubao 当前 Tab 节点结构

`Tab_Normal`（其余 3 个同构）：
```
GameObject "Tab_Normal"
├── RectTransform (AnchorPos 0,347; Size 100×100; Pivot 0.5,0.5)
├── Image (m_Sprite: 0, RaycastTarget: 0)   ← Toggle.m_TargetGraphic 指向它
└── Toggle (m_Group → TypeTabGroup.ToggleGroup, onValueChanged.m_Calls: [])
    m_Children: []   ← 无任何文字/背景/勾选视觉
```

容器 `TypeTabGroup`：
```
GameObject "TypeTabGroup"
├── RectTransform (Size 40×200)         ← 太小，装不下 4 个带文字 Tab
├── CanvasRenderer
├── Image (m_Sprite: 0)
└── ToggleGroup (m_AllowSwitchOff: 运行时由 Lua 设 false)
m_Children: [8 个 fileID]  ← 含 4 个 Tab + 4 个 RedDot（红点为平级节点）
```

### 2.2 ActivityWdt Toggle 参考样式

`LimitTimeTgl`（`DailyTgl` 同构）：
```
GameObject "LimitTimeTgl"
├── RectTransform (AnchorPos 230.5,0; Size 225×83)
└── Toggle (m_TargetGraphic → 子 Image; graphic → 子 Checkmark Image; m_Group → 父 ToggleGroup)
    m_Children: [Background, Checkmark, Label]
```

登记：`Toggles:` 数组 `m_DailyTgl` / `m_LimitTimeTgl`。

### 2.3 待修 bug（顺便修）

| 位置 | 问题 |
|---|---|
| `Controls:` | `m_FilterDropdown` 连续登记 2 次（该 prefab 无 Dropdown，应整体删除） |
| `ScrollRects:` | `m_m_ListRoot` 名字多一层 `m_`，应改为 `m_ListRoot` |

### 2.4 工作区残留

`Bin/LWClient/.../Gubao/GuBaoMain_Window 1.prefab` + `.meta`（Unity 复制粘贴产物，未加入 git），应删除。

## 3. 目标设计

### 3.1 单个 Tab 节点最终结构

```
Tab_Normal (GameObject m_IsActive: 1)
├── RectTransform (AnchorMin/Max 0.5,0.5; Pivot 0.5,0.5; Size 160×50)
├── Toggle 组件
│   ├── m_TargetGraphic → Tab_Normal/Background 的 Image
│   ├── graphic         → Tab_Normal/Checkmark 的 Image
│   ├── m_Group         → TypeTabGroup.ToggleGroup (fileID 4207641319308546200)
│   ├── onValueChanged.m_PersistentCalls.m_Calls: []   （Lua AddListener）
│   └── m_IsOn: Tab_Normal=1，其余三个=0（默认选中普通）
└── m_Children:
    ├── Background (GameObject m_IsActive: 1)
    │   ├── RectTransform (Anchor 0,0 / 1,1; SizeDelta 0,0; 铺满父节点)
    │   ├── CanvasRenderer
    │   └── Image (Sliced, m_Sprite GUID 8554cb48604372448a48f52060b6272b /* ActivityWdt Tab 底图 */)
    ├── Checkmark (GameObject m_IsActive: 0)  ← Toggle 未选中时不显示
    │   ├── RectTransform (Anchor 0,0 / 1,1; SizeDelta 0,0; 铺满父节点)
    │   ├── CanvasRenderer
    │   └── Image (Sliced, m_Sprite GUID b7d7a6c02d03a9d4c8fc017f16026c8e /* ActivityWdt Tab 选中底图 */)
    ├── Label (GameObject m_IsActive: 1)
    │   ├── RectTransform (Anchor 0,0 / 1,1; SizeDelta 0,0; 铺满父节点)
    │   ├── CanvasRenderer
    │   └── Text (Font GUID 8fb5a9864cc06cd499c5378fee73ef50 msyhbd.ttf; Size 28; Alignment 4 中间居中; m_Text 见 3.2)
    └── RedDot (GameObject m_IsActive: 0)    ← 原 m_Tab_RedDot_N 节点迁移进来
        ├── RectTransform (Anchor 1,1 右上角对齐 / Pivot 1,1 / 绝对位置由美术决定；这里用 Size 16×16, AnchoredPosition -6,-6)
        ├── CanvasRenderer
        └── Image (m_Sprite 沿用原红点 sprite GUID，保留不变)
```

### 3.2 4 个 Tab 差异矩阵

| Tab | 节点名 | Label 文本 | Label 颜色 (RGBA) | IsOn | 原 RedDot 节点名（迁移进来） |
|---|---|---|---|---|---|
| Tab_Normal | Tab_Normal | 普通 | (0.86, 0.86, 0.86, 1) 白/灰 | 1 | Tab_RedDot_1 |
| Tab_Fine | Tab_Fine | 精品 | (0.25, 0.75, 1.0, 1) 蓝 | 0 | Tab_RedDot_2 |
| Tab_Epic | Tab_Epic | 史诗 | (0.75, 0.35, 1.0, 1) 紫 | 0 | Tab_RedDot_3 |
| Tab_Legend | Tab_Legend | 传奇 | (1.0, 0.55, 0.15, 1) 橙 | 0 | Tab_RedDot_4 |

Background / Checkmark sprite 临时统一使用 ActivityWdt 的两张 tab 底图，等美术出品质差异图后替换。

### 3.3 容器 TypeTabGroup

```
TypeTabGroup (GameObject)
├── RectTransform (Size 180×240; AnchorPos 不变)        ← 从 40×200 扩容
├── CanvasRenderer
├── Image (m_Sprite: 0, RaycastTarget: 0)                ← 保留
├── ToggleGroup (m_AllowSwitchOff: 0 默认，Lua 端已再设一次 false)
└── VerticalLayoutGroup  ← 新增
    ├── m_Padding: 0,0,0,0
    ├── m_Spacing: 8
    ├── m_ChildAlignment: 4 (UpperCenter→MiddleCenter 取 4=MiddleCenter)
    ├── m_ChildControlWidth: 1
    ├── m_ChildControlHeight: 1
    ├── m_ChildScaleWidth: 0
    ├── m_ChildScaleHeight: 0
    ├── m_ChildForceExpandWidth: 1
    └── m_ChildForceExpandHeight: 0
m_Children (排序后): [Tab_Normal, Tab_Fine, Tab_Epic, Tab_Legend]
```

红点节点从 `TypeTabGroup.m_Children` 移除、改为 `Tab_*.m_Children` 下的子节点。

### 3.4 UIWindowBehaviour 控件数组最终形态

```yaml
Controls:
- Name: m_RuleBtn / m_TypeTabGroup / m_ListRoot / m_ItemCellTemplate / m_ItemCellContent
        / m_FilterTabGroup / m_FilterTab_All / m_FilterTab_Inactive / m_FilterTab_CanStarUp
        / m_FilterTab_CanActivate / m_OneKeyBtn / m_SuitBtn / m_BagBtn
        （按现存结构保留，**删除 m_FilterDropdown 的 2 条重复登记**）
Labels: []
Images:
- m_Tab_RedDot_1 / m_Tab_RedDot_2 / m_Tab_RedDot_3 / m_Tab_RedDot_4   ← 名字不变
- m_EntryRedDot
Buttons: m_RuleBtn / m_OneKeyBtn / m_SuitBtn / m_BagBtn
Toggles: m_Tab_Normal / m_Tab_Fine / m_Tab_Epic / m_Tab_Legend
         / m_FilterTab_All / m_FilterTab_Inactive / m_FilterTab_CanStarUp / m_FilterTab_CanActivate
ScrollRects:
- Name: m_ListRoot                                        ← 从 m_m_ListRoot 修正
Objects: []
```

> `m_Tab_RedDot_N` 的 fileID 保持不变，只是节点层级变了（从 TypeTabGroup 的直接子挪到 Tab_*.m_Children），Images 数组里的 fileID 引用无须改。

## 4. Lua 侧影响

### 4.1 契约保持部分

- `self.Controls.m_Tab_Normal/Fine/Epic/Legend` 访问 Toggle（在 `_InitTypeToggles`/`_SetTypeToggle`）
- `self.Controls.m_Tab_RedDot_1~4` 访问红点（在 `RefreshTypeTabs`）
- `self.Controls.m_TypeTabGroup` 取 ToggleGroup 组件

名字和 fileID 都保留。

### 4.2 顺手修复的 bug

`Bin/LWClient/LuaScript/Lua/GuiSystem/WindowList/Gubao/GubaoMainWindow.lua:170-173` 里 `OnTypeChanged` 的 `RefreshList()` 调用被注释掉了，导致点击 Tab 切品质时中间列表不刷新。本次一并修复（否则 prefab 改造后视觉可用但功能不可用）：

```diff
 function GubaoMainWindow:OnTypeChanged(byType)
     self.m_CurSelType = byType
-    --self:RefreshList()
+    self:RefreshList()
 end
```

### 4.3 未修改的已知隐性问题

`_SetTypeToggle` 里 `if toggle and not toggle.isOn then toggle.isOn = true end` 的"已是 true 不重设"逻辑会在"Lua 端 m_CurSelType 初值与 prefab `m_IsOn` 默认值一致"时不触发 onValueChanged。当前初值 1 与 `Tab_Normal.m_IsOn: 1` 匹配，**实际可工作**；非本次范围，留存。

## 5. 文档更新

`Bin/LWClient/ClientProject/Assets/AssetFolder/GUIAsset/Prefabs/Gubao/PrefabStructure.md` 第 1 节 `GubaoMain_Window.prefab` 结构说明：
- 把 `m_Tab_RedDot_1~4` 从 `m_TypeTabGroup` 直接子节点移到每个 Tab 的子节点下
- 在 4 个 Tab 下新增 `Background / Checkmark / Label / m_Tab_RedDot_N` 说明
- 在顶部容器说明里补充 VerticalLayoutGroup

## 6. 文件改动清单

| 文件 | 改动 |
|---|---|
| `Bin/LWClient/ClientProject/Assets/AssetFolder/GUIAsset/Prefabs/Gubao/GuBaoMain_Window.prefab` | 手写 YAML：4 个 Tab 加 Background/Checkmark/Label/RedDot 子节点；TypeTabGroup 加 VerticalLayoutGroup + 扩容 SizeDelta；红点节点迁移；Controls 数组去重；ScrollRects 名字修正 |
| `Bin/LWClient/ClientProject/Assets/AssetFolder/GUIAsset/Prefabs/Gubao/PrefabStructure.md` | 同步结构说明 |
| `Bin/LWClient/LuaScript/Lua/GuiSystem/WindowList/Gubao/GubaoMainWindow.lua` | 取消注释 `OnTypeChanged` 里的 `self:RefreshList()` |
| `Bin/LWClient/ClientProject/Assets/AssetFolder/GUIAsset/Prefabs/Gubao/GuBaoMain_Window 1.prefab` | **删除** |
| `Bin/LWClient/ClientProject/Assets/AssetFolder/GUIAsset/Prefabs/Gubao/GuBaoMain_Window 1.prefab.meta` | **删除** |

**不改动的文件**：
- `GuiAssetList.lua`（窗口资源注册已就绪）

## 7. 风险与验收

### 7.1 已知风险（重要，实施前确认）

1. **手写 YAML fileID 冲突**：我会用 `uuidgen`-风格长随机数生成新 fileID（至少 18 位），扫描现有文件确保不重复
2. **Checkmark 显示机制**：Unity Toggle 组件的 `graphic` 字段在 Toggle 选中时自动 enable/disable 该 Graphic 的 GameObject（实际通过 `m_Graphic.enabled = isOn`）。初始 `m_IsActive: 0` 可能冲突 —— **修正**：GameObject 保持 `m_IsActive: 1`，依靠 Toggle 组件在运行时自动开关 Image.enabled
3. **VerticalLayoutGroup 与手动 AnchoredPosition 冲突**：子节点 AnchorMin/Max 必须是 (0.5, 0.5) 或固定锚，不能铺满父；AnchoredPosition 由 LayoutGroup 覆盖，可任意
4. **Unity Editor 打开可能报黄错**：Serialization 字段顺序/默认值若与 Editor 预期不一致会提示 deprecated 字段。按现存预设的字段顺序照抄，降低风险
5. **红点节点从 TypeTabGroup.m_Children 挪走后**：原父 RectTransform 的 `m_Children` 列表必须同步把红点 fileID 移除，否则 Unity 载入会报 "Father mismatch"

### 7.2 验收步骤

| 步骤 | 检查点 |
|---|---|
| 1 | Unity Editor 打开 `GuBaoMain_Window.prefab` 无黄/红错 |
| 2 | Scene 视图：左侧出现 4 个纵向排列的 Tab，分别写"普通/精品/史诗/传奇"，颜色为灰/蓝/紫/橙 |
| 3 | Play 模式或实际运行：点任一 Tab，Checkmark 背景切换正确 |
| 4 | 默认选中普通；有操作项时选中最小品质档，与 Lua 一致 |
| 5 | 4 个红点仍绑定到各自 Tab，测试数据有可操作项时显示 |
| 6 | `UIWindowBehaviour.Controls` 无 `m_FilterDropdown` 重复；`ScrollRects` 为 `m_ListRoot` |
| 7 | `GubaoMainWindow:_InitTypeToggles()` 打印 4 次 `onValueChanged` |

## 8. 后续（非本次范围）

- 美术补 4 档品质差异化 Tab 底图后，替换 Background/Checkmark 的 sprite GUID
- 选中/未选中态动画（如果需要）放在后续 ticket

## 9. 不做什么（YAGNI）

- 不改横向/改排列方式
- 不修改 `GubaoMainWindow.lua`
- 不改其余 Gubao 子窗口
- 不为 Tab 新建任何 C# 辅助脚本
- 不做 TabItem 小 prefab 复用（4 个 Tab 直接 inline）
