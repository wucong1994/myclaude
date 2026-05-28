---
name: prop-desc
description: 在 UI 中显示属性名称、属性值描述、属性差值时使用——列出 GameHelp 中属性相关接口及选择决策表，避免重复实现或调错接口
---

# 属性描述接口速查

所有属性显示相关逻辑统一走 `GameHelp` 已有接口，**禁止自行拼接属性文本**。

## 核心概念

- **propID**：策划配置表中的属性ID（如 22=攻击、26=物防），称为 Scheme ID
- **bScheme**：传 `true` 表示 propID 是策划表ID（需通过 `PropertyKey` 映射为人物属性枚举）；传 `false` 或 `nil` 表示已经是人物属性枚举
- **bGlobalPercentProp**：传 `true` 表示该属性是全局百分比属性（来自 `SpecialPowerProp.csv`，如伤害加成%），值会自动 /100 并加 `%` 后缀
- **descID**：属性描述ID，大部分场景传 `0` 即可

## 接口决策表

| 需求 | 接口 | 返回值 | 适用场景 |
|------|------|--------|---------|
| 只要属性名 | `GameHelp:GetPropertyName(propID, bScheme)` | `string` 如"攻击" | 表头、标签 |
| 完整描述（名称+符号+值） | `GameHelp:GetPropDesc(propID, propValue, descID, bScheme, bGlobalPercentProp)` | `string` 如"攻击+100" | **最常用**，直接显示在UI上 |
| 只要数值文本（无名称） | `GameHelp:GetPropDescOnValue(propID, propValue, bScheme, bGlobalPercentProp)` | `string` 如"+100" 或 "50%" | 名称和值分开显示时 |
| 结构化数据（名称+数值+百分比标记） | `GameHelp:GetPropNameAndNum(propID, propValue, nPropType)` | `{szName, value, percent}` | 需要做数值计算（如差值、累加） |
| 结构化键值表 | `GameHelp:GetPropNum(propID, propValue, bScheme, bGlobalPercentProp)` | `{[enumID]={value,percent}}` | 特殊属性会拆成多条，需遍历 |
| 只要名称不要值 | `GameHelp:GetPropNameNoValue(propID, propValue, descID, bScheme, bGlobalPercentProp)` | `string` 如"攻击" | 特殊属性可能返回完整描述 |

## 使用示例

### 场景1：简单显示属性描述（最常用）

配置表中 `PropValue1(list;int)` 解析后为 `{22, 10}` 或 `{22, 10, 1}`（3元素时第三个为 propType）：
- `[1]`=propID, `[2]`=propValue, `[3]`=propType（可选，1=全局百分比属性）

```lua
-- cfg.PropValue1 = {22, 10}  -- 攻击+10（普通属性，2元素）
-- cfg.PropValue1 = {53, 500, 1}  -- 伤害加成+5.00%（百分比属性，3元素）
local tProp = cfg.PropValue1
local szDesc = GameHelp:GetPropDesc(tProp[1], tProp[2], 0, true, tProp[3] == 1)
```

### 场景2：属性有等级增量，需计算当前值

```lua
-- 基础值 PropValue、每级增量 PropDelta，当前等级 nLevel
local nBaseVal  = cfg.PropValue1[2]   -- 基础值
local nDeltaVal = cfg.PropDelta1[2]   -- 每级增量
local nCurVal   = nBaseVal + (nLevel - 1) * nDeltaVal
local szDesc = GameHelp:GetPropDesc(cfg.PropValue1[1], nCurVal, 0, true)
```

### 场景3：计算升级前后属性差值

```lua
local tCur  = GameHelp:GetPropNameAndNum(nPropID, nCurVal, 0)
local tNext = GameHelp:GetPropNameAndNum(nPropID, nNextVal, 0)
local nDiff = tNext.value - tCur.value
local szPercent = tCur.percent == 1 and "%" or ""
-- 显示: "攻击 100 → 110 (+10)"
```

### 场景4：全局百分比属性

```lua
-- 来自 SpecialPowerProp.csv 的属性，第5个参数传 true
local szDesc = GameHelp:GetPropDesc(nPropID, nPropVal, 0, true, true)
-- 结果: "伤害加成+5.00%"
```

### 场景5：遍历多条属性（如PropValue1~6，支持百分比属性）

```lua
local tParts = {}
for i = 1, 6 do
    local tProp = cfg["PropValue" .. i]
    if not tProp or #tProp < 2 then break end
    local szDesc = GameHelp:GetPropDesc(tProp[1], tProp[2], 0, true, tProp[3] == 1)
    if szDesc then
        table.insert(tParts, szDesc)
    end
end
local szAllDesc = table.concat(tParts, "\n")
```

## 注意事项

- `GetPropDesc` / `GetPropNum` 等内部自动处理**特殊属性**（暴击+暴击伤害等多重属性）、**百分比属性**（自动/100加%）、**被动属性**，调用方不需要额外判断
- **bScheme 参数**：CSV 配置表中的 propID 是策划ID，必须传 `bScheme=true`；如果是从人物属性枚举获取的，传 `false`
- 不要自己写 `string.format("%s+%d", name, value)` 这种拼接，因为会漏掉百分比、符号、特殊属性等处理
