# 升阶装备自启检测逻辑重构 — 设计文档

## Context

当前 EquipExHD（进阶装备活动）系统的自启检测采用"全开"策略：后台运营活动只能在全部 8 条升阶线（坐骑→魂器）自启完成后才能手动创建（见 `EquipExHD:Begin()` line 156-158 调用 `IsAllFinish()`）。这造成了前期开放等级与后期魂器开启之间的"真空期"——运营无法在中期对已开放的升阶线进行手动活动操作。

本次重构目标：将"全开"限制改为基于**服务器等级 (nServerLv)** 和**开服天数 (nLaunchDay)** 的分组动态检测机制，实现渐进式解锁。

### 关键文件

| 文件 | 作用 |
|------|------|
| `Bin/Server/Data/Lua_Cehua/EquipExHD_Cfg.lua` | 配置表：`tAutoHD`（自启顺序）、`tLevelMax`（等级上限） |
| `Bin/Server/Data/Lua/EquipEx/EquipExHD_Server.lua` | 核心逻辑：`OnTimeSt()`、`IsAllFinish()`、`CanCreate()`、`Begin()` |
| `Bin/Server/Data/Lua/PlayData/PlayData.lua` | 全局数据 Key 定义（lines 245-258） |

---

## 设计方案

### 一、新增配置表结构

在 `EquipExHD_Cfg.lua` 中新增 `gEquipExAutoCheckCfg`，替代原有的全-or-nothing 检测逻辑：

```lua
-- 升阶线自启检测条件配置
-- 按优先级从高到低排列（高 nLv/nDay 在前），第一个匹配即为当前生效组
-- tCheckLines: 需检测的升阶线 ID 列表（对应 gEquipExHD_Type 枚举值 1~8）
gEquipExAutoCheckCfg = {
    {nLv = 182, nDay = 85,  tCheckLines = {1, 2, 3, 4, 5, 6, 7, 8}},  -- 魂器组
    {nLv = 162, nDay = 57,  tCheckLines = {1, 2, 3, 4, 5, 6, 7}},      -- 丹灵组
    {nLv = 135, nDay = 22,  tCheckLines = {1, 2}},                      -- 神兵组
    {nLv = 123, nDay = 15,  tCheckLines = {1}},                          -- 坐骑组
}

-- 防跳过兜底配置（可选，始终生效的最低优先级检测）
-- 目的：防止服务器因异常跳级导致某些中间升阶线被遗漏
gEquipExSkipGuardCfg = {
    {nLv = 1, nDay = 1, tCheckLines = {1, 2, 3, 4, 5, 6, 7}},  -- 始终检测前7条核心线
}
```

**与当前 `tAutoHD` 的区别**：

| 维度 | 当前 `tAutoHD` | 新增 `gEquipExAutoCheckCfg` |
|------|---------------|---------------------------|
| 用途 | 控制每日自启触发顺序 | 控制后台活动开启条件 |
| 条目数 | 8 条（每升阶线一条） | 4 组（渐进合并检测） |
| 检测方式 | 仅检测下一个未完成项 | 检测当前组内全部升阶线 |
| 魂器天数 | day >= 74 | day >= 85（根据需求调整） |

> **注意**：`tAutoHD` 保持不变，仍负责每日自动开启的触发。新增 `gEquipExAutoCheckCfg` 仅影响后台活动的 `CanCreate()`/`Begin()` 判断。

### 二、核心函数伪代码

