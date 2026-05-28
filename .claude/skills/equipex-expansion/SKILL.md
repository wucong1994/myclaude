---
name: equipex-expansion
description: 为外显系统（神兵/步韵/精灵/翅膀/暗器/丹灵等）添加装备扩展功能（EquipEx），覆盖服务端 C++ 到客户端 Lua 完整流程
version: 1.3.0
author: Claude Code
tags:
  - cpp
  - lua
  - server
  - client
  - forge
  - equipex
  - database
  - power
---

# EquipEx 装备扩展功能 — 通用接入技能

为外显系统添加「进阶装备」功能（6 个装备孔位 + 双线强化：橙星 nType=1 / 粉星 nType=2）。本技能覆盖从 C++ 底层常量到客户端 UI 的完整链路，约 **54 个文件**。

## 模板变量

所有代码替换均使用以下 **4 个模板变量**，执行前先确定目标系统的值：

| 变量 | 格式 | 举例（神兵→新系统） |
|------|------|-------------------|
| `{SystemName}` | PascalCase | ShenBing → MagicWeapon |
| `{SYSTEM_NAME}` | UPPER_CASE | SHENBING → MAGICWEAPON |
| `{system_name}` | lowercase | shenbing → magicweapon |
| `{SystemCN}` | 中文名 | 神兵 → 魔兵 |

> **重要**：同一消息中不要混用多个变量名风格的引用。在常量/宏中搜索 `SHENBING`，在类型/函数中搜索 `ShenBing` 来确定具体位置。

---

## 执行步骤

### 阶段 1：CommonMsg + Common 层 — 常量与结构体定义

本阶段定义新系统的所有「身份证」信息。**必须先完成此阶段**，后续所有阶段都依赖这里的枚举值和宏。

#### 1.1 CommonMsg/DGlobalMacro.h — 3 处修改

**修改 1** — MAX_EQUIPHOE_DATALEN（附近搜索 `MAX_EQUIPHOLE_DATALEN_RideEquipEx`）：
```cpp
#define MAX_EQUIPHOLE_DATALEN_{SYSTEM_NAME} 50
```

**修改 2** — MAX_PACKET_SIZE 数组（在 `MAX_PACKET_SIZE_RideEquipEx` 行后）：
```cpp
MAX_PACKET_SIZE_{SYSTEM_NAME},
```
> 该数组是 `static const int` 结构，按 PACK_TYPE 枚举顺序排列。在 `PACK_TYPE_{SYSTEM_NAME}_EQUIPEX` 对应的位置插入此行。

**修改 3** — emPersonPower 枚举（在枚举末尾、`emPersonPower_Max` 之前追加）：
```cpp
emPersonPower_{SYSTEM_NAME}EquipExPower,    // {SystemCN}进阶装备战力
```

#### 1.2 CommonMsg/DEntityProp.h — 2 处修改

**修改 1** — PERSON_EQUIPPLACE 枚举（在枚举末尾的 `_MAX` 哨兵之前插入）：
```cpp
PERSON_EQUIPPLACE_{SYSTEM_NAME}_EX1 = N,     // N = 当前最大值+1
PERSON_EQUIPPLACE_{SYSTEM_NAME}_EX2,
PERSON_EQUIPPLACE_{SYSTEM_NAME}_EX3,
PERSON_EQUIPPLACE_{SYSTEM_NAME}_EX4,
PERSON_EQUIPPLACE_{SYSTEM_NAME}_EX5,
PERSON_EQUIPPLACE_{SYSTEM_NAME}_EX6,
PERSON_EQUIPPLACE_{SYSTEM_NAME}_MAX,         // 仅作遍历边界
```
> 注意：不允许插在现有 EquipEx 块中间。枚举末尾固定有 `xxx_MAX` 哨兵值，必须在此哨兵**之前**插入新条目（新系统的 `_MAX` 也在此哨兵之前），避免破坏下游遍历逻辑。

**修改 2** — EQUIPMENT_SUBCLASS 枚举（在 `EQUIPMENT_SUBCLASS_MAX` 哨兵之前插入，赋予新的显式数值）：
```cpp
EQUIPMENT_SUBCLASS_{SYSTEM_NAME}_EX1 = N,   // N = 当前最大值+1
EQUIPMENT_SUBCLASS_{SYSTEM_NAME}_EX2,
EQUIPMENT_SUBCLASS_{SYSTEM_NAME}_EX3,
EQUIPMENT_SUBCLASS_{SYSTEM_NAME}_EX4,
EQUIPMENT_SUBCLASS_{SYSTEM_NAME}_EX5,
EQUIPMENT_SUBCLASS_{SYSTEM_NAME}_EX6,
```

#### 1.3 CommonMsg/ForgeDef.h — 3 处修改

**修改 1** — 宏常量（在现有 EquipEx 宏定义块末尾，最后一个 EquipEx 系统的 `#define` 后追加）：
```cpp
#define MAX_EQUIP_SMELT_{SYSTEM_NAME}        2         // {SystemCN}进阶装备强化词条个数
#define MAX_EQUIP_PROP_{SYSTEM_NAME}         4         // {SystemCN}进阶装备属性个数
#define {SystemName}EquipEx_SP_Star          5         // {SystemCN}进阶装备全局属性星级要求
```

**修改 2** — Hole 结构体（在现有 EquipEx Hole 结构体定义块末尾，最后一个 EquipEx 系统的 `stXxxEquipExHole` 后追加）：
```cpp
struct st{SystemName}EquipExHole
{
    st{SystemName}EquipExHole() { memset(this, 0, sizeof(*this)); }

    WORD nPlace;
    WORD tSmeltLv[MAX_EQUIP_SMELT_{SYSTEM_NAME}];  // [0]=橙星等级, [1]=粉星等级
};
```

**修改 3** — 配置结构体（如果使用标准 Smelt1/Smelt2 CSV 结构，在对应位置追加）：
```cpp
// {SystemCN}进阶装备 Smelt1 配置
struct st{SystemName}Smelt1Cfg { ... };
// {SystemCN}进阶装备 Smelt2 配置
struct st{SystemName}Smelt2Cfg { ... };
```
> Smelt1 使用 4 个材料格子（tItem1~tItem4），每个材料是 {子类起始, 子类结束, 品质, 星级} 四元组。Smelt2 使用 nItemID + nNum 的通用道具消耗。

#### 1.4 CommonMsg/DGlobalMisc.h — PACK_TYPE 枚举

在 `PACK_TYPE_MAX` 哨兵之前插入：
```cpp
PACK_TYPE_{SYSTEM_NAME}_EQUIPEX,        /// {SystemCN}进阶
```

#### 1.5 CommonMsg/DGlobalMessage.h — DB 消息

搜索 Hole 相关消息定义，如果新系统需要单独的 Hole 更新消息 ID：
```cpp
#define DBREQ_EQUIPHOLE_UPDATE_{SYSTEM_NAME} N
```

#### 1.6 Common/IGameDatabaseDef.h — DBREQ_EQUIPHOLE_INFO

在结构体末尾（最后一个 EquipEx 字段之后）追加：
```cpp
BYTE byHole{SystemName}EquipEx[MAX_EQUIPHOLE_DATALEN_{SYSTEM_NAME}]; // {SystemCN}进阶装备孔数据
```
> **关键**：每个 Hole 结构体 6 字节（WORD nPlace + WORD tSmeltLv[2]），6 个槽位共 36 字节，`MAX_EQUIPHOLE_DATALEN` 统一为 50。

#### 1.7 Common/OssLogDef.h — OSS 日志枚举

在 `OssResAdd_MAX_DEF` / `OssResDel_MAX_DEF` 哨兵之前插入：
```cpp
OssResAdd_{SYSTEM_NAME}EquipEx = N,
OssResDel_{SYSTEM_NAME}EquipEx = N,
```

#### 1.8 Common/DEntityBuildMsg.h — XXBuf 序列化结构体

在 DEntityBuildMsg.h 对应结构体定义块末尾追加：
```cpp
struct stXXBuf{SystemName}EquipEx
{
    stXXBuf{SystemName}EquipEx() { memset(this, 0, sizeof(*this)); }

    BYTE quality;                                    // 品质
    WORD star;                                       // 星级
    SPropContext szPropContext[MAX_ADDITIONAL_PROP_NUM]; // 随机属性
};
```

#### 1.9 Common/XXBufDef.h — XXBuf 宏包装类型定义

**此步骤极易遗漏！** 在最后一个 EquipEx 系统的 `XXBUF_END` 后追加：
```cpp
// {SystemCN}进阶装备结构
XXBUF_BEGIN(XXBuf_{SYSTEM_NAME})
    stXXBuf{SystemName}EquipEx	data;
    BYTE					xReserve[89];
XXBUF_END(XXBuf_{SYSTEM_NAME})
```
> `xReserve` 大小根据已有结构体对齐需求调整（一般 89，参考 ShenBing/Ride 等现有系统）。**关键**：`XXBuf_{SYSTEM_NAME}` 是 EntityPropBank.h/.cpp 中使用的 XXBuf 类型名，缺少此定义会导致编译报错 `unknown type`。

---

### 阶段 2：ForgeServer 工程 — Scheme 配置 + ForgePart 逻辑

#### 2.1 新建 Scheme 文件

**CScheme{SystemName}EquipEx.h** — 参考 SchemeShenBingEquipEx.h（Singleton + ISchemeUpdateSink）：
```cpp
#pragma once
#include "Singleton.h"
#include "ISchemeUpdateSink.h"

class CScheme{SystemName}EquipEx : public ISchemeUpdateSink, public Singleton<CScheme{SystemName}EquipEx>
{
public:
    virtual bool OnSchemeLoad(ICSVReader* pCSVReader, const tchar* szFileName) override;
    virtual bool OnSchemeUpdate(ICSVReader* pCSVReader, const tchar* szFileName) override;
    // 加载 Smelt1 / Smelt2（各系统可能分别加载两份）
    bool LoadScheme();
    // Get 接口
    const st{SystemName}Smelt1Cfg* GetSmelt1Cfg(DWORD dwPlace, DWORD dwLevel) const;
    const st{SystemName}Smelt2Cfg* GetSmelt2Cfg(DWORD dwPlace, DWORD dwLevel) const;
    // 随机属性生成
    bool RandMakeEquipProperty(WORD wPlace, BYTE byQuality, WORD wStarLv, stXXBuf{SystemName}EquipEx& buf);

private:
    std::map<DWORD, std::map<DWORD, st{SystemName}Smelt1Cfg>> m_mapSmelt1;
    std::map<DWORD, std::map<DWORD, st{SystemName}Smelt2Cfg>> m_mapSmelt2;
};
```

**CScheme{SystemName}EquipEx.cpp** — 实现 CSV 加载：
```cpp
bool CScheme{SystemName}EquipEx::LoadScheme()
{
    ISchemeEngine* pEngine = gZoneServiceProvider->GetSchemeEngine();
    // 加载 Smelt1.csv
    if (!pEngine->LoadScheme(_T("Scp\\{SystemName}EquipExSmelt1.csv"), this, true))
        return false;
    // 加载 Smelt2.csv
    if (!pEngine->LoadScheme(_T("Scp\\{SystemName}EquipExSmelt2.csv"), this, true))
        return false;
    return true;
}
```
> **CSV 路径**：`Scp\{SystemName}EquipExSmelt1.csv` 和 `Scp\{SystemName}EquipExSmelt2.csv`

#### 2.2 新建 CSV 配置表文件

在 `Bin/Server/Data/Scp/` 目录下新建 **4 个 CSV 文件**（三行头格式，参考现有 ShenBing 同名文件）：

**① {SystemName}EquipExSmelt1.csv** — 橙星强化配置（材料 4 格）：
```
部位ID 对应装备位置序号 N~N+5,等级,战斗力,强化所需装备1 分号分隔,强化所需装备2,强化所需装备3,强化所需装备4,属性类型1,属性类型1数值,属性类型2,属性类型2数值,属性类型3,属性类型3数值,属性类型4,属性类型4数值,删除
#$nID(key),nLevel(key),nPower,tItem1(list;int),tItem2(list;int),tItem3(list;int),tItem4(list;int),wPropID1,nPropValue1,wPropID2,nPropValue2,wPropID3,nPropValue3,wPropID4,nPropValue4,[]
int,int,int,string,string,string,string,int,int,int,int,int,int,int,int,string
```
- tItem 格式：`子类起始;子类结束;品质;星级;展示装备ID`（子类填 0 表示任意部位）
- 第 1 行直接复制即可（修改说明文字中的部位范围 N~N+5）

**② {SystemName}EquipExSmelt2.csv** — 粉星强化配置（通用道具消耗）：
```
部位ID 对应装备位置序号 N~N+5,等级,战斗力,所需物品,所需物品个数,全局百分比属性,属性类型1,属性类型1数值,属性类型2,属性类型2数值,属性类型3,属性类型3数值,属性类型4,属性类型4数值,删除
#$nID(key),nLevel(key),nPower,nItemID,nNum,tPropSP(list;int),wPropID1,nPropValue1,wPropID2,nPropValue2,wPropID3,nPropValue3,wPropID4,nPropValue4,[]
int,int,int,int,int,string,int,int,int,int,int,int,int,int,string
```
- tPropSP 格式：`属性ID;属性值`（全局百分比属性，可留空）

