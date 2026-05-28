# 灵境灵丹 (WonderlandLingDan) 系统设计文档

## 1. 概述

### 1.1 背景

灵境灵丹是灵境(Wonderland)赛季玩法的子系统。玩家进入灵境后，根据跨服战力排名获得初始灵丹奖励，在赛季中通过提升战力完成目标任务获取更多灵丹，灵丹提供灵境内的属性百分比加成。被击杀时可掉落类型的灵丹有概率被击杀者夺取。

### 1.2 当前状态

| 层级 | 状态 | 说明 |
|------|------|------|
| C++ 属性层 | ✅ 已完成 | `WonderlandPart.cpp` 读取 PlayData 110+ 应用灵丹属性 |
| CSV 配置表 | ✅ 已完成 | `WonderlandLingDan.csv` 定义灵丹属性数值 |
| 客户端 UI | ✅ 已完成 | 窗口/物品展示/任务列表 |
| 客户端逻辑 | ✅ 已完成(被注释) | `WonderlandClient_LingDan.lua` |
| 服务端配置 | ⚠️ 需补充 | 服务端缺少 `WonderlandLingDanCfg.lua` |
| Social 服排名 | ⚠️ 有 bug | `Wonderland_InitOutRank()` 存在变量名错误 |
| **服务端逻辑** | ❌ **丢失** | **`WonderlandLingDan.lua` 文件丢失，需重新实现** |

---

## 2. 功能需求 (来自策划文档 v1.2)

### 2.1 战力转化（进入灵境时）

- 灵境外玩家按照灵境分组，获取历史最高战力数据重新排名
- 取出排名第 5/15/40/90/150 名玩家的战力作为 5 个区间阈值
- 玩家进入灵境时，对比自身历史最高战力与区间值，确定所属区间
- 获得对应区间的灵丹道具奖励（一次性，每赛季一次）

### 2.2 赛季目标任务

- 根据玩家所属初始区间，动态计算战力提升目标
- 公式：`目标战力 = nFixed + nRatio * 玩家初始战力 / 10000`
- 若超过上限 `nUpperLimit`，则使用上限值
- 每区间最多 10 个任务（当前配置 4 个）
- 任务状态：未达成(0) → 可领取(1) → 已领取(2)
- 一次性任务，完成并领取后不再刷新

### 2.3 灵丹属性

- 背包内拥有灵丹道具即增加灵境内百分比属性（C++ 已实现）
- 按类型分两种：可掉落(Type 1) / 不可掉落(Type 2)

### 2.4 死亡掉落

- 被玩家击杀时，可掉落类型的灵丹按概率掉落
- 掉落时：死者灵丹等级 -1，击杀者灵丹等级 +1
- 受死亡掉落保护特权影响
- 被怪物击杀不触发灵丹掉落

### 2.5 赛季重置

- 新赛季开启时清除上赛季所有灵丹数据
- 重置任务和转化奖励状态

---

## 3. 数据存储设计

### 3.1 PlayData 偏移量 (WONDERLAND_LINGDAN_OFFSET = 100, 范围 100-199)

| 偏移 | 常量名 | 用途 |
|------|--------|------|
| 101 | `WONDERLAND_LINGDAN_INIT_INDEX` | 初始转化区间(1-5) |
| 102 | `WONDERLAND_LINGDAN_INIT_RECV` | 初始奖励领取状态(0/1) |
| 103 | `WONDERLAND_LINGDAN_TASK_STATUS` | 任务状态(bit-packed, 每任务2bit) |
| 104 | `WONDERLAND_LINGDAN_INIT_POWER_B` | 初始战力(十亿倍数) |
| 105 | `WONDERLAND_LINGDAN_INIT_POWER_R` | 初始战力(十亿余数) |
| 110+ | `WONDERLAND_LINGDAN_LEVEL_OFFSET + nID` | 各灵丹类型的等级（C++ 读取） |

### 3.2 全局数据 (Social 服写入, Zone 服读取)

