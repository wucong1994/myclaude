---
name: part-protocol
description: 编写 Part 部件的 ImportBuildContext 解析协议数据时使用——列出 rktBinaryReader 读取接口和 ReadStruct 用法，避免手动逐字段读取
---

# Part 协议数据解析规范

## 解析方式决策

| 场景 | 方式 | 说明 |
|------|------|------|
| 协议结构体已在 AllProtocol.lua 中生成 | `reader:ReadStruct("结构体名")` | **优先使用**，自动按协议定义解析 |
| 协议结构体已生成 + 批量读取 | `reader:ReadStructList("结构体名", count)` | 一次读 N 个结构体 |
| 协议有自动生成的 To_ 函数 | `To_SMsgBuildXxxPart_ZC(reader)` | 整包解析，返回完整 table |
| 以上都不可用（协议未生成） | 手动 `reader:ReadUInt()` 等 | 临时方案，协议生成后替换 |

## ReadStruct（推荐）

```lua
-- 读取单个结构体（字段名与协议定义一致）
local tData = reader:ReadStruct("SCustomBroadcastGroupData")
-- tData.dwGroupID, tData.dwActiveSuitID 等直接使用

-- 读取N个结构体
local tList = reader:ReadStructList("SCustomBroadcastInfo", dwCount)
for _, tSub in ipairs(tList) do
    -- tSub.dwGroupID, tSub.dwTypeID 等
end
```

**注意：** `ReadStruct` 依赖 AllProtocol.lua 中的结构体定义。如果结构体未生成会报错 `Can't found Protocol Struct`。

## ImportBuildContext 标准写法

```lua
-- 对应 SMsgBuildXxxPart_ZC 结构：
-- DWORD dwCount;
-- SXxxData tDataList[0];
function XxxPart:ImportBuildContext(reader, len)
    local dwCount = reader:ReadUInt()

    for i = 1, dwCount do
        local tData = reader:ReadStruct("SXxxData")
        if tData then
            self.m_tDataMap[tData.dwID] = tData
        end
    end
end
```

## BYTE 类型布尔值转换

协议中 `BYTE bXxx` 字段 ReadStruct 后是 number（0或1），需手动转 bool：

```lua
local tSub = reader:ReadStruct("SMyInfo")
tSub.bFlag = (tSub.bFlag or 0) ~= 0  -- number → bool
```

## rktBinaryReader 手动读取接口

仅在结构体未生成时临时使用：

| 接口 | C++ 类型 | Lua 返回值 |
|------|---------|-----------|
| `reader:ReadUInt()` | DWORD / unsigned int | number |
| `reader:ReadInt()` | int | number |
| `reader:ReadByte()` | BYTE | number |
| `reader:ReadShort()` / `reader:ReadUInt16()` | short / WORD | number |
| `reader:ReadFloat()` | float | number |
| `reader:ReadString()` | tchar[] / char[] | string |
| `reader:ReadBool()` | bool | boolean |
| `reader:ReadInt64()` | int64 | int64 |

批量读取：`reader:ReadUIntArray(count)` / `reader:ReadIntArray(count)` 等，返回 table。

## To_ 自动生成函数

部分协议会自动生成 `To_SMsgXxx(reader)` 全局函数，一次解析整包：

```lua
function XxxPart:ImportBuildContext(reader, len)
    local msg = To_SMsgBuildXxxPart_ZC(reader)
    self.m_nValue = msg.nValue
    -- msg 的字段名与协议定义一致
end
```

## 注意事项

- **优先用 ReadStruct/ReadStructList**，不要手动逐字段读取
- 字段名与协议结构体定义**完全一致**（大小写敏感）
- BYTE 布尔值需 `~= 0` 转换
- `ReadStruct` 依赖协议生成，未生成时临时用手动读取并标注 TODO
- `reader:GetPosition()` / `reader:GetLength()` 可用于边界检查
