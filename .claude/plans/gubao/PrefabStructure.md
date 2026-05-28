# 古宝模块 Prefab 节点结构清单

本文件给 UI 同学搭界面用：列出每个 prefab 必备的节点名（Lua 中以 `self.Controls.m_XXX` 索引）、类型、用途；并标注当前 prefab 的实际状态（**已搭** / **缺失**），便于按需补齐。

> **节点命名约定**
> 项目由 `UIWindowBehaviour:FillLuaControlList`（C# 端）扫描 prefab 上所有挂 `UIControlBinder` 的子节点，按节点名填到 `self.Controls`。**Lua 中索引 `self.Controls.m_XXX` 必须与 prefab 节点名严格对应**。
> 实践中两种风格混用：
> - 风格 A：prefab 节点名直接含 `m_` 前缀（如 `m_ListRoot`、`m_ItemCellContent`）。
> - 风格 B：prefab 节点名不含 `m_`（如 `RuleBtn`、`Tab_Normal`），由 C# 端绑定时自动加 `m_` 前缀填到 Controls。
>
> **新增节点统一推荐风格 A**（节点名直接写 `m_XXX`），与代码完全一致最稳。下表里 prefab "实际节点名" 列保持原样，让你能一眼看出当前 prefab 用的是哪种风格。

---

## §1 GubaoMain_Window.prefab

主窗口：4 档品质 Toggle 切页 + 当前类型古宝列表 + 套装/背包/规则按钮 + 4 项筛选。

| 代码索引 (`self.Controls.X`) | 类型 | 用途 | prefab 中节点名 |
|---|---|---|---|
| `m_RuleBtn` | Button | 规则按钮（右上角） | `RuleBtn` |
| `m_OneKeyBtn` | Button | 一键激活按钮 | `OneKeyBtn` |
| `m_SuitBtn` | Button | 套装预览入口 | `SuitBtn` |
| `m_BagBtn` | Button | 古宝背包入口 | `BagBtn` |
| `m_TypeTabGroup` | GameObject | 4 档品质 ToggleGroup 容器 | `TypeTabGroup` |
| `m_Tab_Normal` | Toggle | 品质 Tab：普通 | `Tab_Normal` |
| `m_Tab_Fine` | Toggle | 品质 Tab：精品 | `Tab_Fine` |
| `m_Tab_Epic` | Toggle | 品质 Tab：史诗 | `Tab_Epic` |
| `m_Tab_Legend` | Toggle | 品质 Tab：传奇 | `Tab_Legend` |
| `m_Tab_RedDot_1` ~ `_4` | GameObject | 各品质 Tab 红点 | `Tab_RedDot_1` ~ `_4` |
| `m_FilterTabGroup` | GameObject | 筛选 ToggleGroup 容器 | `FilterTabGroup`（**未在 prefab，需补**） |
| `m_FilterTab_All` | Toggle | 筛选：全部 | `FilterTab_All` |
| `m_FilterTab_Inactive` | Toggle | 筛选：未激活 | `FilterTab_Inactive` |
| `m_FilterTab_CanStarUp` | Toggle | 筛选：可升星 | `FilterTab_CanStarUp` |
| `m_FilterTab_CanActivate` | Toggle | 筛选：可激活 | `FilterTab_CanActivate` |
| `m_ItemCellTemplate` | GameObject | `GubaoItemWidget` 模板（不显示） | `ItemCellTemplate`（**未在 prefab，需补**） |
| `m_ItemCellContent` | RectTransform | 列表内容容器（4 列 GridLayout） | `m_ItemCellContent` |
| `m_ListRoot` | RectTransform | 列表整体根（含 ScrollRect）— **prefab 内已有，代码未直接索引；仅作 UI 结构参考** | `m_ListRoot` |

> 注：顶部材料栏由 `UIWindow.AddCommonTopWindowToThisWindow` 自动接入 `CommonTopWindow`，**不需要在 prefab 顶部画材料栏**。

---

## §2 GubaoDetail_Window.prefab

养成弹窗：左侧古宝列表 / 中间展示 / 右侧升星-注灵 Tab。

| 代码索引 | 类型 | 用途 |
|---|---|---|
| `m_MaskImg` | Image | 全屏半透明遮罩（铺满父级、压在弹窗主体之下、阻断点击穿透；不绑点击事件，仅 `m_CloseBtn` 可关） |
| `m_CloseBtn` | Button | 关闭 |
| `m_LeftListRoot` | RectTransform | 左侧列表根（含 ScrollRect）。需挂 `ScrollRect` 组件：`Content=m_DetailListItemContent`、`Viewport=m_LeftListViewport` |
| `m_LeftListViewport` | RectTransform | 左侧列表 Viewport（含 `Mask` + `Image` 组件），`m_DetailListItemContent` 的父节点。**缺失会导致超出区域的内容无法裁剪** |
| `m_DetailListItemTemplate` | GameObject | `GubaoDetailItemWidget` 模板（不显示） |
| `m_DetailListItemContent` | RectTransform | 列表内容容器（`m_LeftListViewport` 的子节点），挂 `VerticalLayout` + `ContentSizeFitter` |
| `m_MiddlePanel` | RectTransform | 中间展示区容器 |
| `m_NameTxt` | Text | 古宝名（含品质色富文本） |
| `m_TagParent` | RectTransform | 类型标签父节点（被动/特权/成就 小图标容器，按 GubaoBase.csv `szLabel` 动态克隆） |
| `m_TagItemTemplate` | Image | Tag 子项模板（隐藏，作为克隆源；Lua 按 cfg.szLabel 个数克隆复用，图标走 `GubaoHelper.GetEffectTagIcon`） |
| `m_StarBigWidget` | GameObject | 大星级控件容器（挂 `GubaoStarWidget`） |
| `m_EnchantLvTxt` | Text | 注灵等级 "Lv N" |
| `m_PowerTxt` | Text | 战力数值 |
| `m_EffectTypeIcon` | Image | 古宝图标（通过 cfg.szResPath 动态设置） |
| `m_EffectRes` | GameObject | 中间特效占位 |
| `m_SourceBtnRoot` | RectTransform | 获取途径按钮组容器（VerticalLayout，动态克隆 `m_SourceBtnTemplate`） |
| `m_SourceBtnTemplate` | GameObject | 来源按钮模板（Button+Image+Text 子节点，隐藏；Lua 按来源数克隆复用）。Image 为来源图标，Text 为来源名 |
| `m_SuitSection` | GameObject | 中部底部套装区根（无套装时整体隐藏） |
| `m_SuitStatusTxt` | Text | 套装状态："未激活"红字 / "X星套装效果"绿字；左侧 prefab 静态放"当前："标签 |
| `m_SuitAttrBg` | Image | 属性描述底图 |
| `m_SuitAttrTxt` | Text | 属性描述（szProp1/2/3，多行） |
| `m_SuitEffectBg` | Image | 效果描述底图 |
| `m_SuitEffectTxt` | Text | 效果描述（szDesc） |
| `m_SuitLabelImg` | Image | "套装"字样图片（成员图标行左侧） |
| `m_SuitMemberGridRoot` | RectTransform | 套装成员图标行容器（HorizontalLayout，最多 5 个） |
| `m_SuitMemberCellTemplate` | GameObject | `GubaoSuitMemberWidget` 模板（不显示，复用 §10） |
| `m_SuitDetailBtn` | Button | 放大镜按钮（点击打开 `GubaoSuitDetailWindow`） |
| `m_RightPanel` | RectTransform | 右侧整体容器。已挂 `ToggleGroup` 组件，为 `m_StarUpTab`/`m_EnchantTab` 提供单选互斥 |
| `m_StarUpTab` | Toggle | 升星 Tab。**Toggle 自身无 Image 组件**，依赖子节点 `OFF`/`ON` 切换视觉（同 `GubaoMainWindow` 品质切页模式）。必含子节点：`OFF`（选中态背景 Image + Label 子节点 Text）、`ON`（选中态背景 Image + Label 子节点 Text；`m_IsActive: 0`），详见 §2.2 |
| `m_EnchantTab` | Toggle | 注灵 Tab。同 `m_StarUpTab` 结构 |
| `m_Tab_StarUpRedDot` | GameObject | 升星 Tab 红点 |
| `m_Tab_EnchantRedDot` | GameObject | 注灵 Tab 红点 |
| `m_StarUpPanelRoot` | RectTransform | 升星面板根（暂未启用子 prefab 拆分，节点在主 prefab 下） |
| `m_EnchantPanelRoot` | RectTransform | 注灵面板根（暂未启用子 prefab 拆分，节点在主 prefab 下） |