**③ {SystemName}EquipExRandProp.csv** — 随机属性库：
```
装备ID,装备品质,装备星级,属性组ID（对应 RandPropGroup.csv 的 key）,删除
#$nID(key),nQuality(key),nStar(key),nGroupID,[]
int,int,int,int,string
```

**④ {SystemName}EquipExRandPropGroup.csv** — 随机属性组：
```
属性组ID,属性ID,属性值,属性类型 0普通属性 1全局属性,随机权重,删除
#$nGroupID(key),nPropID(key),nPropNum,nType,nRate,[]
int,int,int,int,int,string
```
> 注意：RandProp 和 RandPropGroup 是装备随机属性系统，如果新系统不涉及随机属性可以跳过。

#### 2.3 ForgePart.h — 声明

在对应区域（搜索 `m_vecShenBingEquipExHole` / `GetHoleInfo_ShenBingEquipEx`，在最后一个 EquipEx 系统的声明后追加）：

```cpp
// 成员函数
st{SystemName}EquipExHole* GetHoleInfo_{SystemName}EquipEx(WORD nPlace);
bool SetSmeltLevel_{SystemName}EquipEx(WORD nEquipPlace, WORD nLevel, WORD nIndex);

// 成员变量
std::vector<st{SystemName}EquipExHole> m_vec{SystemName}EquipExHole;
```

#### 2.4 ForgePart.cpp — 实现

在 ForgePart.cpp 中现有代码块之后（ClearHoleData、_LoadHoleDataFromDB、_SaveHoleDataToDB 三个函数内，每个函数在最后一个 EquipEx 系统的操作块后追加）：

**组 1** — clear（ClearHoleData 函数中，在最后一个 EquipEx 系统的 clear 后追加）：
```cpp
m_vec{SystemName}EquipExHole.clear();
```

**组 2** — DB 加载（_LoadHoleDataFromDB 函数中，在最后一个 EquipEx 系统的加载块后追加，**最后必须 sort**）：
```cpp
// {SystemCN}进阶装备孔数据
m_vec{SystemName}EquipExHole.clear();
st{SystemName}EquipExHole* p{SystemName}EquipEx = (st{SystemName}EquipExHole*)pEquipHole->byHole{SystemName}EquipEx;
for (int i = PERSON_EQUIPPLACE_{SYSTEM_NAME}_EX1; i < PERSON_EQUIPPLACE_{SYSTEM_NAME}_MAX; ++i, ++p{SystemName}EquipEx)
{
    if (p{SystemName}EquipEx->nPlace == 0)
        p{SystemName}EquipEx->nPlace = i;
    m_vec{SystemName}EquipExHole.emplace_back(*p{SystemName}EquipEx);
}
std::sort(m_vec{SystemName}EquipExHole.begin(), m_vec{SystemName}EquipExHole.end());
```

> ⚠️ ForgeDef.h 中的 `st{SystemName}EquipExHole` 必须实现 `bool operator<` 才能 sort。

**组 3** — DB 保存（_SaveHoleDataToDB 函数中，在最后一个 EquipEx 系统的保存块后追加）：
```cpp
holelen = m_vec{SystemName}EquipExHole.size() * sizeof(st{SystemName}EquipExHole);
if (holelen > 0 && sizeof(sEquipHole->byHole{SystemName}EquipEx) >= holelen)
    memcpy(sEquipHole->byHole{SystemName}EquipEx, &(m_vec{SystemName}EquipExHole[0]), holelen);
```

**组 3.B** — DB 保存的 **二次校验保存块**（在另一个 SaveHole 函数中，搜索 `打造部件导出数据库现场，失败，数据异常-丹灵进阶装备孔` 在最后一个 EquipEx 系统块后追加）：
```cpp
// {SystemCN}进阶装备孔
nNeedLen = m_vec{SystemName}EquipExHole.size() * sizeof(st{SystemName}EquipExHole);
if (nNeedLen <= 0 || sizeof(sEquipHole->byHole{SystemName}EquipEx) < nNeedLen)
{
    ErrorLn(ModuleNone, _NGT("打造部件导出数据库现场，失败，数据异常-{SystemCN}进阶装备孔") << nNeedLen);
    return false;
}
memcpy(sEquipHole->byHole{SystemName}EquipEx, &(m_vec{SystemName}EquipExHole[0]), nNeedLen);
```

> ⚠️ ForgePart.cpp 中存在 **两个 SaveHoleData 函数**（一个用 `holelen` 不报错，一个用 `nNeedLen` 报错）。两处都必须追加 Horcrux 块，否则数据库回写不完整。

**组 3.C** — `static_assert` 长度校验（搜索 `static_assert(sizeof(pEquipHole->byHoleMedicineEquipEx)`，在 Medicine 校验后追加）：
```cpp
static_assert(sizeof(pEquipHole->byHole{SystemName}EquipEx) >= (PERSON_EQUIPPLACE_{SYSTEM_NAME}_MAX - PERSON_EQUIPPLACE_{SYSTEM_NAME}_EX1) * sizeof(st{SystemName}EquipExHole),
    "sizeof(pEquipHole->byHole{SystemName}EquipEx) >= (PERSON_EQUIPPLACE_{SYSTEM_NAME}_MAX - PERSON_EQUIPPLACE_{SYSTEM_NAME}_EX1) * sizeof(st{SystemName}EquipExHole)");
```

**组 4** — GetHoleInfo 实现：
```cpp
st{SystemName}EquipExHole* CForgePart::GetHoleInfo_{SystemName}EquipEx(WORD nPlace)
{
    for (auto& it : m_vec{SystemName}EquipExHole)
    {
        if (it.nPlace == nPlace)
            return &it;
    }
    return nullptr;
}
```

**组 5** — SetSmeltLevel 实现：
```cpp
bool CForgePart::SetSmeltLevel_{SystemName}EquipEx(WORD nEquipPlace, WORD nLevel, WORD nIndex)
{
    if (!m_pMaster) return false;
    if (nIndex >= MAX_EQUIP_SMELT_{SYSTEM_NAME}) return false;

    IEquipSkepPart* pEquipSkepPart = (IEquipSkepPart*)m_pMaster->GetEntityPart(ENTITYPART_PERSON_EQUIP);
    st{SystemName}EquipExHole* pEquipHole = GetHoleInfo_{SystemName}EquipEx(nEquipPlace);
    if (!pEquipHole)
    {
        ErrorLn(0, _T("【{SystemCN}进阶装备】设置强化等级，失败，孔数据为空") << nEquipPlace);
        return false;
    }

    IEquipment* pEquip = CFacadeAPI::GetEquipment(pEquipSkepPart->GetGoodsUIDByPos(nEquipPlace));
    if (pEquip)
        pEquip->UnEquip(m_pMaster, false, false);

    pEquipHole->tSmeltLv[nIndex] = nLevel;

    if (pEquip)
        pEquip->OnEquip(m_pMaster, true);

    return true;
}
```

#### 2.5 ForgeServer.cpp — 注册 Scheme

在 `LoadConfig` 函数中添加：
```cpp
if (!CScheme{SystemName}EquipEx::getInstance().LoadScheme())
{
    ErrorLn(0, _T("加载{SystemCN}进阶装备配置失败!"));
    return false;
}
```

#### 2.6 ForgeServer.h — Scheme 成员

```cpp
// {SystemCN}进阶装备随机属性
bool RandMake{SystemName}EquipExProp(int nPlace, int nQuality, int nStar, stXXBuf{SystemName}EquipEx& stXXBuf);
```

#### 2.7 IForgeServer.h — 虚接口声明

```cpp
virtual st{SystemName}EquipExHole* GetHoleInfo_{SystemName}EquipEx(WORD nPlace) = 0;
virtual bool SetSmeltLevel_{SystemName}EquipEx(WORD nEquipPlace, WORD nLevel, WORD nIndex) = 0;
```

#### 2.8 ForgeServer.vcxproj + .filters — 添加新文件

在 `.vcxproj` 的 ClCompile/ClInclude 节添加新 Scheme 文件。

---

### 阶段 3：EntityServer 工程 — 战力 + XXBuf 序列化 + 背包

#### 3.1 EntityPropBank.h — 函数声明 + XXBuf 指针定义

**有两类添加项：数据成员和函数声明。** 分别搜索对应锚点定位。

**数据成员** — 搜索 `m_pXXBufShenBingEquipEx`，在最后一个 EquipEx 系统的 XXBuf 指针后追加：
```cpp
XXBuf_{SYSTEM_NAME}* m_pXXBuf{SystemName}EquipEx;  // {SystemCN}进阶装备 XXBuf
```

**函数声明（极易遗漏！）** — 所有以下函数都需要在头文件中声明：
- `ExportDetailContext_{SystemName}EquipEx` — 详细信息导出
- `ExportDBContext_{SystemName}EquipEx` — DB 上下文导出
- `ExportShadowContext_{SystemName}EquipEx` — Shadow 上下文导出（**此函数常被遗漏！**）
- `ImportDBCreateContext_{SystemName}EquipEx` — DB 创建导入
- `ImportDefaultCreateContext_{SystemName}EquipEx` — 默认创建导入
- `ImportMapCreateContext_{SystemName}EquipEx` — 地图创建导入（通常复用 ImportDBCreateContext）

搜索 `bool ExportDetailContext_ShenBingEquipEx` 定位到声明区域，在每个函数对应的位置追加声明：
```cpp
bool ExportDetailContext_{SystemName}EquipEx(PBUF pszContext, int &nLen);
bool ExportDBContext_{SystemName}EquipEx(PBUF pszContext, int &nLen);
bool ExportShadowContext_{SystemName}EquipEx(PBUF pszContext, int &nLen);  // 易漏！
bool ImportDBCreateContext_{SystemName}EquipEx(PBUF pszContext, int nLen);
bool ImportDefaultCreateContext_{SystemName}EquipEx(PBUF pszContext, int nLen);
bool ImportMapCreateContext_{SystemName}EquipEx(PBUF pszContext, int nLen);
```

#### 3.2 EntityPropBank.cpp — XXBuf 完整接入

**⚠️ 这是整个 EquipEx 接入中最容易遗漏修改的地方！EntityPropBank.cpp 中有大量 `szFunc` 调度数组和 XXBuf 处理函数，每个都需要添加新系统的条目。参考现有 ShenBing/Medicine 等 else-if 块，在最后一个 EquipEx 系统的对应块后追加。**

本文件修改分为 **三大类**，请按顺序逐类处理：

---

##### 3.2.A XXBuf 生命周期（共 7 处）

| # | 位置 | 锚点 | 代码 |
|---|------|------|------|
| 1 | 构造函数 | 搜索 `m_pXXBufShenBingEquipEx = NULL` | `m_pXXBuf{SystemName}EquipEx = NULL;` |
| 2 | AllocXXbuf | 搜索 `GetXXBufShenBingEquipEx()` | `m_pXXBuf{SystemName}EquipEx = s_XXBufRecycler.GetXXBuf{SystemName}EquipEx();` |
| 3 | ReleaseXXbuf | 搜索 `RestoreXXBufShenBingEquipEx` | `s_XXBufRecycler.RestoreXXBuf{SystemName}EquipEx(m_pXXBuf{SystemName}EquipEx);` |
| 4 | WriteBuf | 搜索 `E EQUIPMENT_SUBCLASS_SHENBING_EX6` 的 else-if | `else if (m_byXXBufType >= EQUIPMENT_SUBCLASS_{SYSTEM_NAME}_EX1 && ...)` |
| 5 | ReadBuf | 同上 | `*(decltype(m_pXXBuf{SystemName}EquipEx))(xxBuff) = *m_pXXBuf{SystemName}EquipEx;` |
| 6 | SetEquipExRandPropContext | 搜索 `ShenBingEquipEx` 的 else-if | `else if (...) { memset/memcpy szPropContext }` |
| 7 | XXBufRecycler 类 | 搜索 `s_XXBufRecycler` 定义区域 | 添加 `GetXXBuf{SystemName}EquipEx()` 和 `RestoreXXBuf{SystemName}EquipEx()` 方法 |

> **SetEquipExRandPropContext 极易遗漏！** 不在 3.2.B 的调度数组中，而是独立的函数，需要单独添加 else-if 分支。

---

##### 3.2.B Dispatch 函数实现（共 5 个函数）

每个函数都需要在文件末尾附近添加实现（参考 ShenBingEquipEx 的实现，各函数使用 `ofixbuf` / `obuf1024` / `obuf512` 模式）：

