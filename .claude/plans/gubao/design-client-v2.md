# 古宝系统客户端设计文档 v2

> **配套文档**：[PrefabStructure.md](PrefabStructure.md) — 6 个 Window + 5 个 Widget 的 prefab 节点清单（搭界面照此表逐项补节点）。

## Context

服务端设计已在 [design-v2.md](design-v2.md) 固化：C++ 核心 + Lua 效果层、4 张 CSV 配置、独立背包 `PACK_TYPE_GUBAO=22`、3 条 S→C / 4 条 C→S 二进制协议、专属 Part 部件 `ENTITYPART_PERSON_GUBAO`、事件 ID 已在 `EventDef.lua` 登记（931226-931229）。

本文档重新设计客户端实现，完全匹配策划需求（[cehuadoc/G古宝v1.0.xlsx](../../../cehuadoc/G古宝v1.0.xlsx)）与服务端协议，并严格遵循客户端三层架构规范（Part 部件 / Client 业务 / UI 窗口）、模板技能（`new-ui-window` / `new-client-module` / `new-ui-control` / `part-protocol` 等）与记忆系统铁律。

### 已就绪的基础设施（无需新增）

| 项 | 位置 | 值 |
|---|---|---|
| 模块 ID | `Protocol/AllProtocol.lua:11361` | `MSG_MODULEID_GUBAO = 154` |
| S→C 协议 | `AllProtocol.lua:5562-5566` | `MSG_GUBAO_UPDATE_ZC / SUIT_ACTIVATE_ZC / ONEKEY_RESULT_ZC` |
| C→S 协议 | `AllProtocol.lua:14753-14756` | `MSG_GUBAO_ACTIVATE / STARUP / ENCHANT / ONEKEY_ACTIVATE` |
| 协议结构映射 | `ProtocolModuleActionMap.lua:1906-1910` | 3 条 S→C 映射到 Lua 结构体 |
| 事件 ID | `Common/EventDef.lua:2417-2420` | 4 条 EVENT_GUBAO_* |
| 实体部件 ID | `AllProtocol.lua` | `ENTITYPART_PERSON_GUBAO` |
| CSV 常量 | `Scheme/DSchemeNameDef.lua:601-604` | `GUBAO_BASE_CSV / STAR_CSV / ENCHANT_CSV / SUIT_CSV` |
| 背包类型 | `AllProtocol.lua` + `PacketPart.lua` | `PACK_TYPE_GUBAO = 22` |

### 需新增的基础设施

| 项 | 位置 | 备注 |
|---|---|---|
| 模块注册 | `Client/ModuleList.lua` | `IGame["GubaoClient"] = "Client/Gubao/GubaoClient"` |
| 部件挂接 | `Client/EntityClient/EntityClient.lua` | `BuildHero` 末尾创建 `GubaoPart` |
| 窗口配置 | `GuiSystem/GuiWindowList.lua` + `GuiAssetList.lua` | 6 个 UIWindow + 资源路径 |
| 客户端配置 | `Lua_Cehua/GubaoClientCfg.lua` | UI 常量、通用材料 ID 映射（已存在需扩展） |
| 红点接入 | `SysRedDotsMgr.lua` + `MainRightBottomWindow.lua` + `GameHelp.lua` | 主界面右下角入口红点 5 步接入 |

---

## 1. 模块目录结构

```
Bin/LWClient/LuaScript/Lua/
├── Client/
│   ├── Gubao/
│   │   ├── GubaoClient.lua          # 业务主模块：协议收发、红点、配置、getter
│   │   └── GubaoHelper.lua          # 纯函数工具：品质色、星级颜色档、排序比较
│   └── EntityClient/EntityPart/
│       └── GubaoPart.lua            # Part 部件：持有服务器同步数据
├── GuiSystem/WindowList/Gubao/
│   ├── GubaoMainWindow.lua          # 主列表窗口（左列表/中展示/右切页）
│   ├── GubaoDetailWindow.lua        # 养成弹窗（左列表 + 右升星/注灵切页）
│   ├── GubaoSuitPreviewWindow.lua   # 套装预览弹窗
│   ├── GubaoSuitDetailWindow.lua    # 套装详情浮窗（5档预览）
│   ├── GubaoBagWindow.lua           # 古宝背包弹窗（仅展示 PACK_TYPE_GUBAO）
│   ├── GubaoTipsWindow.lua          # 古宝道具 Tips 浮窗
│   ├── GubaoItemWidget.lua          # 列表项 UIControl（主列表）
│   ├── GubaoDetailItemWidget.lua    # 养成弹窗左侧列表项 UIControl（带"可升星"等标签）
│   ├── GubaoStarWidget.lua          # 星级控件 UIControl（5 星一行，颜色档位）
│   ├── GubaoPropItemWidget.lua      # 属性行 UIControl（箭头+差值+颜色）
│   ├── GubaoSuitItemWidget.lua      # 套装列表项 UIControl（预览窗使用）
│   └── GubaoSuitMemberWidget.lua    # 套装成员格子 UIControl（道具图标+星级）
└── Lua_Cehua/
    └── GubaoClientCfg.lua           # UI 常量、通用材料 ID 映射
```

---

## 2. 数据架构：三层分工

| 层 | 文件 | 职责 | 禁止做 |
|---|---|---|---|
| **Part** | `GubaoPart.lua` | 持有服务器同步数据（古宝 map、套装等级 map）、`ImportBuildContext` 解析二进制、`OnMsgUpdate` 单条更新、数据变更后 `FireEvent` | 配置查询、发包、红点、协议注册 |
| **Client** | `GubaoClient.lua` | CSV 配置缓存、协议 `RegHandler` + `Send`、红点缓存、对外 getter、路由到 Part 的写入方法 | 直读 Part 内部字段、发数据变化事件 |
| **UI** | `GubaoXxxWindow/Widget.lua` | 监听事件 → 读 Client getter → 渲染；点击调用 Client 的 `RequestXxx` | 直写 Part 或 Client 内部数据、自己 Send |

**关键铁律**（来自 `.claude/memory/feedback_*.md` 与 `client-lua-architecture.md`）：
- `#t` 禁用，统一 `table_count(t)`
- `end` 配对、复合条件按业务语义拆分
- nil 防空前确认 nil 的业务含义（"未激活"是合法状态，不得用 `data and X` 直接跳过）
- 超过 5 行改动调用 `code-review` skill

---

## 3. Part 部件：`GubaoPart.lua`

### 3.1 数据结构