### §2.0 右侧面板节点（直接挂主 prefab `m_RightPanel` 下）

下列节点为升星/注灵右面板真正被代码 `self.Controls.m_XXX` 索引的节点。**当前阶段不放进子 prefab，统一挂在 `GubaoDetail_Window.prefab` 的 `m_RightPanel` 下**——切页时改数据源即可（升星/注灵共用同一套节点）。

右面板从上到下分为四个区域：

1. **等级变化展示** — 当前级 → 箭头 → 下一级（升星用星控件，注灵用文本）
2. **属性列表（ScrollRect）** — 所有 szProp1~6 的累计属性行，可滚动
3. **特殊效果区（独立 ScrollRect）** — 古宝升级解锁的非普通属性效果，包含：
   - **属性类（type=1）**：同属性列表样式的属性行（属性名+当前累计值 → 箭头 + 下一级增量），展示 `szEffectProp` 的累计，在 `m_EffectListRoot` 中动态克隆 `GubaoPropItemWidget`
   - **特权类（type=2）**：描述文本（`szDesc`），如"每日强化免费10次"
   - **成就类（type=3）**：描述文本 + 进度 "cur/max"，如"击杀妖王攻击提升 进度：3/10"
   - 本段无任何特殊效果时整体隐藏
4. **消耗 & 操作按钮** — 消耗图标+数量、操作按钮、满级/星级不足提示

| 代码索引 | 类型 | 用途 |
|---|---|---|
| `m_CurLevelWidget` | GameObject | 当前级展示容器（升星：挂 GubaoStarWidget 显示星级；注灵：隐藏） |
| `m_CurLevelTxt` | Text | 当前级文本（升星：隐藏；注灵："注灵N级"） |
| `m_ArrowImg` | Image | 升级箭头（→），满级时隐藏 |
| `m_NextLevelWidget` | GameObject | 下一级展示容器（升星：挂 GubaoStarWidget；注灵：隐藏），满级时隐藏 |
| `m_NextLevelTxt` | Text | 下一级文本（升星：隐藏；注灵："注灵N+1级"），满级/未达标时隐藏 |
| **属性列表** | | |
| `m_PropScrollRect` | ScrollRect | 属性列表 ScrollRect，固定宽高，content=m_PropListRoot |
| `m_PropListViewport` | RectTransform | 属性列表 Viewport（含 Mask），m_PropListRoot 的父节点 |
| `m_PropListRoot` | RectTransform | 属性列表容器（content），挂 VerticalLayout + ContentSizeFitter |
| `m_PropItemTemplate` | GameObject | `GubaoPropItemWidget` 模板（不显示） |
| **特殊效果区** | | |
| `m_EffectScrollRect` | ScrollRect | 特殊效果区 ScrollRect，与属性列表独立滚动 |
| `m_EffectViewport` | RectTransform | 效果区 Viewport（含 Mask），m_EffectListRoot 的父节点 |
| `m_EffectListRoot` | RectTransform | 效果列表容器（content），挂 VerticalLayout + ContentSizeFitter；自上而下排列：type=1 属性行（动态克隆）→ type=2/3 描述文本 → 成就进度 |
| `m_EffectDescTxt` | Text | 特权/成就描述文本，全部 type=2/3 的 szDesc 换行拼接 |
| `m_EffectProgressTxt` | Text | 成就进度，全部 type=3 的 "cur/max" 换行拼接（无成就时隐藏） |
| **消耗 & 操作** | | |
| `m_ActionBtn` | Button | 操作按钮（激活/升星/注灵） |
| `m_ActionBtnTxt` | Text | 按钮文字 |
| `m_CostItemQuality` | Image | 消耗道具品质底框（按道具品质设色） |
| `m_CostItemIcon` | Image / Button | 消耗道具图标（需在 prefab 中将此节点挂 Button 组件或添加子 Button 覆盖，使点击也可弹出 Tips） |
| `m_CostItemName` | Text | 消耗道具名（品质色，通过 `goodsScheme.szName` + `DColorDef.getNameColor` 设置） |
| `m_CostPlusBtn` | Button | 加号按钮，点击弹出道具 Tips（`GoodsTooltipsWindow`） |
| `m_CostNumTxt` | Text | "have/need"（足/不足切色） |
| `m_MaxLevelTxt` | Text | "已升至最高级"（满级时显示） |
| `m_StarLimitTxt` | Text | "X 星以上可注灵"（注灵未达标时显示） |

