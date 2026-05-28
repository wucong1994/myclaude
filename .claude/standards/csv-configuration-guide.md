# CSV配置表创建规范与技能指南

## 一、CSV配置文件结构规范

### 1.1 标准三行表头格式

LONGWU项目中的CSV配置文件采用**三行表头**的标准格式：

```csv
第1行：中文注释说明行
第2行：字段定义行（带#$前缀）
第3行：字段类型行
第4行及以后：数据行
```

#### 示例：SkillHeart.csv（技能心法配置）

```csv
职业(0真武 1灵心 2天羽 3玄宗 4长歌),流派,序号,心法ID,心法名,备注,所属角色技能心法,心法分组,解锁需要角色等级,解锁需要技能等级,界面排序序号,图标路径,删除
#$nVoc(key),nLiuPai(key),nIndex(key),nID,strName,strTips,nIndexSkill,nGroupID,nActorLv,nSkillLv,nIndexShow,strIcon,[]
int,int,int,int,string,string,int,int,int,int,int,string,string
0,1,1,1001,星风·夕下行云,[注]星风_真武流派1技能1-落日枪法,1,1,110,100,1,SkillHeart/xinfa_tubiao2.png,删除
```

### 1.2 简化格式（部分配置）

某些简单配置可以省略字段定义行：

```csv
第1行：字段描述行
第2行：字段类型行
第3行及以后：数据行
```

#### 示例：SkillGalaxyProp.csv（星器属性配置）

```csv
数据类型,说明,数据id,增幅值,抵抗值,参数1,参数2,参数3,删除
int,string,int,int,int,int,int,int,string
0,[注]星器攻击参数,1,0,0,25,2000,,删除
```

## 二、字段定义规范

### 2.1 字段定义行格式

字段定义行以 `#$` 开头，格式为：

```
#$字段名(修饰符),字段名(修饰符),...
```

### 2.2 常用修饰符

| 修饰符 | 说明 | 示例 |
|--------|------|------|
| `(key)` | 主键标识，可以有多个主键 | `#$nSkillID(key),SkillSubID(key)` |
| `(list;类型)` | 列表类型，数据用分号分隔 | `Button1(list;int)` |
| `(dict;类型;类型)` | 字典类型，数据用分号分隔 | `Combo(dict;int;int)` |
| `[]` | 空修饰符，通常用于删除标记列 | `[]` |
| 无修饰符 | 普通字段 | `strName` |

### 2.3 字段命名规范

- **整数字段**：以 `n` 或 `dw` 开头，如 `nID`、`dwLevel`
- **字符串字段**：以 `str` 或 `sz` 开头，如 `strName`、`szDesc`
- **布尔字段**：以 `b` 或 `is` 开头，如 `bEnabled`、`isInvincible`
- **浮点字段**：以 `f` 开头，如 `fSpeed`
- **列表字段**：建议加 `list` 标记，如 `arrProps(list;int)`

## 三、数据类型定义

### 3.1 基本数据类型

| 类型 | 说明 | 示例 |
|------|------|------|
| `int` | 整数类型 | `int` |
| `string` | 字符串类型 | `string` |
| `float` | 浮点数类型 | `float` |
| `bool` | 布尔类型 | `bool` |

### 3.2 复杂数据类型

#### 列表类型 (list)

**定义**：`(list;类型)`

**数据格式**：用分号分隔，如 `1;881;1001`

**示例**：

```csv
按钮1技能（技能编号）,按钮2技能
Button1(list;int),Button2(list;int)
string,string
1;881;1001,5;941;932;936
```

#### 字典类型 (dict)

**定义**：`(dict;类型;类型)`

**数据格式**：用分号分隔，如 `1:2;5:8`

**示例**：

```csv
技能连招(1号转2号，5号转8号)
Combo(dict;int;int)
string
1:2;5:8
```

## 四、特殊字段说明

### 4.1 删除标记列

每个CSV文件通常最后一列为"删除"列：

- **表头**：`删除`
- **字段定义**：`[]`
- **字段类型**：`string`
- **数据值**：`删除`

**作用**：标记该行数据是否应该被忽略或删除

### 4.2 主键字段

主键字段用于唯一标识一行数据：

```csv
技能ID,技能等级,条件类型
#$nSkillID(key),SkillSubID(key),nCondType
int,int,int
```

