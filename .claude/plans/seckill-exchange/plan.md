# 秒杀兑换 - 独立 UI 层方案

> **版本**：v2.0
> **日期**：2026.05.25
> **之前方案**：复用 CommonExchangeWidget + ChipLimitListWidget（存在耦合问题）

---

## 1. Context

CommonExchangeWidget 及其依赖链（ChipLimitListWidget、ChipConfirmWidget）与 `UIManager.ChipExchangeWindow` 高度耦合，不适合直接复用到 DiscountGiftWindow 内的秒杀兑换页签。用户要求独立出专门用于兑换商店的 UI 层 Lua 脚本。

## 2. Prefab 结构（已存在，无需改动）

`DiscountGiftWindow.prefab` 内已有 `m_SeckillExchangePanel/BG`，其 WindowBehaviour 注册了三个控件：
- `m_ChipListWidget` — 商品列表区域（ChipItemBg）
- `m_ChipCurExpenseWidget` — 消耗/购买操作区
- `m_ChipCurGoodsInfoWidget` — 商品详情展示区

此结构与 `CommonExchangeWidget.prefab` 完全一致，可直接 attach。

## 3. 方案

### 3.1 新建文件

| 文件 | 职责 |
|------|------|
| `SeckillExchange/SeckillExchangeWidget.lua` | 顶层 UIControl，管理列表+详情+消耗三个子模块，NPC 固定为 6 |
| `SeckillExchange/SeckillExchangeItemCell.lua` | 商品格子（已创建，需移动到子目录并微调） |

### 3.2 复用文件（不改动）

| 文件 | 原因 |
|------|------|
| `ChipGoodsInfo.lua` | 纯展示控件，无 UIManager 依赖，通过 `m_ChipExchangeWidget` 回调 |
| `ChipExpenseInfo.lua` | 购买面板，已支持 type 23（秒杀徽章），通过 `m_ChipExchangeWidget` 回调获取 NPC ID |
| `ChipItemGroupCell.lua` | 列表行容器，只做子节点回收，无任何 IGame/UIManager 依赖 |

### 3.3 不复用文件

| 文件 | 原因 |
|------|------|
| `CommonExchangeWidget.lua` | 多 NPC/多切页复杂度、事件耦合、prefab 路径硬编码 |
| `ChipLimitListWidget.lua` | `UpdateData()` 直接调用 `UIManager.ChipExchangeWindow`，多 NPC 筛选逻辑 |
| `ChipConfirmWidget.lua` | `OnConfirmClick()` 硬编码 `UIManager.ChipExchangeWindow` |

### 3.4 ChipExpenseInfo 兼容性

ChipExpenseInfo 通过 `self.m_ChipExchangeWidget` 回调以下方法：
- `GetCurExchangeNpcID()` → 返回 6
- `SetSecIndex(index)` → 记录当前选中索引
- `ChipExchengeGoodsInfo:UpdateExchangeGoodsInfo(index)` → 刷新商品详情

SeckillExchangeWidget 需实现这些接口，保持与 ChipExpenseInfo 的兼容。

---

## 4. 详细设计

### 4.1 SeckillExchangeWidget.lua

职责：
- Attach 到 m_SeckillExchangePanel/BG
- 创建 EnhancedListView + ChipItemGroupCell + SeckillExchangeItemCell 商品列表
- 创建 ChipGoodsInfo + ChipExpenseInfo 子控件
- 提供 m_ChipExchangeWidget 兼容接口（GetCurExchangeNpcID, SetSecIndex）
- 管理事件订阅/取消

关键方法：

```
Init()
  - 创建 ChipGoodsInfo、ChipExpenseInfo 子控件
  - 调用各自的 Init()

Attach(obj)
  - 获取 EnhancedListView 组件
  - Attach ChipGoodsInfo → m_ChipCurGoodsInfoWidget
  - Attach ChipExpenseInfo → m_ChipCurExpenseWidget
  - 设置列表回调

Refresh()
  - 调用 IGame.ChipExchangeClient:InitData(6) 刷新数据
  - 重设 EnhancedListView cell count
  - 刷新第一个商品的详情和消耗信息

SubControlExecute() / UnSubControlExecute()
  - 订阅/取消事件：
    - EVENT_CHIPEXCHANGE_LIST_UPDATE → 刷新列表
    - EVENT_SYNC_PERSON_RECORD_DATA → 刷新消耗信息（徽章数量）
    - REDDOT_UI_EVENT_CHIPEXCHANGE_REFRESH → 刷新红点

OnGetCellView(goCell)
  - 创建 ChipItemGroupCell 行容器
  - 每行创建 3 个 SeckillExchangeItemCell
  - 异步加载 SeckillExchangeItem.prefab

RefreshCellItems(listcell)
  - 遍历行内 cell，设置 item 数据和回调

OnItemCellSelected(itemCell, on)
  - 选中回调：刷新 ChipGoodsInfo + ChipExpenseInfo + SetSecIndex

GetCurExchangeNpcID() → 返回 6
SetSecIndex(index) → 记录当前选中
```