```lua
GubaoPart = CObject:new
{
    m_pMaster          = nil,
    m_tGubaoMap        = {},  -- [wGubaoID] = {wGubaoID, byStarLevel, byEnchantLevel, wAchieveCount}
    m_tSuitActiveLevel = {},  -- [wSuitID] = bySuitLevel  (0 或 nil = 未激活)
}
```

### 3.2 生命周期

```lua
function GubaoPart:Create(pMaster)           -- EntityClient:BuildHero 中创建时调用
function GubaoPart:Release(master)           -- 释放时清空两个 map
function GubaoPart:GetPartID() return ENTITYPART_PERSON_GUBAO end
```

### 3.3 协议解析 `ImportBuildContext`

严格对应服务端 `SMsgBuildGubaoPart_ZC`：`BYTE byCount` + `CGubaoData tGubaoTable[0]`。遵循 `part-protocol` skill：优先 `ReadStruct("CGubaoData")`。

```lua
function GubaoPart:ImportBuildContext(reader, len)
    self.m_tGubaoMap = {}
    self.m_tSuitActiveLevel = {}
    local byCount = reader:ReadByte()
    for i = 1, byCount do
        local data = reader:ReadStruct("CGubaoData")
        if data and data.wGubaoID and data.wGubaoID > 0 then
            self.m_tGubaoMap[data.wGubaoID] = data
        end
    end
    rktEventEngine.FireEvent(EVENT_GUBAO_DATA_RESET, SOURCE_TYPE_SYSTEM, 0)
end
```

> **禁止**注入测试数据的 `if 1 then ... ImportTestData()` 分支。Editor 自测数据通过独立 GM 入口或配置开关（见 §10）提供，不得污染正式路径。

### 3.4 增量更新

```lua
-- 来自 Client OnMsgGubaoUpdate(msgBody) 的路由，msgBody.tGubaoData 已被协议中心反序列化为 table
function GubaoPart:OnMsgUpdate(tGubaoData)
    if not tGubaoData or not tGubaoData.wGubaoID or tGubaoData.wGubaoID <= 0 then return end
    self.m_tGubaoMap[tGubaoData.wGubaoID] = tGubaoData
    rktEventEngine.FireEvent(EVENT_GUBAO_SINGLE_UPDATE, SOURCE_TYPE_SYSTEM, tGubaoData.wGubaoID)
end

function GubaoPart:OnMsgSuitActivate(wSuitID, bySuitLevel)
    self.m_tSuitActiveLevel[wSuitID] = bySuitLevel
    rktEventEngine.FireEvent(EVENT_GUBAO_SUIT_UPDATE, SOURCE_TYPE_SYSTEM, wSuitID)
end

function GubaoPart:OnMsgOneKeyResult(byActivatedCount)
    rktEventEngine.FireEvent(EVENT_GUBAO_ONEKEY_DONE, SOURCE_TYPE_SYSTEM, byActivatedCount)
end
```

### 3.5 查询接口

```lua
GetGubaoData(wID) / GetStarLevel(wID) / GetEnchantLevel(wID) / GetAchieveCount(wID)
IsActivated(wID)                         -- wID ∈ m_tGubaoMap 且 byStarLevel > 0
GetAllGubaoMap()                         -- 只读返回引用
GetSuitActiveLevel(wSuitID)              -- 0 或 nil 都返回 0
GetAllSuitActiveLevel()
```

---

## 4. Client 业务模块：`GubaoClient.lua`

### 4.1 模块骨架（`new-client-module` skill 模板）

```lua
GubaoClient = {}

function GubaoClient:Initalize()
    self:_LoadConfigs()       -- 加载 4 张 CSV 到 m_tBaseCfg/m_tStarCfg/m_tEnchantCfg/m_tSuitCfg
    self:_BuildIndexes()      -- 建立反查索引（成员→套装、4 类切页列表等）
    self:Subscribe()
end

function GubaoClient:Destroy()             self:UnSubscribe() end
function GubaoClient:ExitCleanData()       self.m_bHasRedDot = nil end
function GubaoClient:SwitchAreaCleanData() self.m_bHasRedDot = nil end

function GubaoClient:CreatePart()
    return require("Client.EntityClient.EntityPart.GubaoPart"):new()
end

function GubaoClient:GetPart()
    local pHero = GetHero and GetHero()
    if not pHero then return nil end
    return pHero:GetEntityPart(ENTITYPART_PERSON_GUBAO)
end
```

### 4.2 配置加载与反查索引

| 索引 | 来源 | 用途 |
|---|---|---|
| `m_tBaseCfg[wGubaoID]` | `GUBAO_BASE_CSV` | 基础信息 |
| `m_tStarCfg[wGubaoID][nStarLevel]` | `GUBAO_STAR_CSV` | 升星当级消耗+属性+效果 |
| `m_tEnchantCfg[wGubaoID][nEnchantLevel]` | `GUBAO_ENCHANT_CSV` | 注灵当级消耗+属性+效果 |
| `m_tSuitCfg[wSuitID][nSuitLevel]` | `GUBAO_SUIT_CSV` | 套装各档属性+成员ID |
| `m_tGubao2Suits[wGubaoID] = {suitID,...}` | 扫描 m_tSuitCfg | 一个古宝可能在多个套装中 |
| `m_tTypeGubaoList[nType] = {wGubaoID,...}` | 扫描 m_tBaseCfg，按 `nSortOrder` 排序 | 主列表按 4 类分切页 |
| `m_tSortedGubaoIDs` | 扫描 m_tBaseCfg，按 `nSortOrder` 排序 | 养成弹窗左列表遍历 |

**CSV 字段读取严格走 `csv-fields` skill**：用 `IGame.rktScheme:GetSchemeTable(GUBAO_BASE_CSV)` 拿全表，遍历取行；`PropValue1` 等 list 字段解析为 `{propID, value}` 或 `{propID, value, propType}`（3 元素时第三位为全局百分比标记）。

### 4.3 协议注册

