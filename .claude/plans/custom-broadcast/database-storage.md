# CustomBroadcastServer 数据库存储方案

## 一、概述

参考PerfectSuitServer的实现，CustomBroadcastServer的玩家部件数据需要能够正常存入数据库和从数据库读取。本方案详细说明需要修改的文件和实现步骤。

## 二、关键文件分析

### 1. IGameDatabaseDef.h
**作用**: 定义数据库存储结构

**现有实现**: 
- `DBREQ_PARAM_SAVEACTOR` 结构中已有 `byPerfectSuitData[MAX_PERFECTSUIT_DATALEN]` 字段
- `DBREQ_RESULT_LOADACTOR` 结构中也有相同字段用于加载数据

**需要修改**:
- 添加 `MAX_CUSTOMBROADCAST_DATALEN` 宏定义（参考MAX_PERFECTSUIT_DATALEN）
- 在 `DBREQ_PARAM_SAVEACTOR` 结构中添加 `byCustomBroadcastData[MAX_CUSTOMBROADCAST_DATALEN]`
- 在 `DBREQ_RESULT_LOADACTOR` 结构中添加相同字段

### 2. DEntityBuild.h
**作用**: 定义实体构建时的数据结构

**现有实现**:
- 已有 `byPerfectSuitData[MAX_PERFECTSUIT_DATALEN]` 字段

**需要修改**:
- 添加 `byCustomBroadcastData[MAX_CUSTOMBROADCAST_DATALEN]` 字段

### 3. SaveActorToVan.cpp
**作用**: 保存玩家数据到数据库前端

**关键函数**: `CSaveActorHelper::SaveToVan`

**现有实现** (第614-620行):
```cpp
// 至臻套装数据
IEntityPart* pPerfectSuitPart = pMaster->GetEntityPart(ENTITYPART_PERSON_PERFECTSUIT);
nSaveLen = sizeof(reqsaveactor.byPerfectSuitData);
if (!pPerfectSuitPart->ExportDBContext((PBUF)reqsaveactor.byPerfectSuitData, nSaveLen))
{
    return 0;
}
```

**需要修改**:
- 在适当位置（建议在至臻套装数据之后）添加定制广播数据的保存代码

### 4. EntityServer.cpp
**作用**: 实体服务器，负责创建和管理实体部件

**关键内容**:
- 第103行包含 `#include "IPerfectSuitServer.h"`
- 需要添加 `#include "ICustomBroadcastServer.h"`

### 5. Person.cpp
**作用**: 玩家实体创建和初始化

**需要修改**:
- 在创建玩家时，从数据库加载数据并创建CustomBroadcastPart部件
- 参考PerfectSuitPart的创建方式

## 三、数据存储格式

### CustomBroadcastPart 已实现的存储格式（变长存储）

**ExportDBContext 输出格式**:
```
[dwGroupCount (DWORD)]
[dwSubTypeCount (DWORD)]
[SCustomBroadcastGroupData × dwGroupCount]
[SCustomBroadcastActiveSubTypeData × dwSubTypeCount]
```

**优点**:
- 只存储实际有数据的条目，节省数据库空间
- 支持动态数量的组和子类型

**示例代码** (CustomBroadcastPart.cpp 已实现):
```cpp
bool CCustomBroadcastPart::ExportDBContext(PBUF pszContext, int &nLen)
{
    if (m_pMaster == nullptr || pszContext == nullptr)
    {
        nLen = 0;
        return true;
    }

    // 计算需要的缓冲区大小
    size_t nNeedLen = 2 * sizeof(DWORD) + 
                      m_DBData.dwGroupCount * sizeof(SCustomBroadcastGroupData) +
                      m_DBData.dwSubTypeCount * sizeof(SCustomBroadcastActiveSubTypeData);
    
    if (nLen < (int)nNeedLen)
    {
        ErrorLn(0, _NGT("[CCustomBroadcastPart::ExportDBContext] Buffer too small"));
        return false;
    }

    // 写入数量头
    DWORD* pHeader = (DWORD*)pszContext;
    pHeader[0] = m_DBData.dwGroupCount;
    pHeader[1] = m_DBData.dwSubTypeCount;

    // 写入组数据
    PBUF pCurrent = pszContext + 2 * sizeof(DWORD);
    if (m_DBData.dwGroupCount > 0)
    {
        memcpy(pCurrent, m_DBData.groups, m_DBData.dwGroupCount * sizeof(SCustomBroadcastGroupData));
        pCurrent += m_DBData.dwGroupCount * sizeof(SCustomBroadcastGroupData);
    }

    // 写入子类型数据
    if (m_DBData.dwSubTypeCount > 0)
    {
        memcpy(pCurrent, m_DBData.subTypes, m_DBData.dwSubTypeCount * sizeof(SCustomBroadcastActiveSubTypeData));
    }

    nLen = (int)nNeedLen;
    return true;
}
```

## 四、实施步骤

