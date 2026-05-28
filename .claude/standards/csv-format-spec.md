# LONGWU项目CSV配置表规范

## 文件格式规范

### 基本结构

CSV文件必须遵循以下格式：

```
第1行: 中文注释行（各列的中文名称和详细说明）
第2行: 英文字段名行（C++代码中的字段名）
第3行: 数据类型行（各字段的数据类型）
第4行起: 数据行（实际的数据内容）
```

### 分隔符规范

- **列分隔符**: 使用竖线 `|` 分隔各列
- **列表分隔符**: 使用分号 `;` 分隔列表元素
- **键值对分隔符**: 使用分号 `;` 分隔键值对中的键和值

## 字段定义规范

### 第2行 - 英文字段名

格式: `#$FieldName(key)` 或 `FieldName(key)` 或 `FieldName`

- **第一个主键字段**: 使用 `#` 开头，字段名后加上 `(key)` 标记，如 `#$nID(key)`
- **其他主键字段**: 直接写字段名后加上 `(key)` 标记，如 `nSmeltLV(key)`（不需要#号）
- **普通字段**: 直接写字段名即可，如 `szName`

**示例**:
```csv
#$nID(key),nSmeltLV(key),szName,Value1(list;int),[]
int,int,string,string,string
```

**重要**:
- 复合主键时，只有第一个字段需要 `#` 前缀
- 其他主键字段只需要 `(key)` 标记即可

### 第3行 - 数据类型

支持的数据类型:
- `int` - 整数类型
- `string` - 字符串类型
- `bool` - 布尔类型（0/1）
- `list;type` - 列表类型，格式为 `列表元素类型`
- `float` - 浮点类型

**类型说明**:
- `list;int`: 整数列表，格式如 `1;2;3;4`
- `list;string`: 字符串列表，格式如 `item1;item2;item3`

## 常用数据模式

### 1. 属性列表模式

用于存储多个属性（类型;数值）:

```csv
属性(属性类型;数值),属性(属性类型;数值),属性(属性类型;数值)
Prop1(list;int),Prop2(list;int),Prop3(list;int)
int,string,string
8;120,22;60,49;30
```

**解析规则**:
- 每个属性格式: `类型ID;数值`
- 多个属性用分号分隔
- 例如: `8;120,22;60,49;30` 表示:
  - 属性1: 类型8，数值120
  - 属性2: 类型22，数值60
  - 属性3: 类型49，数值30

### 2. 装备列表模式

用于存储多个装备ID:

```csv
装备列表(13个位置 用0表示该位置不显示装备)
EquipList(list;int)
int
28001;28002;28003;28004;28005;28006;28007;28008;0;0;0;0;0
```

### 3. 坐标字符串模式

用于存储坐标信息:

```csv
怪物坐标
Position(string)
int
70;13;70
```

### 4. 奖励物品模式

用于存储奖励物品:

```csv
奖励
Reward(string)
string
2413;1;2234;1
```

**解析规则**: `物品ID1;数量1;物品ID2;数量2...`

## 特殊列规范

### 1. 删除列

**强制要求**: 每个CSV表最后一列必须是"删除"列

```csv
字段1,字段2,字段3,删除
Field1,Field2,Field3,[]
int,int,int,string
1,2,3,删除
```

- 第2行标记为 `[]`
- 第3行类型为 `string`
- 数据行为固定字符串 `删除`

### 2. 可选字段

如果某个字段在某些行可能为空，在类型行标记为 `null`:

```csv
字段1,字段2,字段3,字段4
Field1,Field2,Field3,Field4
int,int,int,string
1,2,3,值
4,5,6,删除
```

或者标记为 `Type(null)`:
```csv
属性类型4(null),属性数值4(null)
Type4(null),Value4(null)
int,int
22,20,,,,,
```

## 完整示例

### 示例1: 简单配置表

```csv
装备位置,强化等级,消耗材料物品ID,消耗材料数量,属性类型1,属性数值1,删除
#$nPlace(key),nSmeltLV(key),nGoodID,nGoodNum,wPropID1,nPropValue1,[]
int,int,int,int,int,int,string
189,1,19415,10,22,3,删除
189,2,19415,10,22,7,删除
189,3,19415,10,22,10,删除
```

### 示例2: 属性列表表