```lua
function GubaoClient:Subscribe()
    IGame.Network:RegHandler(MSG_MODULEID_GUBAO, MSG_GUBAO_UPDATE_ZC,
        handler(self, self.OnMsgGubaoUpdate), _NGT("OnMsgGubaoUpdate"))
    IGame.Network:RegHandler(MSG_MODULEID_GUBAO, MSG_GUBAO_SUIT_ACTIVATE_ZC,
        handler(self, self.OnMsgGubaoSuitActivate), _NGT("OnMsgGubaoSuitActivate"))
    IGame.Network:RegHandler(MSG_MODULEID_GUBAO, MSG_GUBAO_ONEKEY_RESULT_ZC,
        handler(self, self.OnMsgGubaoOneKeyResult), _NGT("OnMsgGubaoOneKeyResult"))

    -- 古宝数据变化 → 刷新红点缓存
    rktEventEngine.SubscribeExecute(EVENT_GUBAO_DATA_RESET,    SOURCE_TYPE_SYSTEM, 0, self.RefreshRedDotCache, self)
    rktEventEngine.SubscribeExecute(EVENT_GUBAO_SINGLE_UPDATE, SOURCE_TYPE_SYSTEM, 0, self.RefreshRedDotCache, self)
    -- 背包物品变化 → 红点（消耗材料判定依赖碎片/通用材料数量）
    rktEventEngine.SubscribeExecute(EVENT_SKEP_ADD_GOODS,      SOURCE_TYPE_SKEP,   0, self.OnGoodsChanged, self)
    rktEventEngine.SubscribeExecute(EVENT_SKEP_REMOVE_GOODS,   SOURCE_TYPE_SKEP,   0, self.OnGoodsChanged, self)
end

function GubaoClient:UnSubscribe()
    -- 三条 Network:UnRegHandler + 4 条 UnSubscribeExecute，参数与 Subscribe 完全对称
end
```

### 4.4 协议回调

> 三条 S→C 均已注册到 `ProtocolModuleActionMapList[MSG_MODULEID_GUBAO]`，由协议中心反序列化为 Lua table 传入 handler。

```lua
function GubaoClient:OnMsgGubaoUpdate(msgBody)
    -- msgBody 对应 SMsgGubaoUpdate_ZC，含 tGubaoData (CGubaoData)
    local part = self:GetPart()
    if part then part:OnMsgUpdate(msgBody.tGubaoData) end
    self:RefreshRedDotCache()
end

function GubaoClient:OnMsgGubaoSuitActivate(msgBody)
    -- 字段：wSuitID, bySuitLevel
    local part = self:GetPart()
    if part then part:OnMsgSuitActivate(msgBody.wSuitID, msgBody.bySuitLevel) end
end

function GubaoClient:OnMsgGubaoOneKeyResult(msgBody)
    -- 字段：byActivatedCount
    local part = self:GetPart()
    if part then part:OnMsgOneKeyResult(msgBody.byActivatedCount) end
    IGame.ChatClient:addSystemTips(TipType_Operate, InfoPos_ActorUnder,
        SPrintf(_GT("成功激活%1个古宝"), msgBody.byActivatedCount, "%d"))
end
```

### 4.5 C→S 发包（Request 前缀，使用 `MSG_ENDPOINT_ZONE`）

> 古宝逻辑跑在 ZoneServer，所以 endpoint 是 `MSG_ENDPOINT_ZONE` 而非 `MSG_ENDPOINT_GAME`。

```lua
function GubaoClient:RequestActivate(wGubaoID)
    IGame.Network:Send({wGubaoID = wGubaoID},
        MSG_MODULEID_GUBAO, MSG_GUBAO_ACTIVATE, MSG_ENDPOINT_ZONE)
end

function GubaoClient:RequestStarUp(wGubaoID)
    IGame.Network:Send({wGubaoID = wGubaoID},
        MSG_MODULEID_GUBAO, MSG_GUBAO_STARUP, MSG_ENDPOINT_ZONE)
end

function GubaoClient:RequestEnchant(wGubaoID)
    IGame.Network:Send({wGubaoID = wGubaoID},
        MSG_MODULEID_GUBAO, MSG_GUBAO_ENCHANT, MSG_ENDPOINT_ZONE)
end

function GubaoClient:RequestOneKeyActivate()
    IGame.Network:Send({}, MSG_MODULEID_GUBAO, MSG_GUBAO_ONEKEY_ACTIVATE, MSG_ENDPOINT_ZONE)
end
```

### 4.6 状态判定对外接口

```lua
CanActivate(wGubaoID)   -- 未激活 + 碎片 >= 1星消耗 + 角色等级 >= 105
CanStarUp(wGubaoID)     -- 已激活 + 未满级 + 当前升星材料充足（1-5星消耗本碎片，6+ 消耗通用材料）
CanEnchant(wGubaoID)    -- 已激活 + 注灵未满级 + 星级达要求 + 注灵材料充足
IsActivated(wGubaoID)   -- 转发 Part:IsActivated
GetStarUpCost(wGubaoID)    -> {nGoodsID, nNeedNum, nOwnNum}
GetEnchantCost(wGubaoID)   -> {nGoodsID, nNeedNum, nOwnNum}
GetCurrentProps(wGubaoID)  -> {tProp1~6}  -- 升星累积 + 注灵累积
GetSuitsOfGubao(wGubaoID)  -> {suitID, ...}
GetSuitActiveInfo(wSuitID) -> {nCurLevel, nMaxLevel, bActivated, tMembers}
GetGubaoListByType(nType, nFilter) -> {wGubaoID,...}  -- 按切页 + 筛选条件返回
```

**材料拥有量**用 `GameHelp.GetHeroPacketGoodsNum(nGoodsID, PACK_TYPE_GUBAO)` 查询；古宝碎片与通用材料都在 `PACK_TYPE_GUBAO` 背包中。

### 4.7 红点系统（走 `reddot` skill 5 步）

**Client 侧缓存**：

```lua
function GubaoClient:RefreshRedDotCache()
    local bHasOperate = false
    for wGubaoID, _ in pairs(self.m_tBaseCfg) do
        if self:CanActivate(wGubaoID) or self:CanStarUp(wGubaoID) or self:CanEnchant(wGubaoID) then
            bHasOperate = true
            break
        end
    end
    self.m_bHasRedDot = bHasOperate
    SysRedDotsMgr.UpdateSysRedDot("MainRightBottom", _GT("古宝"), bHasOperate)
end

function GubaoClient:HasRedDot() return self.m_bHasRedDot or false end

function GubaoClient:HasGubaoRedDot(wGubaoID)
    return self:CanActivate(wGubaoID) or self:CanStarUp(wGubaoID) or self:CanEnchant(wGubaoID)
end

function GubaoClient:HasTypeRedDot(nType)
    local tList = self.m_tTypeGubaoList[nType]
    if not tList then return false end
    for _, wID in ipairs(tList) do
        if self:HasGubaoRedDot(wID) then return true end
    end
    return false
end
```

**5 步接入**见 §7.3。

### 4.8 背包物品变化回调

```lua
function GubaoClient:OnGoodsChanged(eventID, srcType, srcID, tEventData)
    -- tEventData 含变化的 goodsID；我们只关心古宝相关物品（碎片/通用材料/注灵材料）
    -- 命中判断：物品 ID 是否是某星/注灵配置的 nCostGoodsID 或分解产出
    -- 命中后刷新红点缓存
    self:RefreshRedDotCache()
end
```