**规则**：
- 一个CSV可以有多个主键字段
- 主键组合必须唯一
- 主键字段用 `(key)` 标识

### 4.3 注释字段

字段注释说明在第一行的中文说明中，可以包含：

- 字段用途说明
- 取值范围
- 特殊标记说明
- 枚举值说明

**示例**：

```csv
职业(0真武 1灵心 2天羽 3玄宗 4长歌),条件类型(人物装备;宠物装备)
#$nVoc(key),nCondType
int,int
```

## 五、创建CSV配置表的完整流程

### 5.1 步骤一：定义数据结构

在 `CommonMsg/xxxDef.h` 文件中定义对应的数据结构：

```cpp
// 示例：星器攻击属性配置结构
struct stSchemeSkillGalaxy
{
    int     nParam1;
    int     nParam2;
    int     nParam3;
    int     nParam4;

    stSchemeSkillGalaxy()
    {
        memset(this, 0, sizeof(*this));
    }
};

// 主键结构
struct stSkillGalaxyCfgKey
{
    int     nID;
    WORD    nEnhanceLv;
    WORD    nAbsorbLv;

    stSkillGalaxyCfgKey()
    {
        memset(this, 0, sizeof(*this));
    }

    stSkillGalaxyCfgKey(int _nID, WORD _nEnhanceLv, WORD _nAbsorbLv)
        : nID(_nID), nEnhanceLv(_nEnhanceLv), nAbsorbLv(_nAbsorbLv)
    {
    }

    bool operator<(const stSkillGalaxyCfgKey& rhs) const
    {
        if (rhs.nID != nID)
            return nID < rhs.nID;
        if (rhs.nEnhanceLv != nEnhanceLv)
            return nEnhanceLv < rhs.nEnhanceLv;
        return nAbsorbLv < rhs.nAbsorbLv;
    }
};
```

**重要规范**：
- **必须**在结构体定义前添加 `#pragma pack(push, 1)`
- **必须**在结构体定义后添加 `#pragma pack(pop)`
- 结构体必须包含默认构造函数
- 主键结构必须实现 `<` 运算符（用于map排序）

### 5.2 步骤二：创建Scheme类

创建 `xxxScheme.h` 和 `xxxScheme.cpp` 文件：

#### xxxScheme.h

```cpp
#pragma once

#include "ISchemeEngine.h"
#include "ISchemeCenter.h"
#include "Singleton.h"

// 配置文件路径
#define MY_CONFIG_SCHEME_FILENAME    _NGT("Scp\\MyConfig.csv")

class CMyScheme : public ISchemeUpdateSink, public Singleton<CMyScheme>
{
public:
    // ISchemeUpdateSink 接口实现
    virtual bool OnSchemeLoad(ICSVReader* pCSVReader, const tchar* szFileName);
    virtual bool OnSchemeLoad(TiXmlDocument* pTiXmlDocument, const tchar* szFileName);
    virtual bool OnSchemeUpdate(ICSVReader* pCSVReader, const tchar* szFileName);
    virtual bool OnSchemeUpdate(TiXmlDocument* pTiXmlDocument, const tchar* szFileName);

    // 公共方法
    bool LoadScheme(void);
    void Close(void);
    stMyConfig* GetConfig(int nID);

    CMyScheme(void);
    virtual ~CMyScheme(void);

private:
    void Clear();

private:
    std::map<int, stMyConfig> m_scheme;  // 使用主键作为map的key
};
```

#### xxxScheme.cpp