> **跨 prefab 节点的隐患说明**：项目里子 prefab 实例化进容器后，子节点的 `UIControlBinder` **不会自动合并到父窗口 `self.Controls`**。所以右面板节点必须直接放在主 prefab 的 `m_RightPanel` 下，不能拆到子 prefab，否则代码侧会拿到 `nil`。
>
> **升星/注灵 Tab ON/OFF 切换模式**：`m_StarUpTab` 和 `m_EnchantTab` 采用与 `GubaoMainWindow` 品质切页相同的 ON/OFF 子节点方案。Tab 自身**没有 Image 组件**，视觉由两个子节点 `OFF`（未选中）和 `ON`（选中）各自控制。每个子节点包含一个 Image（提供背景）和一个子级 `Label` GameObject（内含 Text 标签文字）。Lua 通过 `SetActive` 切换 `OFF`/`ON` 的显示，Text 颜色区分选中态（ON=白色，OFF=灰色）。`ON` 节点在 prefab 中预设 `m_IsActive: 0`（默认隐藏）。两个 Tab 共用 `RightPanel` 上的 `ToggleGroup` 组件实现单选互斥。

> 遮罩搭建要点：`m_MaskImg` 放在弹窗根节点下、层级排在主体面板之前（最先渲染、最先接 raycast），`Image` 的 `raycastTarget=true` 即可阻断穿透；不绑点击事件，仅 `m_CloseBtn` 可关。命名约定与 `GubaoBag_Window` 保持一致。

> 中部套装区：`m_SuitSection` 挂在 `m_MiddlePanel` 下方独立排版（套装名+状态 → 属性/效果（各有底图）→ "套装"字样+成员图标行+放大镜）。当前古宝取 `IGame.GubaoClient:GetSuitsOfGubao(wID)[1]`（只有一个）展示；不属于任何套装时整段 `SetActive(false)`。成员格子复用 §10 的 `GubaoSuitMemberWidget` 模板。点击 `m_SuitDetailBtn` 调 `UIManager.GubaoSuitDetailWindow:Show(wSuitID)`，与套装预览窗放大镜行为一致。

> 获取途径按钮：`m_SourceBtnRoot` 放在 `m_MiddlePanel` 底部（VerticalLayout）。`m_SourceBtnTemplate` 为克隆模板（Button+Text，隐藏），代码按 `GubaoBase.csv` 的 `szSource`+`szJump` 解析来源列表逐行克隆。`szJump` 非 "0" 的按钮点击执行跳转函数（`loadstring`），无跳转的仅显示文字。

### §2.2 升星/注灵 Tab 子节点结构（ON/OFF 模式）

`m_StarUpTab` 和 `m_EnchantTab` 自身**没有 Image 组件**（仅有 RectTransform + CanvasRenderer + Toggle），采用与 `GubaoMainWindow` 品质切页相同的 ON/OFF 子节点模式。Toggle 设置：`m_Transition: 0`（None）、`m_TargetGraphic: {fileID: 0}`、`graphic: {fileID: 0}`——完全绕过 Toggle 内置视觉管理，改由 Lua 手动切换子节点。两个 Tab 共用 `RightPanel` 上的 `ToggleGroup` 组件实现单选互斥（同一时间只有一个 Toggle 的 `isOn=true`）。

Image 使用 `m_Type: 1`（Sliced）拉伸填满父级；Text 放在子节点 `Label`（独立 GameObject）上，与 Image 分属不同 `CanvasRenderer`，避免渲染冲突。

**`m_StarUpTab` 子节点布局：**
```
StarUpTab (Toggle)
├── OFF (GameObject) — 未选中态，m_IsActive: 1
│   ├── Image (填满父级，raycastTarget=true，供 Toggle 接收点击；m_Type: 1 Sliced)
│   └── Label (GameObject)
│       └── Text "升星", color: 灰 #7A8C9B
└── ON (GameObject) — 选中态，m_IsActive: 0（默认隐藏，由代码 SetActive 切换）
    ├── Image (填满父级，raycastTarget=true；m_Type: 1 Sliced)
    └── Label (GameObject)
        └── Text "升星", color: 白 #FFFFFF
```

`m_EnchantTab` 结构同上，Label 文字为 "注灵"。

Lua 通过以下方式切换：
```lua
function GubaoDetailWindow:_UpdateTabToggleOnOff(toggle, isOn)
    local offNode = toggle.transform:Find("OFF")
    local onNode  = toggle.transform:Find("ON")
    if offNode then offNode.gameObject:SetActive(not isOn) end
    if onNode  then onNode.gameObject:SetActive(isOn) end
end
```

Image 组件在 prefab 中已设置 Sprite（OFF 使用 `b7d7a6c` 未选中态背景、ON 使用 `888cd0ef` 选中态背景，与 `GubaoMain_Window` 品质页签共用同一套贴图）。Text 通过子节点 `Label` 独立渲染，与 `Image` 分离到不同 GameObject 上，避免 `CanvasRenderer` 渲染冲突。

### §2.3 GubaoStarUpPanel.prefab / §2.4 GubaoEnchantPanel.prefab（未来扩展，当前阶段不使用）

> ⚠️ **当前阶段为占位 prefab**：升星/注灵右面板的所有节点请按 §2.0 直接放在主 `GubaoDetail_Window.prefab` 的 `m_RightPanel` 下。本节列出的"目标设计清单"用于将来如果决定把右面板拆成独立 prefab 时的参考；**现阶段代码不会通过 `self.Controls.m_XXX` 索引以下节点**。
>
> 如果未来要落地子 prefab 方案，需要先实现"子 prefab Controls 合并到父窗口"的扩展逻辑（在 `GubaoDetailWindow:OnLoadStarUpPanel` 后扫描子 prefab 上的 `UIControlBinder` 并并入 `self.Controls`），并保证升星/注灵两份子 prefab 不能同时驻留在 `self.Controls` 名空间下（要么切页时只 `SetActive(true)` 一份，要么切页时重新绑定）。

| 代码索引（目标设计） | 类型 | 用途 |
|---|---|---|
| ~~`m_CurLevelWidget`~~ | ~~GameObject~~ | ~~已由 §2.0 升级为 Text+Widget 双模式，不再使用独立 widget 容器~~ |
| ~~`m_NextLevelWidget`~~ | ~~GameObject~~ | ~~同上~~ |
| ~~`m_ArrowImg`~~ | ~~Image~~ | ~~已由 §2.0 直接索引~~ |
| ~~`m_EffectPanel`~~ | ~~GameObject~~ | ~~已由 §2.0 的 m_EffectScrollRect + m_EffectListRoot 取代~~ |
| ~~`m_EffectTypeTxt`~~ | ~~Text~~ | ~~已由 §2.0 的 m_EffectDescTxt 取代（纯文本，无图标）~~ |
| ~~`m_EffectDescTxt`~~ | ~~Text~~ | ~~已由 §2.0 直接索引~~ |
| ~~`m_AchieveProgress`~~ | ~~Text~~ | ~~由 §2.0 的 m_EffectProgressTxt 取代~~ |
| ~~`m_CostItemName`~~ | ~~Text~~ | ~~消耗道具名~~ |
| `m_CostPlusBtn` | Button | 消耗+号（前往获取） |
| `m_ActionBtnRedDot` | GameObject | 按钮红点 |
| `m_ReqStarLvUnmet` | GameObject | 注灵未达标整体灰显容器 |