| 函数名 | 说明 | 搜索锚点 |
|--------|------|---------|
| `ExportDetailContext_{SystemName}EquipEx` | 详细信息导出 | `ExportDetailContext_ShenBingEquipEx` |
| `ExportDBContext_{SystemName}EquipEx` | DB 上下文导出 | `ExportDBContext_ShenBingEquipEx` |
| `ExportShadowContext_{SystemName}EquipEx` | Shadow 上下文导出（**极易遗漏！**） | `ExportShadowContext_ShenBingEquipEx` |
| `ImportDBCreateContext_{SystemName}EquipEx` | DB 创建导入 | `ImportDBCreateContext_ShenBingEquipEx` |
| `ImportDefaultCreateContext_{SystemName}EquipEx` | 默认创建导入 | `ImportDefaultCreateContext_ShenBingEquipEx` |
| `ImportMapCreateContext_{SystemName}EquipEx` | 地图创建导入（通常复用 ImportDBCreateContext） | `ImportMapCreateContext_ShenBingEquipEx` |

---

##### 3.2.C Dispatch 数组条目（共 7 组数组，每组 6 条）

EntityPropBank.cpp 中有多个 `static const` 调度数组，每个数组的元素按 `EQUIPMENT_SUBCLASS` 顺序排列。**每个数组需要添加 6 个新条目**（对应 EX1~EX6）。

**关键模式**：先搜索 `ShenBing` 在数组中的条目位置，确认数组结构后，在最后一个 EquipEx 系统的条目后追加新条目。

| 数组名 | 每条目格式 | 搜索定位锚点 |
|--------|-----------|------------|
| `ExportDetailContext` | `ExportDetailContext_{SystemName}EquipEx` | `ExportDetailContext_ShenBingEquipEx` |
| `ExportDBContext` | `ExportDBContext_{SystemName}EquipEx` | 注意：**此数组在文件中出现 2 次！** 分别在 `static g_ExportDBContext[]` 和 `ExportMapContext`（复用 DB 函数）中各出现一次，需两处都加！ |
| `ExportMapContext` | `ExportDBContext_{SystemName}EquipEx`（复用 DB 函数） | 搜索 `ExportMapContext` 数组，在其中的 ShenBing 条目后追加 |
| `ExportShadowContext` | `ExportShadowContext_{SystemName}EquipEx`（**极易遗漏！**） | `ExportShadowContext_ShenBingEquipEx` |
| `ImportDefaultCreateContext` | `ImportDefaultCreateContext_{SystemName}EquipEx` | `ImportDefaultCreateContext_ShenBingEquipEx` |
| `ImportDBCreateContext` | `ImportDBCreateContext_{SystemName}EquipEx` | 注意：**此数组也在文件中出现 2 次！** 分别在 `g_ImportDBCreateContext` 和 `ImportMapCreateContext`（复用 DB 函数）中各出现一次，需两处都加！ |
| `ImportMapCreateContext` | `ImportDBCreateContext_{SystemName}EquipEx`（复用 DB 函数） | 搜索 `ImportMapCreateContext` 数组 |

> **⚠️ 特别注意**：`ExportDBContext` 和 `ImportDBCreateContext` 的数组各出现 **2 次**（一次是自身数组，一次是 Map 复用数组），必须两处都添加。`ExportShadowContext` 是独立数组，**非常容易被忽略**。

---

##### 3.2.D 实现代码参考模板

**ExportDetailContext**（ofixbuf 放入单个属性）：
```cpp
bool CEntityPropBank::ExportDetailContext_{SystemName}EquipEx(PBUF pszContext, int &nLen)
{
    if (!m_pXXBuf{SystemName}EquipEx) return false;
    ofixbuf ofixb((char*)pszContext, nLen);
    stXXBuf{SystemName}EquipEx& data = ((XXBuf_{SYSTEM_NAME}*)m_pXXBuf{SystemName}EquipEx)->data;
    // ... 写入 data 的各字段
    nLen = (int)ofixb.length();
    return true;
}
```

**ExportDBContext**（obuf1024 写入全部数据）：
```cpp
bool CEntityPropBank::ExportDBContext_{SystemName}EquipEx(PBUF pszContext, int &nLen)
{
    if (!m_pXXBuf{SystemName}EquipEx) return false;
    obuf1024 ob;
    stXXBuf{SystemName}EquipEx& data = ((XXBuf_{SYSTEM_NAME}*)m_pXXBuf{SystemName}EquipEx)->data;
    ob << data;
    nLen = (int)ob.length();
    if (nLen > 0) memcpy(pszContext, ob.data(), nLen);
    return true;
}
```

**ExportShadowContext**（同 ExportDBContext 模式）：
```cpp
bool CEntityPropBank::ExportShadowContext_{SystemName}EquipEx(PBUF pszContext, int &nLen)
{
    if (!m_pXXBuf{SystemName}EquipEx) return false;
    obuf1024 ob;
    stXXBuf{SystemName}EquipEx& data = ((XXBuf_{SYSTEM_NAME}*)m_pXXBuf{SystemName}EquipEx)->data;
    ob << data;
    nLen = (int)ob.length();
    if (nLen > 0) memcpy(pszContext, ob.data(), nLen);
    return true;
}
```

**ImportDBCreateContext**（obuf 读取反序列化）：
```cpp
bool CEntityPropBank::ImportDBCreateContext_{SystemName}EquipEx(PBUF pszContext, int nLen)
{
    if (!m_pXXBuf{SystemName}EquipEx) return false;
    stXXBuf{SystemName}EquipEx& data = ((XXBuf_{SYSTEM_NAME}*)m_pXXBuf{SystemName}EquipEx)->data;
    // 从 pszContext 反序列化到 data
    return true;
}
```

**ImportDefaultCreateContext**（默认值初始化）：
```cpp
bool CEntityPropBank::ImportDefaultCreateContext_{SystemName}EquipEx(PBUF pszContext, int nLen)
{
    // 使用默认值创建，参考 ShenBing 实现
}
```

#### 3.3 PersonEquipSkepPart.h — 战力缓存

```cpp
DWORD m_dw{SystemName}EquipExPower;        // {SystemCN}进阶装备战力
int Get{SystemName}EquipExPower();          // 计算方法
```

#### 3.4 PersonEquipSkepPart.cpp — 战力计算

**处 1** — 构造函数初始化：
```cpp
m_dw{SystemName}EquipExPower = 0;
```

**处 2** — 战力计算方法：
```cpp
int CPersonEquipSkepPart::Get{SystemName}EquipExPower()
{
    if (!m_bReculate[PROP_CLASS_NORMAL - 1])
        return m_dw{SystemName}EquipExPower;

    IForgeServer* pForgeServer = gZoneServiceProvider->GetForgeServer();
    if (!m_pMaster || !pForgeServer)
        return 0;

    int totalPower = 0;
    // 计算逻辑：遍历 6 个槽位，取装备基础属性 + smeltLv 加成
    // 参考 GetShenBingEquipExPower() 实现
    m_dw{SystemName}EquipExPower = totalPower;
    return m_dw{SystemName}EquipExPower;
}
```

**处 3** — 战力清空（`ClearPowerData` 中）：
```cpp
m_dw{SystemName}EquipExPower = 0;
```

**处 4** — 如果战力用于 artifact 等汇总（如 ShenBing 战力加到 nArtifactPower 中）：
```cpp
pMsgLook->nArtifactPower = pArtifactPart->GetArtifactPower()
    + ((IPerson*)m_pMaster)->GetEmPersonPower(emPersonPower_{SYSTEM_NAME}EquipExPower);
```

#### 3.5 PersonEquipSkepPart.cpp — 战力通知

发送到客户端的战力消息中，在对应位置追加 `Get{SystemName}EquipExPower()` 的返回值。

#### 3.6 PersonPacketSkepPart.cpp — 背包尺寸 + FillEmptyPlace

**处 1** — PACK_SIZE 数组（在 PACK_SIZE 数组末尾，对应 PACK_TYPE 枚举顺序追加）：
```cpp
MAX_PACKET_SIZE_{SYSTEM_NAME},
```

**处 2** — FillEmptyPlace 调用（在 FillEmptyPlace 调用序列末尾追加）：
```cpp
FillEmptyPlace(PACK_TYPE_{SYSTEM_NAME}_EQUIPEX);
```

#### 3.7 PersonPropBank.cpp — 总战力汇总

搜索 `后面增加战力在此行上面添加`，在之前追加：
```cpp
// {SystemCN}进阶装备战力
nPropPower += m_pMaster->GetEmPersonPower(emPersonPower_{SYSTEM_NAME}EquipExPower);
```

#### 3.8 Person.cpp — emPersonPower lambda 数组

搜索 `emPersonPower_ShenBingEquipExPower` 定位到 lambda 数组位置，在数组末尾（最后一个 lambda 后、`};` 前）追加（注意顺序必须与枚举一致）：
```cpp
//emPersonPower_{SYSTEM_NAME}EquipExPower
[](CPerson* pThis)->int {
    auto pPart = (IEquipSkepPart*)pThis->GetEntityPart(ENTITYPART_PERSON_EQUIP);
    return (nullptr == pPart ? 0 : pPart->Get{SystemName}EquipExPower());
},
```

#### 3.9 IEntityServer.h — 虚接口声明

如果 `Get{SystemName}EquipExPower()` 在 IEntityServer 中被声明为虚接口，在此追加。

#### 3.10 Equipment.h/.cpp — 装备生效三件套（**极易遗漏！**）

每个 EquipEx 装备都必须实现 **三个核心函数**，并把它们注册到 OnEquip / UnEquip 函数指针数组中。**漏改任何一处会导致：装备穿上不生效属性、卸下属性不减回**。

##### 3.10.1 Equipment.h — 三件套声明

搜索 `EquipAddProp_MedicineEquipEx`，在该行后追加：
```cpp
bool EquipAddProp_{SystemName}EquipEx(ICreature* pCreature, bool bAdd, bool bExcalcFlag);
```

搜索 `OnEquip_MedicineEquipEx`，在该行后追加：
```cpp
bool OnEquip_{SystemName}EquipEx(ICreature* pCreature, bool bFresh = true, bool bSyncFlag = true, bool bExcalcFlag = true);
```

搜索 `UnEquip_MedicineEquipEx`，在该行后追加：
```cpp
bool UnEquip_{SystemName}EquipEx(ICreature* pCreature, bool bFresh = true, bool bSyncFlag = true, bool bExcalcFlag = true);
```

##### 3.10.2 Equipment.cpp — 三件套实现

**整段复制 Medicine 三个函数体，改名 Horcrux 即可**。注意命名替换的顺序（防止误伤）：
1. `MedicineEquipEx_SP_Star` → `{SystemName}EquipEx_SP_Star`（先长后短）
2. `MedicineEquipEx_CfgSmelt1/2` → `{SystemName}EquipEx_CfgSmelt1/2`
3. `GetMedicineEquipEx_CfgSmelt1/2` → `Get{SystemName}EquipEx_CfgSmelt1/2`
4. `stMedicineEquipEx_CfgSmelt1/2` → `st{SystemName}EquipEx_CfgSmelt1/2`
5. `GetHoleInfo_MedicineEquipEx` → `GetHoleInfo_{SystemName}EquipEx`
6. `EquipAddProp_MedicineEquipEx` → `EquipAddProp_{SystemName}EquipEx`
7. `stXXBufMedicineEquipEx` → `stXXBuf{SystemName}EquipEx`
8. `MAX_EQUIP_PROP_MedicineEquipEx` → `MAX_EQUIP_PROP_{SystemName}EquipEx`

> ⚠️ **不要简单全局替换 `Medicine → Horcrux`**！Medicine 函数中可能引用了 `FootmarkEquipEx_SP_Star`（历史遗留代码），全局替换会变成 `FootmarkHorcrux...`。必须按上面的精确顺序替换。

##### 3.10.3 Equipment.cpp — 函数指针数组（**索引按 SUBCLASS 顺序！**）

Equipment.cpp 中 **3 个**独立的静态分发数组，都需注册 HorcruxEquipEx 条目：

**① CanEquip 数组** — `CEquipment::CanEquip()` 函数内（约第 741 行）：

搜索 `CanEquip_Wonderland,` 数组末尾位置：
```cpp
// 灵镜装备
&CEquipment::CanEquip_Wonderland,
// 魂器进阶装备
&CEquipment::CanEquip_Normal,    // EX1
&CEquipment::CanEquip_Normal,    // EX2
&CEquipment::CanEquip_Normal,    // EX3
&CEquipment::CanEquip_Normal,    // EX4
&CEquipment::CanEquip_Normal,    // EX5
&CEquipment::CanEquip_Normal,    // EX6
```
> ⚠️ **CanEquip 数组极易遗漏！** OnEquip/UnEquip 已被覆盖，但 CanEquip 常被忽略。缺失症状：运行时报 `"CEquipment::CanEquip 装备子类函数为空，N"`（其中 N 是 EQUIPMENT_SUBCLASS_{SYSTEM_NAME}_EX1 的值），编译期无任何警告。

**② OnEquip 数组** — `CEquipment::OnEquip()` 函数内（约第 940 行）：