```cpp
#include "StdAfx.h"
#include "MyScheme.h"
#include "MyDef.h"

CMyScheme::CMyScheme(void)
{
}

CMyScheme::~CMyScheme(void)
{
    Clear();
}

bool CMyScheme::LoadScheme(void)
{
    ISchemeEngine* pSchemeEngine = gZoneServiceProvider->GetSchemeEngine();
    if (pSchemeEngine == NULL)
    {
        return false;
    }

    tstring stringPath = MY_CONFIG_SCHEME_FILENAME;
    bool bResult = pSchemeEngine->LoadScheme(stringPath.c_str(), (ISchemeUpdateSink*)this);
    if (!bResult)
    {
        ErrorLn(ModuleNone, _NGT("加载配置文件失败。文件名 = ") << stringPath.c_str());
        return false;
    }

    return true;
}

void CMyScheme::Close(void)
{
    Clear();
}

void CMyScheme::Clear()
{
    m_scheme.clear();
}

bool CMyScheme::OnSchemeLoad(ICSVReader* pCSVReader, const tchar* szFileName)
{
    if (!pCSVReader || !szFileName)
        return false;

    Clear();

    int col = 0;
    const int row = pCSVReader->GetRecordCount();
    
    for (int i = 0; i < row; ++i)
    {
        col = 0;

        // 读取主键
        int nID = pCSVReader->GetInt(i, col++);

        // 检查重复
        auto itr = m_scheme.find(nID);
        if (itr != m_scheme.end())
        {
            ErrorLn(0, _NGT("【配置错误】") << MY_CONFIG_SCHEME_FILENAME 
                << _NGT(" id 重复，行号：") << (i + 2));
            return false;
        }

        // 读取数据
        stMyConfig config;
        config.nValue1 = pCSVReader->GetInt(i, col++);
        config.nValue2 = pCSVReader->GetInt(i, col++);
        config.strName = pCSVReader->GetString(i, col++);
        
        m_scheme[nID] = config;
    }

    return true;
}

bool CMyScheme::OnSchemeLoad(TiXmlDocument* pTiXmlDocument, const tchar* szFileName)
{
    return false;  // CSV配置不支持XML
}

bool CMyScheme::OnSchemeUpdate(ICSVReader* pCSVReader, const tchar* szFileName)
{
    return OnSchemeLoad(pCSVReader, szFileName);  // 热更新重新加载
}

bool CMyScheme::OnSchemeUpdate(TiXmlDocument* pTiXmlDocument, const tchar* szFileName)
{
    return false;
}

stMyConfig* CMyScheme::GetConfig(int nID)
{
    auto itr = m_scheme.find(nID);
    if (itr != m_scheme.end())
    {
        return &(itr->second);
    }
    return nullptr;
}
```

### 5.3 步骤三：创建CSV文件

在 `Bin/Server/Data/Scp/` 目录下创建CSV文件：

```csv
ID,数值1,数值2,名称,删除
#$nID(key),nValue1,nValue2,strName,[]
int,int,int,string,string
1,100,200,测试数据1,删除
2,300,400,测试数据2,删除
```

### 5.4 步骤四：集成到服务器

在服务器启动时加载配置：

```cpp
// 在 xxxServer.cpp 的初始化方法中
bool CMyServer::Init()
{
    // 加载配置
    if (!CMyScheme::getInstance().LoadScheme())
    {
        ErrorLn("加载配置失败");
        return false;
    }
    
    return true;
}
```

## 六、ICSVReader 接口使用

### 6.1 常用读取方法

```cpp
// 读取整数
int nValue = pCSVReader->GetInt(row, col);

// 读取字符串
string strValue = pCSVReader->GetString(row, col);

// 读取浮点数
float fValue = pCSVReader->GetFloat(row, col);

// 获取记录数
int nRecordCount = pCSVReader->GetRecordCount();
```

### 6.2 读取列表数据

对于 `(list;类型)` 类型的字段，需要手动解析：

```cpp
// 读取列表字符串
string strList = pCSVReader->GetString(i, col++);

// 解析列表
vector<int> vecList;
int nValue = 0;
const char* p = strList.c_str();
while (sscanf(p, "%d", &nValue) == 1)
{
    vecList.push_back(nValue);
    p = strchr(p, ';');
    if (p == NULL) break;
    p++;
}
```

### 6.3 读取字典数据

对于 `(dict;类型;类型)` 类型的字段：

```cpp
// 读取字典字符串
string strDict = pCSVReader->GetString(i, col++);

// 解析字典
map<int, int> mapDict;
int nKey = 0, nValue = 0;
const char* p = strDict.c_str();
while (sscanf(p, "%d:%d", &nKey, &nValue) == 2)
{
    mapDict[nKey] = nValue;
    p = strchr(p, ';');
    if (p == NULL) break;
    p++;
}
```

## 七、CSV配置文件命名规范

### 7.1 文件命名规则

- **格式**：`功能名.csv`
- **示例**：`Skill.csv`、`Monster.csv`、`ChargeConfig.csv`
- **路径**：`Bin/Server/Data/Scp/` 或 `Bin/Social/Data/Scp/`