> 如需进一步精确化（避免每次变化都遍历整表），可走 `reddot` skill §物品变化监听的 `GoodsChangeConfig` 路径，注册古宝相关物品的回调。

---

## 5. 配置文件

### 5.1 `Lua_Cehua/GubaoClientCfg.lua`（已存在，需扩展）

```lua
gGubaoClientCfg = {
    -- 角色等级开放
    nLimitLevel = 105,

    -- 通用升星材料：nType (1普/2精/3史/4传) → 顶部材料栏显示的 goodsID
    -- 注意：服务端 6 星+ 消耗由 GubaoStar.csv 的 nCostGoodsID 指定，此表仅用于客户端顶部材料栏展示
    tCommonMaterialIDs = {
        [1] = 16001, [2] = 16002, [3] = 16003, [4] = 16004,
    },

    -- 注灵统一材料 ID（顶部材料栏第 5 个）
    nEnchantMaterialID = 17001,

    -- 星级颜色档（每 5 星 1 档，6 档色，策划 L69-70）
    tStarColorByLevel = {
        [1] = "00FF00",   -- 1-5 星 绿
        [2] = "00CCFF",   -- 6-10 蓝
        [3] = "CC66FF",   -- 11-15 紫
        [4] = "FF3333",   -- 16-20 红
        [5] = "FF9900",   -- 21-25 橙
        [6] = "FF66CC",   -- 26-30 粉
    },
    nStarsPerRow = 5,       -- 每行显示 5 颗星

    -- 品质色（用于古宝名/标签）
    tQualityColor = {
        [1] = "FFFFFF",   -- 普通
        [2] = "00CC00",   -- 精品
        [3] = "9933FF",   -- 史诗
        [4] = "FF9900",   -- 传奇
    },

    -- 筛选选项（主列表底部，策划 L95-97）
    tFilterOptions = { "ALL", "UNACTIVATED", "STARUP_AVAILABLE", "ACTIVATE_AVAILABLE" },

    -- 规则说明文档 ID
    nRuleID = 0,  -- TODO: 策划配规则后填入

    -- 被动/特权标签小图标（策划 L76，UI 出图后填充）
    tEffectTagIcon = {
        [1] = "",   -- 属性/被动
        [2] = "",   -- 特权
        [3] = "",   -- 成就
    },
}
```

### 5.2 CSV 表读取

4 张 CSV 由服务端策划维护，客户端只读。字段名按 [design-v2.md §7](design-v2.md) 定义：

- **GubaoBase.csv**: `nGubaoID, szName, nType, nSortOrder, szResPath, szUISize, szTipSize, szLabel(list;int), nShow, szSource, szJump, nDecomposeGoodsID, nDecomposeGoodsNum`
- **GubaoStar.csv**: `nGubaoID, nStarLevel, nCostGoodsID, nCostGoodsNum, nPower, PropValue1~6(list;int), nEffectType, nTaskType, nMaxCount, EffectPropValue(list;int), szDesc`
- **GubaoEnchant.csv**: `nGubaoID, nEnchantLevel, nCostGoodsID, nCostGoodsNum, nRequiredStarLevel, nPower, PropValue1~6, nEffectType, nTaskType, nMaxCount, EffectPropValue, szDesc`
- **GubaoSuit.csv**: `nSuitID, szName, nSortOrder, nSuitLevel, MemberIDs(list;int), nRequiredStarLevel, nEffectID, nPower, PropValue1~3, szDesc`

> CSV 中的 `szName/szDesc` 已在转表工具中完成本地化，Lua 内**禁止再包 `_GT()`**（铁律，见 `csv-fields` skill §CSV string 字段的本地化）。

### 5.3 CSV 注册

`DSchemeNameDef.lua:601-604` 已注册 4 个常量；客户端如本地测试需读 CSV，需确保 `../editordata/LoginCsvFileList.txt` 已由策划同步追加 4 个文件名。

---

## 6. UI 层设计

所有窗口走 `new-ui-window` / `new-ui-subpanel` / `new-ui-control` skill 模板；列表项独立 UIControl 脚本；事件订阅统一在 `SubscribeWinExecute`/`UnSubscribeWinExecute`（Window）或 `SubControlExecute`/`UnSubControlExecute`（Control）中成对注册。

### 6.1 窗口清单

| 窗口 | 基类 | 层级 | 触发 | 数据源 |
|---|---|---|---|---|
| `GubaoMainWindow` | UIWindow | WindowLayer | 主界面右下角入口点击 | Part + CSV |
| `GubaoDetailWindow` | UIWindow | WindowLayer | 主窗口点击古宝格子 | Part + CSV |
| `GubaoSuitPreviewWindow` | UIWindow | WindowLayer | 主窗口左下角"套装"按钮 | Part + CSV |
| `GubaoSuitDetailWindow` | UIWindow | SpecialTopLayer | 套装预览/主窗口"查看"按钮 | CSV |
| `GubaoBagWindow` | UIWindow | WindowLayer | 主窗口左下角"背包"按钮 | PacketPart + CSV + 本地配置 |
| `GubaoTipsWindow` | UIWindow | SpecialTopLayer | 套装成员格子点击 / 古宝图标点击 | CSV |

**注册入口**：`GuiSystem/GuiWindowList.lua` + `GuiSystem/GuiAssetList.lua` 末尾各追加 6 条。

### 6.2 列表项 UIControl

| Widget | 用途 | 核心字段 |
|---|---|---|
| `GubaoItemWidget` | 主窗口中间古宝格子 | 图标（未激活置灰）+ 品质边框 + 名字 + 注灵等级 + 碎片进度（未激活）/ 星级控件（已激活）+ 套装标签 + 被动/特权小图标 + 操作提示 + 红点 |
| `GubaoDetailItemWidget` | 养成弹窗左侧列表项 | 图标（未激活置灰）+ 品质边框 + 星级（已激活）+ 注灵等级"N级"（已激活）+ 状态提示（可激活/可升星/可注灵/无）+ 红点 + 选中态 |
| `GubaoStarWidget` | 星级展示 | 5 颗/行，颜色按 5 级分档；空槽为灰 |
| `GubaoPropItemWidget` | 属性行 | 属性名 + 当前值 + "→" + 目标值（绿字）+ 差值括号 |
| `GubaoSuitItemWidget` | 套装预览列表项 | 套装名 + 已激活/总档数 + 成员格子行（最多 5 个 + 放大镜按钮） |
| `GubaoSuitMemberWidget` | 套装成员格子 | 道具图标（用 `HuoDongRewardItem`）+ 星级控件 + 点击弹 Tips |

