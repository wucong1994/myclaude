---
name: csv-fields
description: 在逻辑代码中读取 CSV 字段时使用——说明字段声明格式、类型解析规则和 GetSchemeInfo 正确用法，避免字段名写错或类型用错
---

# CSV 字段读取规范

## 字段声明格式（第2行）

CSV 第2行声明字段，解析规则来自 `CsvParser.lua`：

| 声明写法 | 含义 | Lua 中的类型 |
|---------|------|------------|
| `#$fieldName(key)` | 第一个主键 | 按第3行类型 |
| `fieldName(key)` | 后续主键 | 按第3行类型 |
| `fieldName` | 普通字段 | 按第3行类型 |
| `fieldName(null)` | 可为空字段，空串时该字段不存在 | 按第3行类型或nil |
| `fieldName(list;int)` | 分号分隔整数列表 | `{1, 2, 3}` |
| `fieldName(list;string)` | 分号分隔字符串列表 | `{"a", "b"}` |
| `[]` | 删除标记列，忽略 | — |

## 第3行类型 → Lua 实际值

| CSV类型 | Lua 值 | 空串时 |
|--------|--------|-------|
| `int` | `number`（tonumber，失败返回0） | `0` |
| `float` | `number` | `0` |
| `long` | `number`（tointeger） | `0` |
| `bool` | `boolean`（`"0"`/`"false"`/`""`→false，其余→true） | `false` |
| `string` | `string` | `""` |

## GetSchemeInfo 调用规则

主键按声明顺序传参，有几个 `(key)` 就传几个参数：

```lua
-- 单主键
local cfg = IGame.rktScheme:GetSchemeInfo(CSV_CONST, key1)

-- 双主键
local cfg = IGame.rktScheme:GetSchemeInfo(CSV_CONST, key1, key2)

-- 三主键
local cfg = IGame.rktScheme:GetSchemeInfo(CSV_CONST, key1, key2, key3)
```

返回值是该行的 table，字段名即为第2行声明的名称（不含括号内容）。

## list 字段的读取

`(list;int)` 字段解析后是 **数组 table**，按序访问：

```lua
local cfg = IGame.rktScheme:GetSchemeInfo(SOME_CSV, id)
-- 字段声明: PropValue1(list;int)，CSV 值 "22;10"
-- cfg.PropValue1 == {22, 10}
local nAttrID = cfg.PropValue1[1]   -- 22
local nValue  = cfg.PropValue1[2]   -- 10
```

## null 字段的读取

`(null)` 字段在 CSV 值为空时**不存在于 table 中**（不是 nil，是根本没有这个 key）：

```lua
-- 必须用 and 或先判断
local szDesc = cfg.szDesc or ""     -- 安全写法
```

## 多主键 CSV 的查询策略

当 CSV 有多个 `(key)` 且**其中部分 key 是配置数据本身**（如 nLevelBegin、nLevelEnd），不能用具体数值作为固定查询参数，否则 CSV 数据变动后代码逻辑失效。

**错误做法**（把配置值 1/10 写死进代码）：
```lua
-- nLevelBegin=1, nLevelEnd=10 是CSV数据，随时可能变
IGame.rktScheme:GetSchemeInfo(ATTR_GROUP_CSV, dwAttrGroupID, 1, 10)
```

**正确做法**（按业务 key 遍历全表建缓存，懒加载）：
```lua
local m_tCache = {}

function Module:GetAttrGroupCfg(dwAttrGroupID)
    if not next(m_tCache) then
        local tAll = IGame.rktScheme:GetSchemeTable(ATTR_GROUP_CSV)
        if tAll then
            for _, row in pairs(tAll) do
                if row.dwAttrGroupID then
                    m_tCache[row.dwAttrGroupID] = row
                end
            end
        end
    end
    return m_tCache[dwAttrGroupID]
end
```

**原则**：代码中只能用**业务语义 key**（如 ID、类型），不得把 CSV 中的具体数据值硬编码为查询参数。

所有 CSV 名称常量定义在 `Lua/Client/Scheme/DSchemeNameDef.lua`，命名规则：`模块名_子表名_CSV`（全大写）。

代码中**只用常量名**，禁止写裸字符串：

```lua
-- 正确
local cfg = IGame.rktScheme:GetSchemeInfo(CUSTOM_BROADCAST_CSV, dwGroupID, dwTypeID)

-- 错误
local cfg = IGame.rktScheme:GetSchemeInfo("CustomBroadcast", dwGroupID, dwTypeID)
```

## 新增 CSV 文件的转表注册

新建 CSV 后必须在 `../editordata/LoginCsvFileList.txt` 中按字母序添加文件名，否则不会转表：
```
CustomBroadcast.csv
CustomBroadcastAttrGroup.csv
```

## CSV string 字段的本地化

CSV 中的 `string` 类型字段（如 szName、szDesc 等中文文本）在**转表工具生成时已完成本地化处理**，代码中直接使用，**禁止**再包裹 `_GT()`：

```lua
-- 正确：CSV 字符串直接用
local szName = cfg.szTypeName
local szDesc = StrsCat(cfg.szDefaultFormat, szArg1, szArg2)

-- 错误：重复本地化
local szName = _GT(cfg.szTypeName)
```
