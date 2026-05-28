---
name: show-item-cell
description: 在 UI 中显示物品/装备图标格子时使用——列出 HuoDongRewardItem 和 CommonGoodCell 的正确用法、数据格式和选型决策，避免重复造轮子
---

# 物品格子显示规范

项目已有两套通用物品格子组件，**禁止自行拼接图标+品质边框+数量**，统一复用现有组件。

## 组件选型决策表

| 需求 | 推荐组件 | 说明 |
|------|---------|------|
| 奖励预览、活动奖励、配置表物品展示 | `HuoDongRewardItem` | **最常用**，轻量、支持标签/光效/数量格式化 |
| 背包格子（需拖拽/选中/双击/装备评分） | `CommonGoodCell` | 重量级，功能完整但复杂 |
| 其他模块的物品展示列表 | `HuoDongRewardItem` | 参考 JadeClothesShowItem 的用法 |

**大部分场景用 `HuoDongRewardItem` 即可。** `CommonGoodCell` 仅用于需要背包级交互的场景。

---

## HuoDongRewardItem 用法

### 引用与创建

```lua
local HuoDongRewardItemClass = require("GuiSystem.WindowList.HuoDong.HuoDongRewardItem")

-- 创建实例并绑定 GameObject
local luaItem = HuoDongRewardItemClass:new({})
luaItem:Attach(itemGameObject)
```

### 核心接口：SetItemCellInfo(tGoods, op)

```lua
luaItem:SetItemCellInfo(tGoods, op)
```

**tGoods 数据结构**（必填 ID，其余按需）：

| 字段 | 类型 | 说明 |
|------|------|------|
| `ID` | `number` | 物品ID（必填） |
| `Num` | `number` | 数量（<=1 不显示，>=10000 显示"X万"） |
| `Label` | `number` | 标签类型，见 `GOODSLABEL` 枚举（可选） |
| `ExText` | `string` | 额外文字描述（可选） |
| `TopMask` | `table` | 顶部遮罩 `{bShow=true, szImg="路径"}`（可选） |
| `KuanPath` | `string` | 自定义边框路径，覆盖默认品质边框（可选） |
| `bNeedGou` | `bool` | 显示勾选框（可选） |
| `bCanRecv` | `bool` | 显示可领取标识（可选） |
| `bRedDot` | `bool` | 显示红点（可选） |

**op 选项结构**（可选，传 nil 使用默认值）：

| 字段 | 类型 | 默认值 | 说明 |
|------|------|--------|------|
| `bShowExpNum` | `bool` | `true` | 经验物品是否显示经验数值 |
| `IsEquipment` | `bool` | `false` | 是否为装备（影响图标/边框加载逻辑） |
| `szOnSelectFun` | `string` | `nil` | 自定义点击回调（Lua 表达式字符串） |
| `bShowEffect` | `bool` | `false` | 显示品质光效 |
| `bShowRank` | `bool` | `false` | 显示档次 |
| `fScale` | `number` | `nil` | 特效缩放 |
| `szIconPath` | `string` | `nil` | 自定义图标路径（覆盖默认） |
| `IsBadgeLv` | `number` | `nil` | 徽章阶数 |
| `bAllNum` | `bool` | `false` | 数量为1时也显示 |
| `szNumColor` | `string` | `"FFFFFF"` | 数量文字颜色（十六进制） |

### 标签枚举 GOODSLABEL

```lua
GOODSLABEL.Personal      -- 1  个人
GOODSLABEL.Auction       -- 2  拍卖
GOODSLABEL.Pubg          -- 3  吃鸡
GOODSLABEL.SingleMonster -- 4  单只怪
GOODSLABEL.Owner         -- 5  归属
GOODSLABEL.Recv          -- 6  已领取
GOODSLABEL.ZhenXi        -- 7  珍稀
GOODSLABEL.GaiLv         -- 8  概率
GOODSLABEL.YourPirze     -- 9  你的奖励
GOODSLABEL.LimitPrize    -- 10 达到上限
GOODSLABEL.XieZhuPrize   -- 11 协助奖励
GOODSLABEL.JiPin         -- 12 极品
GOODSLABEL.NextSeason    -- 13 下赛季
```

### 其他常用方法

| 方法 | 说明 |
|------|------|
| `luaItem:Show()` | 显示格子 |
| `luaItem:Hide()` | 隐藏格子 |
| `luaItem:Destroy()` | 销毁 |
| `luaItem:SetLabelInfo(tGoods)` | 单独设置标签（SetItemCellInfo 内部已调用） |