### 步骤1: 定义数据库字段大小宏

**文件**: `Common/IGameDatabaseDef.h` (文件开头部分)

**添加内容**:
```cpp
// 定制广播数据最大长度
#define MAX_CUSTOMBROADCAST_DATALEN (sizeof(DWORD) * 2 + \
                                     sizeof(SCustomBroadcastGroupData) * MAX_CUSTOMBROADCAST_GROUP + \
                                     sizeof(SCustomBroadcastActiveSubTypeData) * MAX_CUSTOMBROADCAST_GROUP * MAX_CUSTOMBROADCAST_SUBTYPE)
```

**位置**: 在 `MAX_PERFECTSUIT_DATALEN` 定义之后

### 步骤2: 修改 DBREQ_PARAM_SAVEACTOR 结构

**文件**: `Common/IGameDatabaseDef.h`

**查找位置**: 搜索 `struct DBREQ_PARAM_SAVEACTOR`

**添加字段** (在 `byPerfectSuitData` 之后):
```cpp
BYTE    byPerfectSuitData[MAX_PERFECTSUIT_DATALEN];     // 至臻套装数据
BYTE    byCustomBroadcastData[MAX_CUSTOMBROADCAST_DATALEN]; // 定制广播数据
```

### 步骤3: 修改 DBREQ_RESULT_LOADACTOR 结构

**文件**: `Common/IGameDatabaseDef.h`

**查找位置**: 搜索 `struct DBREQ_RESULT_LOADACTOR`

**添加字段** (在 `byPerfectSuitData` 之后):
```cpp
BYTE    byPerfectSuitData[MAX_PERFECTSUIT_DATALEN];     // 至臻套装数据
BYTE    byCustomBroadcastData[MAX_CUSTOMBROADCAST_DATALEN]; // 定制广播数据
```

### 步骤4: 修改 DEntityBuild.h

**文件**: `Common/DEntityBuild.h`

**查找位置**: 搜索 `byPerfectSuitData`

**添加字段** (在 `byPerfectSuitData` 之后):
```cpp
BYTE    byPerfectSuitData[MAX_PERFECTSUIT_DATALEN];     // 至臻套装数据
BYTE    byCustomBroadcastData[MAX_CUSTOMBROADCAST_DATALEN]; // 定制广播数据
```

### 步骤5: 修改 SaveActorToVan.cpp

**文件**: `Server/EnterManager/Src/SaveActorToVan.cpp`

**查找位置**: 搜索 `// 至臻套装数据` (约第614行)

**添加代码** (在至臻套装数据保存之后):
```cpp
// 至臻套装数据
IEntityPart* pPerfectSuitPart = pMaster->GetEntityPart(ENTITYPART_PERSON_PERFECTSUIT);
nSaveLen = sizeof(reqsaveactor.byPerfectSuitData);
if (!pPerfectSuitPart->ExportDBContext((PBUF)reqsaveactor.byPerfectSuitData, nSaveLen))
{
    return 0;
}

// 定制广播数据
IEntityPart* pCustomBroadcastPart = pMaster->GetEntityPart(ENTITYPART_PERSON_CUSTOMBROADCAST);
nSaveLen = sizeof(reqsaveactor.byCustomBroadcastData);
if (!pCustomBroadcastPart->ExportDBContext((PBUF)reqsaveactor.byCustomBroadcastData, nSaveLen))
{
    return 0;
}
```

**还需要修改**: 在 `ExportMapContext` 相关函数中添加相同的代码（搜索另一个 `byPerfectSuitData`）

### 步骤6: 包含头文件

**文件**: `Server/EntityServer/Src/EntityServer.cpp`

**添加位置**: 在 `#include "IPerfectSuitServer.h"` 之后

**添加内容**:
```cpp
#include "IPerfectSuitServer.h"
#include "ICustomBroadcastServer.h"
```

### 步骤7: 创建玩家时加载部件数据

**文件**: `Server/EntityServer/Src/Person.cpp` 或相关创建玩家的文件

**需要查找**: 创建其他部件的代码模式，例如：
```cpp
// 创建至臻套装部件
CCustomBroadcastPart* pCustomBroadcastPart = new CCustomBroadcastPart();
pPerson->AddEntityPart(ENTITYPART_PERSON_CUSTOMBROADCAST, pCustomBroadcastPart);
pCustomBroadcastPart->Create(pPerson, pDBData->byCustomBroadcastData, sizeof(pDBData->byCustomBroadcastData), nLoginMode);
```

**注意**: 具体位置需要进一步分析Person.cpp中的创建逻辑

## 五、数据流程图