### 6.3 主窗口 `GubaoMainWindow`

**布局**：顶部材料栏（5 个材料：4 档通用升星 + 1 注灵）、左侧 4 类切页（普通/精品/史诗/传奇）、中间古宝列表（每行 4 个、每类显示 2.5 行可上下滑动）、底部工具栏（"套装"按钮 + "背包"按钮 + 筛选下拉 + "一键激活"按钮）、右上"规则"按钮。

**关键流程**：

1. **Show 入口默认选中逻辑**（策划 L47-51）：
   - 遍历 4 类，第一个有操作项的切页置为默认
   - 4 类都无操作项 → 默认选中"普通"
2. **Toggle 切页**：用 `ui-controls-spec` 规定的 `Toggle + ToggleGroup`，每个切页对应一个 `nType`
3. **中间列表渲染**：取 `GubaoClient:GetGubaoListByType(nType, nFilter)` 后克隆 `m_GubaoItem` 模板到 `m_GubaoGrid`；重用池保存 `self.m_tItems`，只调 `SetData`，**禁止**每次 `new` + `Attach`
4. **筛选下拉**：4 个选项（全部/未激活/可升星/可激活），状态缓存在 `self.m_nCurFilter`，切换时重新渲染当前切页列表
5. **一键激活**：`ConfirmPopWindow` 二次确认后调 `GubaoClient:RequestOneKeyActivate()`；响应走 `OnMsgGubaoOneKeyResult` 飘字提示

**事件订阅**（`SubscribeWinExecute`）：
```
EVENT_GUBAO_DATA_RESET    → 全量刷新（含顶部材料数）
EVENT_GUBAO_SINGLE_UPDATE → 刷新对应古宝格子 + 类型切页红点 + 底部按钮状态
EVENT_GUBAO_SUIT_UPDATE   → 无需刷新（主窗口不显示套装状态）
EVENT_SKEP_ADD_GOODS      → 顶部材料栏刷新
EVENT_SKEP_REMOVE_GOODS   → 顶部材料栏刷新
```

**Controls 清单**（按 `ui-controls-spec`）：
```
m_CloseBtn, m_RuleBtn                              -- 关闭、规则
m_TypeTog1~4, m_TypeTogParent(ToggleGroup父节点)   -- 4 类切页
m_TypeRedDot1~4                                    -- 类型红点
m_MaterialGrid, m_MaterialCell                     -- 顶部材料栏（5 个槽位克隆）
m_GubaoGrid, m_GubaoItem                           -- 中间列表（克隆模板）
m_GubaoScroll                                      -- 滚动容器
m_FilterBtn, m_FilterTxt                           -- 筛选按钮
m_SuitEntryBtn, m_BagEntryBtn                      -- 套装/背包入口
m_OneKeyBtn, m_OneKeyRedDot                        -- 一键激活
```

### 6.4 养成弹窗 `GubaoDetailWindow`

**布局**：左列表（类似主窗口，但为单列大图 + 操作提示） + 右切页（升星 Tab / 注灵 Tab） + 右下角道具消耗 + 升星/激活按钮

**关键流程**：

1. **外部调用**：`UIManager:ShowWindow("GubaoDetailWindow")`，目标古宝 ID 用 `SetPendingData(wGubaoID)`，Attach 后消费
2. **左列表排序**（策划 L119）：`可激活 > 可升星 > 可注灵 > 无操作`，同类按 `nSortOrder` 升序
3. **切页选中策略**（策划 L206-211）：
   - 有操作项 → `升星 > 注灵` 顺序找第一个可操作项的切页
   - 未激活时默认选升星（策划 L208-210）；点击注灵切页飘字"古宝激活后可注灵"
   - 已满级：隐藏消耗栏与按钮，显示"已升至最高级"
4. **属性对比**（策划 L222 / L294）：
   - 升星 Tab：当前属性 = 升星累积 + 注灵累积；下一级属性差 = 下一级 Star 配置的 `PropValue`
   - 注灵 Tab：同上；成就类效果需实时算 `tEffectProp.value × min(wAchieveCount, nMaxCount)`，升级会改变 `nMaxCount`
   - 差值展示走 `prop-desc` skill 的 `GameHelp:GetPropDesc` + `GetPropNameAndNum`
5. **满级判定**：`byStarLevel >= 30` / `byEnchantLevel >= 30`
6. **按钮状态**：
   - 未激活星级 0→1：按钮文字"激活"
   - 已激活：按钮文字"升星"/"注灵"
   - 注灵星级不足（策划 L311）：隐藏按钮与消耗栏，显示"X星以上可注灵"红字

**两个 Tab 内的控件复用同一套 Controls**（星级控件、属性行、消耗行、升级按钮），切页时改数据源即可——避免 Prefab 重复。

### 6.5 套装预览 `GubaoSuitPreviewWindow`

**布局**：左上套装名 + 已激活/目标数、下方成员格子行（最多 5 个 + 放大镜），右侧属性与状态，底部筛选（全部/已激活/未激活）

**核心**：列表内每一行 `GubaoSuitItemWidget` + 放大镜按钮点击打开 `GubaoSuitDetailWindow`。

### 6.6 套装详情 `GubaoSuitDetailWindow`

**布局**：顶部套装图标区（成员道具图标 + 星级）固定；中部 5 档套装属性滚动列表，生效档显绿字，未生效档显灰色。

**逻辑**：遍历 `m_tSuitCfg[wSuitID][1..5]`，按当前 `bySuitLevel` 标记生效/未生效。

### 6.7 背包弹窗 `GubaoBagWindow`

**布局**：古宝背包道具列表 + 底部关闭按钮。

> 备注：旧版 prefab `GubaoBag_Window.prefab` 中保留了名为 `m_MaterialBar` 的空 GameObject 占位（无子节点、代码未引用），可在后续 prefab 整理时移除，不影响当前运行。

**逻辑**：仅展示 `PACK_TYPE_GUBAO` 背包内的所有道具，**不提供分解操作**。
- 通过 `PersonPacketSkepPart:GetGoodsUIDTable(PACK_TYPE_GUBAO)` 取道具列表
- 每项用 `HuoDongRewardItem` 渲染（图标 + 数量 + 品质边框）
- 点击道具弹出 `GoodsTooltipsWindow`
- 监听 `EVENT_SKEP_ADD_GOODS` / `EVENT_SKEP_REMOVE_GOODS`，事件中过滤出 `PACK_TYPE_GUBAO` 的物品后局部刷新

