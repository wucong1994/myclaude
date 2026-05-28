# 古宝激活从 1 星改为 0 星 — 设计文档

## 背景

古宝系统当前激活逻辑固定激活 1 星配置（`byStarLevel = 1`），并以此区分激活/未激活状态（`byStarLevel > 0` → 已激活）。

策划要求改为：激活时激活 **0 星**配置。`m_mapGubao` 中存在条目 = 已激活，不存在 = 未激活。`byStarLevel = 0` 表示"已激活但 0 星"。

## 核心变更

| 变更点 | 旧语义 | 新语义 |
|--------|--------|--------|
| 区分激活/未激活 | `byStarLevel > 0` | `m_mapGubao` 中存在 |
| 激活后星级 | 1 | 0 |
| 激活消耗配置 | 查 1 星配置 | 查 0 星配置 |

## 改动清单

### 一、协议定义 — CommonMsg/GubaoDef.h

- `CGubaoData::byStarLevel` 注释从 `0=未激活, 1-30` 改为 `0-30，map中存在即已激活`

### 二、配置加载 — Server/GubaoServer/Src/GubaoScheme.cpp

1. `ReadStarScheme`（第290行）：移除 `cfg.byStarLevel == 0` 过滤条件，允许加载 0 星配置
2. `BuildLookupTables`（第531行）：`byLv >= 1` → `byLv >= 0`，0 星消耗道具也反查古宝 ID

### 三、核心业务 — Server/GubaoServer/Src/GubaoPart.cpp

| 函数 | 改动 |
|------|------|
| `ActivateGubao` | `GetGubaoStarCfg(wGubaoID, 1)` → `0`；`byStarLevel = 1` → `0`；`ApplyStarPropsLevel(wGubaoID, 1, ...)` → `0` |
| `OneKeyActivate` | 同上，所有 1 星改为 0 星 |
| `IsGubaoActivated` | `it != end && byStarLevel > 0` → `it != end` |
| `GubaoStarUp` | `it == end \|\| byStarLevel == 0` → `it == end` |
| `GubaoEnchant` | 同上 |
| `AddAchieveCount` | 同上 |
| `ApplyStarPropsLevel` | 移除 `if (byLevel == 0) return` 守卫 |
| `ParseGubaoPartInfo` | 移除 `byStarLevel == 0` 过滤，仅保留 `wGubaoID == 0` |
| `ExportDBContext` | 移除 `byStarLevel == 0` 过滤 |
| `BuildClientSelf` | `byStarLevel > 0` → 无条件计数 |
| `SetGubaoPro` | `byStarLevel > 0` → 允许 0 星属性恢复 |
| `ResetGubaoData` | 同上，卸载时移除 0 星属性 |
| `GetGubaoPower` | `byStarLevel > 0` → 允许 0 星战力计入 |
| `SetGubaoStarLevel`(GM) | `byLv == 0` 时不再 erase，保留在 map |

### 四、客户端 Lua

| 文件 | 改动 |
|------|------|
| `Client/EntityClient/EntityPart/GubaoPart.lua` | `IsActivated`: `byStarLevel >= 1` → `data ~= nil` |
| `Client/Gubao/GubaoClient.lua` | `CanActivate`: `GetStarCfg(wGubaoID, 1)` → `0` |
| `GuiSystem/WindowList/Gubao/GubaoDetailWindow.lua` | 按钮逻辑 `star == 0` → `not part:IsActivated()` |
| `Client/Gubao/GubaoHelper.lua` | 检查 0 星时 `GetStarColorIdx`/`GetStarInRow` 的边界情况 |

### 五、策划需配合

在 `GubaoStar.csv` 中为每个古宝新增 `nStarLevel=0` 的配置行，消耗道具沿用原 1 星配置。

## 边界情况

1. **登录恢复**：`SetGubaoPro()` 允许 0 星属性恢复
2. **DB 兼容**：旧 DB 无 0 星条目不受影响；新条目 0 星正常存取
3. **升星**：0→1 走正常的 `GubaoStarUp()`，和以前 1→2 完全一致
4. **自动分解**：6 星+ 才触发，0 星不影响
5. **套装**：0 星 `<` 任何 `byRequiredStarLevel`，不影响
6. **注灵**：0 星不满足星级门槛，不影响

## 验证

1. 编译 `GubaoServer` 项目通过
2. 策划配置 0 星 CSV 后，激活古宝应消耗 0 星配置的道具、获得 0 星属性
3. 已激活 0 星古宝可正常升星到 1 星
4. 0 星古宝登录/切图后数据正确恢复
5. 一键激活正常工作