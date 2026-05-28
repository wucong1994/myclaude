---
name: add-config-table
description: 添加新的游戏配置表（CSV + Scheme）
version: 1.0.0
author: Claude Code
tags:
  - config
  - csv
  - scheme
  - data
---

# 添加新的配置表

根据 LONGWU 项目的配置管理规范，添加一个新的 CSV 配置表。

## 输入参数

- `table_name`: 表名（如 BuffConfig、SkillData）
- `primary_keys`: 主键字段列表
- `fields`: 字段定义列表
- `server_module`: 所属服务器模块（如 BuffServer、SkillServer）

## 执行步骤

### 1. 创建 CSV 配置文件

在 `Bin/Server/Data/Scp/<TableName>.csv` 创建配置表：

```csv
主键ID,名称,等级,数值,删除
#$nID(key),szName,nLevel,nValue,[]
int,string,int,int,string
1,配置项1,1,100,删除
2,配置项2,2,200,删除
```

**CSV 格式规范**：
- 第1行：中文列名（注释）
- 第2行：英文字段名，主键用 `(key)` 标记，第一个主键用 `#$` 前缀
- 第3行：数据类型（int/string/float/bool）
- 第4行起：数据行
- 最后一列必须是"删除"列

### 2. 创建数据定义文件

在 `CommonMsg/<TableName>Def.h` 中定义数据结构：

```cpp
#ifndef __<TABLENAME>DEF_H__
#define __<TABLENAME>DEF_H__

#include "Common.h"
#include "DGlobalMacro.h"
#pragma pack(push, 1)

struct S<TableName>Scheme
{
    DWORD dwID;
    tchar szName[96];
    int nLevel;
    int nValue;

    S<TableName>Scheme()
    {
        memset(this, 0, sizeof(*this));
    }
};

typedef std::unordered_map<DWORD, S<TableName>Scheme> TMAP_<TABLENAME>SCHEME;

#pragma pack(pop)

#endif // __<TABLENAME>DEF_H__
```

### 3. 创建配置管理类

**头文件** `Server/<ServerModule>/Src/Scheme<TableName>.h`：

```cpp
#pragma once
#include "ISchemeUpdateSink.h"
#include "<TableName>Def.h"
#include "Singleton.h"

class CScheme<TableName> : public ISchemeUpdateSink, public Singleton<CScheme<TableName>>
{
public:
    CScheme<TableName>(void);
    virtual ~CScheme<TableName>(void);

    void Close(void);
    bool LoadScheme();

    const S<TableName>Scheme* GetScheme(DWORD dwID) const;

    // ISchemeUpdateSink 接口
    virtual bool OnSchemeLoad(ICSVReader* pCSVReader, const tchar* szFileName) override;
    virtual bool OnSchemeLoad(TiXmlDocument* pTiXmlDocument, const tchar* szFileName) override;
    virtual bool OnSchemeUpdate(ICSVReader* pCSVReader, const tchar* szFileName) override;
    virtual bool OnSchemeUpdate(TiXmlDocument* pTiXmlDocument, const tchar* szFileName) override;

private:
    bool OnRead<TableName>(ICSVReader* pCSVReader);

private:
    TMAP_<TABLENAME>SCHEME m_mapScheme;
};
```

**实现文件** `Server/<ServerModule>/Src/Scheme<TableName>.cpp`：

```cpp
#include "stdafx.h"
#include "Scheme<TableName>.h"

CScheme<TableName>::CScheme<TableName>(void)
{
}

CScheme<TableName>::~CScheme<TableName>(void)
{
}

void CScheme<TableName>::Close(void)
{
    m_mapScheme.clear();
}

bool CScheme<TableName>::LoadScheme()
{
    ISchemeEngine* pSchemeEngine = gZoneServiceProvider->GetSchemeEngine();
    if (pSchemeEngine == nullptr) {
        ErrorLn(0, _NGT("获取SchemeEngine失败"));
        return false;
    }

    if (!pSchemeEngine->LoadScheme(_NGT("Scp/<TableName>.csv"),
                                   (ISchemeUpdateSink*)this, true))
    {
        ErrorLn(0, _NGT("加载<TableName>配置文件失败"));
        return false;
    }

    return true;
}

bool CScheme<TableName>::OnSchemeLoad(ICSVReader* pCSVReader, const tchar* szFileName)
{
    if (pCSVReader == nullptr || szFileName == nullptr) {
        return false;
    }

    if (_tcsicmp(szFileName, _NGT("Scp/<TableName>.csv")) == 0) {
        return OnRead<TableName>(pCSVReader);
    }

    return false;
}

bool CScheme<TableName>::OnSchemeUpdate(ICSVReader* pCSVReader, const tchar* szFileName)
{
    return OnSchemeLoad(pCSVReader, szFileName);
}

bool CScheme<TableName>::OnRead<TableName>(ICSVReader* pCSVReader)
{
    m_mapScheme.clear();

    int nRecordCount = pCSVReader->GetRecordCount();

    for (int nRow = 0; nRow < nRecordCount; ++nRow) {
        int nCol = 0;

        S<TableName>Scheme scheme;
        memset(&scheme, 0, sizeof(scheme));

        // 读取字段（使用列索引递增）
        scheme.dwID = (DWORD)pCSVReader->GetInt(nRow, nCol++);

        tchar szBuffer[256] = {0};
        pCSVReader->GetString(nRow, nCol++, szBuffer, sizeof(szBuffer));
        _tcsncpy_s(scheme.szName, sizeof(scheme.szName) / sizeof(tchar),
                  szBuffer, _TRUNCATE);

        scheme.nLevel = pCSVReader->GetInt(nRow, nCol++);
        scheme.nValue = pCSVReader->GetInt(nRow, nCol++);

        // 跳过删除列
        nCol++;

        m_mapScheme[scheme.dwID] = scheme;
    }

    TraceLn(0, _NGT("加载<TableName>配置成功，共 %d 条"), nRecordCount);
    return true;
}

const S<TableName>Scheme* CScheme<TableName>::GetScheme(DWORD dwID) const
{
    auto it = m_mapScheme.find(dwID);
    if (it != m_mapScheme.end()) {
        return &it->second;
    }
    return nullptr;
}
```