> **分解机制说明**：服务端采用"自动分解"——玩家某古宝升至 5 星后，再次获得该古宝的 1-5 星升星碎片自动分解为通用材料（详见 [design-v2.md §4.5](design-v2.md)）。客户端不提供任何分解界面、按钮、勾选框或开关，自动分解的飘字提示由服务端在自动分解完成时下发。

### 6.8 Tips 浮窗 `GubaoTipsWindow`

**布局**：顶部名字（品质色）+ 类型 + 使用等级 + 功能描述；中部基础属性（升星+注灵汇总）+ 特殊属性；套装区域（若有）；底部获取途径。

**逻辑**：根据传入 wGubaoID 渲染；获取途径文字来自 `m_tBaseCfg[wGubaoID].szSource`（CSV 中已本地化）。

### 6.9 EntityClient 挂接

`Lua/Client/EntityClient/EntityClient.lua` 的 `BuildHero` 末尾（`return pHero` 之前）新增：

```lua
-- 古宝部件
local pGubaoPart = IGame.GubaoClient:CreatePart()
if not self:CreatePart(pHero, pGubaoPart, nil) then
    uerror("通过默认数据构造Hero实体失败！-- 创建古宝部件")
    return nil
end
```

---

## 7. 集成点清单

### 7.1 模块注册（`Client/ModuleList.lua`）

```lua
IGame["GubaoClient"] = "Client/Gubao/GubaoClient"
```

### 7.2 窗口注册

**`GuiSystem/GuiWindowList.lua`** 末尾追加：
```lua
WindowList["GubaoMainWindow"]        = { script = "GuiSystem/WindowList/Gubao/GubaoMainWindow",        layer = "WindowLayer" }
WindowList["GubaoDetailWindow"]      = { script = "GuiSystem/WindowList/Gubao/GubaoDetailWindow",      layer = "WindowLayer" }
WindowList["GubaoSuitPreviewWindow"] = { script = "GuiSystem/WindowList/Gubao/GubaoSuitPreviewWindow", layer = "WindowLayer" }
WindowList["GubaoSuitDetailWindow"]  = { script = "GuiSystem/WindowList/Gubao/GubaoSuitDetailWindow",  layer = "SpecialTopLayer" }
WindowList["GubaoBagWindow"]         = { script = "GuiSystem/WindowList/Gubao/GubaoBagWindow",         layer = "WindowLayer" }
WindowList["GubaoTipsWindow"]        = { script = "GuiSystem/WindowList/Gubao/GubaoTipsWindow",        layer = "SpecialTopLayer" }
```

**`GuiSystem/GuiAssetList.lua`** 末尾追加：
```lua
this.Gubao = {
    GubaoMainWindow        = this.GuiRootPrefabPath .. "Gubao/GubaoMain_Window.prefab",
    GubaoDetailWindow      = this.GuiRootPrefabPath .. "Gubao/GubaoDetail_Window.prefab",
    GubaoSuitPreviewWindow = this.GuiRootPrefabPath .. "Gubao/GubaoSuitPreview_Window.prefab",
    GubaoSuitDetailWindow  = this.GuiRootPrefabPath .. "Gubao/GubaoSuitDetail_Window.prefab",
    GubaoBagWindow         = this.GuiRootPrefabPath .. "Gubao/GubaoBag_Window.prefab",
    GubaoTipsWindow        = this.GuiRootPrefabPath .. "Gubao/GubaoTips_Window.prefab",
}
```

### 7.3 红点接入（`reddot` skill 5 步）

1. **`GuiSystem/SysRedDotsMgr.lua`** 的 `MainRightBottom.Layout`：
   ```lua
   [_GT("古宝")] = {flag = false, pos = LayoutPos.RightTop},
   ```
2. **`Client/GameHelp.lua`** 的 `MainRightIsCanUpGrade` 末尾新增 index：
   ```lua
   elseif nIndex == <下一可用> then
       return IGame.GubaoClient:HasRedDot()
   ```
3. **`GuiSystem/WindowList/MainRightBottomWindow.lua`** 的 `FunName_TransName`：
   ```lua
   [_GT("古宝")] = <上条 index>,
   ```
4. 同文件 `EventIdToLayoutName`：
   ```lua
   [_GT("古宝")] = { EVENT_GUBAO_DATA_RESET, EVENT_GUBAO_SINGLE_UPDATE, EVENT_GUBAO_ONEKEY_DONE, },
   ```
5. 同文件 `SubscribeWinExecute` / `UnSubscribeWinExecute` 中追加 3 个事件的订阅/反订阅，handler 统一走已有 `self.OnEventRefreshRedDot`。

### 7.4 主界面入口按钮

若还未有古宝图标按钮，需在主界面右下角 `MainRightBottomWindow` 的按钮配置表追加"古宝"项（策划 L6："右下角独立入口"），图标资源由 UI 同学给出。

### 7.5 本地化

所有 UI 中的中文字符串按 `localization` skill：
- 静态文本：`_GT("...")`
- 变量拼接（无格式）：`StrsCat(_GT("%1/%2"), tostring(a), tostring(b))`
- 数字格式化：`SPrintf(_GT("Lv %1"), nLevel, "%d")`
- CSV 的 `szName/szDesc/szSource` 已本地化，不再包 `_GT()`

### 7.6 飘字

统一走 `show-tips` skill 的 `IGame.ChatClient:addSystemTips(TipType_Operate, InfoPos_ActorUnder, _GT("..."))`。

### 7.7 物品格子

所有物品图标统一用 `HuoDongRewardItem`（`show-item-cell` skill），通过 `SetItemCellInfo({ID=nGoodsID, Num=nNum})` 渲染；套装成员道具、分解列表道具、背包道具都复用。

### 7.8 CeHuaInit

如果 `Lua_Cehua/CeHuaInit.lua` 尚未 `RequireVersionFile("Lua_Cehua.GubaoClientCfg")` 需补一行，确保该配置在登录时加载。

---

## 8. 关键交互与时序

### 8.1 激活流程

```
UI 点击激活按钮
 ├─ GubaoDetailWindow:OnClickActivate()
 │   ├─ 判 GubaoClient:CanActivate(wID)
 │   │    false → 飘字"材料不足" / "等级不够" 返回
 │   └─ GubaoClient:RequestActivate(wID)   -- Network:Send
 │
 └─ 服务端处理 → SMsgGubaoUpdate_ZC（byStarLevel=1）
     └─ GubaoClient:OnMsgGubaoUpdate
         ├─ GubaoPart:OnMsgUpdate → FireEvent(EVENT_GUBAO_SINGLE_UPDATE)
         ├─ GubaoClient:RefreshRedDotCache
         └─ UI 各层响应事件 → 重新渲染
```

