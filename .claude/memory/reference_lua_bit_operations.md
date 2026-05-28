---
name: 服务器 Lua 位运算正确方法
description: 服务器 Lua 位移用 lua_NumberShiftR/L，位与用 lua_NumberAndValue，位或用 lua_NumberOrTo，设 bit 段用差值加法模式
type: reference
---

## 正确方法（必须使用）

| 用途 | 函数 | 说明 |
|------|------|------|
| 右移 | `lua_NumberShiftR(value, n)` | 逻辑右移 n 位 |
| 左移 | `lua_NumberShiftL(value, n)` | 逻辑左移 n 位 |
| 位与取值 | `lua_NumberAndValue(value, mask)` | 返回数值结果 (value & mask) |
| 位与判断 | `lua_NumberAnd(value, mask)` | 返回布尔，用于 if 判断 |
| 位或置位 | `lua_NumberOrTo(value, bits)` | 返回 value \| bits |
| 位清除 | `lua_NumberUnOrTo(value, bits)` | 清除指定位（NOT+AND 组合） |

## 错误方法（禁止使用）

| 错误名称 | 正确替代 |
|---------|---------|
| `lua_Rshift` | `lua_NumberShiftR` |
| `lua_Lshift` | `lua_NumberShiftL` |
| `lua_NumberOr` | `lua_NumberOrTo` |
| `lua_NumberNot` | 改用差值加法模式或 `lua_NumberUnOrTo` |

## 设置 Bit 段的标准模式（差值加法）

```lua
-- 设置某几bit的值
function SetStatus(nAll, nIndex, nStatus, nOffset, nAndValue)
    local nShift = nOffset * (nIndex - 1)
    local temp = lua_NumberShiftR(nAll, nShift)
    local nLastSub = lua_NumberAndValue(temp, nAndValue)
    local nAddSub = lua_NumberShiftL(nStatus - nLastSub, nShift)
    return nAll + nAddSub
end
```

## 读取 Bit 段的标准模式

```lua
-- 读取某几bit的值
function GetStatus(nAll, nIndex, nOffset, nAndValue)
    local nShift = nOffset * (nIndex - 1)
    if nIndex > 1 then
        nAll = lua_NumberShiftR(nAll, nShift)
    end
    return lua_NumberAndValue(nAll, nAndValue)
end
```

## 参考文件
- `Bin/Server/Data/Lua/ChargeLuxuryGifts/SelfHelpGift.lua` — 标准位操作模式
- `Bin/Server/Data/Lua/Accumulate/LingYuShopServer.lua` — 单位标记模式
- `Bin/Server/Data/Lua/ChargeLuxuryGifts/ZhaoCaiMiaoMiaoServer.lua` — 多bit状态模式
