---
name: 数据系统速查
description: CSV/Lua 配置表加载方式、rktScheme 接口、模块数据管理规范（静态配置 vs 动态服务器数据）
type: reference
originSessionId: bf3a8cf1-e496-48a1-95f0-553621de653d
---
# 数据系统速查（L2）

## 两类配置

| 类型 | 位置 | 加载方式 |
|------|------|----------|
| Lua 配置 | `Lua/Lua_CeHua/` | CeHuaInit require 加载，定义为全局 table |
| CSV 配置 | `../../Server/Data/Scp/` | rktScheme 按需动态加载 |

## CSV 加载 API

```lua
-- 加载二进制 csv（性能好）
local dbc = IGame.rktScheme:GetSchemeInfoDBC(CSV_NAME)

-- 加载 csv 转 lua table（方便遍历）
local tbl = IGame.rktScheme:GetSchemeInfo(CSV_NAME)

-- 按 ID 获取单行（从 GetSchemeTable 返回的 table 中）
local row = tbl[id]
```

## CSV 文件名常量

定义在 `Lua/Client/Scheme/DSchemeNameDef.lua`，新建 CSV 时必须在此注册。

## CSV 4行头格式

```
行1: 字段名（英文）
行2: 字段类型（int/float/string/...）
行3: 注释说明
行4+: 数据行
```

## 模块数据管理

### 静态配置数据（初始化时加载，不变）
```lua
function Module:Initialize()
    self.m_tXxxCfg = IGame.rktScheme:GetSchemeTable(CSV_NAME)
end
function Module:GetXxxConfig(id) return self.m_tXxxCfg[id] end
```

### 动态服务器数据（协议同步，随状态变化）
```lua
function Module:Initialize()
    IGame.Network:RegHandler(MID, AID, self.OnDataHandler, self)
end
function Module:OnDataHandler(data)
    self.m_tXxxData = data
    rktEventEngine:FireEvent(EventID.XXX_CHANGED)
end
function Module:GetXxxData() return self.m_tXxxData end
```

## 数据命名约定

| 前缀 | 类型 | 示例 |
|------|------|------|
| `m_tXxxCfg` | 配置缓存 | `m_tRewardCfg` |
| `m_tXxxData` | 服务器同步数据 | `m_tPlayerData` |
| `m_bXxx` | bool 标记 | `m_bIsOpen` |
| `m_nXxx` | number | `m_nCurPage` |

## 数据封装规则

- 有 Part：Client 层禁止直读 Part 字段，用 Part 的 Update/Get 方法
- 无 Part：Client 自持数据，getter/setter 对外，UI 禁直写 Client 数据
- `ExitCleanData()` 退出登录清空，`SwitchAreaCleanData()` 切区清空

## 深度知识 → L3 / Skill

- CSV 字段类型与 GetSchemeInfo → 调用 `csv-fields` skill | [增量踩坑](data/csv-field-types.md)