### 8.2 一键激活流程

```
UI 点击"一键激活"
 ├─ ConfirmPopWindow 二次确认
 ├─ GubaoClient:RequestOneKeyActivate()
 │
 └─ 服务端处理 → 多条 SMsgGubaoUpdate_ZC + 1 条 SMsgGubaoOneKeyActivate_ZC
     ├─ 逐条 OnMsgGubaoUpdate → 更新 Part + FireEvent
     └─ OnMsgGubaoOneKeyResult
         └─ 飘字"成功激活 N 个古宝"
```

### 8.3 异步加载时序（`new-ui-window` 铁律）

主窗口从主界面按钮点击到可交互，可能跨 2-3 帧：
```
T0: UIManager:ShowWindow("GubaoMainWindow")   -- 触发异步加载
T0: GubaoMainWindow:Show()                    -- self:isLoaded() = false
T1..Tn: prefab 加载完成
Tn: GubaoMainWindow:OnAttach(obj)
     ├─ UIWindow.OnAttach(self, obj)
     ├─ 绑定 Listener
     ├─ _InitTypeToggles / _InitMaterialCells -- 一次性构建
     └─ RefreshAll()                          -- 走默认选中逻辑
```

**禁止**：在 `Show()` 中直接读 `self.Controls.m_XxxTog`（可能 nil）。

---

## 9. 验证方案

### 9.1 静态验证

1. Lua 语法：`require("Client.Gubao.GubaoClient")` / `require("GuiSystem.WindowList.Gubao.GubaoMainWindow")` 在 Editor 不报错
2. `end` 配对、`table_count` 替代 `#t`、CSV 字段名与 CSV 表头逐字一致
3. 调 `code-review` skill 对所有超 5 行的 Lua 改动做自审

### 9.2 功能验证（需服务端 `Bin/Server/Data/Scp/Gubao*.csv` 就绪）

| 场景 | 步骤 | 预期 |
|---|---|---|
| 登录建部件 | 登录角色 | `GubaoPart` 被创建、`ImportBuildContext` 解析 0 条或 N 条古宝数据 |
| 打开主窗口 | 点击主界面右下角入口 | 默认选中有操作项的切页（策划 L47） |
| 筛选 | 切到"可激活"筛选 | 只显示满足 CanActivate 的古宝 |
| 激活 | 点击激活按钮 | 扣碎片、星级变 1、图标不再置灰、飘字 |
| 升星（1-5） | 点击升星 | 扣本道具碎片 `SGubaoStarCfg.nCostGoodsID` |
| 升星（6+） | 同上 | 扣通用材料（由 CSV `nCostGoodsID` 决定） |
| 注灵受限 | 未达星级要求点注灵 Tab | 显示"X星以上可注灵"红字，无消耗栏 |
| 一键激活 | 点击按钮 | 多条 update + 结果飘字 |
| 套装激活 | 激活/升星使套装达标 | `EVENT_GUBAO_SUIT_UPDATE` 触发，套装预览窗数据变绿 |
| 红点 | 无操作 → 满足激活条件 | 主界面入口、主窗口切页、古宝格子都亮红点 |
| Tips | 点击古宝 | Tips 窗显示名字/属性/套装/来源 |
| 背包弹窗 | 点击背包按钮 | 列出 `PACK_TYPE_GUBAO` 内物品 |
| 切图/重登 | 传送后 | 数据与服务端一致（`ImportBuildContext` 重放） |

### 9.3 时序/异步验证

- `Show()` 后立即 `Hide()` 不崩（SetData 走 pending 模式）
- 主窗口二次打开无重复 Listener 堆叠
- 关闭后事件全部反订阅（通过打印订阅数验证）

---

## 10. 测试数据策略（替代 `if 1 then ImportTestData`）

当前实现 `GubaoPart.lua:58` 的 `if 1 then self:ImportTestData()` 属于污染正式路径的反例，必须清理。替代方案：

### 方案 A（推荐）：GM 命令入口
在 `Client/GMClient.lua` 或 `ZoneClientRunScriptFunc.lua` 增加测试钩子：
```lua
function GM_GubaoInjectTestData()
    if not UnityEngine.Application.isEditor then return end
    local part = IGame.GubaoClient:GetPart()
    if part then part:ImportTestData() end
end
```
保留 `GubaoPart:ImportTestData()` 函数，只是不在主路径调用。

### 方案 B：Editor 配置开关
`gGubaoClientCfg` 增加 `bInjectTestDataInEditor = false`，`ImportBuildContext` 在**服务端返回 0 条 + 该开关为 true + 处于 Editor** 时调 `ImportTestData()`：
```lua
if byCount == 0
   and gGubaoClientCfg.bInjectTestDataInEditor
   and UnityEngine.Application.isEditor then
    self:ImportTestData()
end
```

**推荐方案 A**，避免"开关一直为 true"式误用。

---

## 11. 与服务端交接的前置条件

客户端实现前服务端必须完成：
1. `GubaoServer` 模块编译通过（见 [design-v2.md §8](design-v2.md) 26 个集成点）
2. 4 张 CSV 表在 `Bin/Server/Data/Scp/Gubao*.csv` 就绪，且客户端可读
3. `PACK_TYPE_GUBAO = 22` 常量 + `PACK_NAME` 已同步（集成点 #20-#22）
4. `CreateGubaoServer` DLL 导出，`ZoneServer` 加载成功

客户端独立可做的前置：
1. 新建 6 个 UIWindow prefab（配合美术出图）
2. `GubaoClient` 骨架 + CSV 读取（无网络返回时只渲染空态）
3. Editor 模式用 `ImportTestData`（通过 GM 入口）验证 UI 布局

---

## 12. 依赖的 Skill 与记忆