```csv
装备位置,装备品质,装备星级,属性类型1,属性数值1,属性类型2,属性数值2,属性类型3,属性数值3,属性类型4(null),属性数值4(null),战力值,删除
#$nPlace(key),nQuality(key),nStar(key),Type1,Value1,Type2,Value2,Type3,Value3,Type4(null),Value4(null),nPower,[]
int,int,int,int,int,int,int,int,int,int,int,string
400,4,0,22,192,49,128,51,80,,,,,6720,删除
400,4,3,22,240,49,160,51,100,,,,,8400,删除
```

**注意**: 复合主键只有第一个字段需要 `#` 前缀

### 示例3: 组合主键表

```csv
索引,组合ID,组合名字,品质,星级,装备列表,删除
#$nIndex(key),nCombinationID,szCombinationName,nQuality,nStarLv,EquipList(list;int),[]
int,int,string,int,int,string,string
1,401,[1]九炎·外,5,10,28001;28002;28003;28004;28005;28006;28007;28008;0;0;0;0;0,删除
2,402,[2]炎魔·外,5,20,28001;28002;28003;28004;28005;28006;28007;28008;0;0;0;0;0,删除
```

### 示例4: 复杂属性表

```csv
等级,显示阶级,阶级,星级,所需物品ID,每次消耗物品数量,属性(属性类型;数值),属性(属性类型;数值),属性(属性类型;数值),战斗力,删除
#$nLevel(key),szShowLevel,nStage,nStageLevel,nGoodsID,nGoodsNum,Value1(list;int),Value2(list;int),Value3(list;int),nPower,[]
int,string,int,int,int,int,string,string,string,int,string
1,独幽 1/3阶,1,0,2372,2,8;0,22;0,49;0,0,删除
2,独幽 1/3阶,1,1,2372,2,8;120,22;12,49;3,600,删除
```

## 命名规范

### 文件命名

- 使用英文驼峰命名: `AchievementTarget.csv`
- 使用下划线分隔单词: `Badge_Smelt.csv`（不推荐）

### 字段命名

- 整数: `n` 开头，如 `nID`, `nLevel`, `nValue`
- 字符串: `sz` 开头，如 `szName`, `szDesc`
- 布尔: `b` 开头，如 `bActive`, `bDefault`
- DWORD: `dw` 开头，如 `dwID`, `dwTypeID`
- WORD: `w` 开头，如 `wPropID`

### 中文注释

- 使用清晰的中文描述
- 可以包含详细说明和单位
- 例如: `装备位置（外圈：189-196 内圈：197-200 核心：201）`

## 数据约束

### 1. 主键约束

- 主键字段的值必须唯一
- 复合主键的组合值必须唯一

### 2. 数据类型约束

- `int` 类型必须是整数
- `string` 类型可以是任意字符（除分隔符外）
- `bool` 类型只能是 0 或 1

### 3. 列表格式约束

- 列表元素用分号 `;` 分隔
- 不能包含连续的分号 `;;`
- 空列表可以不填或只填一个空字符串

## 常见错误

### 错误1: 缺少删除列

```csv
# 错误
#$nID,szName,nLevel
int,string,int
1,名称,1

# 正确
#$nID,szName,nLevel,删除
int,string,int,string
1,名称,1,删除
```

### 错误2: 列表格式错误

```csv
# 错误 - 使用了逗号分隔
#$nID,AttrList(list;int)
int,string
1,1,2,3,4

# 正确 - 使用分号分隔
#$nID,AttrList(list;int)
int,string
1,1;2;3;4
```

### 错误3: 数据类型不匹配

```csv
# 错误 - Level列填了字符串
#$nID,szName,nLevel
int,string,int
1,名称,十级

# 正确
#$nID,szName,nLevel
int,string,int
1,名称,10
```

### 错误4: 主键重复

```csv
# 错误 - nID重复
#$nID,szName,删除
int,string,string
1,名称1,删除
1,名称2,删除

# 正确
#$nID,szName,删除
int,string,string
1,名称1,删除
2,名称2,删除
```

## 最佳实践

1. **文件编码**: 使用 UTF-8 编码（带BOM或无BOM均可）
2. **字段顺序**: 主键字段放在前面
3. **注释清晰**: 中文注释要详细，包含单位和取值范围
4. **类型准确**: 数据类型定义要准确，避免隐式转换
5. **空值处理**: 可选字段在数据行中留空
6. **列表展开**: 长列表适当换行，提高可读性
7. **命名统一**: 遵循项目命名规范
8. **删除标记**: 每行数据必须有"删除"列的值