### 7.2 宏定义命名

在Scheme头文件中定义文件路径宏：

```cpp
#define SKILL_GALAXYPROP_SCHEME_FILENAME    _NGT("Scp\\SkillGalaxyProp.csv")
```

## 八、高级技巧与最佳实践

### 8.1 复合主键处理

当有多个主键时，使用复合主键结构：

```cpp
struct stSkillGalaxyCfgKey
{
    int     nID;
    WORD    nEnhanceLv;
    WORD    nAbsorbLv;

    bool operator<(const stSkillGalaxyCfgKey& rhs) const
    {
        if (rhs.nID != nID)
            return nID < rhs.nID;
        if (rhs.nEnhanceLv != nEnhanceLv)
            return nEnhanceLv < rhs.nEnhanceLv;
        return nAbsorbLv < rhs.nAbsorbLv;
    }
};

// 使用
std::map<stSkillGalaxyCfgKey, stSchemeSkillGalaxy> m_scheme;
```

### 8.2 枚举值说明

在CSV第一行的中文注释中说明枚举值：

```csv
职业(0真武 1灵心 2天羽 3玄宗 4长歌),货币类型（1 CNY 2 TWD 3 USD）
#$nVocation(key),nCurrencyType
int,int
```

### 8.3 多值字段处理

对于需要配置多个值的字段，使用列表或字典类型：

```csv
技能连招(1号转2号，5号转8号),按钮技能列表
Combo(dict;int;int),Button1(list;int)
string,string
1:2;5:8,1;881;1001
```

### 8.4 空值处理

字段可以为空，在CSV中留空即可：

```csv
ID,名称,可选参数,删除
#$nID(key),strName,nOptional,[]
int,string,int,string
1,测试数据,,删除
```

在C++中判断空值：

```cpp
string strValue = pCSVReader->GetString(i, col++);
if (!strValue.empty())
{
    // 有值
}
```

### 8.5 配置热更新

Scheme类实现 `OnSchemeUpdate` 方法支持热更新：

```cpp
bool CMyScheme::OnSchemeUpdate(ICSVReader* pCSVReader, const tchar* szFileName)
{
    return OnSchemeLoad(pCSVReader, szFileName);
}
```

### 8.6 错误检查

在加载CSV时添加错误检查：

```cpp
// 检查主键重复
auto itr = m_scheme.find(nID);
if (itr != m_scheme.end())
{
    ErrorLn(0, _NGT("【配置错误】") << MY_CONFIG_SCHEME_FILENAME 
        << _NGT(" id 重复，行号：") << (i + 2));
    return false;
}

// 检查数据范围
if (nValue < 0 || nValue > 100)
{
    ErrorLn(0, _NGT("【配置错误】") << MY_CONFIG_SCHEME_FILENAME 
        << _NGT(" 数值超出范围，行号：") << (i + 2));
    return false;
}
```

## 九、常见问题与解决方案

### 9.1 中文乱码问题

**问题**：CSV文件中的中文显示为乱码

**解决方案**：
1. 使用UTF-8编码保存CSV文件
2. 或者在项目配置中添加 `/utf-8` 编译选项

```xml
<ClCompile>
  <AdditionalOptions>/utf-8 %(AdditionalOptions)</AdditionalOptions>
</ClCompile>
```

### 9.2 字段顺序错误

**问题**：读取CSV时字段顺序与定义不一致

**解决方案**：
- 使用 `col++` 顺序读取，确保与CSV列顺序一致
- 在代码中添加注释说明每列的含义

```cpp
int col = 0;
int nID = pCSVReader->GetInt(i, col++);      // ID
int nValue1 = pCSVReader->GetInt(i, col++);  // 数值1
string strName = pCSVReader->GetString(i, col++);  // 名称
```

### 9.3 结构体大小不匹配

**问题**：编译时报结构体大小不匹配错误

**解决方案**：
- 确保 `#pragma pack(push, 1)` 和 `#pragma pack(pop)` 成对使用
- 不要在结构体中间使用 `#pragma pack()`

```cpp
#pragma pack(push, 1)
struct stMyConfig
{
    int nID;
    char szName[64];
};
#pragma pack(pop)
```

### 9.4 主键查找效率

**问题**：配置项很多时查找效率低

