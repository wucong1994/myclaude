# StarWish 大奖池单独配置 - 实现计划

## Context

当前 StarWish（星语星愿）活动的奖励机制是**纯加权随机**：每抽从 `normallist` 中按 `pro/randtotal` 概率随机抽取，没有任何保底机制。这导致：
- 普通玩家可能低于预期次数就抽到大奖
- 大R玩家两次活动都在预期次数左右才抽到，心态失衡
- 大奖收益不稳定，缺乏可控性

**需求**：参照 LuckyEgg（砸蛋）/ TurnTable（寻宝）的成熟模式，为 StarWish 增加独立大奖池（`goodlist`）+ 幸运值递增保底机制，提高大奖获取的稳定性。

**参考模式**（LuckyEgg.lua:295-335）：两段式抽奖——先判断是否中大奖（概率 = `randgood` + 幸运值加成），中则从 `goodlist` 抽取并重置幸运值，否则从 `normallist` 抽取并累加幸运值。

## 改动文件清单

| # | 文件 | 改动类型 |
|---|------|---------|
| 1 | `Bin/Server/Data/Lua_Cehua/StarWishCfg.lua` | 每个批次增加大奖池配置字段 |
| 2 | `Bin/Server/Data/Lua_Cehua/StarWishCfg_G.lua` | 同上（需重新生成或手动同步） |
| 3 | `Bin/LWClient/LuaScript/Lua/Lua_CeHua/StarWishCfg.lua` | 同步服务端手动配置 |
| 4 | `Bin/LWClient/LuaScript/Lua/Lua_CeHua/StarWishCfg_G.lua` | 同步服务端 G 配置 |
| 5 | `Bin/Server/Data/Lua/Huodong/StarWish.lua` | 核心逻辑：幸运值跟踪、两段式抽奖、数据同步 |
| 6 | `Bin/LWClient/LuaScript/Lua/Client/StarWish/StarWishClient.lua` | 客户端接收/存储/展示幸运值 |
| 7 | `Bin/LWClient/LuaScript/Lua/Client/Misc/ZoneClientRunScriptFunc.lua` | ZC_StarWishResult 增加幸运值更新 |

---

## 一、配置改动（StarWishCfg.lua + StarWishCfg_G.lua × 服务端+客户端）

### 1.1 每个批次新增字段

在 `randtotal` 之后、`normallist` 之前，增加以下四个字段（参照 LuckyEggCfg.lua:56-65 完全相同的结构）：

```lua
randgood = 10,       -- 大奖基础概率（分子，分母=randtotal=100000，即 0.01%）
addlucky = 1,        -- 每次抽奖未中大奖时增加的幸运值（中大奖后重置为0）
luckeypro = {         -- 幸运值加成表：{幸运值阈值, 加成概率值}
    {0,   190},       -- 幸运值>=0，加成190    (总=200/100000=0.2%)
    {100, 240},       -- 幸运值>=100，加成240  (总=250/100000=0.25%)
    {220, 490},       -- 幸运值>=220，加成490  (总=500/100000=0.5%)
    {320, 2490},      -- 幸运值>=320，加成2490 (总=2500/100000=2.5%)
    {360, 9990},      -- 幸运值>=360，加成9990 (总=10000/100000=10%)
},
goodlist = {          -- 大奖道具列表（从原normallist中移出的大奖物品）
    -- item格式同normallist: {id, num, pro, bind, effectid, broad, ...}
    -- goodlist内pro总和必须等于randtotal
},
```

### 1.2 normallist 调整

将原 `normallist` 中的大奖物品**移入** `goodlist`，然后重新调整 `normallist` 各项 `pro` 值，使其总和仍然等于 `randtotal`。

### 1.3 G 文件处理

`StarWishCfg_G.lua` 是自动生成文件（~520KB，对应 CSV/Excel 数据源）。需要：
- 如果存在生成工具：更新生成工具模板后重新生成
- 如果手动维护：同步所有批次（1201-1444）的字段变更
- **实现阶段先改手动配置文件（StarWishCfg.lua），G 文件通知策划同步**

---

## 二、服务端逻辑改动（StarWish.lua）

### 2.1 增加幸运值 PlayData 常量（行58后）

```lua
STAR_WISH_LUCKY = 14    -- 当前幸运值（大奖池保底计数）
```

### 2.2 注册幸运值 Key（StarWish_PlayData，行147-153）

将循环上限从 `STAR_WISH_SCORE_PRIZE_STATUS` 改为 `STAR_WISH_LUCKY`：

```lua
for i = STAR_WISH_TIME, STAR_WISH_LUCKY do
```

### 2.3 重置时清零幸运值（StarWish_Reset，行284）

将循环上限从 `STAR_WISH_SCORE_PRIZE_STATUS` 改为 `STAR_WISH_LUCKY`：

```lua
for i = STAR_WISH_PRIZE, STAR_WISH_LUCKY do
```

### 2.4 新增 GetGoodPro 函数（行297前）

参照 LuckyEgg.lua:326-335：

```lua
function StarWish_GetGoodPro(actor, lucky)
    local pro = 0
    for index, _data in ipairs(gStarWishCurCfg.luckeypro) do
        if lucky >= _data[1] then
            pro = _data[2]
        end
    end
    return pro + gStarWishCurCfg.randgood
end
```

### 2.5 重写 StarWish_Rand（替换行298-308）