## 工具支持

项目可能提供以下工具来处理CSV文件:

1. **CSV验证工具**: 检查格式是否符合规范
2. **CSV转C++工具**: 将CSV转换为C++结构体和加载代码
3. **CSV转Lua工具**: 将CSV转换为Lua配置表
4. **CSV编辑器**: 专门的CSV编辑工具

## C++ 读表代码规范

### 1. 文件位置与命名

**源文件**: `Server/<ModuleName>Server/Src/Scheme<TableName>.cpp`  
**头文件**: `Server/<ModuleName>Server/Src/Scheme<TableName>.h`

### 2. 类定义规范

```cpp
// Scheme<TableName>.h
#pragma once
#include "ISchemeUpdateSink.h"
#include "CustomBroadcastDef.h"  // 数据定义头文件

class CScheme<TableName> : public ISchemeUpdateSink
{
public:
    CScheme<TableName>(void);
    virtual ~CScheme<TableName>(void);

    // ISchemeUpdateSink 接口
    virtual bool OnSchemeLoad(SCRIPT_READER reader, const char* szFileName);
    virtual bool OnSchemeUpdate(SCRIPT_READER reader, const char* szFileName);

    // 数据查询接口（根据业务需要添加）
    const S<TableName>Scheme* GetScheme(DWORD dwKey) const;

private:
    // 实际读取函数
    bool OnLoad<TableName>(ICSVReader* pCSVReader, const char* szFileName);
    
    // 清空数据
    void ClearScheme(void);

private:
    // 数据存储容器
    std::map<DWORD, S<TableName>Scheme> m_mapScheme;
};
```

### 3. 读取函数实现规范

#### 3.1 入口函数

```cpp
bool CScheme<TableName>::OnSchemeLoad(SCRIPT_READER reader, const char* szFileName)
{
    // 检查文件名是否匹配
    if (strcmp(szFileName, "Scp/<TableName>.csv") != 0)
    {
        return true;  // 不匹配时返回true，让其他模块处理
    }

    // 清空旧数据
    ClearScheme();

    ICSVReader* pCSVReader = reader.pCSVReader;
    if (pCSVReader == NULL)
    {
        return false;
    }

    return OnLoad<TableName>(pCSVReader, szFileName);
}

bool CScheme<TableName>::OnSchemeUpdate(SCRIPT_READER reader, const char* szFileName)
{
    return OnSchemeLoad(reader, szFileName);
}
```

#### 3.2 实际读取函数 - 使用列索引递增模式

**强制使用列索引递增方式读取，禁止使用硬编码列号！**

```cpp
bool CScheme<TableName>::OnLoad<TableName>(ICSVReader* pCSVReader, const char* szFileName)
{
    if (pCSVReader == NULL)
    {
        return false;
    }

    // 获取数据行数
    int nRecordCount = pCSVReader->GetRecordCount();
    
    for (int nRow = 0; nRow < nRecordCount; ++nRow)
    {
        int nCol = 0;  // 列索引起始值
        
        S<TableName>Scheme scheme;
        memset(&scheme, 0, sizeof(scheme));

        // === 读取主键字段 ===
        scheme.dwID = (DWORD)pCSVReader->GetInt(nRow, nCol++);
        
        // === 读取整数字段 ===
        scheme.nLevel = pCSVReader->GetInt(nRow, nCol++);
        scheme.dwType = (DWORD)pCSVReader->GetInt(nRow, nCol++);
        
        // === 读取字符串字段 ===
        char szBuffer[256] = {0};
        int nLen = pCSVReader->GetString(nRow, nCol++, szBuffer, sizeof(szBuffer));
        if (nLen <= 0)
        {
            // 处理空字符串或错误
            szBuffer[0] = '\0';
        }
        strncpy(scheme.szName, szBuffer, sizeof(scheme.szName) - 1);
        
        // === 读取布尔字段 ===
        scheme.bActive = (pCSVReader->GetInt(nRow, nCol++) != 0);
        
        // === 读取列表字段（分号分隔的字符串）===
        char szListBuffer[512] = {0};
        pCSVReader->GetString(nRow, nCol++, szListBuffer, sizeof(szListBuffer));
        ParseIntList(szListBuffer, scheme.arrValues, MAX_COUNT);

        // 存储数据
        m_mapScheme[scheme.dwID] = scheme;
    }

    return true;
}
```