搜索 `&CEquipment::OnEquip_WonderlandEquip,` 数组末尾位置：
```cpp
&CEquipment::OnEquip_WonderlandEquip,
&CEquipment::OnEquip_{SystemName}EquipEx,    // EX1
&CEquipment::OnEquip_{SystemName}EquipEx,    // EX2
&CEquipment::OnEquip_{SystemName}EquipEx,    // EX3
&CEquipment::OnEquip_{SystemName}EquipEx,    // EX4
&CEquipment::OnEquip_{SystemName}EquipEx,    // EX5
&CEquipment::OnEquip_{SystemName}EquipEx,    // EX6
```

**③ UnEquip 数组** — `CEquipment::UnEquip()` 函数内（约第 5750 行），同样在 `UnEquip_WonderlandEquip,` 之后追加 6 个 `UnEquip_{SystemName}EquipEx`。

> 三个数组均以 `EQUIPMENT_SUBCLASS` 枚举值为索引，必须严格按照 enum 顺序一一对应。新系统通常排在 `EQUIPMENT_SUBCLASS_WONDERLAND` 之后，所以所有三个数组的追加位置都是 `WonderlandEquip` 条目之后。

##### 3.10.4 Equipment.cpp — `EquipmentIsEquipEx()` 上界判断

搜索 `bool CEquipment::EquipmentIsEquipEx()` 函数：
```cpp
return m_pSchemeInfo->lGoodsSubClass >= EQUIPMENT_SUBCLASS_RIDE_EX1 && m_pSchemeInfo->lGoodsSubClass <= EQUIPMENT_SUBCLASS_MEDICINE_EX6 ...;
```

如果新系统的 SUBCLASS 值在 MEDICINE_EX6 之后（比如有 JIANG_EX、WONDERLAND 隔开），原判断会漏掉新系统。需改为：
```cpp
return (m_pSchemeInfo->lGoodsSubClass >= EQUIPMENT_SUBCLASS_RIDE_EX1 && m_pSchemeInfo->lGoodsSubClass <= EQUIPMENT_SUBCLASS_MEDICINE_EX6 && m_pSchemeInfo->lGoodsSubClass != EQUIPMENT_SUBCLASS_EXPPIG2)
    || (m_pSchemeInfo->lGoodsSubClass >= EQUIPMENT_SUBCLASS_{SYSTEM_NAME}_EX1 && m_pSchemeInfo->lGoodsSubClass <= EQUIPMENT_SUBCLASS_{SYSTEM_NAME}_EX6);
```

#### 3.11 PersonPacketSkepPart.cpp — MAX_PACKET_TOTAL_SIZE / PACK_SIZE / PACK_NAME

**3 处修改**（搜索 `MAX_PACKET_SIZE_MedicineEquipEx`）：

**处 1** — `MAX_PACKET_TOTAL_SIZE` 累加公式：
```cpp
static const int MAX_PACKET_TOTAL_SIZE = (... + MAX_PACKET_SIZE_MedicineEquipEx + MAX_PACKET_SIZE_{SystemName}EquipEx + ...);
```

**处 2** — `PACK_SIZE[PACK_TYPE_MAX]` 数组（**按 PACK_TYPE 枚举顺序**！注意新系统 PACK_TYPE 通常是最后一个，所以追加到数组末尾）：
```cpp
static const int PACK_SIZE[PACK_TYPE_MAX] = {
    ...,
    MAX_WONDERLAND_PACKET_SIZE2,
    MAX_PACKET_SIZE_{SystemName}EquipEx,    // 在 PACK_TYPE 枚举对应位置
};
```

**处 3** — `PACK_NAME[PACK_TYPE_MAX]` 中文名数组（同上，对应位置追加）：
```cpp
_GT("灵境装备"),
_GT("{SystemCN}进阶装备"),
```

#### 3.12 EntityPropBank.cpp — Reset 函数末尾 NULL 列表

搜索 `m_pXXBufMedicineEquipEx = NULL;` 在 Reset 函数末尾（紧靠 `}` 之前）的列表中追加：
```cpp
m_pXXBufMedicineEquipEx = NULL;
m_pXXBuf{SystemName}EquipEx = NULL;    // 易漏！
m_pXXBufJiangEquipEx = NULL;
```

> ⚠️ **此处独立于 3.2.A 的 7 处修改**。Reset 函数会把所有 m_pXXBuf 指针清零，遗漏会导致野指针。

---

### 阶段 4：LuaServer + EnterManager 工程

#### 4.1 GameEntityAPI.h/.cpp — Lua 导出函数声明和实现

在对应区域添加：
```cpp
// {SystemCN}进阶装备
DECLARE_LUA_FUN(GetHoleInfo_{SystemName}EquipEx);
DECLARE_LUA_FUN(SetSmeltLevel_{SystemName}EquipEx);
```

#### 4.2 EnterManager/SaveActorToVan.cpp — 战力存档（**仅在新系统需要跨服/排行榜战力时才追加**）

> ⚠️ 是否新增 `emSundry_{SystemName}EquipExPower` 取决于现有 EquipEx 系统的处理方式。**如果现有同类系统（如魂器进阶）没有添加 emSundry 战力存档**，新增系统也保持一致即可，不必强行加。
> 如确实需要：在 `CommonMsg/DGlobalMacro.h` 的 emSundry 枚举中追加，并在 SaveActorToVan.cpp 中追加 `pReqSave->nExtendSundryData[emSundry_xxx] = pPerson->GetEmPersonPower(emPersonPower_xxx)`。

---

### 阶段 5：服务器 Lua 脚本

#### 5.1 新建 Lua 脚本 — {SystemName}EquipExServer.lua

`Bin/Server/Data/Lua/EquipEx/{SystemName}EquipExServer.lua`  **（新建文件）**：

```lua
--{SystemName}EquipExServer.lua---------------------------------------------------------------------
-- 版  权: (C) 深圳冰川网络技术有限公司 2008 - All Rights Reserved
-- 描  述: {SystemCN}进阶装备 场景服
------------------------------------------------------------------------------

gNormalRequestFun["Request{SystemName}EquipExServer_AddLv"] = 1
gPublicRequestFun["Request{SystemName}EquipExServer_AddLv"] = 1

{SystemName}EquipExServer =
{
    nMsgAddLv = 1,
    nMsgShow = 2,

    tCfgSmelt1 = {},
    tCfgSmelt2 = {},

    nItemSmeltMax = 4,

    tLimit = nil,   -- 功能限制 {SystemName}EquipExServer_InitLimit
}

-- 初始化模块限制
function {SystemName}EquipExServer_InitLimit(bForce)
    local nLvMaxStar4, nLvMaxStar5 = EquipExHD_Server_GetLvMax(LuaGetThisGameWorldID())
    local nOpenFlg = 0
    if EquipExHD_Server_IsEquipExOpen(gEquipExHD_Type.n{SystemName}EquipEx) then
        nOpenFlg = 1
    end

    {SystemName}EquipExServer.tLimit = {
        nOpenFlg = nOpenFlg,
        tLvMax = {nLvMaxStar4, nLvMaxStar5},
    }

    if bForce then
        for szName, nActor in ACTOR_LIST do
            {SystemName}EquipExServer_SendFlg(nActor)
        end
    end
end

-- 请求升级
function Request{SystemName}EquipExServer_AddLv(nPlace, nType, tItem)
    local nActor = GetRequestSerialNo()
    if nActor == 0 then return end

    local nEquipUID = EquipGetGoodsUIDByPos(nActor, nPlace)
    if nEquipUID == 0 then
        NotifyClientMessage(TipType_Operate, nActor, _GT("该位置还没有装备"), InfoPos_ActorUnder+InfoPos_ChatWindow)
        return
    end
    local nEquipStar = GetEquipmentProperty(UID2Serial(nEquipUID), EQUIP_PROP_STAR_LEVEL)

    local nDBID = Serial2DBID(nActor)
    local nOldLv = {SystemName}EquipExServer_GetLv(nDBID, nPlace, nType)
    local nNewLv = 1 + nOldLv

    local tLimit = {SystemName}EquipExServer.tLimit or {tLvMax={500, 100}}
    if nOldLv >= tLimit.tLvMax[nType] then
        NotifyClientMessage(TipType_Operate, nActor, _GT("该装备已满级."), InfoPos_ActorUnder+InfoPos_ChatWindow)
        return
    end

    local tCfg = {SystemName}EquipExServer["tCfgSmelt"..nType][nPlace][nOldLv]
    local tCfgNext = {SystemName}EquipExServer["tCfgSmelt"..nType][nPlace][nNewLv]
    if not tCfgNext then
        NotifyClientMessage(TipType_Operate, nActor, _GT("该装备已满级.."), InfoPos_ActorUnder+InfoPos_ChatWindow)
        return
    end

    local nItemID = 0
    local nNum = 0
    local tItemDel = {}

    if nType == 1 then          -- 橙星
        if nEquipStar < 4 then
            NotifyClientMessage(TipType_Operate, nActor, _GT("该装备无法升级"), InfoPos_ActorUnder+InfoPos_ChatWindow)
            return
        end
        for n = 1, {SystemName}EquipExServer.nItemSmeltMax do
            local nSubClassBeg = tCfg["tItem"..n][1]
            local nSubClassEnd = tCfg["tItem"..n][2]
            local nQualityCfg  = tCfg["tItem"..n][3]
            local nStarLvCfg   = tCfg["tItem"..n][4]

            local nUidSelect = tonumber(tItem[n])
            if nSubClassBeg and nSubClassEnd then
                if nUidSelect == 0 then
                    NotifyClientMessage(TipType_Operate, nActor, _GT("材料不足，无法升级."), InfoPos_ActorUnder+InfoPos_ChatWindow)
                    return
                end
                local nSerialEquip = UID2Serial(nUidSelect)
                local nQuality = GetEquipmentProperty(nSerialEquip, EQUIP_PROP_QUALITY)
                local nStar    = GetEquipmentProperty(nSerialEquip, EQUIP_PROP_STAR_LEVEL)
                if nQuality ~= nQualityCfg or nStar ~= nStarLvCfg then
                    NotifyClientMessage(TipType_Operate, nActor, _GT("材料不足，无法升级."), InfoPos_ActorUnder+InfoPos_ChatWindow)
                    return
                end
                if nSubClassBeg > 0 and (nSubClassBeg > GetItemSubClass(nGoodsID) or GetItemSubClass(nGoodsID) > nSubClassEnd) then
                    NotifyClientMessage(TipType_Operate, nActor, _GT("材料不足，无法升级..."), InfoPos_ActorUnder+InfoPos_ChatWindow)
                    return
                end
                tItemDel[n] = nSerialEquip
            end
        end
    elseif nType == 2 then      -- 粉星
        if nEquipStar < 5 then
            NotifyClientMessage(TipType_Operate, nActor, _GT("该装备无法升级"), InfoPos_ActorUnder+InfoPos_ChatWindow)
            return
        end
        nItemID = tCfg.nItemID
        nNum = tCfg.nNum
        local nHaveCostNum = CountItem(nActor, nItemID)
        if nHaveCostNum < nNum then
            NotifyClientMessage(TipType_Operate, nActor, _GT("材料不足，无法升级."), InfoPos_ActorUnder+InfoPos_ChatWindow)
            return
        end
    else
        return
    end

    -- 扣除通用道具
    if nItemID > 0 and not RemoveItemWithPriority(nActor, nItemID, nNum,
        _NGT("{SystemCN}进阶装备升级消耗"), OssResDel_{SYSTEM_NAME}EquipEx, false, false, 0, 0, 0, 0, 0) then
        error(0, "【{SystemCN}进阶装备】消耗物品失败", GetActorName(nActor), nItemID, nNum)
        return
    end

    -- 扣除装备材料
    for _, nSerialEquip in pairs(tItemDel) do
        if not RemoveGivenItem(nActor, nSerialEquip, true,
            _NGT("{SystemCN}进阶装备升级消耗"), OssResDel_{SYSTEM_NAME}EquipEx, true, 0, 0, 0, 0, 0) then
            error(0, "【{SystemCN}进阶装备】删除装备，失败", GetActorName(nActor))
            return
        end
    end

    -- 保存等级
    if not SetSmeltLevel_{SystemName}EquipEx(nDBID, nPlace, nNewLv, nType-1) then
        error(0, "【{SystemCN}进阶装备】升级，失败", GetActorName(nActor), nPlace, nNewLv, nType)
        return
    end

    -- 通知客户端
    local tMsg = {nPlace, nType, {SystemName}EquipExServer_GetLv(nDBID, nPlace, nType)}
    {SystemName}EquipExServer_SendToClient(nActor, {SystemName}EquipExServer.nMsgAddLv, tMsg)
end

function {SystemName}EquipExServer_OnLoginHD(nActor, flag, triggerID, nDBID)
    {SystemName}EquipExServer_InitLimit()
    {SystemName}EquipExServer_SendFlg(nActor)
end

function {SystemName}EquipExServer_SendFlg(nActor, nOpenFlg)
    {SystemName}EquipExServer_SendToClient(nActor, {SystemName}EquipExServer.nMsgShow, {SystemName}EquipExServer.tLimit)
end

function {SystemName}EquipExServer_SendToClient(nActor, nMsgID, tMsg, bIsStr)
    if not tMsg then
        ClientRunScript(nActor, "ZC_{SystemName}EquipExClient_OnMessage("..nMsgID..")")
        return
    end
    if bIsStr then
        ClientRunScript(nActor, "ZC_{SystemName}EquipExClient_OnMessage("..nMsgID..","..tMsg..")")
        return
    end
    ClientRunScript(nActor, "ZC_{SystemName}EquipExClient_OnMessage("..nMsgID..","..tableToString(tMsg)..")")
end

function {SystemName}EquipExServer_GetLv(nDBID, nPlace, nType)
    nType = nType - 1
    local tHoleProp = tolua.cast(GetHoleInfo_{SystemName}EquipEx(nDBID, nPlace), "st{SystemName}EquipExHole")
    if not tHoleProp then
        return 0
    end
    return tHoleProp.tSmeltLv[nType] or 0
end

function {SystemName}EquipExServer_ResetLv(nActor)
    local nDBID = Serial2DBID(nActor)
    if nDBID <= 0 then return end
    for n = PERSON_EQUIPPLACE_{SYSTEM_NAME}_EX1, PERSON_EQUIPPLACE_{SYSTEM_NAME}_MAX-1 do
        SetSmeltLevel_{SystemName}EquipEx(nDBID, n, 0, 0)
        SetSmeltLevel_{SystemName}EquipEx(nDBID, n, 0, 1)
    end
end

function {SystemName}EquipExServer_CsvSmelt1()
    {SystemName}EquipExServer.tCfgSmelt1 = {}
    local tTable = ReadCsvFile("Scp\\{SystemName}EquipExSmelt1.csv")
    if not tTable then
        error(0, "【{SystemCN}进阶装备】读取 {SystemName}EquipExSmelt1.csv 失败!")
        return
    end
    for nID, tData in pairs(tTable) do
        if not tData[1] then return end
        {SystemName}EquipExServer.tCfgSmelt1[tData[1]] = {SystemName}EquipExServer.tCfgSmelt1[tData[1]] or {}
        local tCfg = {
            nID    = tData[1],
            nLevel = tData[2],
            tItem1 = split_string(tData[4], ";", tonumber),
            tItem2 = split_string(tData[5], ";", tonumber),
            tItem3 = split_string(tData[6], ";", tonumber),
            tItem4 = split_string(tData[7], ";", tonumber),
        }
        {SystemName}EquipExServer.tCfgSmelt1[tData[1]][tData[2]] = tCfg
    end
end

function {SystemName}EquipExServer_CsvSmelt2()
    {SystemName}EquipExServer.tCfgSmelt2 = {}
    local tTable = ReadCsvFile("Scp\\{SystemName}EquipExSmelt2.csv")
    if not tTable then
        error(0, "【{SystemCN}进阶装备】读取 {SystemName}EquipExSmelt2.csv 失败!")
        return
    end
    for nID, tData in pairs(tTable) do
        if not tData[1] then return end
        {SystemName}EquipExServer.tCfgSmelt2[tData[1]] = {SystemName}EquipExServer.tCfgSmelt2[tData[1]] or {}
        local tCfg = {
            nID     = tData[1],
            nLevel  = tData[2],
            nItemID = tData[4],
            nNum    = tData[5],
        }
        {SystemName}EquipExServer.tCfgSmelt2[tData[1]][tData[2]] = tCfg
    end
end

function {SystemName}EquipExServer_Init()
    {SystemName}EquipExServer_CsvSmelt1()
    {SystemName}EquipExServer_CsvSmelt2()
    if IsPublicGameWorld() then return end
    if not {SystemName}EquipExServer.pLoginHD then
        {SystemName}EquipExServer.pLoginHD = CreateLoginTrigger("{SystemName}EquipExServer_OnLoginHD", 0)
    end
end
{SystemName}EquipExServer_Init()
```