| 偏移 | 常量名 | 用途 |
|------|--------|------|
| 100+i | `WONDERLAND_GLOBAL_LINGDAN_POWER_BILLION+i` | 第 i 区间战力阈值(十亿倍数) |
| 150+i | `WONDERLAND_GLOBAL_LINGDAN_POWER_REMAIN+i` | 第 i 区间战力阈值(十亿余数) |

### 3.3 任务状态 bit-packing

每个任务占 2 bit，存储在一个整数中：
- `00`(0) = 未达成
- `01`(1) = 可领取
- `10`(2) = 已领取

示例：4 个任务共占 8 bit，整数值 `0b10_01_00_01` = 任务1可领取、任务2未达成、任务3可领取、任务4已领取

---

## 4. 配置数据结构

### 4.1 gWonderlandLingDanIniteward（初始转化奖励）

```lua
gWonderlandLingDanIniteward = {
    [1] = { nOrder = 5,   tReward = {{id=道具ID, num=数量}, ...} },  -- 第1区间(最强)
    [2] = { nOrder = 15,  tReward = {{id=道具ID, num=数量}, ...} },
    [3] = { nOrder = 40,  tReward = {{id=道具ID, num=数量}, ...} },
    [4] = { nOrder = 90,  tReward = {{id=道具ID, num=数量}, ...} },
    [5] = { nOrder = 150, tReward = {{id=道具ID, num=数量}, ...} },  -- 第5区间(最弱)
}
-- nOrder: 取排名第几名玩家的战力作为该区间的下限阈值
```

### 4.2 gWonderlandLingDanTaskCfg（赛季目标任务）

```lua
gWonderlandLingDanTaskCfg = {
    [区间1..5] = {
        [任务ID] = {
            nFixed = 10000,        -- 固定增量
            nRatio = 5000,         -- 系数(万分比)
            nUpperLimit = 9999999, -- 目标上限
            tReward = {{id=道具ID, num=数量}, ...},
        },
        ...
    },
}
-- 目标战力 = min(nFixed + nRatio * 玩家初始战力 / 10000, nUpperLimit)
```

### 4.3 gWonderlandLingDanListCfg（灵丹分类）

```lua
gWonderlandLingDanListCfg = {
    [1] = {  -- 可掉落
        nDropRate = 5000,  -- 掉落概率(万分比)
        [1] = 2704,        -- [灵丹ID] = 道具ID
        [2] = 2705,
    },
    [2] = {  -- 不可掉落
        [3] = 2706,
    },
}
```

---

## 5. 核心函数设计

### 5.1 数据注册与重置

| 函数 | 职责 |
|------|------|
| `WonderlandLingDan_RegisterOwnData()` | 注册 PlayData 键，文件加载时自动执行 |
| `WonderlandLingDan_ResetActorSeason(nActor)` | 赛季重置：清除所有灵丹数据 |

### 5.2 初始化与区间计算

| 函数 | 职责 |
|------|------|
| `WonderlandLingDan_CalcInitIndex(nActor)` | 读取全局排名阈值，对比玩家战力，返回区间(1-5) |
| `WonderlandLingDan_OnFirstJoin(nActor)` | 首次加入：计算区间、保存初始战力、通知客户端 |

**区间计算流程：**
1. `GetGlobalData` 读取 `WONDERLAND_GLOBAL_LINGDAN_POWER_BILLION/REMAIN + i` (共5组)
2. 获取玩家历史最高战力
3. 从区间 1(最强)到 5(最弱)依次比较，返回第一个 `玩家战力 >= 阈值` 的区间
4. 都不满足则返回 5（最弱区间）

### 5.3 任务系统

| 函数 | 职责 |
|------|------|
| `WonderlandLingDan_PowerChange(actor)` | 战力变化时检测任务是否达成 |
| `WonderlandLingDan_CalcTaskTarget(nActor, nTaskCfg)` | 计算单个任务的目标战力 |
| `WonderlandLingDan_GetTaskStatus(nAll, nTaskID)` | 位操作：读取任务状态 |
| `WonderlandLingDan_SetTaskStatus(nAll, nTaskID, nStatus)` | 位操作：设置任务状态 |