```lua
--------------------------------------------------------------------------------
-- 函数: CheckAutoOpenCondition(nLv, nDay)
-- 用途: 根据服务器等级和开服天数，判断后台活动是否允许开启
-- 参数:
--   nLv  - 当前服务器怪物等级 (GetMonsterOrderLevel)
--   nDay - 最老区服开服天数 (GetLaunchTime_Day)
-- 返回值:
--   bPass      - true: 检测通过，允许后台活动; false: 未通过
--   sReason    - 失败原因字符串 ("no_match" / "lines_unfinished")
--   tFailedLines - 未完成的升阶线 ID 列表 (bPass=true 时为 nil)
--------------------------------------------------------------------------------
function CheckAutoOpenCondition(nLv, nDay)

    -- Step 1: 从检测配置中找到最高匹配组（配置已按 lv/day 降序排列）
    local tMatchedGroup = nil
    local nGroupIndex = 0
    for nIdx, tCfg in ipairs(gEquipExAutoCheckCfg) do
        if nLv >= tCfg.nLv and nDay >= tCfg.nDay then
            tMatchedGroup = tCfg
            nGroupIndex = nIdx
            break  -- 第一个匹配即为最高优先级组
        end
    end

    if not tMatchedGroup then
        return false, "no_match", nil  -- 不满足任何检测条件，不开启
    end

    -- Step 2: 收集需检测的升阶线集合（当前组 ∪ 兜底配置）
    local tRequiredLines = {}
    local function AddLines(tLines)
        for _, nLine in ipairs(tLines) do
            tRequiredLines[nLine] = true
        end
    end

    -- 先加入当前匹配组的检测线
    AddLines(tMatchedGroup.tCheckLines)

    -- 再合并兜底配置（兜底配置始终生效，防止跳线遗漏）
    for _, tGuard in ipairs(gEquipExSkipGuardCfg) do
        if nLv >= tGuard.nLv and nDay >= tGuard.nDay then
            AddLines(tGuard.tCheckLines)
        end
    end

    -- Step 3: 逐条校验所有需检测的升阶线是否已完成自启
    local tFailedLines = {}
    for nLine, _ in pairs(tRequiredLines) do
        if not EquipExHD_Server_IsFinish(nLine) then
            table.insert(tFailedLines, nLine)
        end
    end

    if #tFailedLines > 0 then
        return false, "lines_unfinished", tFailedLines
    end

    return true, "all_pass", nil
end
```

### 三、与现有代码的集成点

**修改 `EquipExHD:Begin()`（line 147-186）**：

```lua
-- 旧代码 (line 156-160):
local bFlg, nIndex = EquipExHD_Server_IsAllFinish()
if not bFlg then
    error(0,"【进阶装备活动-后台】活动开始，本服还没完成所有自启，不处理后台开活动", ...)
    return
end

-- 新代码:
local nServerLv = GetMonsterOrderLevel(nil, LuaGetDistrictID(LuaGetThisGameWorldID()))
local nLaunchDay = GetLaunchTime_Day(LuaGetThisGameWorldID(), os.time())
local bPass, sReason, tFailed = CheckAutoOpenCondition(nServerLv, nLaunchDay)
if not bPass then
    error(0, StrsCat(_NGT("【进阶装备活动-后台】活动开始失败，原因=%1，未完成升阶线=%2"),
        sReason, table.concat(tFailed or {}, ",")),
        self.nID, self.strName)
    return
end
```

**修改 `EquipExHD:End()`（line 188-208）**：同上，将 `IsAllFinish()` 替换为 `CheckAutoOpenCondition()`。

**修改 `EquipExHD:CanCreate()`（line 104-145）**：同样替换 `IsAllFinish()` 调用。

### 四、配置表热更新支持

在 `EquipExHD_Server_InitCfg()` 中添加新配置的初始化逻辑（或在 `EquipExHD_Server_Init()` 中加载）。

---

## 边界测试用例

### 用例 1: 刚好在阈值线上

| 条件 | 值 |
|------|-----|
| 输入 | nLv=162, nDay=57 |
| 期望 | 匹配丹灵组 (index 2)，检测线 1-7，合并兜底后仍为 1-7 |
| 实际检测线 | {1, 2, 3, 4, 5, 6, 7} |
| 边界说明 | nLv=161, nDay=57 应降级匹配神兵组，仅检测 {1, 2} |

### 用例 2: 魂器未完成时允许后台活动

| 条件 | 值 |
|------|-----|
| 输入 | nLv=170, nDay=65 |
| 前提 | 升阶线 1-7 全部自启完成，升阶线 8 (魂器) 未完成 |
| 期望 | 匹配丹灵组 (nLv≥162, nDay≥57)，检测线 1-7 |
| 结果 | `CheckAutoOpenCondition` 返回 true, "all_pass" |
| 关键验证 | 后台活动不需要等魂器自启完成即可开启 |

### 用例 3: 兜底配置拦截跳线异常