#### 5.1b LuaMain.lua — 注册脚本加载

在 `Bin/Server/Data/Lua/LuaMain.lua` 的 EquipEx 脚本加载序列末尾（其他 `EquipExServer.lua` 之后，聚宝盆之前）添加：
```lua
-- {SystemCN}进阶装备
RequireVersionFile("{SystemName}EquipExServer.lua")
```

> ⚠️ **常见遗漏**：新建了 `{SystemName}EquipExServer.lua` 但忘了在 `LuaMain.lua` 中注册 `RequireVersionFile`，导致脚本不会被加载执行，升级/显示请求无响应。

#### 5.2 EquipExHD_Server.lua — 活动注册

**处 1** — tFlgHD_Key 表添加：
```lua
[gEquipExHD_Type.n{SystemName}EquipEx] = gtPlayDataFight_Social.{SystemName}EquipEx_FlgHD,
```

**处 2** — InitLimit 函数添加：
```lua
{SystemName}EquipExServer_InitLimit(true)
```

#### 5.3 EquipExHD_Cfg.lua — 活动配置（**改服务端，客户端会自动转表过来**）

服务端 `Bin/Server/Data/Lua_Cehua/EquipExHD_Cfg.lua` 中 `gEquipExHD_Type` 表追加新系统：
```lua
nMedicineEquipEx = 7,	-- 丹灵
n{SystemName}EquipEx = 8,	-- {SystemCN}
}
```

> ⚠️ **不要直接改客户端的 `Bin/LWClient/LuaScript/Lua/Lua_CeHua/EquipExHD_Cfg.lua`**！该文件是从服务端 Lua_Cehua 转表生成的产物，手改会被下次转表覆盖。所有"策划配置类"的 Lua_Cehua 文件都遵循这一规则：**只改服务端，客户端通过工具转换过来**。

> ⚠️ **gEquipExHD_Cfg 中的 `tAutoHD`（自启项）和 `[1015]/[1016]`（奖励批次）等具体数值由策划填写**，程序员只需要保证 `gEquipExHD_Type` 中有对应的类型常量即可。不要在程序接入中预填这些值。

#### 5.4 PlayData.lua (Social) — tPlayDataFight 标志

在 `gtPlayDataFight_Social` 中添加：
```lua
{SystemName}EquipEx_FlgHD = N,     -- {SystemCN}进阶装备活动标记
```

---

### 阶段 6：客户端 Lua 代码

客户端 EquipEx 涉及 **约 24 个文件**，涵盖协议常量、数据解析、业务逻辑、UI 窗口四个层次。

#### 6.1 数据层 — ForgePart.lua

**处 1** — 成员初始化：
```lua
self.m_tHole{SystemName}EquipEx = {},    -- {SystemCN}进阶装备孔数据
```

**处 2** — 重置/清零：
```lua
self.m_tHole{SystemName}EquipEx = {}
```

**处 3** — 协议解析（`ParseHoleData` 中，在最后一个 EquipEx 系统的解析块后追加，参考现有 ShenBing 块的结构）：
```lua
-- 解析{SystemCN}进阶装备
self.m_tHole{SystemName}EquipEx = {}
holereader = rktBinaryReader:new(pStruct.byHole{SystemName}EquipEx)
nEPos = PERSON_EQUIPPLACE_{SYSTEM_NAME}_EX1
nEEnd = PERSON_EQUIPPLACE_{SYSTEM_NAME}_MAX - 1
pNode = holereader:ReadStruct("st{SystemName}EquipExHole")
while pNode do
    self.m_tHole{SystemName}EquipEx[pNode.nPlace] = {}
    copy_table(self.m_tHole{SystemName}EquipEx[pNode.nPlace], pNode)
    if holereader:GetPosition() >= holereader:GetLength() then break end
    if nEPos >= nEEnd then break end
    pNode = holereader:ReadStruct("st{SystemName}EquipExHole")
    nEPos = nEPos + 1
end
```

#### 6.2 数据层 — ForgePart.lua 访问器函数

在文件末尾的 EquipEx 函数块（搜索 `GetHoleProp_RideEquipEx`）中，追加三个函数（参考 ShenBing 块的结构）：

```lua
function ForgePart:GetHoleProp_{SystemName}EquipEx(nPlace)
    return self.m_tHole{SystemName}EquipEx[nPlace]
end

function ForgePart:GetSmeltLevel_{SystemName}EquipEx(nPlace, nIndex)
    local tHoleProp = self:GetHoleProp_{SystemName}EquipEx(nPlace)
    if not tHoleProp then
        return 0
    end
    return tHoleProp.tSmeltLv[nIndex] or 0
end

function ForgePart:SetSmeltLevel_{SystemName}EquipEx(nPlace, nIndex, nLevel)
    local tHoleProp = self:GetHoleProp_{SystemName}EquipEx(nPlace)
    if not tHoleProp then
        return
    end
    tHoleProp.tSmeltLv[nIndex] = nLevel
end
```

> **注意**：这三个访问器函数是客户端 Lua 脚本（如 `{SystemName}EquipExClient.lua` 和 `{SystemName}EquipExWnd.lua`）调用 ForgePart 数据的入口，容易被遗漏。结构完全一致，直接复制替换即可。

#### 6.3 数据层 — PacketPart.lua

**至少 4 处修改**（搜索 `PACK_TYPE_MedicineEquipEx` 在最后一个 EquipEx 之后追加）：

**处 1** — 文件头部 PACK_TYPE 注释表：
```lua
PACK_TYPE_{PackType_Horcrux_Style}    -> {SystemCN}进阶
```

**处 2** — `g_PackTypeName` 中文名映射表：
```lua
[PACK_TYPE_{PackType_Horcrux_Style}]    = _GT("{SystemCN}进阶装备"),
```

**处 3** — `on_equip_func_EquipEx` 子类→函数映射表中追加 6 行 EX1~EX6：
```lua
[EQUIPMENT_SUBCLASS_{SYSTEM_NAME}_EX1] = on_equip_func_EquipEx,
[EQUIPMENT_SUBCLASS_{SYSTEM_NAME}_EX2] = on_equip_func_EquipEx,
[EQUIPMENT_SUBCLASS_{SYSTEM_NAME}_EX3] = on_equip_func_EquipEx,
[EQUIPMENT_SUBCLASS_{SYSTEM_NAME}_EX4] = on_equip_func_EquipEx,
[EQUIPMENT_SUBCLASS_{SYSTEM_NAME}_EX5] = on_equip_func_EquipEx,
[EQUIPMENT_SUBCLASS_{SYSTEM_NAME}_EX6] = on_equip_func_EquipEx,
```

**处 4** — `GetMaxSize` 函数中的 elseif 分发：
```lua
elseif pack_type == PACK_TYPE_{PackType_Horcrux_Style} then
    return MAX_PACKET_SIZE_{SystemName}EquipEx    -- {SystemCN}进阶装备
```

> ⚠️ **PACK_TYPE 命名陷阱**：服务端 C++ DGlobalMisc.h 中如果用 `PACK_TYPE_HORCRUX_EQUIPEX`（UPPER_SNAKE）则客户端必须一致；如果是 `PACK_TYPE_HorcruxEquipEx`（PascalCase 同 Medicine 风格）则用此风格。客户端 AllProtocol.lua 是协议产物，**必须以服务端枚举为准**。

#### 6.4 数据层 — Equipment.lua（**核心分发表，至少 5 处修改**）

Equipment.lua 中有 **多个 if/elseif 调度块** 散布在文件各处，每个块都需要为新系统追加分支。**这是最容易遗漏 1 个或多个分发点的地方！**

**处 1** — `BatchUpdatePropForShadow` 调度（搜索 `BatchUpdatePropForShadow_Normal`）：
```lua
elseif subclass>=EQUIPMENT_SUBCLASS_{SYSTEM_NAME}_EX1 and subclass<=EQUIPMENT_SUBCLASS_{SYSTEM_NAME}_EX6 then
    return self:BatchUpdatePropForShadow_Normal(reader, len)
```

**处 2** — `Equipment.PreBuildShadow` 调度（同函数下一个 elseif）：
```lua
elseif subclass>=EQUIPMENT_SUBCLASS_{SYSTEM_NAME}_EX1 and subclass <= EQUIPMENT_SUBCLASS_{SYSTEM_NAME}_EX6 then
    return Equipment.PreBuildNormalShadow(reader, len)
```

**处 3** — `BatchUpdatePropForDetail` 调度（搜索 `BatchUpdatePropForDetail_MedicineEquipEx`）：
```lua
elseif subclass>=EQUIPMENT_SUBCLASS_{SYSTEM_NAME}_EX1 and subclass<=EQUIPMENT_SUBCLASS_{SYSTEM_NAME}_EX6 then
    return self:BatchUpdatePropForDetail_{SystemName}EquipEx(reader, len)
```

**处 4** — `OnUpdateXXBuf` 调度（搜索 `OnUpdateXXBuf_MedicineEquipEx`）：
```lua
elseif _type >=EQUIPMENT_SUBCLASS_{SYSTEM_NAME}_EX1 and _type<=EQUIPMENT_SUBCLASS_{SYSTEM_NAME}_EX6 then
    return self:OnUpdateXXBuf_{SystemName}EquipEx(reader)
```