**解决方案**：
- 使用 `std::map` 或 `std::unordered_map` 存储
- 对于复合主键，实现高效的比较运算符

```cpp
// 使用 unordered_map 提升查找效率（需要实现 hash 函数）
std::unordered_map<stSkillGalaxyCfgKey, stSchemeSkillGalaxy, stKeyHash> m_scheme;
```

## 十、完整示例

### 10.1 示例：创建自定义广播配置表

#### 步骤1：定义数据结构（CustomBroadcastDef.h）

```cpp
#pragma once
#include "Common.h"
#include "DGlobalMacro.h"

#pragma pack(push, 1)

// 自定义广播等级配置
struct SCustomBroadcastLevelScheme
{
    DWORD   dwLevel;        // 等级
    int     nExpRequired;   // 所需经验
    int     nPropID;        // 属性ID
    int     nPropValue;     // 属性值
    
    SCustomBroadcastLevelScheme()
    {
        memset(this, 0, sizeof(*this));
    }
};

#pragma pack(pop)
```

#### 步骤2：创建CSV文件（CustomBroadcastLevel.csv）

```csv
等级,所需经验,属性ID,属性值,删除
#$dwLevel(key),nExpRequired,nPropID,nPropValue,[]
int,int,int,int,string
1,100,101,50,删除
2,200,101,100,删除
3,400,101,150,删除
```

#### 步骤3：创建Scheme类（CustomBroadcastScheme.h）

```cpp
#pragma once

#include "ISchemeEngine.h"
#include "ISchemeCenter.h"
#include "Singleton.h"
#include "CustomBroadcastDef.h"

#define CUSTOM_BROADCAST_LEVEL_SCHEME_FILENAME    _NGT("Scp\\CustomBroadcastLevel.csv")

class CCustomBroadcastScheme : public ISchemeUpdateSink, public Singleton<CCustomBroadcastScheme>
{
public:
    virtual bool OnSchemeLoad(ICSVReader* pCSVReader, const tchar* szFileName);
    virtual bool OnSchemeLoad(TiXmlDocument* pTiXmlDocument, const tchar* szFileName);
    virtual bool OnSchemeUpdate(ICSVReader* pCSVReader, const tchar* szFileName);
    virtual bool OnSchemeUpdate(TiXmlDocument* pTiXmlDocument, const tchar* szFileName);

    bool LoadScheme(void);
    void Close(void);
    
    SCustomBroadcastLevelScheme* GetLevelScheme(DWORD dwLevel);

    CCustomBroadcastScheme(void);
    virtual ~CCustomBroadcastScheme(void);

private:
    void Clear();

private:
    std::map<DWORD, SCustomBroadcastLevelScheme> m_levelScheme;
};
```

#### 步骤4：实现Scheme类（CustomBroadcastScheme.cpp）