数据流：
```
IGame.ChipExchangeClient:InitData(6)
  → UpdateFilterInfoList(NPC=6, BigType=1, subType=1)
  → m_FilterInfoList 填充 NPC6 的商品
  → EnhancedListView 渲染 SeckillExchangeItemCell
  → 用户点击 cell → ChipGoodsInfo 显示详情 + ChipExpenseInfo 显示价格
  → 用户调节数量点购买 → ChipExpenseInfo:OnTradeBtnClick()
  → RequestChipExchange(exchID, prizeid, num, useUnBind, 6, 6)
```

### 4.2 SeckillExchangeItemCell.lua

基于 ChipItemCell.lua，windowName = "SeckillExchangeItemCell"。核心逻辑：
- `SetItemCellInfo(index)` — 从 ChipExchangeClient 取数据，显示图标/名称/价格/限购
- `SetIcon(IconPath, index)` — 设置装备/道具图标、品阶、星级
- `OnIconBtnClicked()` — 弹出道具 Tooltips
- `RefreshRedDot(childCanBuyFlag)` — 红点刷新
- Toggle 选中回调 → 通知父级 SeckillExchangeWidget

### 4.3 DiscountGiftWindow.lua 改动（精简）

删除之前的 `InitExchangeWidget`、`InitExchangeUI`、`ExitExchangeUI` 三函数，替换为：

```lua
function DiscountGiftWindow:InitExchangeWidget()
    if not self.m_ExchangeWidget then
        self.m_ExchangeWidget = require("GuiSystem.WindowList.ChipExchange.SeckillExchange.SeckillExchangeWidget"):new()
        self.m_ExchangeWidget:Init()
    end
end

function DiscountGiftWindow:InitExchangeUI()
    -- 隐藏秒杀相关 UI
    ...
    self.Controls.m_SeckillExchangePanel.gameObject:SetActive(true)
    self:InitExchangeWidget()
    self.m_ExchangeWidget:Attach(self.Controls.m_SeckillExchangePanel.transform:Find("BG").gameObject)
    self.m_ExchangeWidget:Refresh()
    self.m_ExchangeWidget:SubControlExecute()
end

function DiscountGiftWindow:ExitExchangeUI()
    if self.m_ExchangeWidget then
        self.m_ExchangeWidget:UnSubControlExecute()
    end
    self.Controls.m_SeckillExchangePanel.gameObject:SetActive(false)
end
```

不再需要：
- `m_ChipConfirmWidget`（ChipExpenseInfo 内有自己的购买按钮，不走 ChipConfirmWidget 确认弹窗流程）
- `m_ChipItemCellClass` / `m_ChipItemCellPath` 等参数透传
- CommonExchangeWidget 的 FetchWidget/ShowWidget 异步 prefab 加载流程

---

## 5. 需要回滚的临时改动

之前为了复用 CommonExchangeWidget 做的 hack 修改需要回滚：
- `CommonExchangeWidget.lua` 第 24 行 → 去掉 `m_ChipItemCellClass=self.m_ChipItemCellClass`
- `ChipLimitListWidget.lua` → 恢复原版（去掉 GetItemCellClass、DefaultChipItemCellClass、windowName 检查修改）
- 删除 `SeckillExchangeItemCell.lua`（移到 SeckillExchange/ 子目录后）

## 6. 实现顺序

1. 创建 `SeckillExchange/` 目录
2. 移动并调整 `SeckillExchangeItemCell.lua` 到子目录
3. 编写 `SeckillExchangeWidget.lua`
4. 修改 `DiscountGiftWindow.lua`（精简三函数）
5. 回滚 CommonExchangeWidget.lua 和 ChipLimitListWidget.lua 的临时改动

## 7. 验证方式

1. 打开 DiscountGiftWindow → 点击「兑换商店」页签 → 确认商品列表显示（3 列布局）
2. 点击商品 → 确认右侧详情面板更新、消耗面板显示徽章价格
3. 调节数量 → 确认消耗徽章数正确计算
4. 点击购买 → 确认服务器交互正常
5. 限购商品达到上限 → 确认「售罄」显示
6. 切换回秒杀页签 → 确认 UI 正常隐藏/显示
7. 数据更新事件触发 → 确认列表和消耗信息刷新