---

## §3 GubaoSuitPreview_Window.prefab

套装预览弹窗：底部筛选 + 可滚动的套装列表（卡片内嵌详情面板）。

**布局说明（按策划截图 cehuadoc/gubaosuitpreview.png）：**
- 顶部：由 `CommonTopWindow` 自动接入（标题+材料栏），prefab 中不画
- 中部：可滚动的套装列表，每项为一张套装卡片
- 底部：3 项筛选 Toggle（全部 / 已激活 / 未激活）
- 遮罩：`m_MaskImg` 全屏半透明遮罩，阻断穿透，不绑点击事件，仅 `m_CloseBtn` 可关
- **注意：左侧品质切页不属于此弹窗**，无品质 Tab

| 代码索引 | 类型 | 用途 |
|---|---|---|
| `m_MaskImg` | Image | 全屏半透明遮罩（铺满父级、压在弹窗主体之下、阻断点击穿透；不绑点击事件，仅 `m_CloseBtn` 可关） |
| `m_CloseBtn` | Button | 关闭 |
| `m_FilterTabGroup` | GameObject | 底部筛选 ToggleGroup 容器（allowSwitchOff=false） |
| `m_FilterTab_All` | Toggle | 筛选：全部（默认选中） |
| `m_FilterTab_Activated` | Toggle | 筛选：已激活 |
| `m_FilterTab_Inactive` | Toggle | 筛选：未激活 |
| `m_SuitListRoot` | ScrollRect | 列表根（含 ScrollRect）。`Content=m_SuitItemContent`，`Viewport=m_SuitListViewport` |
| `m_SuitListViewport` | RectTransform | Viewport（含 Mask+Image 组件），`m_SuitItemContent` 的父节点 |
| `m_SuitItemTemplate` | GameObject | `GubaoSuitItemWidget` 模板（**隐藏**，不显示） |
| `m_SuitItemContent` | RectTransform | 列表内容容器（VerticalLayout + ContentSizeFitter），`m_SuitListViewport` 的子节点 |

> 遮罩搭建要点：`m_MaskImg` 放在弹窗根节点下、层级排在主体面板之前（最先渲染、最先接 raycast），Image 的 `raycastTarget=true` 即可阻断穿透；不绑点击事件，仅 `m_CloseBtn` 可关。命名约定与本仓库其他弹窗一致。
>
> ScrollRect 三层结构：`SuitListRoot(ScrollRect)` → `SuitListViewport(Mask+Image)` → `SuitItemContent(VerticalLayout)`，与 GubaoBag_Window 的 BagListRoot 模式一致。
>
> 底部筛选 Toggle 使用自带视觉切换（Text 颜色区分选中态），不需要 ON/OFF 子节点。
>
> 套装卡片（GubaoSuitItem_Cell.prefab）内嵌详情面板，见 §7。无右侧独立属性区。">

<｜DSML｜parameter name

---

## §4 GubaoSuitDetail_Window.prefab

套装效果详情浮窗：深蓝紫色半透明背景，金色描边与分隔线，竖向长条卡片式布局。**SpecialTopLayer 浮窗，外部点击遮罩关闭。**

**整体视觉风格：**
- 背景：深蓝紫色（#1A0A2E 或类似深紫蓝）半透明，圆角矩形主体
- 边框：金色描边（#C9A84C 或 #D4AF37），1~2px
- 文字色彩体系：绿色（#00D68F）=激活档位标题与属性标签；黄色（#FFD700）=进度数值与关键属性数值；白色=普通描述；灰色（#7A8C9B）=未激活/未达成内容
- 不同档位之间用细金色分隔线（#C9A84C, 半透明 50%）区分
- 未达成档位整体半透明（Alpha 0.4~0.5）或灰色置灰

**布局结构（从上到下共 5 区）：**

```
┌─────────────────────────────────────┐
│  [金色描边圆角卡片主体]                │
│  ┌─────────────────────────────────┐ │
│  │ ① 顶部标题栏                    │ │
│  │     套装名称 (2/5)              │ │
│  ├─────────────────────────────────┤ │
│  │ ② 古宝图标行                     │ │
│  │   [图1] [图2] [图3] [图4] [图5] │ │
│  ├─────┬───────────────────────────┤ │
│  │ ③   │ ④ 全激活档位内容块         │ │
│  │ 全  │ 特殊技能                   │ │
│  │ 激  │ [技能描述文字]              │ │
│  │ 活  │ 属性                      │ │
│  │     │ 生命+1500  攻击+2600       │ │
│  ├─────┼───────────────────────────┤ │
│  │ 全  │ ⑤ 全二星档位内容块          │ │
│  │ 二  │ (同上结构)          │ │
│  │ 星  │                           │ │
│  ├─────┼───────────────────────────┤ │
│  │ ... │ ...（全三星/全四星/全五星）  │ │
│  └─────┴───────────────────────────┘ │
└─────────────────────────────────────┘
```

### §4.1 节点清单

| 代码索引 (`self.Controls.X`) | 类型 | 用途 | prefab 中节点名 |
|---|---|---|---|
| `m_CloseMask` | Button | 全屏遮罩点击关闭（铺满父级、排在弹窗主体之前） | |
| **① 顶部标题栏** | | | |
| `m_TitleBarRoot` | RectTransform | 标题栏根容器（整体背景条，金色底纹或深色底+金色描边） | |
| `m_NameTxt` | Text | 套装名字，居中显示，白色/金色 | |
| `m_ProgressTxt` | Text | 进度数值 "（2/5）"，跟在套装名右侧或换行居中，数字用黄色 `#FFD700` 高亮 | |
| **② 古宝图标行** | | | |
| `m_MemberGridRoot` | RectTransform | 5 个成员图标横向排列容器（HorizontalLayout，均匀间距） | |
| `m_MemberCellTemplate` | GameObject | `GubaoSuitMember_Cell` 模板（不显示，克隆用） | |
| **③ 套装等级分级展示区** | | | |
| `m_LevelListRoot` | ScrollRect | 分级罗列区根，竖向可滚动。`Content=m_LevelListContent`，`Viewport=m_LevelListViewport` | |
| `m_LevelListViewport` | RectTransform | Viewport（含 Mask+Image），`m_LevelListContent` 的父节点 | |
| `m_LevelListContent` | RectTransform | 内容容器（VerticalLayout + ContentSizeFitter + 子节点间细金色分隔线） | |
| `m_LevelItemTemplate` | GameObject | 单档位内容块模板（**隐藏**，不显示；含以下 §4.2 全部子节点结构） | |

### §4.2 单档位内容块（`m_LevelItemTemplate` 的子节点结构）

