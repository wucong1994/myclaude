---
name: create-ui-prefab
description: 创建/修改 LWClient UI 预设（.prefab），保证根节点契约、控件登记、字体/资源引用合规
version: 1.0.0
author: Claude Code
tags:
  - client
  - ui
  - prefab
  - unity
  - lua
---

# 创建/修改 LWClient UI 预设

适用于在 `Bin/LWClient/ClientProject/Assets/AssetFolder/GUIAsset/Prefabs/` 下新建或修改 `.prefab` 文件。本目录已有 1700+ 预设，必须遵守既有契约，否则 Lua 端取不到控件、字体显示为 Arial、Editor 报错。

## 1. 适用场景

- 新建 `XxxWindow` / `XxxItem` / `XxxCell` / `XxxPanel` 预设
- 修改现有预设的根节点脚本或控件清单（`UIWindowBehaviour` 的 7 个数组）
- 排查 "Lua 端 `m_Xxx` 控件为 nil"、"字体显示为 Arial"、"Editor 回收报错 RemoveListener" 一类问题

## 2. 命名与放置规范

| 后缀 | 用途 | 数量参考 | 放置位置 |
|---|---|---|---|
| `XxxWindow.prefab` | 顶层窗口/对话框 | 581 | `GUIAsset/Prefabs/<模块>/` |
| `XxxItem.prefab` | 列表行 / 物品格 / Toggle 项 | 435 | 同上 |
| `XxxCell.prefab` | 表格单元、网格项（EnhancedScroller） | 103 | 同上 |
| `XxxPanel.prefab` | 窗口内子区域，少用 | 4 | 同上 |

`<模块>` 目录用 PascalCase（如 `PerfectSuit`、`Chat`、`Shop`），与对应 Lua 模块同名优先。

## 3. Window 根节点强制契约

每个 Window 预设的根 GameObject 必须包含以下组件，缺一不可：

1. `RectTransform` —— 全屏窗口用 `m_AnchorMin: (0,0)` / `m_AnchorMax: (1,1)` / `m_SizeDelta: (0,0)`；浮窗居中用 `m_AnchorMin: m_AnchorMax: (0.5, 0.5)` + 定 `m_SizeDelta`
2. `CanvasRenderer`
3. `UIWindowBehaviour`（脚本 GUID `27c4d4899c0312e42bfdba98fb0b4ca6`）—— **必填**，否则 UIManager 无法回调、Lua 端无法注入控件
4. （可选）根 `Image` 作背景；`Canvas` + `GraphicRaycaster` 仅在需要 overrideSorting 的子窗口加

最小根节点 YAML 模板（fileID 用 Unity 自动生成的 long 数，**不要**手填小整数；GUID **不可**改）：

```yaml
%YAML 1.1
%TAG !u! tag:unity3d.com,2011:
--- !u!1 &<GO_FILEID>
GameObject:
  m_ObjectHideFlags: 0
  m_CorrespondingSourceObject: {fileID: 0}
  m_PrefabInstance: {fileID: 0}
  m_PrefabAsset: {fileID: 0}
  serializedVersion: 6
  m_Component:
  - component: {fileID: <RT_FILEID>}
  - component: {fileID: <CR_FILEID>}
  - component: {fileID: <UIW_FILEID>}
  m_Layer: 5                       # UI 层
  m_Name: XxxWindow
  m_TagString: Untagged
  m_Icon: {fileID: 0}
  m_NavMeshLayer: 0
  m_StaticEditorFlags: 0
  m_IsActive: 1
--- !u!224 &<RT_FILEID>
RectTransform:
  m_ObjectHideFlags: 0
  m_CorrespondingSourceObject: {fileID: 0}
  m_PrefabInstance: {fileID: 0}
  m_PrefabAsset: {fileID: 0}
  m_GameObject: {fileID: <GO_FILEID>}
  m_LocalRotation: {x: 0, y: 0, z: 0, w: 1}
  m_LocalPosition: {x: 0, y: 0, z: 0}
  m_LocalScale: {x: 1, y: 1, z: 1}
  m_Children: []
  m_Father: {fileID: 0}
  m_RootOrder: 0
  m_AnchorMin: {x: 0, y: 0}
  m_AnchorMax: {x: 1, y: 1}
  m_AnchoredPosition: {x: 0, y: 0}
  m_SizeDelta: {x: 0, y: 0}
  m_Pivot: {x: 0.5, y: 0.5}
--- !u!222 &<CR_FILEID>
CanvasRenderer:
  m_ObjectHideFlags: 0
  m_CorrespondingSourceObject: {fileID: 0}
  m_PrefabInstance: {fileID: 0}
  m_PrefabAsset: {fileID: 0}
  m_GameObject: {fileID: <GO_FILEID>}
  m_CullTransparentMesh: 0
--- !u!114 &<UIW_FILEID>
MonoBehaviour:
  m_ObjectHideFlags: 0
  m_CorrespondingSourceObject: {fileID: 0}
  m_PrefabInstance: {fileID: 0}
  m_PrefabAsset: {fileID: 0}
  m_GameObject: {fileID: <GO_FILEID>}
  m_Enabled: 1
  m_EditorHideFlags: 0
  m_Script: {fileID: 11500000, guid: 27c4d4899c0312e42bfdba98fb0b4ca6, type: 3}
  m_Name:
  m_EditorClassIdentifier:
  Controls: []
  Labels: []
  Images: []
  Buttons: []
  Toggles: []
  ScrollRects: []
  Objects: []
```