```
┌─────────────────────────────────────────────────────────────┐
│                     玩家登录流程                              │
└─────────────────────────────────────────────────────────────┘
                           │
                           ↓
┌─────────────────────────────────────────────────────────────┐
│ 1. 从数据库加载玩家数据 (DBREQ_RESULT_LOADACTOR)              │
│    - byCustomBroadcastData[MAX_CUSTOMBROADCAST_DATALEN]     │
└─────────────────────────────────────────────────────────────┘
                           │
                           ↓
┌─────────────────────────────────────────────────────────────┐
│ 2. 创建玩家实体时创建部件                                      │
│    - new CCustomBroadcastPart()                             │
│    - Create(pPerson, byCustomBroadcastData, len, loginMode) │
└─────────────────────────────────────────────────────────────┘
                           │
                           ↓
┌─────────────────────────────────────────────────────────────┐
│ 3. ParseCustomBroadcastPartInfo 解析数据                      │
│    - 读取 dwGroupCount 和 dwSubTypeCount                     │
│    - 解析组数据和子类型数据                                     │
└─────────────────────────────────────────────────────────────┘

┌─────────────────────────────────────────────────────────────┐
│                     玩家下线流程                              │
└─────────────────────────────────────────────────────────────┘
                           │
                           ↓
┌─────────────────────────────────────────────────────────────┐
│ 1. SaveToVan 保存玩家数据                                     │
│    - GetEntityPart(ENTITYPART_PERSON_CUSTOMBROADCAST)       │
└─────────────────────────────────────────────────────────────┘
                           │
                           ↓
┌─────────────────────────────────────────────────────────────┐
│ 2. ExportDBContext 导出数据                                   │
│    - 写入 dwGroupCount 和 dwSubTypeCount                     │
│    - 写入实际存在的组和子类型数据                               │
└─────────────────────────────────────────────────────────────┘
                           │
                           ↓
┌─────────────────────────────────────────────────────────────┐
│ 3. 存入数据库 (DBREQ_PARAM_SAVEACTOR)                         │
│    - byCustomBroadcastData[MAX_CUSTOMBROADCAST_DATALEN]     │
└─────────────────────────────────────────────────────────────┘
```

## 六、注意事项

### 1. 数据大小计算
`MAX_CUSTOMBROADCAST_DATALEN` 必须足够大以容纳最大数据量：
- 头部: 2个DWORD (dwGroupCount + dwSubTypeCount)
- 组数据: MAX_CUSTOMBROADCAST_GROUP * sizeof(SCustomBroadcastGroupData)
- 子类型数据: MAX_CUSTOMBROADCAST_GROUP * MAX_CUSTOMBROADCAST_SUBTYPE * sizeof(SCustomBroadcastActiveSubTypeData)

### 2. pack对齐
确保所有数据结构使用 `#pragma pack(push, 1)` 定义，避免结构体大小不匹配。

### 3. 字符集
项目使用 Unicode 字符集，CustomBroadcastServer.vcxproj 必须设置：
```xml
<CharacterSet>Unicode</CharacterSet>
```

### 4. 变长存储
CustomBroadcastPart 已经实现了变长存储格式，只保存实际有数据的条目，节省空间。

### 5. 编译顺序
修改完成后需要重新编译：
1. 先编译 CustomBroadcastServer
2. 再编译 EntityServer
3. 最后编译 EnterManager

## 七、验证步骤

### 1. 编译验证
```cmd
cd Bat
_buildserver.bat Debug
```

### 2. 功能测试
- 创建新角色，检查数据库是否正确初始化
- 激活定制广播功能，检查数据是否正确保存
- 下线后重新登录，检查数据是否正确加载
- 切换地图/跨进程，检查数据是否正确传递

### 3. 数据库验证
- 检查数据库表中对应字段是否正确写入
- 验证数据大小是否在限制范围内

## 八、参考实现

### PerfectSuitServer 相关文件
- `Server/PerfectSuitServer/Src/PerfectSuitPart.cpp` (ExportDBContext 实现)
- `Server/PerfectSuitServer/Src/PerfectSuitPart.h` (数据结构定义)
- `CommonMsg/PerfectSuitDef.h` (数据结构定义)
- `Common/IGameDatabaseDef.h` (数据库字段定义)
- `Common/DEntityBuild.h` (构建数据定义)
- `Server/EnterManager/Src/SaveActorToVan.cpp` (保存逻辑)
- `Server/EntityServer/Src/EntityServer.cpp` (头文件包含)

### CustomBroadcastServer 已有实现
- `Server/CustomBroadcastServer/Src/CustomBroadcastPart.cpp` (ExportDBContext, ParseCustomBroadcastPartInfo 已实现)
- `Server/CustomBroadcastServer/Src/CustomBroadcastPart.h` (部件定义)
- `CommonMsg/CustomBroadcastDef.h` (数据结构定义)
- `CommonMsg/DEntityProp.h` (ENTITYPART_PERSON_CUSTOMBROADCAST 已定义)

## 九、后续工作

完成数据库存储后，还需要：
1. 实现 Lua 接口（参考 memory 中的规范）
2. 完善客户端消息处理
3. 添加灰盒测试用例
4. 性能优化和异常处理