每个档位为一个内容块，预置在 `m_LevelItemTemplate` 下，Lua 按配置数据克隆 5 份（全激活/全二星/全三星/全四星/全五星），动态设数据。

**内容块整体容器**：`LevelItemRoot`（GameObject，根节点）— 挂 `HorizontalLayout` 或手动左右排版，左侧为标签区，右侧为内容区，两区之间无分隔。

**左侧标签区：**

| 代码索引 | 类型 | 用途 |
|---|---|---|
| `m_LevelLabelRoot` | RectTransform | 左侧标签垂直容器（固定宽度 ~80px，VerticalLayout），水平居中 |
| `m_LevelLabelTxt` | Text | 档位标签文字如 "全激活"、"全二星"、"全三星"、"全四星"、"全五星"。绿色 `#00D68F` 表示本档已达成，白色/灰色表示未达成 |
| `m_MaxLevelMark` | GameObject | 满级标记容器（满级档位时显示），内含子 Text "已满级"。位置在 `m_LevelLabelTxt` 下方 |
| `m_LevelDividerLine` | Image | 标签区底部的金色短分隔线（点缀装饰，半透明 #C9A84C, Alpha 0.6） |

**右侧内容区（`m_LevelContentRoot` 下）：**

| 代码索引 | 类型 | 用途 |
|---|---|---|
| `m_LevelContentRoot` | RectTransform | 右侧内容区容器（剩余宽度填充） |
| **特殊技能模块** | | |
| `m_SkillSection` | RectTransform | 特殊技能区根（描述文本不为空时显示） |
| `m_SkillTitleTxt` | Text | "特殊技能" 标题，绿色 `#00D68F`，可选加小图标（如◆菱形前置） |
| `m_SkillDescTxt` | Text | 技能描述文本（从上往下读：`szDesc` 字段）。已达成 = 白色 `#FFFFFF`，未达成 = 灰色 `#7A8C9B`。多行自动换行 |
| **属性模块** | | |
| `m_AttrSection` | RectTransform | 属性区根（始终显示） |
| `m_AttrTitleTxt` | Text | "属性" 标题，绿色 `#00D68F`，同 `m_SkillTitleTxt` 样式 |
| `m_AttrListRoot` | RectTransform | 属性值列表容器（VerticalLayout 或 GridLayout）。每行为一个属性项 |
| `m_AttrItemTpl` | GameObject | 属性单行模板（隐藏），内含 `m_AttrNameTxt` + `m_AttrValueTxt` 并排 |
| `m_AttrNameTxt` | Text | 属性名（"生命"、"攻击"、"防御"），白色 |
| `m_AttrValueTxt` | Text | 属性值（"+1500"、"+2600"、"+8888"），黄色 `#FFD700` 高亮 |
| `m_AttrSingleLineTxt` | Text | （备选方案）属性一行通吃 Text，富文本格式 `"生命 <color=#FFD700>+1500</color>  攻击 <color=#FFD700>+2600</color>"`；当不想用多行 Grid 时使用 |

### §4.3 状态逻辑对应的视觉效果

| 状态 | 左侧标签 | 右侧内容 | 代码实现要点 |
|---|---|---|---|
| **已达成档位**（curLevel >= 该档） | `m_LevelLabelTxt` 绿色高亮 `#00D68F` | 文字白色，属性值黄色 `#FFD700`，完全不透明 | 正常数据填充，`alpha=1` |
| **未达成档位**（curLevel < 该档） | `m_LevelLabelTxt` 灰色 `#7A8C9B` | 整体半透明（`CanvasGroup.alpha=0.4~0.5`），或 Image/Text 逐一调灰 | 遍历所有 Image/Text 子节点将颜色 ×0.5 灰化 |
| **满级档位**（最高档且 curLevel == max） | `m_LevelLabelTxt` 绿色，`m_MaxLevelMark` 显示"已满级"标签 | 正常高亮显示 | 额外启用 `m_MaxLevelMark`，标签后缀追加"（已满级）" |

### §4.4 分隔线

`m_LevelItemTemplate` 之间在 `m_LevelListContent` 中由 VerticalLayout 排列。档位之间预置一条金色分隔线 `m_SeparatorLine`（Image，颜色 `#C9A84C`，Alpha 0.5，高度 1~2px，宽度填充父级），制作模板时直接将此线作为内容块的最后一个子节点，或由 VerticalLayout 的 spacing + 分隔图片实现。

### §4.5 颜色 & 字体规范速查

| 用途 | 颜色值 | 应用目标 |
|---|---|---|
| 激活标签/标题 | `#00D68F`（翠绿） | `m_LevelLabelTxt` 已达成态、`m_SkillTitleTxt`、`m_AttrTitleTxt` |
| 进度数值/属性值 | `#FFD700`（金色/黄） | `m_ProgressTxt` 数字、`m_AttrValueTxt` |
| 未达成标签 | `#7A8C9B`（灰蓝） | `m_LevelLabelTxt` 未达成态 |
| 普通描述 | `#FFFFFF`（白） | `m_SkillDescTxt` 已达成态 |
| 未达成描述 | `#7A8C9B`（灰蓝） | `m_SkillDescTxt` 未达成态 |
| 描边/分隔线 | `#C9A84C`（金） | 主体描边、档位分隔线 |
| 弹窗背景 | `#1A0A2E`（深紫蓝） | 卡片主体背景 |

### §4.6 代码 Lua 对接说明

```lua
-- GubaoSuitDetailWindow 中关键控制逻辑：

-- 1. 标题栏
self.Controls.m_NameTxt.text = suitName
self.Controls.m_ProgressTxt.text = string.format("(%d/%d)", curCount, totalCount)
-- 数字用富文本高亮：string.format("(%s%d%s/%d)", "<color=#FFD700>", curCount, "</color>", totalCount)

-- 2. 图标行：复用 GubaoSuitMemberWidget，同 §10 模板
-- 已激活图标：m_IconImg 正常彩色，m_StarSmallWidget 显示星级
-- 未激活图标：m_IconImg 置灰，m_StarSmallWidget 隐藏或置灰

-- 3. 档位列表：按配置数据循环克隆 m_LevelItemTemplate
-- 每档的 szSkillDesc（特殊技能描述）为空时隐藏 m_SkillSection
-- 属性通过 szProp1~3 逐行追加到 m_AttrListRoot

-- 4. 状态标记
local isReached = curLevel >= needLevel
local isMaxLevel = (idx == #levelList and curLevel >= maxLevel)
-- isReached → 正常颜色；!isReached → 灰化/半透明
-- isMaxLevel → 启用 m_MaxLevelMark
```