| 分类 | 必读 |
|---|---|
| 架构规范 | `.claude/standards/client-lua-architecture.md` |
| 记忆 L2 | `.claude/memory/systems/ui.md` / `event.md` / `data.md` / `network.md` / `module.md` / `lua-pitfalls.md` |
| 铁律（feedback） | Lua `table_count`、end 匹配、nil 防空、>5 行 code-review |
| 创建窗口 | `new-ui-window` / `new-ui-subpanel` / `new-ui-control` |
| 业务模块 | `new-client-module`（含 Part 挂接三步法） |
| 协议解析 | `part-protocol`（ReadStruct + ImportBuildContext） |
| CSV 读取 | `csv-fields`（list 类型、null 类型、string 不重复本地化） |
| 红点 | `reddot`（5 步接入 + GoodsChangeConfig） |
| 本地化 | `localization`（`_GT`/`StrsCat`/`SPrintf`） |
| 物品格子 | `show-item-cell`（`HuoDongRewardItem`） |
| 飘字 | `show-tips`（`ChatClient:addSystemTips`） |
| 属性描述 | `prop-desc`（`GameHelp:GetPropDesc`，不自拼属性文本） |
| 确认弹窗 | `confirm-dialog`（`ConfirmPopWindow`） |
| 事件 | `event-system`（点号调用、srcType 匹配） |
| Controls 规范 | `ui-controls-spec`（Toggle + ToggleGroup，不自己管理选中） |
| Skep 查询 | `skep-api`（`GetGoodsCountByGoodsID` 等） |
| 文本显示 | `text-usage` |
| 资源加载 | `load-resource` |
| 自审 | `code-review`（11 项清单） |

---

## 13. 关键文件索引

- [.claude/plans/gubao/design-v2.md](design-v2.md) — 服务端设计（26 集成点、协议、CSV）
- [Bin/LWClient/LuaScript/Lua/Protocol/AllProtocol.lua](../../../Bin/LWClient/LuaScript/Lua/Protocol/AllProtocol.lua) — 协议常量（5562-5566 / 11361 / 14753-14756）
- [Bin/LWClient/LuaScript/Lua/Common/EventDef.lua](../../../Bin/LWClient/LuaScript/Lua/Common/EventDef.lua) — 事件 ID（2417-2420）
- [Bin/LWClient/LuaScript/Lua/Client/Scheme/DSchemeNameDef.lua](../../../Bin/LWClient/LuaScript/Lua/Client/Scheme/DSchemeNameDef.lua) — CSV 常量（601-604）
- [Bin/LWClient/LuaScript/Lua/Lua_Cehua/GubaoClientCfg.lua](../../../Bin/LWClient/LuaScript/Lua/Lua_Cehua/GubaoClientCfg.lua) — 客户端专属配置
- [Bin/LWClient/ClientProject/Assets/AssetFolder/GUIAsset/Prefabs/Gubao/](../../../Bin/LWClient/ClientProject/Assets/AssetFolder/GUIAsset/Prefabs/Gubao/) — Prefab 目录
- [cehuadoc/G古宝v1.0.xlsx](../../../cehuadoc/G古宝v1.0.xlsx) — 策划需求原文档

---

## 14. 新建/修改文件清单

### 新建
| 类型 | 文件 |
|---|---|
| Part | `Client/EntityClient/EntityPart/GubaoPart.lua` |
| Client | `Client/Gubao/GubaoClient.lua` |
| Client | `Client/Gubao/GubaoHelper.lua` |
| UIWindow | `GuiSystem/WindowList/Gubao/GubaoMainWindow.lua` |
| UIWindow | `GuiSystem/WindowList/Gubao/GubaoDetailWindow.lua` |
| UIWindow | `GuiSystem/WindowList/Gubao/GubaoSuitPreviewWindow.lua` |
| UIWindow | `GuiSystem/WindowList/Gubao/GubaoSuitDetailWindow.lua` |
| UIWindow | `GuiSystem/WindowList/Gubao/GubaoBagWindow.lua` |
| UIWindow | `GuiSystem/WindowList/Gubao/GubaoTipsWindow.lua` |
| UIControl | `GuiSystem/WindowList/Gubao/GubaoItemWidget.lua` |
| UIControl | `GuiSystem/WindowList/Gubao/GubaoDetailItemWidget.lua` |
| UIControl | `GuiSystem/WindowList/Gubao/GubaoStarWidget.lua` |
| UIControl | `GuiSystem/WindowList/Gubao/GubaoPropItemWidget.lua` |
| UIControl | `GuiSystem/WindowList/Gubao/GubaoSuitItemWidget.lua` |
| UIControl | `GuiSystem/WindowList/Gubao/GubaoSuitMemberWidget.lua` |

### 修改
| 文件 | 改动 |
|---|---|
| `Client/ModuleList.lua` | 注册 `GubaoClient` |
| `Client/EntityClient/EntityClient.lua` | `BuildHero` 末尾创建 `GubaoPart` |
| `GuiSystem/GuiWindowList.lua` | 6 条 UIWindow 配置 |
| `GuiSystem/GuiAssetList.lua` | 6 条 prefab 路径（挂 `this.Gubao` 子表） |
| `GuiSystem/SysRedDotsMgr.lua` | `MainRightBottom.Layout` 追加 `[_GT("古宝")]` |
| `GuiSystem/WindowList/MainRightBottomWindow.lua` | `FunName_TransName` + `EventIdToLayoutName` + 事件订阅 |
| `Client/GameHelp.lua` | `MainRightIsCanUpGrade` 追加 case |
| `Lua_Cehua/GubaoClientCfg.lua` | 补充 UI 常量（星颜色档、品质色、nLimitLevel、标签图标等） |
| `Lua_Cehua/CeHuaInit.lua` | 若 `GubaoClientCfg` 尚未 require 则添加 |

---

## 15. 遗留确认项（待与策划/服务端对齐）

1. **规则弹窗文案**：策划 L492 要求右上角"规则"按钮。`gGubaoClientCfg.nRuleID` 需策划在 `CommonGuide.csv` 配置后填入。
2. **6+ 星通用材料 ID**：`gGubaoClientCfg.tCommonMaterialIDs` 用于顶部材料栏展示，需与策划在 `GubaoStar.csv` 中的 `nCostGoodsID` 保持一致。若策划改 ID，此表必须同步。
3. **主界面入口图标**：需 UI 同学在 `MainRightBottomWindow` prefab 中添加"古宝"按钮与图标资源。
4. **事件类型标签图标**：策划 L76 要求"被动/特权"标签，需 UI 出图后配到 `gGubaoClientCfg.tEffectTagIcon`。
5. **来源"跳转"按钮**：策划 L137-142 要求来源支持跳转（或飘字"活动未开启/请关注游戏内运营活动"）。跳转函数调用字符串（如 `"OpenVipWindow()"`）由 CSV `szJump` 字段提供，客户端需安全执行（如 `loadstring` 或白名单映射），**具体方案待确认**。
6. **角色等级 105 限制**：目前仅客户端在 `CanActivate` 校验，服务端需同样校验（[design-v2.md §4.1](design-v2.md) 已包含）。客户端侧提前拦截并飘字"105 级可激活"。
7. **背包分解界面已删除**：策划案 L382-446 描绘的"分解 Tab"客户端不实现，与服务端"自动分解"机制对齐。如策划后续要求恢复手动分解，需服务端追加分解协议。
