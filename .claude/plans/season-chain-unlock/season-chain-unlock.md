# 赛季礼包链式解锁功能实施方案

## 背景

当前赛季礼包系统（秘传宝藏）将配置的所有礼包全部展示，`SeasonItem.lua` 硬编码 3 个图标，超过 3 个直接报错。需要支持配置超过 3 个礼包，并实现"前 3 个买完后解锁后续"的链式机制。

## 核心设计：可见索引抽象层

在 `SeasonClient.lua` 中新增 `m_tVisibleList` 数组（存储实际配置索引的有序列表），UI 层始终操作"可见索引"，`SeasonClient` 内部完成可见索引→实际索引的转换。

```
之前: UI idx (== 实际配置索引) → SeasonClient → Server
之后: UI visibleIdx → SeasonClient [m_tVisibleList 转换] → realIdx → Server
```

## 修改文件清单

### 1. SeasonCfg.lua（配置表）— 仅文档说明

文件：`Bin/LWClient/LuaScript/Lua/Lua_CeHua/SeasonCfg.lua`

新增两个可选字段（策划按需配置）：
- `nPostBag = 4` — 前 3 个礼包可选，值为购买完后解锁的后置礼包索引
- `nPreBag = 1` — 第 4+ 个礼包可选，值为必须买完的前置礼包索引

`nPostBag` 和 `nPreBag` 应成对配置（pack1.nPostBag=4 ↔ pack4.nPreBag=1）。

### 2. SeasonClient.lua（客户端数据层）— 核心改动

文件：`Bin/LWClient/LuaScript/Lua/Client/Season/SeasonClient.lua`

#### 2a. 新增成员变量（行 19 附近）
```lua
m_tVisibleList = {},  -- 可见礼包实际索引的有序数组
```

#### 2b. 新增 `ComputeVisibleList()` 方法
- 前 3 个礼包始终加入可见列表
- 第 4+ 个礼包：仅当 `nPreBag` 指向的前置礼包已买完 (`nHadBuyTimes >= nLimitBuyTimes`) 才加入
- 同时检查前 3 个礼包的 `nPostBag` 做兜底（避免只配 nPostBag 不配 nPreBag 的情况）
- 去重处理

#### 2c. 修改现有方法

| 方法 | 修改内容 |
|---|---|
| `GetListCnt()` | 返回 `#self.m_tVisibleList`（可见数量） |
| `GetRewardData(nVisibleIdx)` | 通过 `m_tVisibleList[nVisibleIdx]` 获取实际索引，再查 `m_tRewardList` |
| `GetAllRewardData()` | 返回可见礼包的有序数据列表（新建 table） |
| `RequestSeasonBuyGiftBag(nVisibleIdx)` | 转换为实际索引后发给服务端 |
| `RequestSeasonBuyGiftBagByBuyItem(nVisibleIdx)` | 同上 |
| `RequestSeasonSendGiftBag(nVisibleIdx)` | 同上 |
| `ResponseSeasonData()` | 数据更新后（行 227 后）调用 `ComputeVisibleList()` |
| `CheckAndDealWithLevelPrize()` | 重建列表后调用 `ComputeVisibleList()` |
| `ExitCleanData()` / `SwitchAreaCleanData()` | 清理 `m_tVisibleList = {}` |

### 3. SeasonItem.lua（列表项）

文件：`Bin/LWClient/LuaScript/Lua/GuiSystem/WindowList/Season/SeasonItem.lua`

修改 `SetCellInfo` 中的图标映射（行 56-65）：
- 删除 `if not tImage[idx] then uerror(...)` 的硬编码限制
- 改为取模循环：`local nIconIdx = ((idx - 1) % 3) + 1`

### 4. Season.lua（服务端）

文件：`Bin/Server/Data/Lua/Accumulate/Season.lua`

在 3 个购买/赠送函数中增加前置礼包校验，插入位置在配置检查之后、限购次数检查之前：

```lua
-- 检查前置礼包是否已购买完
if tData.nPreBag then
    local nPreKey = SEASON_STATUS_BUY_TIMES * nDay + tData.nPreBag
    local nPreBuyTimes = GetOwnData(actor, PLAYDATA_OTHER, PLAYDATA_ID_SEASONPACKAGE, nPreKey)
    local tPreCfg = gSeasonCfg.Prize[nDay][tData.nPreBag]
    if tPreCfg and nPreBuyTimes < tPreCfg.Times then
        NotifyClientMessage(TipType_Operate, actor, _GT("数据异常，无法购买礼包！"), InfoPos_ActorUnder)
        return
    end
end
```

涉及函数：
- `RequestSeasonBuyGiftBag()`（行 375 后，约在行 381 前）
- `RequestSeasonSendGiftBag()`（行 302 后，约在行 311 前）
- `RequestSeasonBuyGiftBagByBuyItem()`（行 455 后，约在行 464 前）

### 5. SeasonWdt.lua / SeasonPreferenceWindow.lua（UI 面板）

**无需修改**。两个 UI 面板通过 `SeasonClient` 的接口操作，接口语义保持一致（可见索引进、可见索引出），所有数据转换由 `SeasonClient` 内部完成。

### 6. SeasonCfg_G.lua（另一个配置表）

文件：`Bin/LWClient/LuaScript/Lua/Lua_CeHua/SeasonCfg_G.lua`

与 SeasonCfg.lua 同结构，同样支持 `nPostBag`/`nPreBag` 字段，按需配置即可，无需代码改动。

## 兼容性

- **不配置新字段**：`nPostBag` 和 `nPreBag` 均为可选。不配置时行为与原来完全一致，前 3 个正常显示，第 4+ 个永不显示。
- **`SeasonCfg_G.lua`**：结构相同，无需额外处理。

## 验证方案

1. **基础兼容测试**：现有 3 个礼包的配置，确认界面正常展示、购买、赠送功能不受影响
2. **链式解锁测试**：
   - 配置 pack1(限购4次, nPostBag=4) + pack4(nPreBag=1)，确认 pack4 初始不显示
   - 购买 pack1 至买完（4/4），确认 pack4 出现
   - pack4 出现后尝试购买，确认可正常购买
3. **前置校验测试**：
   - 模拟客户端绕过 UI 直接发购买 pack4 的请求（前置 pack1 未买完），确认服务端返回"数据异常，无法购买礼包！"
4. **边界测试**：
   - 配置 10 个礼包，确认只有前 3 个初始可见
   - 多级链式（pack1→pack4→pack7），确认逐级解锁