> 实际项目里建议用 Unity Editor 直接拖控件、再保存，**不要手写 YAML**；本模板只用于评审字段是否齐全。

## 4. 控件分类登记规则（最关键）

`UIWindowBehaviour.FillLuaControlList()` 在窗口打开时把 7 个数组遍历一次，按 `elem.Name` 作 key、`elem.Control` 作 value 塞进 Lua 表回调给窗口脚本。这是 C# 与 Lua 之间**唯一**的控件查找契约。

强制规则：

- **Lua 要访问的所有控件必须登记到对应数组**，未登记的控件 Lua 端取不到
- `Name` 字段：默认 `m_` + 控件节点名（由 `NameAutoFillAttribute("m_", "Control")` 在 Inspector 自动填）；`Objects` 数组例外，`Name` 无前缀
- **同名 Name 不能在不同数组里重复登记**，Lua 表 key 会被后面的覆盖
- 一个控件只登记到一个数组，按"最具体的类型"选

控件类型 → 数组映射：

| 数组 | 元素类型 | 用途 |
|---|---|---|
| `Controls` | `RectTransform` | 容器节点、需要 SetActive/Position 操作的子节点 |
| `Labels` | `UnityEngine.UI.Text` | 文字 |
| `Images` | `UnityEngine.UI.Image` | 图片（包括按钮背景，如果 Lua 要换图） |
| `Buttons` | `UnityEngine.UI.Button` | 按钮（Lua 要 AddListener 的） |
| `Toggles` | `UnityEngine.UI.Toggle` | 单选/复选 |
| `ScrollRects` | `UnityEngine.UI.ScrollRect` | 滚动视图 |
| `Objects` | `UnityEngine.Object`（Sprite/AudioClip/Prefab） | 预加载资源，配合 `SetCachedImageSprite` 命中缓存 |

## 5. 子节点组件使用规范

### Text
- `m_FontData.m_Font` 必须是 `{fileID: 12800000, guid: 8fb5a9864cc06cd499c5378fee73ef50, type: 3}`（msyhbd.ttf）
- 常用字号：列表项 24，正文 28，标题 30-36
- `m_RichText: 1` 默认开
- **禁止**使用 Unity 默认 Arial（Editor 端 `CheckUnityDefaultFont` 会报红）

### Image
- `m_Type` 取值：`0`=Simple / `1`=Sliced / `2`=Tiled / `3`=Filled
- 九宫格按钮一律 Sliced；纯背景 Simple；进度条 Filled
- Sprite 通过 GUID 引用（`m_Sprite: {fileID: 21300000, guid: ..., type: 3}`），从 `Textures/<模块>/` 找；命名 `模块_功能_状态.png`

### Button
- 必须设置 `m_TargetGraphic` 指向同节点或子节点的 Image（用于点击视觉反馈）
- 透明热区（点击区不要绘制）用 `NoDrawingRayCast`（GUID `68967148f43a5c8439097444c3d44154`）替代 Image 当 TargetGraphic
- `onClick.m_PersistentCalls.m_Calls: []` 留空，事件由 Lua 端 AddListener
- **不要**在预设里持久化挂死方法名

### Toggle
- 可在预设里持久化挂 `onValueChanged`，目标方法名（如 `OnSwitch`）由 Lua 在窗口脚本中实现（参考 `PerfectSuiTabItem.prefab`）

### ScrollRect / EnhancedScroller
- 列表行预设挂 `EnhancedListViewCell`（GUID `78b852633db623b4084b9f4467690bcb`）

### 其他常用辅助脚本
| 脚本 | GUID | 用途 |
|---|---|---|
| `UIPlaySound` | `020fb863e541f1c4ba5f83915ee8f14f` | 按钮音效 |
| `RktOutLine` | `edcbc094441ab1040bd1b9f57d303e9d` | 文字描边 |

## 6. 资源引用强制规范