参照 LuckyEgg.lua:295-323 的 `bFirstChou` 模式（每批多次抽取最多中一次大奖）：

```lua
function StarWish_Rand(actor, curlucky, bFirstChou)
    -- 向后兼容：无goodlist配置时走原单池逻辑
    if bFirstChou and gStarWishCurCfg.goodlist and table_count(gStarWishCurCfg.goodlist) > 0 then
        local pro = DedicateRand(actor, 1, gStarWishCurCfg.randtotal)
        local goodpro = StarWish_GetGoodPro(actor, curlucky)
        if pro <= goodpro then
            SetOwnData(actor, PLAYDATA_OTHER, PLAYDATA_ID_STARWISH, STAR_WISH_LUCKY, 0)
            local index = StarWish_RandomItem(actor, gStarWishCurCfg.goodlist)
            local _goods = gStarWishCurCfg.goodlist[index]
            if not _goods then
                error(0, "[StarWish_Rand]: 确认出大奖道具, 但没选中物品!", GetActorName(actor), index)
            else
                return _goods, false  -- false = 本批不再出大奖
            end
        end
    end

    -- 未中大奖，从普通道具列表抽取
    SetOwnData(actor, PLAYDATA_OTHER, PLAYDATA_ID_STARWISH, STAR_WISH_LUCKY, curlucky + gStarWishCurCfg.addlucky)
    local index = StarWish_RandomItem(actor, gStarWishCurCfg.normallist)
    local _goods = gStarWishCurCfg.normallist[index]
    if not _goods then
        error(0, "[StarWish_Rand]: 没有随机到普通道具", GetActorName(actor), index)
        return
    end
    return _goods, bFirstChou
end
```

### 2.6 更新抽奖循环（RequestStarWishGo，行630/688）

将行630的 `local isHaveBest = false` 改为语义更清晰的变量名，并在行688处传入幸运值参数：

```lua
-- 行630: 变量改名
local bFirstChou = true   -- 本批抽奖是否还可以中大奖

-- 行688: 替换原来的 StarWish_Rand(actor) 调用
local curlucky = GetOwnData(actor, PLAYDATA_OTHER, PLAYDATA_ID_STARWISH, STAR_WISH_LUCKY)
local _tgoods
_tgoods, bFirstChou = StarWish_Rand(actor, curlucky, bFirstChou)
```

### 2.7 数据同步：UpDateData 增加幸运值（行231-237）

在 `_t` 表中增加 `nLucky` 字段：

```lua
local nLucky = GetOwnData(actor, PLAYDATA_OTHER, PLAYDATA_ID_STARWISH, STAR_WISH_LUCKY)
local _t = {
    nBatchID = gStarWishIdx,
    goods = _goods,
    nLucky = nLucky,   -- 当前幸运值
}
```

### 2.8 抽奖结果：ZC_StarWishResult 携带幸运值（行735-739）

在 `_t` 表中增加幸运值，供客户端展示：

```lua
_t.nLucky = GetOwnData(actor, PLAYDATA_OTHER, PLAYDATA_ID_STARWISH, STAR_WISH_LUCKY)
```

---

## 三、客户端逻辑改动

### 3.1 StarWishClient.lua - 数据字段（行29后）

```lua
m_nLucky = 0,   -- 当前幸运值
```

### 3.2 UpdateData 提取幸运值（行138附近）

```lua
self.m_nLucky = _t.nLucky or 0
```

### 3.3 UpdateFlag 清零幸运值（行164-170区域）

活动结束时 Reset：

```lua
self.m_nLucky = 0
```

### 3.4 新增 UpDateLucky / GetLucky 方法（行178后）

```lua
function StarWishClient:UpDateLucky(nLucky)
    self.m_nLucky = nLucky or self.m_nLucky
end

function StarWishClient:GetLucky()
    return self.m_nLucky
end
```

### 3.5 ShowGetedRewards 传递幸运值（行326-353）

在 `tData` 表中增加 `nLucky` 用于 UI 展示：

```lua
nLucky = self.m_nLucky,
```

### 3.6 ZoneClientRunScriptFunc.lua - ZC_StarWishResult

在现有 `UpDateScore` 调用后增加：

```lua
IGame.StarWishClient:UpDateLucky(_t and _t.nLucky or 0)
```

---

## 四、向后兼容

`StarWish_Rand()` 通过 `gStarWishCurCfg.goodlist and table_count(gStarWishCurCfg.goodlist) > 0` 守卫：
- 配置了 `goodlist` 的批次 → 走两段式抽奖（大奖池+普通池）
- 未配置 `goodlist` 的旧批次 → 与原逻辑完全一致，不受影响

---

## 五、验证方法

1. **配置验证**：检查各批次的 `goodlist.pro` 总和 = `randtotal`，`normallist.pro` 总和 = `randtotal`
2. **功能验证**：
   - 无 `goodlist` 批次：抽奖行为与改动前完全一致
   - 有 `goodlist` 批次：多次抽奖未中大奖时，`STAR_WISH_LUCKY` 递增；中大奖后清零
   - 十连/五十连：每批最多出一次大奖（`bFirstChou` 保证）
3. **持久化验证**：下线再上线，幸运值保持不变
4. **活动重置验证**：新一期活动开始，幸运值正确清零
5. **客户端验证**：`CommonRewardRetWnd` 展示奖励时可获取到正确的幸运值