**处 5** — `IsAllowEnchant` 类的简单 `return true` 块（搜索同样的 EquipEx 块格式）：
```lua
elseif subclass>=EQUIPMENT_SUBCLASS_{SYSTEM_NAME}_EX1 and subclass<=EQUIPMENT_SUBCLASS_{SYSTEM_NAME}_EX6 then
    return true
```

**处 6** — 单件评分 `ComputeScore` 调度（**两处！**），分别在 ~1683 行和 ~4297 行（带和不带尾随空格）：
```lua
elseif self:IsMedicineEquipEx() then
    return self:ComputeScore_MedicineEquipEx()
elseif self:IsHorcruxEquipEx() then              -- 在 Medicine 之后追加
    return self:ComputeScore_{SystemName}EquipEx()
```

**处 7** — 完整功能函数集（约 80 行，可整段复制 Medicine 块改名）：
- `Equipment:Is{SystemName}EquipEx()` — 类型判断
- `Equipment:OnUpdateXXBuf_{SystemName}EquipEx(reader)` — XXBuf 更新
- `Equipment:BatchUpdatePropForDetail_{SystemName}EquipEx(reader, len)` — 详细信息
- `Equipment:ComputeScore_{SystemName}EquipEx()` — 单件评分
- `Equipment:ComputeScoreAll_{SystemName}EquipEx()` — 总评分（含强化）

> ⚠️ **必须使用 grep 检查所有 `MedicineEquipEx` 出现位置**，每一处通常都需要追加 Horcrux/新系统的对应处理。Equipment.lua 中遗漏一处分支可能导致：装备 tooltip 不显示、属性不更新、评分错误等问题。

#### 6.4.B 装备外观/分类列表 — EquipPart.lua

在 `g_EquipSubClassName`（中文名表）中追加 6 行：
```lua
[EQUIPMENT_SUBCLASS_{SYSTEM_NAME}_EX1] = _GT("..."),
...
[EQUIPMENT_SUBCLASS_{SYSTEM_NAME}_EX6] = _GT("..."),
```

#### 6.5 业务逻辑层 — {SystemName}EquipExClient.lua **（新建文件）**

按以下结构新建 `Bin/LWClient/LuaScript/Lua/Client/EquipEx/{SystemName}EquipExClient.lua`：

```lua
--{SystemName}EquipExClient.lua----------------------------------------------------------------------
-- 描  述: {SystemCN}进阶装备 客户端逻辑
------------------------------------------------------------------------------

{SystemName}EquipExClient = {
    nMsgAddLv = 1,
    nMsgShow = 2,
    tLimit = nil,
}

function {SystemName}EquipExClient.OnMessage(nMsgID, tMsg)
    if nMsgID == {SystemName}EquipExClient.nMsgShow then
        {SystemName}EquipExClient.tLimit = tMsg
        -- 刷新 UI 状态
    elseif nMsgID == {SystemName}EquipExClient.nMsgAddLv then
        -- 更新升级结果
    end
end

-- 注册消息处理
function {SystemName}EquipExClient.Init()
    -- 通过 ZoneClientRunScriptFunc 注册
end
```

#### 6.6 CSV 转表注册

客户端需要通过 **两处注册** 将服务端 CSV 配置同步到客户端：

**① LoginCsvFileList.txt** — `Bin/LWClient/editordata/LoginCsvFileList.txt`（在现有 EquipEx 系统的 CSV 条目后追加）：
```
{SystemName}EquipExRandProp.csv
{SystemName}EquipExRandPropGroup.csv
{SystemName}EquipExSmelt1.csv:binary
{SystemName}EquipExSmelt2.csv
```
> 注意：Smelt1.csv 有时带有 `:binary` 标记（参考现有系统的写法）。

**② DSchemeNameDef.lua** — `Client/Scheme/DSchemeNameDef.lua`（在对应注释块后追加）：
```lua
--------------------------{SystemCN}装备------------------------
HORCRUXEQUIPEXSMELT1_CSV = "{SystemName}EquipExSmelt1"
HORCRUXEQUIPEXSMELT2_CSV = "{SystemName}EquipExSmelt2"
HORCRUXEQUIPEXRANDPROP_CSV = "{SystemName}EquipExRandProp"
--------------------------{SystemCN}装备------------------------
```

#### 6.7 UI 层 — {SystemName}EquipExWnd.lua **（新建文件）**

`GuiSystem/WindowList/EquipEx/{SystemName}EquipExWnd.lua`：
- 约 1270 行的 UI 窗口，含装备位显示、Smelt1/Smelt2 两个强化页签、材料选择、动画播放等
- 参考 `ShenBingEquipExWnd.lua` 实现

> ⚠️ **实体 View UID 冲突**：EquipExWnd 必须使用与主窗口**不同**的 `GUI_ENTITY_ID_XXX` 常量，否则关闭 EquipExWnd 会导致主窗口的模型消失。每种 EquipEx 系统都有独立的 ID（如 `GUI_ENTITY_ID_HORCRUX_SKINUPGRADE`、`GUI_ENTITY_ID_RIDE_SKIN`）。

> ⚠️ **模型加载使用正确的系统客户端**：EquipExWnd 的模型加载函数（如 `ShowXxxModel()`）必须使用对应系统的 Client（如 `IGame.HorcruxClient`、`IGame.RideClient`），不要错误引用 `IGame.ArtifactClient`。

#### 6.7.A 特殊模式：主窗口嵌入（HorcruxUpgradeWidget 模式）

**适用场景**：主系统（如魂器 Horcrux）在开发时已预见到 EquipEx 扩展，在 UI 中预先设计了双页布局（Page 1 = 主系统，Page 2 = EquipEx 装备页），EquipEx 相关的控件和逻辑已作为注释块预留。

**前置检查**：搜索主 Widget 文件中是否存在带 `--[[` 块注释的 EquipEx 相关代码，如：
```lua
--[[for n = 1, self.nEquipMax do
    local item = CommonGoodCellClass:new{}
    -- 预留的 EquipEx 装备格子创建
end--]]
```

**所需修改**（共 5~6 处）：

| # | 修改点 | 说明 |
|---|--------|------|
| 1 | 取消注释装备格子创建循环 | 在 `Attach` 中取消注释 `for n = 1, self.nEquipMax do` 循环，并**修复格子位置偏移**：`SetUserData(n + EX1)` → `SetUserData(n - 1 + EX1)`，使格子 1~6 正确映射到 EX1~EX6 |
| 2 | 启用 Page BG 按钮显隐 | 在 `ShowDetail` 中将 `SetActive(false--[[IsOpen()--]])` → `SetActive(IsOpen())`，使页签栏仅在 EquipEx 开启时可见 |
| 3 | 启用背包按钮 | 在 `OnBtnBag` 中取消注释 `IGame.XxxEquipExClient:ShowWnd()` |
| 4 | 取消注释装备渲染循环 | 在 `RefreshEquip` 中取消注释渲染循环，并**修复 `GetUpgradeFlag` 偏移**：`GetUpgradeFlag(nPlace-1)` → `GetUpgradeFlag(nPlace)`，与 `CanEquipBetter` 一致 |
| 5 | 启用红点检测 | 将 `local bShow = false--CanEquipBetter()` → `local bShow = CanEquipBetter() or CanLvUpRedDot()`。另见 §6.7.C **红点注册完整路径**（主界面入口 + 主窗口页签的完整红点注册） |
| 6 | 事件绑定确认 | 确认 `EVENT_SKEP_ONEQUIP` / `EVENT_SKEP_UNEQUIP` 已绑定到 `RefreshEquip` |

**修复 EquipExWnd 的模型冲突**（关键！）：
如果 EquipExWnd 已经存在，需要确保其模型不与主窗口冲突：

- **实体 UID**：将 `param.UID` 从 `GUI_ENTITY_ID_{MAIN}` 改为 `GUI_ENTITY_ID_{SYSTEM}_SKINUPGRADE`（独立的 ID）
- **模型加载**：将 `ShowHorcruxModel` 中的 `IGame.ArtifactClient` 替换为对应系统的 Client
- **配置表**：使用对应系统的 Skin CSV（如 `HORCRUX_SKIN_CSV`）而非 `ARTIFACTUPGRADE_CSV`
- **位置配置**：使用对应系统的 ModelCfg 函数（如 `GetHorcruxModelCfg`）而非 `gArtifactModelCfg`

**注意事项**：
- 开发前先搜索所有 `--[[` 块注释，确认是否有预留代码
- 检查 `UpdateMergeEquipCfg`（在 `RideEquipExClient.lua` 中）是否已有新系统的索引项
- 检查 `EquipExHD_Cfg.lua` 的 `gEquipExHD_Type` 是否已有新系统的类型常量
- 检查 `HorcruxEquipExClient.lua` 中需要的函数（`IsOpen`、`ShowWnd`、`GetUpgradeFlag`、`CanEquipBetter`、`CanLvUpRedDot`）是否都已实现

#### 6.7 UI 层 — {SystemName}EquipExWnd.prefab **（新建文件）**

`GuiSystem/WindowList/EquipEx/{SystemName}EquipExWnd.prefab`：
- Unity UI 预设文件，UIWindowBehaviour（GUID: 27c4d489...）挂在根节点
- 控件按类型登记到 Controls/Labels/Images/Buttons/Toggles/ScrollRects/Objects

#### 6.7.B 客户端跨文件分发表清单（**容易遗漏！按文件清点**）

下表是新系统接入时**必须修改的客户端文件清单**，每个都需要追加新系统的对应分支：

| # | 文件 | 修改内容 | 锚点搜索 |
|---|------|---------|---------|
| 1 | `Client/EntityClient/Entity/Equipment.lua` | 至少 5+ 处 elseif 调度 + 完整功能函数集 | `MedicineEquipEx` |
| 2 | `Client/EntityClient/EntityPart/PacketPart.lua` | 4 处：注释/中文名/on_equip 映射/GetMaxSize | `PACK_TYPE_MedicineEquipEx` |
| 3 | `Client/EntityClient/EntityPart/EquipPart.lua` | 6 行子类→中文名 | `EQUIPMENT_SUBCLASS_MEDICINE_EX1` |
| 4 | `Client/EntityClient/EntityPart/ForgePart.lua` | 4 处：成员/重置/解析块/三个访问器函数 | `m_tHoleMedicineEquipEx` |
| 5 | `Client/EquipMerge/EquipMergeClient.lua` | 1 行 PACK_TYPE 列表 | `PACK_TYPE_MedicineEquipEx,` |
| 6 | `Client/Misc/ZoneClientRunScriptFunc.lua` | 1 个 ZC_*OnMessage 路由函数 | `ZC_MedicineEquipExClient_OnMessage` |
| 7 | `Client/Misc/PasterGoodsInfo.lua` | 1 个 elseif IsXxxEquipEx 块 | `IsMedicineEquipEx` |
| 8 | `Client/ModuleList.lua` | 1 行模块路径注册 | `MedicineEquipExClient =` |
| 9 | `Client/Scheme/DSchemeNameDef.lua` | 3 行 CSV 名常量 | `MEDICINEEQUIPEXSMELT1_CSV` |
| 10 | `Client/GameHelp.lua` | 4 处：Is* / Is*_SubClass / IsEquipExBy* / GetPackTypeBySubClass | `MedicineEquipEx` |
| 11 | `GuiSystem/GuiWindowList.lua` | 1 行窗口模块注册 | `MedicineEquipExWnd =` |
| 12 | `GuiSystem/GuiAssetList.lua` | 1 行 prefab 路径 | `MedicineEquipExWnd =` |
| 13 | `GuiSystem/WindowList/Forge/ForgeMerge/ForgeMergeWidget.lua` | 6 行子类列表 | `EQUIPMENT_SUBCLASS_MEDICINE_EX` |
| 14 | `GuiSystem/WindowList/Forge/ForgeMerge/ChoseMaterialWidget.lua` | 1 个 if 过滤块 | `IsMedicineEquipEx_SubClass` |
| 15 | `GuiSystem/WindowList/Package/PersonPackSkepWidget.lua` | 1 行 or IsXxx_SubClass 链 | `IsMedicineEquipEx_SubClass` |
| 16 | `GuiSystem/WindowList/Tooltips/EquipTooltipsWidget.lua` | 4 处：评分调度/SetBasicInfo/SetAdditionalInfo + 完整函数集 | `MedicineEquipEx` |
| 17 | `Bin/Server/Data/Lua_Cehua/EquipExHD_Cfg.lua` | **服务端**配置文件，加 `n{SystemName}EquipEx = N`（客户端 Lua_CeHua 同名文件由转表自动同步，**不要直接改客户端**） | `nMedicineEquipEx` |

**审计方法**：实现完成后，用此命令 grep 检查每个文件是否补齐：
```bash
grep -l "MedicineEquipEx" e:/MyServer2/Bin/LWClient/LuaScript/Lua/ -r
```
将结果与上表对照，**每个文件都必须有对应的 Horcrux/新系统引用**，否则就是漏改。

#### 6.7.C 红点注册完整路径（**极易遗漏！**）