**任务检测流程：**
1. 获取玩家当前灵境战力 `GetActorProperty(actor, CREATURE_PROP_POWER, PROP_CLASS_WONDERLAND)`
2. 获取初始战力（从 PlayData 104/105 读取）
3. 遍历该区间所有任务，计算各任务目标
4. 状态为"未达成"且当前战力 >= 目标的，改为"可领取"
5. 保存并通知客户端

### 5.4 奖励领取

| 函数 | 职责 |
|------|------|
| `RequestWonderland_LingDan_RecvInitReward()` | 请求领取初始转化奖励 |
| `RequestWonderland_LingDan_RecvTaskReward(nTaskID)` | 请求领取任务奖励 |

### 5.5 死亡掉落

| 函数 | 职责 |
|------|------|
| `WonderlandLingDan_OnActorDead(nActor, nMurdererUID, bSafe, tSafeList)` | 死亡掉落判定 |

**掉落流程：**
1. 检查保护：`bSafe` 且 `tSafeList` 含 `LINGDAN` → 跳过
2. 检查凶手类型：非玩家 → 跳过
3. 遍历 Type 1 的灵丹，对有等级(>0)的灵丹进行概率判定
4. 命中概率：死者等级 -1，击杀者等级 +1
5. 通知 C++ 刷新属性，同步双方客户端
6. 记录日志

### 5.6 数据同步

| 函数 | 职责 |
|------|------|
| `WonderlandLingDan_SendInfo2Client(nActor)` | 通过 ClientRunScript 发送完整灵丹数据 |

**客户端期望数据格式：**
```lua
ZC_Wonderland_UpdateLingDanInfo({
    nInitPower = number,        -- 初始战力
    nInitIndex = number,        -- 区间(1-5), 0=未初始化
    nInitRecv = number,         -- 初始奖励领取(0/1)
    nTaskStatus = number,       -- bit-packed任务状态
    tLingDan = {[nID]=nLevel},  -- 各灵丹的等级
})
```

---

## 6. 集成点修改

### 6.1 WonderlandService.lua (Social 服) — 修复 bug

**文件**: `Bin\Social\Data\Lua\Wonderland\WonderlandService.lua`

| 行号 | 修改 |
|------|------|
| 1480 | `nOrder` → `n`（循环变量） |
| 1494 | `nMaxPower` → `nPower` |
| 1495 | `nMaxPower` → `nPower` |
| 335 附近(DistrictOpen末尾) | 添加 `Wonderland_InitOutRank()` 调用 |

### 6.2 WonderlandServer.lua (Zone 服) — 注册+集成

**文件**: `Bin\Server\Data\Lua\Wonderland\WonderlandServer.lua`

| 行号附近 | 修改 |
|---------|------|
| 87 行 | 添加 `RequireVersionFile("WonderlandLingDan.lua")` |
| 13-37 行 | 注册请求函数 |
| 720 行 (登录) | 添加 `WonderlandLingDan_SendInfo2Client(nActor)` |
| 899 行 (赛季重置) | 添加 `WonderlandLingDan_ResetActorSeason(nActor)` |
| 1297 行 (选初始职业后) | 添加 `WonderlandLingDan_OnFirstJoin(nActor)` |
| 2635 行 (被怪物击杀) | 添加 `WonderlandLingDan_OnActorDead(...)` |
| 2709 行 (被玩家击杀) | 添加 `WonderlandLingDan_OnActorDead(...)` |

### 6.3 TransManager.lua — 取消注释

**文件**: `Bin\Server\Data\Lua\Entity\TransManager.lua`

| 行号 | 修改 |
|------|------|
| 327 | 取消注释 `WonderlandLingDan_PowerChange(actor)` |

### 6.4 客户端启用（3处取消注释）

| 文件 | 行号 | 修改 |
|------|------|------|
| `Client\Wonderland\WonderlandClient.lua` | 69 | 取消注释 require |
| `Client\Wonderland\WonderlandClient.lua` | 75 | 取消注释 Initalize_LingDanInfo |
| `Client\Misc\ZoneClientRunScriptFunc.lua` | 8167 | 取消注释 OnLingDanInfoUpdate |