```cpp
#include "StdAfx.h"
#include "CustomBroadcastScheme.h"

CCustomBroadcastScheme::CCustomBroadcastScheme(void)
{
}

CCustomBroadcastScheme::~CCustomBroadcastScheme(void)
{
    Clear();
}

bool CCustomBroadcastScheme::LoadScheme(void)
{
    ISchemeEngine* pSchemeEngine = gZoneServiceProvider->GetSchemeEngine();
    if (pSchemeEngine == NULL)
    {
        return false;
    }

    tstring stringPath = CUSTOM_BROADCAST_LEVEL_SCHEME_FILENAME;
    bool bResult = pSchemeEngine->LoadScheme(stringPath.c_str(), (ISchemeUpdateSink*)this);
    if (!bResult)
    {
        ErrorLn(ModuleNone, _NGT("加载配置文件失败。文件名 = ") << stringPath.c_str());
        return false;
    }

    return true;
}

void CCustomBroadcastScheme::Close(void)
{
    Clear();
}

void CCustomBroadcastScheme::Clear()
{
    m_levelScheme.clear();
}

bool CCustomBroadcastScheme::OnSchemeLoad(ICSVReader* pCSVReader, const tchar* szFileName)
{
    if (!pCSVReader || !szFileName)
        return false;

    Clear();

    int col = 0;
    const int row = pCSVReader->GetRecordCount();
    
    for (int i = 0; i < row; ++i)
    {
        col = 0;

        DWORD dwLevel = pCSVReader->GetInt(i, col++);

        // 检查重复
        auto itr = m_levelScheme.find(dwLevel);
        if (itr != m_levelScheme.end())
        {
            ErrorLn(0, _NGT("【自定义广播配置】") << CUSTOM_BROADCAST_LEVEL_SCHEME_FILENAME 
                << _NGT(" level 重复，行号：") << (i + 2));
            return false;
        }

        SCustomBroadcastLevelScheme scheme;
        scheme.dwLevel = dwLevel;
        scheme.nExpRequired = pCSVReader->GetInt(i, col++);
        scheme.nPropID = pCSVReader->GetInt(i, col++);
        scheme.nPropValue = pCSVReader->GetInt(i, col++);

        m_levelScheme[dwLevel] = scheme;
    }

    return true;
}

bool CCustomBroadcastScheme::OnSchemeLoad(TiXmlDocument* pTiXmlDocument, const tchar* szFileName)
{
    return false;
}

bool CCustomBroadcastScheme::OnSchemeUpdate(ICSVReader* pCSVReader, const tchar* szFileName)
{
    return OnSchemeLoad(pCSVReader, szFileName);
}

bool CCustomBroadcastScheme::OnSchemeUpdate(TiXmlDocument* pTiXmlDocument, const tchar* szFileName)
{
    return false;
}

SCustomBroadcastLevelScheme* CCustomBroadcastScheme::GetLevelScheme(DWORD dwLevel)
{
    auto itr = m_levelScheme.find(dwLevel);
    if (itr != m_levelScheme.end())
    {
        return &(itr->second);
    }
    return nullptr;
}
```

## 十一、配置检查清单

创建新的CSV配置表时，请按以下清单检查：

### 11.1 数据结构检查

- [ ] 在 `CommonMsg/xxxDef.h` 中定义数据结构
- [ ] 使用 `#pragma pack(push, 1)` 和 `#pragma pack(pop)` 包裹
- [ ] 结构体包含默认构造函数，使用 `memset` 初始化
- [ ] 复合主键实现了 `<` 运算符

### 11.2 CSV文件检查

- [ ] 文件位于 `Bin/Server/Data/Scp/` 或 `Bin/Social/Data/Scp/` 目录
- [ ] 使用UTF-8编码保存
- [ ] 第一行为中文注释说明
- [ ] 第二行为字段定义（可选）
- [ ] 第三行为字段类型
- [ ] 最后一列为"删除"列
- [ ] 主键字段使用 `(key)` 标识

### 11.3 Scheme类检查

- [ ] 继承 `ISchemeUpdateSink` 和 `Singleton<T>`
- [ ] 实现 `OnSchemeLoad` 和 `OnSchemeUpdate` 方法
- [ ] 在构造函数中初始化，在析构函数中清理
- [ ] 添加错误检查和日志输出
- [ ] 提供 `Get` 方法获取配置数据

### 11.4 服务器集成检查

- [ ] 在服务器初始化时调用 `LoadScheme()`
- [ ] 在服务器关闭时调用 `Close()`
- [ ] 通过 `CMyScheme::getInstance()` 访问单例
- [ ] 编译测试通过

## 十二、参考资源

### 12.1 相关文件位置

- **数据结构定义**：`CommonMsg/xxxDef.h`
- **Scheme类定义**：`Server/xxxServer/Src/xxxScheme.h`
- **Scheme类实现**：`Server/xxxServer/Src/xxxScheme.cpp`
- **CSV配置文件**：`Bin/Server/Data/Scp/xxx.csv`
- **接口定义**：`Base/SchemeEngine/Include/ISchemeEngine.h`

### 12.2 参考示例

- **简单配置**：`SkillGalaxyProp.csv` + `SchemeGalaxyProp.h/cpp`
- **复杂配置**：`Skill.csv` + `SkillServer/Src/SkillScheme.h/cpp`
- **列表类型**：`SkillButton.csv`
- **字典类型**：`Skill.csv` 中的 `Combo` 字段

### 12.3 相关文档

- [项目架构文档](../architecture/architecture-overview.md)
- [新增服务器模块规范](add-new-module.md)
- [属性生效规范](../api/api-reference.md)
- [先定义后使用原则](../../.codebuddy/rules/define-before-use.mdc)

---

**最后更新时间**：2026-03-31  
**文档版本**：v1.0