> **遮罩搭建要点**：`m_CloseMask` 放在弹窗根节点下、层级排在主体面板之前（最先渲染、最先接 raycast），Button 组件绑定关闭回调。命名采用 `m_CloseMask` 表明"点击可关"。
>
> **ScrollRect 三层结构**：`LevelListRoot(ScrollRect)` → `LevelListViewport(Mask+Image)` → `LevelListContent(VerticalLayout + ContentSizeFitter)`。Viewport 需裁剪超出内容，llista 内容整体高度由子节点自动撑开。
>
> **模板克隆模式**：`m_LevelItemTemplate` 为隐藏的完整内容块预制体（含标签+内容+分隔线），Lua 中按档位数克隆到 `m_LevelListContent`，设数据后按状态切换颜色/透明度。
>
> **半透明灰化方案**：对未达成档位，建议在 content 根节点挂 `CanvasGroup`，设 `alpha=0.45`、`interactable=false`、`blocksRaycasts=false`——一次搞定无需遍历子节点。代码中每档预挂 `CanvasGroup` 组件，Lua 只需设 `cg.alpha = isReached and 1.0 or 0.45`。如果 UI 同学希望未达成仅文字变色、图标保留半彩色，则需逐节点调色而非使用 CanvasGroup。

---

## §5 GubaoTips_Window.prefab

Tips 浮窗：深蓝/黑色半透明背景，金色描边与分隔线，竖向长条形弹窗。**非固定高度**，由内容撑开。**SpecialTopLayer**，点击遮罩关闭。

**核心布局架构：**
```
弹窗根节点（无固定 SizeDelta，仅 anchors 居中锚定，高度由子节点撑开）
└── m_ContentRoot（VerticalLayoutGroup + ContentSizeFitter VerticalFit=PreferredSize）
    ├── ① 顶部标题栏（固定高度，内含品质底图 + 道具信息区）
    │   ├── m_NameTxt（古宝名字）
    │   └── m_InfoSection（道具信息区）
    │       ├── m_IconImg（古宝图标）
    │       └── m_InfoTextGroup（类型/等级/功能文字）
    ├── ② 基础属性区（自适应 —— 属性条数不定，行数撑开）
    ├── ③ 特殊属性区（自适应 —— 描述/进度文本行数不定，无特殊时隐藏）
    ├── ④ 套装效果区（自适应 —— 无套装时整块隐藏）
    └── ⑤ 获取途径区（自适应 —— 无途径时隐藏）
```

- 弹窗根节点自身**不设固定 SizeDelta**，仅设 anchors（居中锚定），高度由 `m_ContentRoot` 的 ContentSizeFitter 自动计算。
- `m_ContentRoot` 挂 **VerticalLayoutGroup**（Spacing、Padding 控制各区间距 + 子节点间金色分隔线）+ **ContentSizeFitter**（VerticalFit = PreferredSize）。
- 各自适应区（②③④⑤）自身也挂 **ContentSizeFitter**（VerticalFit = PreferredSize），确保内部内容增减时区高度自动适配，不影响相邻区。

**布局（从上到下共 5 区）：**

1. **顶部标题栏（`m_TitleBar`）** — 品质底图背景（金色底纹），内含古宝名字（居中）及道具信息区（左侧古宝图标 + 右侧类型/等级/功能文字）；`m_InfoSection` 作为 `m_TitleBar` 的子节点，排在名字下方
2. **基础属性区（`m_BasePropSection`）** — **自适应**：升星+注灵的属性总和（生命+5000、攻击+500 等），属性条数不定
3. **特殊属性区（`m_SpecialSection`）** — **自适应**：橙色圆形标题【特殊属性】+ 描述 + 进度（绿色高亮数值）；无特殊时隐藏
4. **套装效果区（`m_SuitSection`）** — **自适应**：橙色圆形标题【套装效果】+ 状态 + 属性 + 5 个成员图标；无套装时隐藏
5. **获取途径区（`m_SourceSection`）** — **自适应（克隆模板模式）**：菱形图标 + 来源中文名 + "前往"跳转按钮；由 `GubaoHelper.ParseSourceJump` 解析配置，`GubaoClientCfg.tSourceConfig` 映射中文名，每行克隆 `m_SourceItemTpl`；无途径时隐藏

**视觉重点：**
- 橙色圆形 Image 做分区标题
- 绿色 = 已激活 / 正向数值，红色 = 未激活 / 警示
- 数值类文字加粗高亮
- 整体沉稳神秘，符合仙侠养成类 Tips 审美