---

## 7. 文件清单

### 新建文件

| 文件路径 | 说明 |
|---------|------|
| `Bin\Server\Data\Lua\Wonderland\WonderlandLingDan.lua` | 服务端核心逻辑（约300行） |
| `Bin\Server\Data\Lua_Cehua\WonderlandLingDanCfg.lua` | 服务端配置文件 |

### 修改文件

| 文件路径 | 修改量 |
|---------|--------|
| `Bin\Social\Data\Lua\Wonderland\WonderlandService.lua` | 修复3行 + 添加1行调用 |
| `Bin\Server\Data\Lua\Wonderland\WonderlandServer.lua` | 添加约10行集成代码 |
| `Bin\Server\Data\Lua\Entity\TransManager.lua` | 取消1行注释 |
| `Bin\LWClient\...\WonderlandClient.lua` | 取消2行注释 |
| `Bin\LWClient\...\ZoneClientRunScriptFunc.lua` | 取消1行注释 |

---

## 8. 关键参考文件

| 文件 | 用途 |
|------|------|
| `Bin\Server\Data\Lua\Wonderland\WonderlandLingQi.lua` | 最直接的模板（数据注册、重置、同步模式） |
| `Bin\Server\Data\Lua\Wonderland\WonderlandPrivilege.lua` | 死亡保护检测、PlayData 读写参考 |
| `Bin\Server\Data\Lua\Wonderland\WonderlandServer.lua` | 所有集成点 |
| `Bin\Social\Data\Lua\Wonderland\WonderlandService.lua:1468-1504` | 排名阈值计算 |
| `Bin\LWClient\...\WonderlandClient_LingDan.lua` | 客户端期望的数据格式 |
| `Server\WonderlandServer\Src\WonderlandPart.cpp:774-898` | C++ 属性应用逻辑 |
| `CommonMsg\WonderlandDef.h:346-360` | `SWonderlandLingDanScheme` 结构体 |

---

## 9. 数据流图

```
赛季开启:
  Social服 Wonderland_InitOutRank()
    → 读取各分组战力排行 → 计算5个区间阈值
    → SetGlobalData(WONDERLAND_GLOBAL_LINGDAN_POWER_BILLION/REMAIN + 1..5)

玩家首次选择职业:
  Zone服 WonderlandLingDan_OnFirstJoin(nActor)
    → GetGlobalData 读取阈值 → 对比玩家战力 → 确定区间
    → 保存 InitIndex/InitPower 到 PlayData

玩家领取初始奖励:
  RequestWonderland_LingDan_RecvInitReward()
    → 检查 InitRecv == 0 → 发放奖励物品 → 标记已领取

战力变化:
  TransManager → WonderlandLingDan_PowerChange(actor)
    → 计算目标战力 → 对比当前灵境战力 → 更新任务状态

玩家死亡:
  Wonderland_OnActorDead → WonderlandLingDan_OnActorDead(...)
    → 概率判定 → 转移灵丹等级 → 通知C++刷新属性

登录/数据变更:
  WonderlandLingDan_SendInfo2Client(nActor)
    → ClientRunScript("ZC_Wonderland_UpdateLingDanInfo(...)")
    → 客户端 OnLingDanInfoUpdate 更新UI

C++ 属性应用 (EVENT_PERSON_PLAYDATA 触发):
  SetWonderlandLingDanTotalPro(true)
    → 读取 PlayData[110+nType] → 查 CSV 配置 → SetNumProp
```

---

## 10. 验证方式

1. 启动服务器，创建角色进入灵境选择职业 → 验证区间计算和初始化
2. 领取初始奖励 → 验证物品发放到灵境背包
3. 提升灵境战力(杀怪/升级) → 验证任务状态自动变为"可领取"
4. 领取任务奖励 → 验证物品和状态更新
5. 被其他玩家击杀 → 验证灵丹概率掉落和转移
6. 触发新赛季重置 → 验证所有数据清除
7. 重新登录 → 验证客户端数据同步正确