新系统的红点需要注册 **3 个层级**，缺一不可：

**层级 1 — 主界面入口红点**（`MainRightBottomWindow.lua`）：

主界面右下方面板的按钮红点由该文件管理，涉及 3 处修改：

```lua
-- ① FunName_TransName 表：按钮名称 → nIndex 映射（用于 MainRightIsCanUpGrade 调度）
[_GT("{SystemCN}")] = N,   -- N = 当前最大值+1
```

```lua
-- ② EventIdToLayoutName 表：事件 ID → layout 名称映射（事件触发时只刷新特定 layout）
[_GT("{SystemCN}")] = {MSG_MODULEID_{SYSTEM_NAME}, EVENT_{SYSTEM}EQUIP_UPGRADE_RETURN, },
```

```lua
-- ③ SubscribeWinExecute / UnSubscribeWinExecute：事件订阅/取消订阅
-- Subscribe（参照 Medicine，MSG_MODULEID_MEDICINE → MSG_MODULEID_{SYSTEM_NAME}）：
rktEventEngine.SubscribeExecute(MSG_MODULEID_{SYSTEM_NAME}, SOURCE_TYPE_SYSTEM, {SYSTEM_NAME}_UI_EVENT_LV_UP, self.OnEventRefreshRedDot, self)
rktEventEngine.SubscribeExecute(MSG_MODULEID_{SYSTEM_NAME}, SOURCE_TYPE_SYSTEM, {SYSTEM_NAME}_UI_EVENT_TRAIN_UP, self.OnEventRefreshRedDot, self)
rktEventEngine.SubscribeExecute(MSG_MODULEID_{SYSTEM_NAME}, SOURCE_TYPE_SYSTEM, {SYSTEM_NAME}_UI_EVENT_STATE, self.OnEventRefreshRedDot, self)
rktEventEngine.SubscribeExecute(MSG_MODULEID_{SYSTEM_NAME}, SOURCE_TYPE_SYSTEM, {SYSTEM_NAME}_UI_EVENT_SKIN_UPGRADE, self.OnEventRefreshRedDot, self)
-- UnSubscribe 同理，使用 UnSubscribeExecute
```

> FunName_TransName 决定红点检查函数调度，EventIdToLayoutName 决定事件触发时的局部刷新路径，SubscribeExecute 实际注册事件监听。**三者缺一不可**，否则入口按钮不会显示红点。

搜索锚点：`[_GT("丹药")]`（FunName_TransName）、`[_GT("丹药")]`（EventIdToLayoutName）、`MEDICINE_UI_EVENT_LV_UP`（SubscribeExecute）

**层级 2 — 主窗口（{SystemName}Window.lua）内部页签红点**：

如果新系统有独立的主窗口（如 HorcruxWindow），需要在窗口内订阅 EquipEx 事件并刷新页签红点：

```lua
-- ① 在 m_ArrSubscribeEvent 中取消注释或添加 EVENT_{SYSTEM}EQUIP_UPGRADE_RETURN 订阅
{ e = EVENT_{SYSTEM}EQUIP_UPGRADE_RETURN, s = SOURCE_TYPE_UNKNOW, i = 0, f = function(event, srctype, srcid, nType) self:RefeshRedDotState() end},

-- ② 在 RefeshRedDotState（或等效的红点刷新函数）中加入 EquipEx 条件
controls.m_UpgradeRedDot.gameObject:SetActive(<原有条件> or IGame.{SystemName}EquipExClient:CanEquipBetter() or IGame.{SystemName}EquipExClient:CanLvUpRedDot())
```

> 搜索锚点：`EVENT_MEDICINEEQUIP_UPGRADE_RETURN`（订阅）、`MEDICINE_UI_EVENT_TRAIN_UP`、`IGame.MedicineEquipExClient:CanEquipBetter()`

**层级 3 — GameHelp.lua 红点检查函数**：

```lua
function GameHelp:IsShow{SystemName}RedDot(nGoodsID)
    local sysRed = IGame.{SystemName}Client:CanLvUp() or IGame.{SystemName}Client:IsHaveTrain() or IGame.{SystemName}Client:HaveSkinLvUp()
    if not sysRed then
        return IGame.{SystemName}EquipExClient:CanEquipBetter() or IGame.{SystemName}EquipExClient:CanLvUpRedDot()
    end
    return sysRed
end
```

> 关键：**不要引用错客户端**。EquipEx 回退必须使用 `IGame.{SystemName}EquipExClient`，而非其他已接入系统的 Client。

**红点事件流**：
```
背包获得新物品 → EVENT_SKEP_ADD_GOODS → MainRightBottomWindow:OnEventAddGoods
  → RefreshRedDot() → _realDoRefreshRedDot
  → GameHelp:MainRightIsCanUpGrade(N) → IsShow{SystemName}RedDot()
  → IGame.{SystemName}EquipExClient:CanEquipBetter() or CanLvUpRedDot()
  → SysRedDotsMgr.UpdateSysRedDot("MainRightBottom", "{SystemCN}", flag)
```

**常见遗漏**：
| 遗漏点 | 症状 | 修复 |
|--------|------|------|
| FunName_TransName 缺少条目 | 全量刷新时不会检查该系统 | 添加 `[_GT("{SystemCN}")] = N` |
| EventIdToLayoutName 缺少条目 | 事件触发时不会刷新该系统 | 添加 `[_GT("{SystemCN}")] = {MSG_MODULEID_{SYSTEM_NAME}, ...}` |
| SubscribeExecute 缺少订阅 | 事件触发但 MainRightBottom 没收到 | 添加 4 个 HORCRUX/MEDICINE 风格的订阅 |
| 窗口内 EVENT 订阅被注释 | 窗口打开时页签红点不刷新 | 取消注释 EVENT_{SYSTEM}EQUIP_UPGRADE_RETURN |
| IsShow*RedDot 中的 EquipEx 回退被注释 | EquipEx 红点永远不显示 | 取消注释并确保使用正确的 Client 名 |
| IsShow*RedDot 引用了错误的 Client | EquipEx 红点逻辑检查其他系统 | 将 `IGame.OtherEquipExClient` 改为 `IGame.{SystemName}EquipExClient` |

#### 6.8 注册文件

以下文件需要添加新系统的引用/注册：

| 文件 | 修改内容 | 查找锚点 |
|------|----------|---------|
| `GuiSystem/GuiWindowList.lua` | + `{SystemName}EquipExWnd` 注册 | 搜索 `ShenBingEquipExWnd` |
| `GuiSystem/GuiAssetList.lua` | + prefab 路径 | 搜索 `ShenBingEquipExWnd` |
| `Client/ModuleList.lua` | + Client module 注册 | 搜索 `ShenBingEquipExClient` |
| `Common/EventDef.lua` | + 相关事件定义 | 搜索 `ShenBingEquipEx` |
| `Client/Scheme/DSchemeNameDef.lua` | + CSV 配置名 | 搜索 `ShenBingEquipEx` |
| `Client/GameHelp.lua` | + 类型判断函数 | 搜索 `ShenBingEquipEx` |
| `Client/Misc/ZoneClientRunScriptFunc.lua` | + OnMessage 路由 | 搜索 `ShenBingEquipEx` |
| `Client/Misc/PasterGoodsInfo.lua` | + 装备提示信息 | 搜索 `ShenBingEquipEx` |
| `Client/EquipMerge/EquipMergeClient.lua` | + 装备融合支持 | 搜索 `ShenBingEquipEx` |
| `Client/StrongGuide/StrongGuideManager.lua` | + 变强引导 | 搜索 `ShenBingEquipEx` |
| `Client/Artifact/ArtifactClient.lua` | + 神兵相关战力汇总 | 搜索 `ShenBingEquipEx` |

#### 6.9 UI 控件层引用

以下 UI 控件/Widget 中需要添加对新系统装备位的判断：

| 文件 | 修改内容 |
|------|----------|
| `EquipTooltipsWidget.lua` | 装备 Tooltip 显示 |
| `PersonPackSkepWidget.lua` | 背包中显示 |
| `ForgeMergeWidget.lua` | 锻造合并 |
| `ChoseMaterialWidget.lua` | 选择材料（过滤条件） |
| `ArtifactUpgradeWidget.lua` | 神兵升级界面 |
| `AppearShowWnd.lua` | 外观展示 |

---

## 验证清单

### C++ 编译验证
- [ ] `_buildserver.bat Release` 编译通过
- [ ] `_buildcluster.bat Release` 编译通过（如涉及 Social 服务）
- [ ] tolua++ 绑定生成无报错

### 服务端跨文件分发表清单（**容易遗漏！按文件清点**）

下表是新系统接入时**必须修改的服务端文件清单**，每个都需要追加新系统的对应分支（用 `MedicineEquipEx` 作为锚点）：

| # | 文件 | 修改要点 |
|---|------|---------|
| 1 | `Server/EntityServer/Src/Equipment.h` | 三件套声明：EquipAddProp/OnEquip/UnEquip；GetXxxEquipExPower 虚接口 |
| 2 | `Server/EntityServer/Src/Equipment.cpp` | 三件套实现 + OnEquip/UnEquip 函数指针数组 + EquipmentIsEquipEx 上界 + GetXxxEquipExPower |
| 3 | `Server/EntityServer/Src/EntityPropBank.h` | XXBuf 指针成员 + 6 个 Dispatch 函数声明（**ExportShadowContext 易漏**） |
| 4 | `Server/EntityServer/Src/EntityPropBank.cpp` | 见 3.2 节的 7+6+7 处 + Reset 函数末尾 NULL 列表 |
| 5 | `Server/EntityServer/Src/PersonEquipSkepPart.h` | m_dwXxxEquipExPower 成员 + GetXxxEquipExPower 函数 |
| 6 | `Server/EntityServer/Src/PersonEquipSkepPart.cpp` | 战力成员初始化 + Get 函数实现 + ClearPowerData |
| 7 | `Server/EntityServer/Src/PersonPropBank.cpp` | nPropPower += GetXxxEquipExPower() 总战力累加 |
| 8 | `Server/EntityServer/Src/PersonPacketSkepPart.cpp` | MAX_PACKET_TOTAL_SIZE 公式 + PACK_SIZE 数组 + PACK_NAME 数组 + FillEmptyPlace |
| 9 | `Server/EntityServer/Src/Person.cpp` | emPersonPower lambda 数组追加 |
| 10 | `Server/EntityServer/Include/IEntityServer.h` | 虚接口声明（GetXxxEquipExPower） |
| 11 | `Server/ForgeServer/Src/ForgePart.h` | m_vec 成员 + GetHoleInfo + SetSmeltLevel 声明 |
| 12 | `Server/ForgeServer/Src/ForgePart.cpp` | clear/DB 加载/DB 保存（**两处 SaveHole**）/static_assert/Restore（含 sort） |
| 13 | `Server/ForgeServer/Src/ForgeServer.cpp` | LoadConfig 中加载 Scheme + RandMakeEquipProperty 实现 + 函数指针数组 |
| 14 | `Server/ForgeServer/Src/ForgeServer.h` | 成员 + RandMake 声明 |
| 15 | `Server/ForgeServer/Include/IForgeServer.h` | 虚接口（GetHoleInfo + SetSmeltLevel + GetCfgSmelt1/2） |
| 16 | `Server/ForgeServer/Src/SchemeXxxEquipEx.h/cpp` | **新建文件** Scheme 类 + CSV 加载 |
| 17 | `Server/ForgeServer/Build/ForgeServer.vcxproj+.filters` | 新文件登记 |
| 18 | `Server/LuaServer/Src/GameEntityAPI.h` | Lua 导出函数声明（GetHoleInfo + SetSmeltLevel） |
| 19 | `Server/LuaServer/Src/GameEntityAPI.cpp` | Lua 导出函数实现 |
| 20 | `Server/EnterManager/Src/SaveActorToVan.cpp` | 战力存档（**视项目现状决定是否新增 emSundry**，参考现有 EquipEx 系统） |
| 21 | `CommonMsg/DEntityProp.h` | PERSON_EQUIPPLACE_XXX_EX1~MAX 枚举 + EQUIPMENT_SUBCLASS_XXX_EX1~EX6 枚举 |
| 22 | `CommonMsg/DGlobalMacro.h` | MAX_EQUIPHOLE_DATALEN_XXX + MAX_PACKET_SIZE_XXX + emPersonPower_XxxEquipExPower（emSundry 视情况） |
| 23 | `CommonMsg/DGlobalMisc.h` | PACK_TYPE_XXX_EQUIPEX 枚举 |
| 24 | `CommonMsg/ForgeDef.h` | MAX_EQUIP_SMELT/PROP/SP_Star 宏 + stXxxEquipExHole 结构体（含 operator<）+ Smelt1/2 配置结构体 |
| 25 | `Common/IGameDatabaseDef.h` | DBREQ_EQUIPHOLE_INFO 中 byHoleXxxEquipEx 字段 |
| 26 | `Common/OssLogDef.h` | OssResAdd_XxxEquipEx + OssResDel_XxxEquipEx |
| 27 | `Common/DEntityBuildMsg.h` | stXXBufXxxEquipEx 结构体 |
| 28 | `Common/XXBufDef.h` | XXBUF_BEGIN/END 宏定义 XXBuf_XXX 类型（**易漏**） |