### 4. 关键规则

#### 4.1 必须使用列索引递增

```cpp
// ✅ 正确做法
int nCol = 0;
scheme.dwID = (DWORD)pCSVReader->GetInt(nRow, nCol++);
scheme.nLevel = pCSVReader->GetInt(nRow, nCol++);
scheme.nValue = pCSVReader->GetInt(nRow, nCol++);

// ❌ 错误做法 - 硬编码列号
scheme.dwID = (DWORD)pCSVReader->GetInt(nRow, 0);
scheme.nLevel = pCSVReader->GetInt(nRow, 1);
scheme.nValue = pCSVReader->GetInt(nRow, 2);
```

**原因**:
- 便于维护：CSV列顺序变化时只需调整代码读取顺序，不需要修改所有列号
- 减少错误：避免列号计算错误导致数据错位
- 易于检查：一眼就能看出是否漏读了某列

#### 4.2 字符串读取规范

```cpp
// ✅ 正确做法
char szBuffer[256] = {0};
int nLen = pCSVReader->GetString(nRow, nCol++, szBuffer, sizeof(szBuffer));
if (nLen > 0)
{
    strncpy(scheme.szName, szBuffer, sizeof(scheme.szName) - 1);
}

// ❌ 错误做法 - 不提供默认值
char szBuffer[256];
pCSVReader->GetString(nRow, nCol++, szBuffer, sizeof(szBuffer));  // 可能不初始化

// ❌ 错误做法 - 缓冲区溢出
char szBuffer[32];
pCSVReader->GetString(nRow, nCol++, szBuffer, 1000);  // bufLen大于实际大小
```

#### 4.3 整数类型转换

```cpp
// ✅ 正确做法 - 明确类型转换
scheme.dwID = (DWORD)pCSVReader->GetInt(nRow, nCol++);
scheme.wLevel = (WORD)pCSVReader->GetInt(nRow, nCol++);
scheme.nValue = pCSVReader->GetInt(nRow, nCol++);

// ❌ 错误做法 - 隐式转换可能导致警告
scheme.dwID = pCSVReader->GetInt(nRow, nCol++);  // int转DWORD
```

#### 4.4 属性值解析（使用 SPropContext）

```cpp
// ✅ 正确做法 - 使用项目通用结构 SPropContext
#include "DEntityBuildMsg.h"

struct SPropContext
{
    WORD wPropID;      // 属性ID
    int  nPropValue;   // 属性值
    BYTE byDescType;   // 属性描述类型
};

// 解析属性值字符串（格式: "类型;数值"）
bool ParsePropValue(const char* szValue, WORD& wPropID, int& nPropValue)
{
    if (szValue == NULL || szValue[0] == '\0')
    {
        wPropID = 0;
        nPropValue = 0;
        return true;
    }

    const char* pDelim = strchr(szValue, ';');
    if (pDelim == NULL)
    {
        wPropID = 0;
        nPropValue = atoi(szValue);
        return true;
    }

    char szType[32] = {0};
    int nLen = (int)(pDelim - szValue);
    if (nLen >= sizeof(szType)) nLen = sizeof(szType) - 1;
    strncpy(szType, szValue, nLen);
    
    wPropID = (WORD)atoi(szType);
    nPropValue = atoi(pDelim + 1);

    return true;
}

// ❌ 错误做法 - 自定义属性结构
struct SMyAttrValue  // 不要这样做！
{
    DWORD dwAttrType;
    DWORD dwAttrValue;
};
```

#### 4.5 数据存储容器

```cpp
// ✅ 正确做法 - 使用 std::map 存储，支持快速查找
std::map<DWORD, S<TableName>Scheme> m_mapScheme;

// 插入数据
m_mapScheme[scheme.dwID] = scheme;

// 查询数据
const S<TableName>Scheme* GetScheme(DWORD dwID) const
{
    std::map<DWORD, S<TableName>Scheme>::const_iterator it = m_mapScheme.find(dwID);
    if (it != m_mapScheme.end())
    {
        return &it->second;
    }
    return NULL;
}

// ❌ 错误做法 - 使用 vector 存储，查找效率低
std::vector<S<TableName>Scheme> m_vecScheme;
```