| 条件 | 值 |
|------|-----|
| 输入 | nLv=200, nDay=120 |
| 前提 | 因历史 BUG，升阶线 3 (步韵) 和 5 (翅膀) 的 `IsFinish()` 返回 false |
| 期望 | 匹配魂器组 (检测 1-8) + 兜底 (检测 1-7)，并集 = {1,2,3,4,5,6,7,8} |
| 结果 | `CheckAutoOpenCondition` 返回 false, "lines_unfinished", {3, 5} |
| 关键验证 | 兜底配置确保中间升阶线不被跳过；BUG 修复前后台活动无法开启 |

---

## 配置表变更风险分析

### 风险 1: `tAutoHD` 与 `gEquipExAutoCheckCfg` 的阈值不一致

**场景**：策划修改了 `tAutoHD` 中某个升阶线的 lv/day 阈值，但忘记同步更新 `gEquipExAutoCheckCfg`。

**后果**：自启自动触发的时间点与后台活动允许开启的时间点不一致。例如 `tAutoHD` 中魂器改为 day=70，但 `gEquipExAutoCheckCfg` 仍为 day=85，导致魂器自启已触发但后台活动还要等 15 天才能开。

**缓解**：在 `InitCfg()` 中添加一致性校验，对 `gEquipExAutoCheckCfg` 中每条检测线的最大范围与 `tAutoHD` 对应条目做交叉验证。

### 风险 2: 热更新期间的状态不一致

**场景**：服务器运行中热更了 `gEquipExAutoCheckCfg`，某台服务器恰好处于检测边界状态。

**后果**：热更前 `CheckAutoOpenCondition` 返回 false，热更后阈值降低导致返回 true，后台活动在非预期时间突然变为可创建状态。或反之，阈值提高导致原本可创建的活动被突然封锁。

**缓解**：检测逻辑在 `Begin()` 时做双重校验——既检查当前配置，也检查 `tDataHD.nServerLv`/`nLaunchDay`（活动初始化时的快照值），取较宽松者。配置变更需走灰度发布流程。

### 风险 3: 防跳过兜底配置的"过保护"问题

**场景**：`gEquipExSkipGuardCfg` 配置 `{nLv=1, nDay=1, tCheckLines={1,2,3,4,5,6,7}}` 会始终匹配。

**后果**：在服务器早期阶段（如 nLv=125, nDay=16），匹配坐骑组（仅检测线 1），但兜底配置强制额外检测线 2-7。如果线 2-7 尚未自启（这是正常的，因为服务器等级还不够），则后台活动永远无法开启——兜底配置反而成了阻塞。

**缓解**：兜底配置不应"始终匹配"，而应设为仅在异常情况下触发的高阈值。例如：
```lua
gEquipExSkipGuardCfg = {
    -- 仅在服务器明显越过了丹灵线但还有升阶线未完成时触发
    {nLv = 170, nDay = 65, tCheckLines = {1, 2, 3, 4, 5, 6, 7}},
}
```
或者改为：兜底检测线仅对**已到达其各自触发阈值的升阶线**生效，而非强制检测全部 1-7。

### 风险 4: `IsAllFinish()` 移除后的其他调用点

**场景**：`IsAllFinish()` 还被 `OnTimeSt()` (line 604) 调用，用于判断是否还有自启活动需要触发。

**后果**：如果直接修改 `IsAllFinish()` 或移除它，`OnTimeSt()` 的自启触发逻辑也会受影响。

**缓解**：`IsAllFinish()` 保持原样用于自启触发流程。只在 `CanCreate()`/`Begin()`/`End()` 中替换为新的 `CheckAutoOpenCondition()`。两个函数职责分离：`IsAllFinish()` 管自启，`CheckAutoOpenCondition()` 管后台。

---

## 验证方式

1. **单元级验证**：在 Lua 环境中构造不同 (nLv, nDay) 输入，对照上表验证 `CheckAutoOpenCondition` 返回值
2. **边界用例验证**：依次模拟上述 3 个边界用例，确认返回值符合预期
3. **集成验证**：通过后台活动创建接口（HuoDongModule），在不同服务器等级/天数条件下验证 `CanCreate()` → `Begin()` 全流程
4. **回归验证**：确保原有 `tAutoHD` 自启触发流程（`OnTimeSt()` → `InitHD()` → `RequestOpen()`）不受影响