**审计方法**：实现完成后用此命令批量检查：
```bash
grep -l "MedicineEquipEx" e:/MyServer2/Server/ -r --include="*.h" --include="*.cpp"
grep -l "MedicineEquipEx" e:/MyServer2/Common/ -r --include="*.h"
grep -l "MedicineEquipEx" e:/MyServer2/CommonMsg/ -r --include="*.h"
```
**结果中每个文件都必须有对应的 Horcrux/新系统引用**。

### EntityPropBank.cpp 完整性检查清单
- [ ] **构造函数**：`m_pXXBuf{SystemName}EquipEx = NULL;`
- [ ] **AllocXXbuf**：`m_pXXBuf{SystemName}EquipEx = s_XXBufRecycler.GetXXBuf{SystemName}EquipEx();`
- [ ] **ReleaseXXbuf**：`s_XXBufRecycler.RestoreXXBuf{SystemName}EquipEx(m_pXXBuf{SystemName}EquipEx);`
- [ ] **WriteBuf**：else-if for EQUIPMENT_SUBCLASS_{SYSTEM_NAME}_EX1~EX6
- [ ] **ReadBuf**：else-if for EQUIPMENT_SUBCLASS_{SYSTEM_NAME}_EX1~EX6
- [ ] **SetEquipExRandPropContext**：else-if for EQUIPMENT_SUBCLASS_{SYSTEM_NAME}_EX1~EX6
- [ ] **XXBufRecycler**：Get/Restore 方法
- [ ] **ExportDetailContext 函数实现**
- [ ] **ExportDetailContext 数组**：6 条 EX1~EX6
- [ ] **ExportDBContext 函数实现**
- [ ] **ExportDBContext 数组**：6 条（自身数组）
- [ ] **ExportMapContext 数组**：6 条（复用 ExportDBContext）
- [ ] **ExportShadowContext 函数实现**
- [ ] **ExportShadowContext 数组**：6 条
- [ ] **ImportDBCreateContext 函数实现**
- [ ] **ImportDBCreateContext 数组**：6 条（自身数组）
- [ ] **ImportMapCreateContext 数组**：6 条（复用 ImportDBCreateContext）
- [ ] **ImportDefaultCreateContext 函数实现**
- [ ] **ImportDefaultCreateContext 数组**：6 条
- [ ] **XXBufDef.h**：XXBuf_{SYSTEM_NAME} 宏包装类型定义
- [ ] **EntityPropBank.h 函数声明**：所有 6 个 Dispatch 函数

### 服务端功能验证
- [ ] DB Hole 数据加载正常（查看日志中 ForgePart DB 加载行）
- [ ] SmeltLevel 查询和设置正常
- [ ] 战力计算正确（叠加到总战力后数值无异常）
- [ ] XXBuf 序列化/反序列化正常（装备 Drop 后属性保留）
- [ ] Lua `{SystemName}EquipExServer_Init()` 执行无报错
- [ ] 跨服传送后 Hole 数据不丢失
- [ ] 角色下线再登录后等级保持

### 客户端功能验证
- [ ] ForgePart.lua 协议解析正常
- [ ] 客户端 UI 窗口正常打开
- [ ] Smelt1/Smelt2 升级流程完整
- [ ] 材料选择和扣除显示正常
- [ ] 等级刷新显示正常

---

## 常见陷阱

1. **ShenBing 复制粘贴漏改**：最容易出错的是复制 `ShenBing` 代码块后遗漏替换某个引用。**特别注意**：ShenBingEquipExServer.lua 第 69 行曾出现 `RideEquipExServer.tLimit` 的复制粘贴错误（应为 `ShenBingEquipExServer.tLimit`）。所有 `tLimit` 引用必须确认使用了正确的表名。

2. **EntityPropBank.cpp 大量修改点（核心陷阱）**：XXBuf 接入远不止 6 处修改，实际需要 **3.2.A 共 7 处（生命周期）+ 3.2.B 共 6 个函数实现 + 3.2.C 共 7 组数组条目**。以下是最常遗漏的点：
   - **ExportShadowContext** — 有独立的调度数组和函数实现，极易被忽略
   - **SetEquipExRandPropContext** — 不在调度数组中，是独立的 else-if 分支
   - **ExportDBContext 数组出现 2 次** — 自身数组 + ExportMapContext 复用，两处都需要加条目
   - **ImportDBCreateContext 数组出现 2 次** — 自身数组 + ImportMapCreateContext 复用，两处都需要加
   - **AllocXXbuf** — 构造函数只是赋值 NULL，真正的分配在 AllocXXbuf 函数中
   - **XXBufRecycler** — 类末尾需要添加 Get/Restore 方法

3. **EntityPropBank.h 函数声明遗漏**：所有 6 个 Dispatch 函数（ExportDetailContext、ExportDBContext、ExportShadowContext、ImportDBCreateContext、ImportDefaultCreateContext、ImportMapCreateContext）都必须在头文件中声明，**ExportShadowContext 最常遗漏**。

4. **XXBufDef.h 缺少宏包装类型**：`stXXBuf{SystemName}EquipEx` 结构体定义在 DEntityBuildMsg.h 中，但还需要在 XXBufDef.h 中用 `XXBUF_BEGIN/XXBUF_END` 宏包装为 `XXBuf_{SYSTEM_NAME}` 类型。EntityPropBank 中使用的是后者，缺少此定义会导致编译报错。

5. **PACK_SIZE 数组顺序必须与 PACK_TYPE 枚举一致**：数组按枚举索引取值，插入位置不对会导致背包尺寸错乱。

6. **emPersonPower 枚举与 Person.cpp lambda 数组顺序一致**：两者都是按索引一一对应的，新枚举必须追加在 `emPersonPower_Max` 之前，lambda 也必须对应追加在函数表末尾。

7. **ForgePart.cpp 中 DB 加载和保存一致**：`_LoadHoleDataFromDB` 和 `_SaveHoleDataToDB` 必须使用相同的字段顺序和结构体大小。

8. **EquipExHD_Server.lua 三处修改**：tFlgHD_Key 表、InitLimit 调用、以及可能的 BeginHD/EndHD 函数都需要添加新系统。

9. **tolua++ 绑定**：`st{SystemName}EquipExHole` 结构体必须在 `Server.pkg` 中声明，否则 tolua 无法在 Lua 侧 `tolua.cast`。

10. **ForgePart.lua 协议解析**：客户端解析必须使用 `rktBinaryReader:ReadStruct("st{SystemName}EquipExHole")`，结构体名必须与 C++ 端 `tolua++` 导出的名称完全一致。

11. **`GetHoleInfo_{SystemName}EquipEx` 与 `SetSmeltLevel_{SystemName}EquipEx` 的 nIndex 语义**：Lua 侧传递的 nType（1=橙星,2=粉星）在调用 C++ 前需要减 1 转为 0-based index。

12. **EntityPropBank.cpp 使用 CRLF (\r\n) 行尾**：使用 Edit 工具编辑此文件时，`old_string` 必须包含 CRLF 换行符，否则匹配会失败。建议改用 Python 脚本批量替换以规避此问题。

13. **Python 替换字符串中的转义问题**：使用 Python `replace()` 进行代码替换时，C++ 代码中的 `&` 符号需特别注意。`\&` 在 Python 中不是转义序列，但某些 Python 版本会保留反斜杠，导致 `&` 变成 `\&`。替换时使用原始字符串 `r"..."` 或单独为 `&` 做替换。

14. **EntityPropBank.cpp 嵌套 if/else 陷阱**：在 `ReleaseAllXXBuf` 类函数中追加新系统的 else-if 块时，必须确认追加在**外层 if/else if 链**中，而**不要**意外嵌套到上一个 `if (m_pXXBufWonderlandEquip)` 内部。错误嵌套会导致 `m_byXXBufType >= EQUIPMENT_SUBCLASS_HORCRUX_EX1` 的判断**永远不会执行**（外层条件已是 WONDERLAND）。检查方法：用 grep 搜索新系统的 else-if 块，确认它的兄弟分支是 Wonderland/Medicine 等，而非套在某个 `if (m_pXXBuf...)` 内部。

15. **Equipment.cpp 四件套（CanEquip / OnEquip / UnEquip / EquipAddProp）极易遗漏**：服务端 EquipEx 的"装备生效链路"完全依赖这四组函数（声明 + 实现 + 注册到指针数组）。其中 **CanEquip 的 szFunc 数组最常遗漏**（运行时报 `"装备子类函数为空，N"`），而 OnEquip/UnEquip 缺失则会导致**装备穿戴不加属性、卸下不减属性**。这些错误无任何编译警告。

16. **OnEquip / UnEquip 函数指针数组按 SUBCLASS 索引**：数组从 EQUIPMENT_SUBCLASS_NONE 开始一一对应。新系统通常排在 WONDERLAND 之后，所以追加位置是数组末尾的 `WonderlandEquip,` 之后。**遗漏会导致**：装备 SubClass 命中数组越界或调用错误的函数。

17. **EquipmentIsEquipEx 上界判断**：当新系统的 SUBCLASS 值不在原 RIDE_EX1~MEDICINE_EX6 连续区间时（中间有 JIANG/WONDERLAND 等隔开），原 `<=` 判断会漏掉新系统。改为两个区间的 `||` 组合。

18. **新系统的战力跨服存档需要时再加**：是否新增 `emSundry_{SystemName}EquipExPower` 取决于现有同类 EquipEx 系统是否做了相应处理。如果项目中现有 EquipEx 系统的战力没有做 emSundry 存档（例如沿用某种汇总模式），新系统保持一致即可，不必强行追加。

19. **PersonPacketSkepPart.cpp 三处修改**：`MAX_PACKET_TOTAL_SIZE` 公式 + `PACK_SIZE` 数组 + `PACK_NAME` 数组都要追加。漏 MAX_PACKET_TOTAL_SIZE 可能导致背包缓冲不够、PACK_SIZE 漏导致 GetPackSize 返回 0、PACK_NAME 漏导致打日志显示空字符串。

20. **审计 EquipEx 接入完整性的"灵药"方法**：实现完成后，用以下命令检查每个文件是否补齐：
    ```bash
    grep -l "MedicineEquipEx" {project_root} -r --include="*.h" --include="*.cpp" --include="*.lua"
    ```
    将结果与"理论上应包含 Horcrux 的文件清单"对照。**每个含 MedicineEquipEx 的文件都必须有对应的 Horcrux 引用**，否则就是漏改。这是最可靠的检查方式。

---

## 参考文件映射

### 关键搜索锚点（用于定位插入位置）

| 搜索关键词 | 目标文件 |
|-----------|---------|
| `MAX_EQUIPHOLE_DATALEN_RideEquipEx` | DGlobalMacro.h |
| `PERSON_EQUIPPLACE_ShenBing_EX1` | DEntityProp.h |
| `EQUIPMENT_SUBCLASS_ShenBing_EX1` | DEntityProp.h |
| `MAX_EQUIP_SMELT_ShenBingEquipEx` | ForgeDef.h |
| `stShenBingEquipExHole` | ForgeDef.h + ForgePart.h |
| `PACK_TYPE_ShenBingEquipEx` | DGlobalMisc.h |
| `byHoleShenBingEquipEx` | IGameDatabaseDef.h |
| `OssResAdd_ShenBingEquipEx` | OssLogDef.h |
| `stXXBufShenBingEquipEx` | DEntityBuildMsg.h |
| `m_pXXBufShenBingEquipEx` | EntityPropBank.h |
| `XXBuf_ShenBing` | XXBufDef.h（**易漏！**） |
| `m_vecShenBingEquipExHole` | ForgePart.h |
| `emPersonPower_ShenBingEquipExPower` | DGlobalMacro.h |
| `后面增加战力在此行上面添加` | PersonPropBank.cpp |
| `CanEquip_Wonderland` | Equipment.cpp CanEquip szFunc 数组（**易漏！**） |
| `OnEquip_WonderlandEquip` | Equipment.cpp OnEquip/UnEquip szFunc 数组 |
| `ExportShadowContext_ShenBingEquipEx` | EntityPropBank.cpp（**易漏！**） |
| `gtPlayDataFight_Social.ShenBingEquipEx_FlgHD` | PlayData.lua |
| `ShenBingEquipExWnd` | GuiWindowList.lua |

### CSV 配置表命名约定

| 文件 | 用途 |
|------|------|
| `Scp\{SystemName}EquipExSmelt1.csv` | 橙星强化配置（材料 4 格：子类+品质+星级） |
| `Scp\{SystemName}EquipExSmelt2.csv` | 粉星强化配置（通用道具 + 数量） |
| `Scp\{SystemName}EquipExRandProp.csv` | 随机属性库 |
| `Scp\{SystemName}EquipExRandPropGroup.csv` | 随机属性组 |