| 代码索引 (`self.Controls.X`) | 类型 | 用途 | prefab 中节点名 |
|---|---|---|---|
| `m_CloseMask` | Button | 全屏遮罩点击关闭 | |
| `m_ContentRoot` | RectTransform | **弹窗内容总容器**，挂 VerticalLayoutGroup + ContentSizeFitter（VerticalFit=PreferredSize）；所有 6 区为其子节点，按顺序纵向排列，自动撑开弹窗总高度 | |
| **① 顶部标题栏** | | | |
| `m_TitleBar` | Image | 品质底图背景条（金色底纹），固定高度，铺满横向；`m_InfoSection` 为其子节点，排在 `m_NameTxt` 下方 | |
| `m_NameTxt` | Text | 古宝名字（品质色），居中显示 | |
| **— 道具信息区（`m_TitleBar` 的子节点）** | | | |
| `m_InfoSection` | RectTransform | 信息区容器根（HorizontalLayout 或手动左右排版），固定高度；挂在 `m_TitleBar` 下 | |
| `m_IconImg` | RectTransform | 古宝图标容器（Lua 动态克隆 `m_SuitMemberCellTemplate` 到此节点下作为第一个子节点，通过 `GubaoSuitMemberWidget` 展示品质边框+图标+星级） | |
| `m_InfoTextGroup` | RectTransform | 右侧文字竖排容器（VerticalLayout），固定高度 | |
| `m_TypeTxt` | Text | 类型文本，如"类型：珍稀古宝" | |
| `m_UseLvTxt` | Text | 注灵等级文本，如"注灵等级：5级" | |
| `m_DescTxt` | Text | 功能描述，如"功能：提升古宝战力" | |
| **② 基础属性区 — 自适应** | | | |
| `m_BasePropSection` | RectTransform | 基础属性区根（含分隔线/底图），挂 ContentSizeFitter（VerticalFit=PreferredSize） | |
| `m_BasePropListRoot` | RectTransform | 属性列表容器（VerticalLayout + ContentSizeFitter），动态克隆属性行，行数不定；每行为"属性名+值"如"生命+5000" | |
| `m_PropTextTpl` | Text | 属性单行模板（`m_BasePropListRoot` 的子节点，隐藏；Lua 通过 `transform:Find("m_PropTextTpl"):GetComponent("Text")` 取模板文本格式后克隆） | |
| **③ 特殊属性区 — 自适应** | | | |
| `m_SpecialSection` | RectTransform | 特殊属性区根（含分隔线），挂 ContentSizeFitter；无特殊时 `SetActive(false)` | |
| `m_SpecialTitleImg` | Image | 橙色圆形标题图标（小圆点，橙色 #FF8C00 或类似暖色） | |
| `m_SpecialTitleTxt` | Text | "特殊属性" 文字，排在圆形图标右侧 | |
| `m_SpecialDescTxt` | Text | 特殊描述文字，如"击杀妖王，每次获得20点攻击力"；多行拼接显示，行数不定 | |
| `m_SpecialProgressTxt` | Text | 进度文字，如"累计完成次数：(2/10) <color=#00FF00>攻击力+40</color>"；关键数值用绿色高亮 | |
| **④ 套装效果区 — 自适应** | | | |
| `m_SuitSection` | GameObject | 套装区根（含分隔线），挂 ContentSizeFitter；无套装时整块 `SetActive(false)` | |
| `m_SuitTitleImg` | Image | 橙色圆形标题图标（同 `m_SpecialTitleImg` 样式） | |
| `m_SuitTitleTxt` | Text | "套装效果" 文字；已激活时绿色、未激活时红色 + 追加"（未激活）" | |
| `m_SuitStatusTxt` | Text | 套装状态：已激活显示星级属性（绿字），未激活显示"1星套装效果预览" | |
| `m_SuitAttrTxt` | Text | 套装属性多行描述（取当前激活档或预览档的 `szProp1~3`），行数不定 | |
| `m_SuitMemberGridRoot` | RectTransform | 5 个成员图标横向排列容器（HorizontalLayout），固定高度 | |
| `m_SuitMemberCellTemplate` | GameObject | 成员格子模板（隐藏，克隆源）；已激活 = 彩色图标+星级，未激活 = 灰色剪影 | |
| **⑤ 获取途径区 — 自适应（克隆模板模式）** | | | |
| `m_SourceSection` | RectTransform | 获取途径区根（含分隔线），挂 VLG+CSF（VerticalFit=PreferredSize）；无途径时 `SetActive(false)` | |
| `m_SourceListRoot` | RectTransform | 来源列表容器（VLG+CSF），动态克隆 `m_SourceItemTpl`；与 `m_BasePropListRoot` 模式一致 | |
| `m_SourceItemTpl` | GameObject | 来源行模板（`m_SourceListRoot` 的子节点，隐藏，克隆源）；每行横排：菱形图标 + 来源名 + "前往"按钮 | |
| `m_SourceIconImg` | Image | 菱形图标（如◆ 小图标，sprite 在 prefab 中预设，位于模板行内） | |
| `m_SourceTxt` | Text | 来源文字（如"商城购买"），由 `GubaoHelper.ParseSourceJump` 解析 `GubaoClientCfg.tSourceConfig` 的中文名填入 | |
| `m_SourceGoBtn` | Button | "前往"跳转按钮（位于模板行右侧），`szJump != "0"` 时显示；点击执行 `loadstring+pcall` 跳转 | |
| `m_SourceGoTxt` | Text | 按钮文字 "前往"，金色 #FFD700，位于按钮子节点 | |

> **获取途径区克隆模式**：`m_SourceSection` 不再只显示单行纯文本，改为 `m_SourceListRoot`（VLG+CSF）容器下的模板克隆模式，与 `m_BasePropListRoot` 一致。Lua 通过 `GubaoHelper.ParseSourceJump(cfg.szSource, cfg.szJump)` 解析出 `{szName, szIcon, szJump}` 数组，逐行克隆 `m_SourceItemTpl`。来源中文名来自 `gGubaoClientCfg.tSourceConfig`。`szJump != "0"` 的行显示 "前往" 按钮（金色半透明背景），点击执行 `loadstring+pcall` 跳转；无跳转的行为纯文字显示。`m_SourceSection` 须整体挂 VLG+CSF 以实现自适应撑高。
>
> **橙色圆形标题复用说明**：`m_SpecialTitleImg` 和 `m_SuitTitleImg` 可使用同一 sprite（橙色圆点），prefab 内分别放置。圆形标题的排版为"圆点 + 文字"横向排列，圆点 Image 固定 20×20（或掩码适配），Text 紧贴右侧垂直居中。
>
> **特殊属性区内容组装**：代码按 `szEffectType` 区分 type=2（特权描述）和 type=3（成就描述+进度）。`m_SpecialDescTxt` 展示全部 `szDesc` 换行拼接，`m_SpecialProgressTxt` 展示全部 type=3 的 `cur/max` 进度；无任何特殊属性时整区隐藏。
>
> **套装状态切换**：Lua 根据 `IGame.GubaoClient:GetSuitsOfGubao(wID)` 判断：无套装 → `m_SuitSection.SetActive(false)`；有套装且 `curLevel > 0` → `m_SuitTitleTxt` 绿色、`m_SuitStatusTxt` 显示当前星级属性；`curLevel = 0` → `m_SuitTitleTxt` 红色并追加"（未激活）"、`m_SuitStatusTxt` 显示 1 星套装预览属性。
>
> **遮罩搭建要点**：`m_CloseMask` 放在弹窗根节点下、层级排在主体面板之前（最先渲染、最先接 raycast），Button 组件绑定关闭回调。命名采用 `m_CloseMask` 表明"点击可关"，与 `GubaoSuitDetail_Window` 一致。

---

## §6 GubaoBag_Window.prefab

古宝背包：纯展示列表（**无材料栏**、**无分解**）。

| 代码索引 | 类型 | 用途 |
|---|---|---|
| `m_MaskImg` | Image | 全屏半透明遮罩（铺满父级、压在弹窗主体之下、阻断点击穿透；不绑点击事件，仅 `m_CloseBtn` 可关） |
| `m_CloseBtn` | Button | 关闭 |
| `m_BagListRoot` | RectTransform | 列表根（含 ScrollRect）。`Content=m_BagItemContent`，`Viewport=m_BagListViewport` |
| `m_BagListViewport` | RectTransform | Viewport（含 `Mask` + `Image` 组件），`m_BagItemContent` 的父节点 |
| `m_BagItemTemplate` | GameObject | `HuoDongRewardItem` 模板（不显示） |
| `m_BagItemContent` | RectTransform | 内容容器（GridLayout：5 列，121×121，MiddleCenter） |

> 三层 ScrollRect 结构：`BagListRoot(ScrollRect)` → `BagListViewport(Mask+Image)` → `BagItemContent(GridLayout)`，与 GubaoDetail_Window 的 `LeftListRoot` → `LeftListViewport` → `DetailListItemContent` 模式一致。
> 旧版 prefab 残留了 `m_MaterialBar` 空 GameObject，未被代码引用，可在后续整理时删除。
> 遮罩搭建要点：`m_MaskImg` 放在弹窗根节点下、层级排在主体面板之前（最先渲染、最先接 raycast），`Image` 的 `raycastTarget=true` 即可阻断穿透；不绑点击事件，否则会被误以为可点关。
> 命名约定（本仓库通用）：`m_MaskImg`（Image，纯压暗+阻断，**不可**点关）/ `m_CloseMask`、`m_MaskBtn`、`m_CloseMaskBtn`（Button，可点关）。本弹窗按"仅 m_CloseBtn 可关"需求选用前者。