### 4. 在服务器初始化时加载

在服务器的 `Create()` 方法中：

```cpp
bool C<ServerModule>::Create()
{
    // 加载配置
    if (!CScheme<TableName>::getInstance().LoadScheme()) {
        ErrorLn(0, _NGT("加载<TableName>配置失败"));
        return false;
    }

    return true;
}
```

### 5. 使用配置

```cpp
const S<TableName>Scheme* pScheme = CScheme<TableName>::getInstance().GetScheme(dwID);
if (pScheme) {
    // 使用配置数据
    int nLevel = pScheme->nLevel;
    int nValue = pScheme->nValue;
}
```

### 6. 属性列的标准解析模式

当配置表中包含属性列（格式为 `属性ID;属性值;属性类型` 用分号分隔的三元组）时，**必须使用 `parseIntArray` + `ParserSchemePropID` 标准模式**，禁止手动查找分隔符。

**标准解析代码（参考 PerfectSuitScheme）：**

```cpp
#include "FacadeServer.h"  // 需要引入 CFacadeAPI::ConvertProperty

// 在 Scheme 类中添加属性ID转换函数
WORD CScheme<TableName>::ParserSchemePropID(int nPropID, int nType)
{
    if (0 >= nPropID)
    {
        return 0;
    }

    DWORD wID(0);
    switch (nType)
    {
    case 0: // 普通属性，需要通过 ConvertProperty 转换为程序属性ID
        wID = CFacadeAPI::ConvertProperty((DWORD)nPropID);
        break;
    case 1: // 全局属性，直接使用配置ID
        wID = nPropID;
        break;
    default:
        break;
    }
    return (WORD)wID;
}

// 在读取函数中解析属性列
tchar szContent[256];
int nLen = _countof(szContent);
int arrAddValue[3] = {0};  // [0]=属性ID, [1]=属性值, [2]=属性类型

nLen = _countof(szContent);
if (pCSVReader->GetString(nRow, nCol++, szContent, nLen) == false)
{
    ErrorLn(0, _NGT("载入配置失败，属性配置错误"));
    return false;
}

memset(arrAddValue, 0, sizeof(arrAddValue));
if (nLen != 0)
{
    parseIntArray<int>(szContent, arrAddValue, _countof(arrAddValue));
}

WORD wPropID = ParserSchemePropID(arrAddValue[0], arrAddValue[2]);
if (wPropID > 0)
{
    scheme.m_PropInfo.wPropID = wPropID;
    scheme.m_PropInfo.nPropValue = arrAddValue[1];
    scheme.m_PropInfo.byDescType = arrAddValue[2];
}
```

**关键规则：**
- **禁止**手动使用 `_tcschr` 查找分号分隔符来解析属性列
- **必须**使用 `parseIntArray<int>` 解析三元组（来自 `XlsValue.h`）
- **必须**使用 `CFacadeAPI::ConvertProperty()` 转换普通属性ID（type=0）
- **必须**在 `.cpp` 文件中 `#include "FacadeServer.h"`
- 属性类型含义：`0` = 普通属性（需转换）、`1` = 全局属性（直接使用）

## 自动化选项

- [x] 生成标准 CSV 模板
- [x] 生成数据定义文件（CommonMsg）
- [x] 生成配置管理类（Scheme）
- [x] 使用 Singleton 模式
- [x] 支持热更新
- [x] 列索引递增读取
- [x] 符合项目规范

## 输出

生成完整的配置管理系统，包括：
- CSV 配置文件模板
- 数据结构定义
- 配置加载和管理类
- 单例访问接口
- 热更新支持