### 5. 完整示例

```cpp
// SchemeArtifactTrain.h
#pragma once
#include "ISchemeUpdateSink.h"
#include "ArtifactTrainDef.h"

class CSchemeArtifactTrain : public ISchemeUpdateSink
{
public:
    CSchemeArtifactTrain();
    virtual ~CSchemeArtifactTrain();

    virtual bool OnSchemeLoad(SCRIPT_READER reader, const char* szFileName);
    virtual bool OnSchemeUpdate(SCRIPT_READER reader, const char* szFileName);

    const SArtifactTrainScheme* GetScheme(DWORD dwArtifactID, DWORD dwLevel) const;

private:
    bool OnLoadArtifactTrain(ICSVReader* pCSVReader, const char* szFileName);
    void ClearScheme();
    bool ParsePropValue(const char* szValue, WORD& wPropID, int& nPropValue);

private:
    // 复合主键: ArtifactID + Level
    std::map<DWORD, std::map<DWORD, SArtifactTrainScheme>> m_mapScheme;
};
```

```cpp
// SchemeArtifactTrain.cpp
bool CSchemeArtifactTrain::OnLoadArtifactTrain(ICSVReader* pCSVReader, const char* szFileName)
{
    int nRecordCount = pCSVReader->GetRecordCount();
    
    for (int nRow = 0; nRow < nRecordCount; ++nRow)
    {
        int nCol = 0;
        SArtifactTrainScheme scheme;
        memset(&scheme, 0, sizeof(scheme));

        // 读取字段
        scheme.dwArtifactID = (DWORD)pCSVReader->GetInt(nRow, nCol++);
        scheme.dwLevel = (DWORD)pCSVReader->GetInt(nRow, nCol++);
        
        // 读取属性（使用 SPropContext）
        char szProp[64] = {0};
        for (int i = 0; i < MAX_ARTIFACT_PROP_COUNT; ++i)
        {
            pCSVReader->GetString(nRow, nCol++, szProp, sizeof(szProp));
            ParsePropValue(szProp, scheme.arrProps[i].wPropID, scheme.arrProps[i].nPropValue);
        }
        
        scheme.dwPower = (DWORD)pCSVReader->GetInt(nRow, nCol++);
        
        // 跳过删除列
        nCol++;

        // 存储
        m_mapScheme[scheme.dwArtifactID][scheme.dwLevel] = scheme;
    }

    return true;
}
```

### 6. 常见错误与解决

| 错误类型 | 错误示例 | 正确做法 |
|---------|---------|---------|
| 硬编码列号 | `GetInt(nRow, 3)` | `nCol++` |
| 未检查文件匹配 | 直接读取 | `if (strcmp(szFileName, "Scp/Xxx.csv") != 0) return true;` |
| 未清空旧数据 | 直接插入 | 先调用 `ClearScheme()` |
| 未初始化buffer | `char buf[256];` | `char buf[256] = {0};` |
| 自定义属性结构 | `struct SMyAttr{...}` | 使用 `SPropContext` |
| 返回false不匹配 | `return false;` | `return true;` |

### 7. 检查清单

新增配置表时，按以下清单检查：

- [ ] CSV文件格式正确（3行表头 + 数据行）
- [ ] 最后一列是"删除"列
- [ ] 主键字段标记了 `(key)`
- [ ] 字符串内容不包含英文逗号
- [ ] 数据定义结构体在 `CommonMsg/<TableName>Def.h`
- [ ] 使用 `SPropContext` 定义属性值
- [ ] 读取函数使用列索引递增 `nCol++`
- [ ] 使用 `GetRecordCount()` 获取行数
- [ ] 不匹配的文件返回 `true` 而不是 `false`
- [ ] 字符串读取时初始化buffer

## 扩展阅读

- 参考现有CSV文件: `d:\LW20170101\Bin\Server\Data\Scp\AchievementTarget.csv`
- 配置加载机制: 参见 `SchemeCenter` 相关代码
- 数据定义文件: 参见 `CommonMsg/CustomBroadcastDef.h`
- 读表示例: 参见 `Server/ZoneServer/Src/SchemeMapInfo.cpp`