- **Sprite**：放 `Textures/<模块>/` 下；公共图标可用 `Textures/Common_frame/` 等公共图集；禁止跨模块引用别的功能图集
- **字体**：仅 `AssetFolder/GUIAsset/Fonts/Msyh/msyhbd.ttf`（GUID `8fb5a9864cc06cd499c5378fee73ef50`）；禁用 Arial 与 TextMeshPro
- **材质**：复用 `Materials/SpriteSimple.mat` / `Materials/SpriteFilled.mat`；不为单个预设新建材质
- **资源路径不要硬编码字符串**到预设里，必须通过 GUID 引用（`{fileID: ..., guid: ..., type: 3}`）

## 7. 序列化与编码

- 文件首两行固定：
  ```
  %YAML 1.1
  %TAG !u! tag:unity3d.com,2011:
  ```
- 新预设统一使用 `serializedVersion: 6` + `m_ObjectHideFlags: 0`，**不要**用旧版 `m_PrefabParentObject` 字段
- `fileID` 用 Unity 自动生成的 long 数（如 `7275689947872773668`）
- 文件用 **LF** 行尾、**UTF-8 无 BOM**（与现存预设一致；注意：这条与 C++ 源文件的 UTF-8 BOM 规则相反）
- 提交时必须同时提交 `XxxWindow.prefab` 与 `XxxWindow.prefab.meta`，缺一会让 GUID 重生成、所有引用失效

## 8. 检查清单（创建/修改完后逐条核验）

1. [ ] Window 根 GameObject 挂了 `UIWindowBehaviour`（GUID `27c4d4899c0312e42bfdba98fb0b4ca6`）
2. [ ] Lua 要用的每个控件都登记到正确数组，`Name` 在整个窗口内唯一
3. [ ] 所有 Text 的 `m_FontData.m_Font` GUID 是 `8fb5a9864cc06cd499c5378fee73ef50`
4. [ ] 每个 Button 都有 `m_TargetGraphic`，且 `onClick.m_PersistentCalls.m_Calls: []`
5. [ ] 所有 Sprite/AudioClip/嵌套 Prefab 引用的 GUID 在 `.meta` 文件中能查到
6. [ ] 文件能在 Unity Editor 打开且不报黄/红错（用户在 Unity 中验证）
7. [ ] 同时提交 `.prefab` 与 `.prefab.meta`，行尾 LF、UTF-8 无 BOM
8. [ ] 与窗口绑定的 Lua 脚本里，每个 `AddListener` 都有对应的 `RemoveListener`（避免 Editor 回收时 `CheckRecycleEventNotRemove` 报红）

## 9. 反模式（不要这样做）

- ❌ 直接拷贝 Asset Store 控件而不挂 `UIWindowBehaviour`
- ❌ 用 TextMeshPro / Arial / 系统字体
- ❌ 在 `onClick.m_PersistentCalls` 里写死 Lua 函数名（Toggle.onValueChanged 例外）
- ❌ 给 Image 节点直接用 `Resources.Load` 路径字符串（必须 GUID 引用）
- ❌ 同一个 `Name` 重复登记到多个数组
- ❌ 手写 YAML 时填 `fileID: 1` `fileID: 2` 这种小整数（会与现存预设冲突）
- ❌ 只提交 `.prefab` 不提交 `.prefab.meta`

## 10. 关联文件（开发时直接读）

- 窗口基类源码：[UIWindowBehaviour.cs](../../Bin/LWClient/ClientProject/Assets/RocketClient/GUI/UIWindowBehaviour.cs)
- 参考 Window：[PerfectSuitWindow.prefab](../../Bin/LWClient/ClientProject/Assets/AssetFolder/GUIAsset/Prefabs/PerfectSuit/PerfectSuitWindow.prefab)
- 参考 Toggle Item：[PerfectSuiTabItem.prefab](../../Bin/LWClient/ClientProject/Assets/AssetFolder/GUIAsset/Prefabs/PerfectSuit/PerfectSuiTabItem.prefab)
- 参考 List Item：[AccumulateMenuItem.prefab](../../Bin/LWClient/ClientProject/Assets/AssetFolder/GUIAsset/Prefabs/Accumulate/AccumulateMenuItem.prefab)
- 字体：`AssetFolder/GUIAsset/Fonts/Msyh/msyhbd.ttf`（GUID `8fb5a9864cc06cd499c5378fee73ef50`）

## 11. 关键 GUID 速查表

| 资源 | GUID |
|---|---|
| `UIWindowBehaviour` | `27c4d4899c0312e42bfdba98fb0b4ca6` |
| Unity uGUI（Text/Image/Button/Toggle/ScrollRect 都在此 dll） | `f70555f144d8491a825f0804e09c671c` |
| `NoDrawingRayCast` | `68967148f43a5c8439097444c3d44154` |
| `UIPlaySound` | `020fb863e541f1c4ba5f83915ee8f14f` |
| `EnhancedListViewCell` | `78b852633db623b4084b9f4467690bcb` |
| `RktOutLine` | `edcbc094441ab1040bd1b9f57d303e9d` |
| msyhbd.ttf | `8fb5a9864cc06cd499c5378fee73ef50` |