---

## 典型使用场景

### 场景1：显示配置表中的奖励列表

```lua
local HuoDongRewardItemClass = require("GuiSystem.WindowList.HuoDong.HuoDongRewardItem")

-- 初始化（在 Attach 中创建，保存到 self.tItems）
function MyWindow:InitRewardItems()
    self.tItems = {}
    local nCount = self.Controls.m_ItemGrid.childCount
    for i = 1, nCount do
        local go = self.Controls.m_ItemGrid:GetChild(i - 1)
        local luaItem = HuoDongRewardItemClass:new({})
        luaItem:Attach(go.gameObject)
        self.tItems[i] = luaItem
    end
end

-- 设置数据
function MyWindow:SetRewards(tRewardList)
    for i, luaItem in ipairs(self.tItems) do
        local reward = tRewardList[i]
        if reward then
            luaItem:SetItemCellInfo({ID = reward.nItemID, Num = reward.nItemNum})
            luaItem:Show()
        else
            luaItem:Hide()
        end
    end
end
```

### 场景2：动态克隆格子（数量不定）

```lua
function MyWindow:SetRewards(tRewardList)
    local nNeed = #tRewardList
    local nHave = #self.tItems

    -- 不够则克隆
    if nHave < nNeed then
        for i = nHave + 1, nNeed do
            local go = rkt.GResources.InstantiateGameObject(self.Controls.m_TemplateCell)
            go.transform:SetParent(self.Controls.m_ItemGrid, false)
            local luaItem = HuoDongRewardItemClass:new({})
            luaItem:Attach(go.gameObject)
            self.tItems[i] = luaItem
        end
    end

    -- 多余则隐藏
    for i = nNeed + 1, nHave do
        self.tItems[i]:Hide()
    end

    -- 设置数据
    for i = 1, nNeed do
        local reward = tRewardList[i]
        self.tItems[i]:SetItemCellInfo({ID = reward.nItemID, Num = reward.nItemNum})
        self.tItems[i]:Show()
    end
end
```

### 场景3：显示装备

```lua
luaItem:SetItemCellInfo(
    {ID = nEquipID, Num = 1},
    {IsEquipment = true}
)
```

### 场景4：带标签和光效

```lua
luaItem:SetItemCellInfo(
    {ID = nItemID, Num = nItemNum, Label = GOODSLABEL.ZhenXi},
    {bShowEffect = true}
)
```

---

## Prefab 节点结构要求

HuoDongRewardItem 的 prefab 需包含以下 Controls 序列化节点（按需裁剪）：

| 节点名 | 类型 | 说明 |
|--------|------|------|
| `m_btn` | Button | 点击按钮（必须） |
| `m_Icon` | Image | 物品图标（必须） |
| `m_Kuan` | Image | 品质边框（必须） |
| `m_Count` | Text | 数量文本 |
| `m_LabelImg` | Image | 标签图片 |
| `m_ExText` | Text | 额外描述文本 |
| `m_TopMask` | RectTransform | 顶部遮罩节点 |
| `m_gouxuanImg` | Image | 勾选标识 |
| `m_CanRecvImg` | Image | 可领取标识 |
| `m_RedDotImg` | Image | 红点标识 |

## 注意事项

- **Attach 只做一次**：UIControl/UISubPanel `Attach(go)` 后，只要父 Window 未销毁就不需要重新 `new` + `Attach`。后续刷新数据只调 `SetItemCellInfo` / `SetData`。**禁止**在 RefreshView/SetData 中重复创建实例和 Attach
- **创建时机**：在父窗口/面板的 `Attach`（或 `OnAttach`）中一次性 `new` + `Attach`，保存到 `self.m_xxx` 成员变量
- **销毁用 `luaItem:Destroy()`**：UIControl:Destroy() 内部已包含 `rkt.GResources.DestroyGameObject` + `OnDestroy`，**禁止**手动调 `OnDestroy()` + `DestroyGameObject()`。遍历批量销毁时只需 `item:Destroy()` 再清空表
- **点击事件**：默认点击弹出 `GoodsTooltipsWindow`（物品）或 `TaskPrizeTips`（装备），无需额外绑定
- **自定义点击**：通过 `op.szOnSelectFun`（Lua 表达式字符串）或重写 `OnSelected` 方法
- **数量格式化**：组件内部自动处理万单位、经验计算等，调用方只传原始数量