---

## §7 GubaoSuitItem_Cell.prefab（套装列表项 Widget）

套装列表项卡片：左侧套装信息 + 右侧详情面板。

| 代码索引 | 类型 | 用途 |
|---|---|---|
| **左侧区域** | | |
| `m_SuitNameTxt` | Text | 套装名 + " X/Y" 档数（合并显示） |
| `m_MemberGridRoot` | RectTransform | 成员格子容器（HorizontalLayout，最多 5 个） |
| `m_MemberCellTemplate` | GameObject | `GubaoSuitMemberWidget` 模板（不显示） |
| `m_DetailBtn` | Button | 放大镜按钮（打开 `GubaoSuitDetailWindow`） |
| **右侧详情面板（m_DetailPanel 下）** | | |
| `m_DetailPanel` | RectTransform | 详情面板根容器 |
| `m_StatusTxt` | Text | 当前状态："全X星套装效果"（绿）/ "未激活"（红，curLevel=0） |
| `m_NextLevelHintTxt` | Text | 进阶提示："下一级要求：全X星"（黄）/ "已满级" / "满级预览" |
| `m_AttrTxt` | Text | 属性多行："生命+xxxx\n攻击+xxxxx"（取当前激活档的 szProp1~3） |
| `m_EffectTxt` | Text | 效果描述文字（szDesc，套装特殊技能描述） |

---

## §8 GubaoPropItem.prefab（属性行 Widget）

| 代码索引 | 类型 | 用途 |
|---|---|---|
| `m_CurDescTxt` | Text | 当前属性（属性名+值整合富文本，如 `"<color=#FF9900>攻击</color> +100"`；通过 `GubaoHelper.FormatPropDesc` 渲染） |
| `m_ArrowImg` | Image | 绿色向上箭头（有增量时显示） |
| `m_DeltaValueTxt` | Text | 增量数值（绿字，如 "+10"） |

---

## §9 GubaoItem_Cell.prefab（主列表古宝格子）

| 代码索引 | 类型 | 用途 |
|---|---|---|
| `m_IconImg` | Image | 古宝图标（未激活置灰） |
| `m_QualityFrame` | Image | 品质边框（按品质换 sprite） |
| `m_NameTxt` | Text | 名字（品质色） |
| `m_EnchantLvTxt` | Text | 注灵等级 "Lv N"（仅已激活显示） |
| `m_StarWidget` | GameObject | 星级控件容器（已激活时挂 `GubaoStarWidget`） |
| `m_FragmentIconImg` | Image | 碎片图标（进度条左侧，固定 sprite 在 prefab 里设好；未激活显示） |
| `m_FragmentBarBg` | Image | 碎片进度条底图（未激活显示，渲染层级最低） |
| `m_FragmentBarFill` | Image | 碎片进度条填充（未激活显示，type=Filled, fillMethod=Horizontal, fillOrigin=Left；Lua 按 own/need 设 fillAmount） |
| `m_FragmentTxt` | Text | 碎片进度 "have/need"（叠在进度条中央，渲染层级最高；未激活显示） |
| `m_SuitTagImg` | Image | 套装标签（属于套装时显示） |
| `m_TagParent` | RectTransform | 类型标签父节点（被动/特权/成就 小图标容器，按 GubaoBase.csv `szLabel` 动态克隆） |
| `m_TagItemTemplate` | Image | Tag 子项模板（隐藏，作为克隆源；Lua 按 cfg.szLabel 个数克隆复用，图标走 `GubaoHelper.GetEffectTagIcon`） |
| `m_OperateTipTxt` | Text | 操作提示（可激活/可升星/可注灵，无则隐藏） |
| `m_RedDot` | GameObject | 红点 |
| `m_SelectedBg` | Image | 选中态背景 |
| `m_ClickBtn` | Button | 点击按钮（叠在格子上方） |

---

## §10 GubaoSuitMember_Cell.prefab（套装成员格子）

| 代码索引 | 类型 | 用途 |
|---|---|---|
| `m_QualityFrame` | Image | 品质边框（按品质换 sprite） |
| `m_IconImg` | Image | 古宝图标（未激活置灰） |
| `m_StarSmallWidget` | GameObject | 小星级控件容器（挂 `GubaoStarWidget`） |
| `m_ClickBtn` | Button | 点击弹 `GubaoTipsWindow` |

---

## §11 GubaoStarWidget.prefab（星级控件）

| 代码索引 | 类型 | 用途 |
|---|---|---|
| `m_Star_1` ~ `m_Star_5` | Image | 5 颗星，固定布局 |

> 颜色档由 `GubaoHelper.GetStarColorIdx` 选 sprite，不需要额外档位控件。

---

## §12 GubaoDetailListItem_Cell.prefab（养成弹窗左侧列表项）

| 代码索引 | 类型 | 用途 |
|---|---|---|
| `m_IconImg` | Image | 古宝图标（未激活置灰） |
| `m_QualityFrame` | Image | 品质边框（按品质换 sprite） |
| `m_StarWidget` | GameObject | 星级控件容器（已激活时显示，挂 `GubaoStarWidget`） |
| `m_EnchantLvTxt` | Text | 注灵等级 "N级"（仅已激活显示） |
| `m_OperateTipTxt` | Text | 操作提示（"可激活"/"可升星"/"可注灵"，无操作时隐藏） |
| `m_RedDot` | GameObject | 红点 |
| `m_SelectedBg` | Image | 选中态背景 |
| `m_ClickBtn` | Button | 整格子点击按钮 |

---

## 节点缺失补绘指南

如果某节点在 prefab 中找不到，**Lua 中已用 `if self.Controls.m_XXX then ... end` 做过空判断**，运行时不会崩溃，但对应的功能会静默失效（按钮无响应、文本不刷新等）。所以搭界面时按本文档逐项核对即可，"代码索引"列就是必备清单。

补节点的标准流程：
1. 在 prefab 对应位置创建 GameObject，命名与表中"代码索引"列一致（带 `m_` 前缀最保险）。
2. 挂上对应的 UI 组件（Button / Text / Image / Toggle / Dropdown / RectTransform）。
3. 在节点上挂 `UIControlBinder`（项目里所有可绑定到 Controls 的节点都需要这个组件，无该组件则 C# 端不会扫到）。
4. 保存 prefab，运行时 `self.Controls.m_XXX` 即可拿到。
