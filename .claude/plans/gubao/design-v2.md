# 古宝系统（GubaoServer）设计文档 v2

## Context

策划提出"古宝"养成收集系统（G古宝v1.0.xlsx），角色105级开放。玩家通过激活、升星（0-30星/6档颜色）、注灵（0-30级/受星级限制）、套装组合等多维养成提升角色属性和战力。系统还包含自动分解（古宝 ≥5 星后再获得 1-5 星升星碎片直接分解为通用材料，无手动界面、无开关）、一键激活、三种效果类型（属性/特权/成就）。

**选定方案：C++ 核心 + Lua 效果层**
- C++ 负责：数据存储、属性计算、消息处理、战力、套装检测、激活/升星/注灵核心逻辑
- Lua 负责：成就类效果事件监听（热更新）、自动分解延迟合并（复用装备模式）、特权类效果业务逻辑

**服务端配置结构体字段原则（与本次 v2 修订）**：
只保留服务端逻辑真正依赖的列，UI 字段（资源路径、界面尺寸、浮窗尺寸、标签、是否显示、来源、跳转、名称、排序、描述）全部不在服务端结构体中出现。CSV 表结构与策划 xlsx 一致，加载时跳过 UI 列。套装归属改由 `SGubaoSuitCfg.wMemberIDs` 反向建立。

**古宝专属背包**：
- 新增独立背包类型 `PACK_TYPE_GUBAO`，容量 `MAX_GUBAO_PACKET_SIZE = 50`（= 45 种古宝碎片 + 5 种通用材料，正好填满）
- 古宝系统涉及的所有消耗 / 产出道具（升星碎片、通用升星材料、注灵材料、自动分解产出材料）策划在道具表配置 `lPackType = PACK_TYPE_GUBAO`，自动归入古宝背包，不与普通背包混用
- 对应的加扣道具调用走现有 `PersonPacketSkepPart` 通用接口，只是 `nPackType` 参数指定为 `PACK_TYPE_GUBAO`

---

## 1. 模块目录结构

```
Server/GubaoServer/
├── Build/
│   ├── GubaoServer.vcxproj
│   └── GubaoServer.vcxproj.filters
├── Include/
│   └── IGubaoServer.h          # 接口定义
└── Src/
    ├── stdafx.h / stdafx.cpp   # 预编译头
    ├── GubaoServer.h / .cpp    # 服务器主类 + 消息分发
    ├── GubaoPart.h / .cpp      # 核心组件
    └── GubaoScheme.h / .cpp    # 4张配置表加载管理
```

---

## 2. 数据结构设计

### 2.1 数据定义文件 `CommonMsg/GubaoDef.h`

参照 `CommonMsg/HorcruxDef.h`

```cpp
#pragma pack(push, 1)

#define MAX_GUBAO_NUM               45      // 古宝最大数量（配合 PACK_TYPE_GUBAO 背包 50 槽：45 种碎片 + 5 种通用材料）
#define MAX_GUBAO_STAR_LEVEL        30      // 最高星级（1-30 整数；UI 将每 5 星分 1 档色：绿/蓝/紫/红/橙/粉，共 6 档，由客户端呈现，服务端不关心）
#define MAX_GUBAO_ENCHANT_LEVEL     30      // 最高注灵等级
#define MAX_GUBAO_PROP_NUM          6       // 最大属性条数
#define MAX_GUBAO_SUIT_MEMBER       8       // 套装最大成员数

// ---- 枚举 ----

// 古宝类型
enum EGubaoType
{
    GUBAO_TYPE_NORMAL   = 1,    // 普通
    GUBAO_TYPE_FINE     = 2,    // 精品
    GUBAO_TYPE_EPIC     = 3,    // 史诗
    GUBAO_TYPE_LEGEND   = 4,    // 传奇
};

// 古宝效果类型
enum EGubaoEffectType
{
    GUBAO_EFFECT_PROP       = 1,    // 属性类：按星级逐级提升属性值
    GUBAO_EFFECT_PRIVILEGE  = 2,    // 特权类：一次性生效
    GUBAO_EFFECT_ACHIEVE    = 3,    // 成就类：按星级逐渐提升奖励
};

// OSS日志类型
enum EGubaoLogType
{
    GubaoLogType_Activate       = 1,
    GubaoLogType_StarUp         = 2,
    GubaoLogType_Enchant        = 3,
    GubaoLogType_AutoDecompose  = 4,
    GubaoLogType_OneKeyActivate = 5,
};

// ---- 运行时数据（6字节/个） ----
struct CGubaoData
{
    WORD  wGubaoID;         // 古宝ID
    BYTE  byStarLevel;      // 星级 (0=未激活, 1-30)
    BYTE  byEnchantLevel;   // 注灵等级 (0-30)
    WORD  wAchieveCount;    // 成就类累计完成次数

    CGubaoData() { memset(this, 0, sizeof(*this)); }
};

// ---- 配置结构 ----

// 古宝基础配置（仅服务端字段，UI 字段由客户端独立配置）
struct SGubaoBaseCfg
{
    WORD    wGubaoID;                       // 古宝ID
    BYTE    byType;                         // 类型 (EGubaoType) —— 决定 6 星+ 升星消耗的通用材料档次
    int     nDecomposeGoodsID;              // 分解产出道具ID
    int     nDecomposeGoodsNum;             // 分解产出数量

    SGubaoBaseCfg() { memset(this, 0, sizeof(*this)); }
};

// 古宝升星配置
struct SGubaoStarCfg
{
    WORD        wGubaoID;
    BYTE        byStarLevel;                            // 目标星级
    int         nCostGoodsID;                           // 消耗道具ID
    int         nCostGoodsNum;                          // 消耗数量
    int         nPower;                                 // 战力
    SPropContext tProp[MAX_GUBAO_PROP_NUM];              // 属性加成(当级增量)
    BYTE        byEffectType;                           // 效果类型 (EGubaoEffectType)
    int         nTaskType;                              // 任务类型（成就类用）
    int         nMaxCount;                              // 可完成次数（成就类用）
    SPropContext tEffectProp;                            // 效果属性

    SGubaoStarCfg() { memset(this, 0, sizeof(*this)); }
};

// 古宝注灵配置
struct SGubaoEnchantCfg
{
    WORD        wGubaoID;
    BYTE        byEnchantLevel;                         // 目标注灵等级
    int         nCostGoodsID;
    int         nCostGoodsNum;
    BYTE        byRequiredStarLevel;                    // 星级要求
    int         nPower;
    SPropContext tProp[MAX_GUBAO_PROP_NUM];              // 属性加成(当级增量)
    BYTE        byEffectType;
    int         nTaskType;
    int         nMaxCount;
    SPropContext tEffectProp;

    SGubaoEnchantCfg() { memset(this, 0, sizeof(*this)); }
};

// 古宝套装配置（仅服务端字段）
struct SGubaoSuitCfg
{
    WORD        wSuitID;
    BYTE        bySuitLevel;                            // 套装等级
    WORD        wMemberIDs[MAX_GUBAO_SUIT_MEMBER];      // 成员古宝ID数组
    BYTE        byMemberCount;
    BYTE        byRequiredStarLevel;                    // 星级要求
    int         nEffectID;                              // 套装特殊效果编号（Lua 实现，0=无）
    int         nPower;
    SPropContext tProp[3];                               // 属性加成

    SGubaoSuitCfg() { memset(this, 0, sizeof(*this)); }
};

// ---- DB存储结构 ----
struct SGubaoMsgDB
{
    BYTE       byGubaoCount;                    // 已激活古宝数量
    BYTE       byExtendData[31];                // 预留扩展
    CGubaoData tGubaoTable[MAX_GUBAO_NUM];      // 45*6=270字节

    SGubaoMsgDB() { memset(this, 0, sizeof(*this)); }
};
// 总大小 = 1+31+270 = 302字节 → MAX_GUBAO_DATALEN=320（预留对齐余量）

// ---- 客户端构建消息（变长） ----
struct SMsgBuildGubaoPart_ZC
{
    BYTE       byGubaoCount;
    CGubaoData tGubaoTable[0];                  // 柔性数组

    SMsgBuildGubaoPart_ZC() { memset(this, 0, sizeof(*this)); }
};

// ---- S→C 消息 ----
#define MSG_GUBAO_UPDATE_ZC           1     // 单个古宝信息更新
struct SMsgGubaoUpdate_ZC
{
    CGubaoData tGubaoData;
    SMsgGubaoUpdate_ZC() { memset(this, 0, sizeof(*this)); }
};

#define MSG_GUBAO_SUIT_ACTIVATE_ZC    2     // 套装激活通知
struct SMsgGubaoSuitActivate_ZC
{
    WORD wSuitID;
    BYTE bySuitLevel;
    SMsgGubaoSuitActivate_ZC() { memset(this, 0, sizeof(*this)); }
};

#define MSG_GUBAO_ONEKEY_RESULT_ZC    3     // 一键激活结果
struct SMsgGubaoOneKeyActivate_ZC
{
    BYTE byActivatedCount;
    SMsgGubaoOneKeyActivate_ZC() { memset(this, 0, sizeof(*this)); }
};

// ---- C→S 消息 ----
enum
{
    MSG_GUBAO_ACTIVATE          = 1,
    MSG_GUBAO_STARUP            = 2,
    MSG_GUBAO_ENCHANT           = 3,
    MSG_GUBAO_ONEKEY_ACTIVATE   = 4,
};

struct SMsgGubaoActivate_CZ          { WORD wGubaoID; SMsgGubaoActivate_CZ() { memset(this, 0, sizeof(*this)); } };
struct SMsgGubaoStarUp_CZ            { WORD wGubaoID; SMsgGubaoStarUp_CZ() { memset(this, 0, sizeof(*this)); } };
struct SMsgGubaoEnchant_CZ           { WORD wGubaoID; SMsgGubaoEnchant_CZ() { memset(this, 0, sizeof(*this)); } };
struct SMsgGubaoOneKeyActivate_CZ    { SMsgGubaoOneKeyActivate_CZ() { memset(this, 0, sizeof(*this)); } };

#pragma pack(pop)
```

---

## 3. C++ 模块设计

### 3.1 接口 `IGubaoServer.h`

参照 `Server/HorcruxServer/Include/IHorcruxServer.h`:

```cpp
struct IGubaoPart : public IEntityPart
{
    // 核心操作
    virtual bool  ActivateGubao(WORD wGubaoID) = 0;
    virtual int   OneKeyActivate() = 0;
    virtual bool  GubaoStarUp(WORD wGubaoID) = 0;
    virtual bool  GubaoEnchant(WORD wGubaoID) = 0;

    // 查询接口
    virtual int   GetGubaoPower() = 0;
    virtual BYTE  GetGubaoStarLevel(WORD wID) = 0;
    virtual BYTE  GetGubaoEnchantLevel(WORD wID) = 0;
    virtual bool  IsGubaoActivated(WORD wID) = 0;

    // 成就类效果接口（供 Lua 调用）
    virtual bool  AddAchieveCount(WORD wGubaoID, int nAddCount) = 0;
    virtual WORD  GetAchieveCount(WORD wGubaoID) = 0;

    // 自动分解接口（碎片落袋时背包侧调用，内部判断星级>=6 + 是否为 1-5 星消耗材料）
    virtual void  OnGoodsObtained(int nGoodsID, int nNum) = 0;

    // 测试/GM接口
    virtual void  SetGubaoStarLevel(WORD wID, BYTE lv) = 0;
    virtual void  SetGubaoEnchantLevel(WORD wID, BYTE lv) = 0;
    virtual void  ResetGubaoData() = 0;
};

struct IGubaoServer
{
    virtual void         Release() = 0;
    virtual IGubaoPart*  CreateGubaoPart() = 0;
};
```

### 3.2 服务器类 `CGubaoServer`

- 继承 `IGubaoServer` + `IMessageHandler`
- `Create()`: 加载配置 `CGubaoScheme::LoadScheme()`；注册消息 `registerMessageHandler(MSG_MODULEID_GUBAO, this)`
- `onMessage()`: 获取 `IGubaoPart*` 后调用 `OnMessage(actionId, data, len)`
- DLL 导出函数 `CreateGubaoServer()`

### 3.3 核心组件 `CGubaoPart`

**成员变量：**

| 变量 | 类型 | 说明 |
|------|------|------|
| `m_pMaster` | `ICreature*` | 主人 |
| `m_mapGubao` | `unordered_map<WORD, CGubaoData>` | 所有古宝数据（仅已激活） |
| `m_mapSuitActiveLevel` | `unordered_map<WORD, BYTE>` | 套装已激活等级缓存 |
| `m_dwPower` | `DWORD` | 战力缓存 |
| `m_bReculate` | `bool` | 战力脏标记 |

**IEntityPart 生命周期：**

- `Create()`: 解析 `SGubaoMsgDB` → 填充 `m_mapGubao` → 初始化套装缓存 → 应用所有属性+效果 → 调 Lua `OnGubaoPartLoaded(nDBID)` 恢复成就监听
- `Active()` / `Freeze()`: 切换属性生效/冻结
- `ExportDBContext()` / `ExportMapContext()` / `ExportRenewContext()`: 导出 `SGubaoMsgDB`，仅写入已激活的古宝
- `BuildClientSelf()`: 构建 `SMsgBuildGubaoPart_ZC` 变长消息
- `OnMessage()`: 按消息ID分发

**消息分发：**

```cpp
int CGubaoPart::OnMessage(DWORD dwMsgID, PCBUF pszMsg, int nLen)
{
    switch (dwMsgID)
    {
    case MSG_GUBAO_ACTIVATE:          return OnMsgActivate(pszMsg, nLen);
    case MSG_GUBAO_STARUP:            return OnMsgStarUp(pszMsg, nLen);
    case MSG_GUBAO_ENCHANT:           return OnMsgEnchant(pszMsg, nLen);
    case MSG_GUBAO_ONEKEY_ACTIVATE:   return OnMsgOneKeyActivate(pszMsg, nLen);
    }
    return 0;
}
```

### 3.4 配置管理 `CGubaoScheme`

参照 `Server/HorcruxServer/Src/HorcruxScheme.h`:

- `Singleton<CGubaoScheme>` + `ISchemeUpdateSink`
- 加载4张CSV: `GubaoBase.csv`, `GubaoStar.csv`, `GubaoEnchant.csv`, `GubaoSuit.csv`
  - **CSV 表结构与策划 xlsx 一致**，服务端仅解析服务端结构体中定义的字段，UI 字段（资源路径、界面尺寸、浮窗尺寸、标签、来源、跳转、描述、套装名、UI排序、是否显示等）加载时跳过
- 存储容器:
  - `unordered_map<WORD, SGubaoBaseCfg>` — 基础配置
  - `unordered_map<WORD, unordered_map<BYTE, SGubaoStarCfg>>` — 升星(古宝ID→星级→配置)
  - `unordered_map<WORD, unordered_map<BYTE, SGubaoEnchantCfg>>` — 注灵(古宝ID→等级→配置)
  - `unordered_map<WORD, unordered_map<BYTE, SGubaoSuitCfg>>` — 套装(套装ID→等级→配置)
  - `unordered_map<WORD, vector<WORD>>` — **成员→所属套装反查表**（扫描 `wMemberIDs` 构建，激活/升星时只遍历相关套装）
  - `unordered_map<int, WORD>` — **1-5 星升星消耗道具→古宝ID 反查表**（供 `CGubaoPart::OnGoodsObtained` 判断"落袋道具是否为某古宝的 1-5 星碎片"）
  - `vector<WORD>` — **按 wSortOrder 排序的古宝ID 列表**（一键激活遍历用）
- 查询接口: `GetGubaoBaseCfg(wID)`, `GetGubaoStarCfg(wID, star)`, `GetGubaoEnchantCfg(wID, level)`, `GetGubaoSuitCfg(suitID, level)`, `GetSuitsByMember(wGubaoID) → const vector<WORD>*`, `FindGubaoIDByCostGoods(nGoodsID) → WORD (0=非升星碎片)`, `GetSortedGubaoIDs() → const vector<WORD>&`

---

## 4. 核心功能逻辑

### 4.1 古宝激活

```
1. 校验角色等级 >= 105
2. 查基础配置 GetGubaoBaseCfg(wGubaoID)
3. 检查未激活 (不在 m_mapGubao 中 或 byStarLevel==0)
4. 获取1星升星配置 GetGubaoStarCfg(wGubaoID, 1)
5. 检查背包碎片数量 >= 消耗数量
6. 扣除碎片
7. 创建 CGubaoData, byStarLevel = 1, 加入 m_mapGubao
8. 应用1星属性 SetStarProp(wGubaoID, 0, 1)
9. 应用1星效果 → 调 Lua OnGubaoEffectChanged(...)
10. 检测套装 CheckSuitsByGubao(wGubaoID)
11. 标记重算战力
12. 发送更新消息 + OSS日志
```

### 4.2 古宝升星

```
1. 校验已激活，当前星级 < 30
2. 获取下一星配置 GetGubaoStarCfg(wGubaoID, curStar+1)
3. 判断消耗材料：
   - 1-5星: 本道具碎片（配置表 nCostGoodsID）
   - 6星+: 对应档次通用材料（配置表 nCostGoodsID）
4. 检查材料充足 → 扣除
5. byStarLevel++
6. 增量应用属性 SetStarProp(wGubaoID, oldStar, newStar)
7. 应用效果 → 调 Lua OnGubaoEffectChanged(...)
8. 检测套装 CheckSuitsByGubao(wGubaoID)、重算战力、发消息、日志
```

### 4.3 古宝注灵

```
1. 校验已激活，注灵等级 < 30
2. 获取下一级配置 GetGubaoEnchantCfg(wGubaoID, curLevel+1)
3. 校验星级要求: byStarLevel >= cfg.byRequiredStarLevel
4. 检查注灵消耗道具（所有档次同一种道具，数量不同）
5. 扣除 → byEnchantLevel++
6. 增量应用属性、调 Lua 更新效果、重算战力、发消息、日志
```

### 4.4 套装检测与激活

```
CheckSuitsByGubao(wGubaoID) -- 激活/升星后调用，只处理受影响的套装
│
├─ 通过 CGubaoScheme::GetSuitsByMember(wGubaoID) 获取该古宝所属的套装列表
├─ 遍历这些套装:
│   ├─ CalcSuitActiveLevel(wSuitID):
│   │   从最高等级向下遍历，检查所有成员古宝星级 >= 要求
│   │   返回能激活的最高等级（0=无法激活）
│   ├─ 对比缓存 m_mapSuitActiveLevel
│   └─ 如有变化:
│       移除旧等级属性 → 应用新等级属性（只生效最高级，不叠加）
│       若 nEffectID != 0 → 调 Lua OnGubaoSuitEffectChanged(nDBID, wSuitID, oldLv, newLv, nEffectID)
│       更新缓存 → 发送通知
```

> 登录/切图全量初始化时，遍历自身已激活古宝并合并去重，仅检查相关套装集合。

### 4.5 自动分解（Lua 延迟合并，无开关无手动入口）

策划已取消手动分解界面和自动分解开关——**只要玩家的古宝已升至 5 星以上，再次获得该古宝的 1-5 星升星碎片就自动分解**，转化为对应档次的通用材料。

```
触发链:
  背包获得物品 → PersonPacketSkepPart（针对 PACK_TYPE_GUBAO 背包的入袋路径）
    → 调 CGubaoPart::OnGoodsObtained(goodsID, num)
      → 通过 CGubaoScheme 反查该 goodsID 是否为某古宝"1-5 星升星消耗道具"
        · 不是 → return
        · 是 → 取得对应的 wGubaoID
      → 检查该 wGubaoID 在 m_mapGubao 中星级 >= 6
        · 否 → return（让碎片正常落袋 PACK_TYPE_GUBAO，供未来升星使用）
        · 是 → 调 Lua: OnGubaoFragmentObtained(nDBID, gubaoID, fragNum)

Lua GubaoAutoDecompose.lua:
  OnGubaoFragmentObtained(nDBID, gubaoID, fragNum):
    → 累积到 gGubaoDecomposeQueue[nDBID]
    → 启动5秒定时器（不重复启动）
    → 累积>=20件时立即执行

  ExecuteGubaoAutoDecompose(nDBID):
    → 屏蔽背包刷新
    → 批量: 扣碎片(RemoveGivenItem) + 给材料(AddItem)（数量 = fragNum * nDecomposeGoodsNum）
    → 恢复刷新 → 飘字提示（策划固定文案："已自动分解古宝碎片，获得普通古沙*N"，N 为本次累计通用材料数量） → OSS日志

  传送时: CGubaoPart::OnChangeZone → 调 Lua ForceExecuteGubaoDecompose(nDBID)
```

> **反查表建议**：`CGubaoScheme::LoadScheme` 加载完升星表后，构建 `unordered_map<int, WORD> m_mapCostGoods2GubaoID`（仅收集 `nStarLevel` 1-5 的消耗道具→古宝ID 映射），`OnGoodsObtained` 用它 O(1) 查询。

### 4.6 一键激活

```
1. 按 wSortOrder 从小到大遍历所有古宝基础配置
2. 跳过已激活的
3. 获取1星消耗，检查碎片是否足够
4. 足够则逐个激活（扣碎片+设星级+应用属性效果），收集本次激活的古宝ID集合
5. 对收集到的古宝ID合并去重调用 CheckSuitsByGubao → 重算战力 → 发送结果
```

> 注：`wSortOrder` 是客户端字段，服务端结构体已剔除。一键激活的"有序遍历"通过加载时对 `m_mapBase` 的 key 排序或维护一个辅助 `vector<WORD> m_vSortedGubaoIDs` 实现——建议后者，`CGubaoScheme::LoadScheme` 读取完基础表后，按 CSV 行顺序（策划已按 wSortOrder 编排）或显式读 `wSortOrder` 列排序后存入。

### 4.7 战力计算

脏标记+懒计算（参照 HorcruxPart）:

```cpp
int GetGubaoPower() {
    if (m_bReculate) {
        m_dwPower = 0;
        // 累加所有古宝升星战力 + 注灵战力
        for (auto& [id, data] : m_mapGubao) {
            for (BYTE i = 1; i <= data.byStarLevel; ++i) {
                if (auto pCfg = GetGubaoStarCfg(id, i)) m_dwPower += pCfg->nPower;
            }
            for (BYTE i = 1; i <= data.byEnchantLevel; ++i) {
                if (auto pCfg = GetGubaoEnchantCfg(id, i)) m_dwPower += pCfg->nPower;
            }
        }
        // 累加套装战力
        for (auto& [suitID, level] : m_mapSuitActiveLevel) {
            if (level == 0) continue;
            if (auto pCfg = GetGubaoSuitCfg(suitID, level)) m_dwPower += pCfg->nPower;
        }
        m_bReculate = false;
    }
    return (int)m_dwPower;
}
```

### 4.8 属性应用

增量式操作:

```cpp
void ApplyProp(const SPropContext tProp[], int nCount, bool isAdd) {
    for (int i = 0; i < nCount; ++i) {
        if (tProp[i].wPropID == 0) continue;
        int nValue = isAdd ? tProp[i].nPropValue : -tProp[i].nPropValue;
        CFacadeAPI::SetNumProp(m_pMaster, tProp[i].wPropID, nValue, true);
    }
}

void SetStarProp(WORD wGubaoID, BYTE byOldLevel, BYTE byNewLevel) {
    for (BYTE i = byOldLevel + 1; i <= byNewLevel; ++i) {
        if (auto pCfg = CGubaoScheme::getInstance().GetGubaoStarCfg(wGubaoID, i))
            ApplyProp(pCfg->tProp, MAX_GUBAO_PROP_NUM, true);
    }
}
```

---

## 5. 成就类效果系统（C++ 存储 + Lua 监听）

### 5.1 设计思路

- **C++ 负责**：`CGubaoData.wAchieveCount` 持久化计数 + `AddAchieveCount()` API（校验上限、应用效果属性、重算战力）
- **Lua 负责**：事件监听注册/注销、任务类型→事件ID映射表（可热更新）

### 5.2 数据流

```
玩家登录:
  C++ CGubaoPart::Create()
    → 解析数据，应用已有成就属性
    → 调 Lua: OnGubaoPartLoaded(nDBID)

  Lua OnGubaoPartLoaded(nDBID):
    → 遍历该玩家所有已激活古宝
    → 对 byEffectType==GUBAO_EFFECT_ACHIEVE 的古宝:
      根据 nTaskType 注册 Lua 事件监听
      如 nTaskType=1(击杀妖王) → Subscribe(LUA_EVENT_BOSS_KILLED, ...)

事件触发（如击杀妖王）:
  Lua 事件 → OnGubaoAchieveEvent(actor, gubaoID)
    → 调 C++ API: GubaoAddAchieveCount(actor, gubaoID, 1)
      → C++ 检查 wAchieveCount < nMaxCount
      → wAchieveCount++
      → 应用 tEffectProp 属性
      → 标记重算战力
      → 发送更新消息
      → 返回结果

升星/注灵后效果变更:
  C++ 完成升星/注灵后:
    → 调 Lua: OnGubaoEffectChanged(nDBID, gubaoID, effectType, taskType, newMaxCount)
    → Lua 更新事件监听（如 nMaxCount 增加 → 已有监听继续生效）

玩家下线:
  Lua: OnGubaoPartUnloaded(nDBID)
    → 清理该玩家的所有成就事件监听
```

### 5.3 任务类型映射表（Lua热更新）

```lua
-- GubaoCfg.lua 中定义，可热重载
gGubaoTaskTypeEventMap = {
    [1] = LUA_EVENT_BOSS_KILLED,      -- 击杀妖王
    -- 后续策划新增的任务类型，直接在此添加
}
```

### 5.4 成就属性应用规则

成就类效果的总属性 = tEffectProp.nPropValue × min(wAchieveCount, nMaxCount)

升星/注灵可能改变 nMaxCount 和 tEffectProp 值，变更时需要：
1. 移除旧的成就属性（旧值 × 旧计数）
2. 应用新的成就属性（新值 × min(当前计数, 新上限)）

---

## 6. Lua 脚本设计

### 6.1 文件结构

```
Bin/Server/Data/Lua/Gubao/
├── GubaoServer.lua          # 主入口，加载子模块，定义C++回调
├── GubaoEffect.lua          # 成就类效果事件监听管理
├── GubaoAutoDecompose.lua   # 自动分解延迟合并
└── GubaoCfg.lua             # 任务类型映射表等可热更新配置
```

### 6.2 C++ 回调 Lua 的接口

```lua
-- C++ 登录时回调，恢复成就类效果的监听状态
function OnGubaoPartLoaded(nDBID) end

-- C++ 下线时回调，清理监听
function OnGubaoPartUnloaded(nDBID) end

-- C++ 升星/注灵后回调，处理成就类效果注册变更
function OnGubaoEffectChanged(nDBID, nGubaoID, nEffectType, nTaskType, nMaxCount) end

-- C++ 获得古宝碎片时回调，触发自动分解检测
function OnGubaoFragmentObtained(nDBID, nGubaoID, nFragNum) end

-- C++ 传送/切图时回调，强制执行自动分解队列
function ForceExecuteGubaoDecompose(nDBID) end
```

### 6.3 Lua 调用 C++ 的接口（需在 LuaServer 中导出）

```lua
-- 成就计数增加（Lua事件回调时调用）
GubaoAddAchieveCount(actor, gubaoID, addCount) → bool

-- 获取古宝数据
GubaoGetStarLevel(actor, gubaoID) → int
GubaoGetEnchantLevel(actor, gubaoID) → int
GubaoGetAchieveCount(actor, gubaoID) → int
GubaoIsActivated(actor, gubaoID) → bool

-- 自动分解执行（Lua 定时器批量触发时调用 C++ 完成扣碎片+给材料）
GubaoExecuteAutoDecompose(actor, tDecomposeList) → bool

-- 战力查询（供 TransManager.lua）
GetGubaoPower(actor) → int
```

---

## 7. 配置表设计

> **约定**：CSV 表结构与策划 `cehuadoc/G古宝v1.0.xlsx` 完全一致（客户端也读同一张或平行一张表）。服务端 `CGubaoScheme` 只解析下表中标注 **【S】** 的列，其余列跳过。

### 7.1 GubaoBase.csv

| 中文表头 | 英文字段 | 类型 | 服务端 |
|---------|---------|------|-------|
| 古宝id | nGubaoID | int | 【S】 |
| 古宝名 | szName | string | — (UI) |
| 类型 | nType | int | 【S】1普/2精/3史/4传 |
| ui排序 | nSortOrder | int | — (UI，但一键激活需要策划按此列排序后再编排 CSV 行顺序) |
| 资源路径 | szResPath | string | — (UI) |
| 界面尺寸 | szUISize | string | — (UI) |
| 浮窗尺寸 | szTipSize | string | — (UI) |
| 标签 | szLabel | string | — (UI) 形如 "1;2" |
| 是否显示 | nShow | int | — (UI) |
| 来源 | szSource | string | — (UI) |
| 跳转 | szJump | string | — (UI) |
| 分解id | nDecomposeGoodsID | int | 【S】 |
| 分解数量 | nDecomposeGoodsNum | int | 【S】 |
| 删除 | nDel | int | 【S】(加载时过滤) |

### 7.2 GubaoStar.csv

| 中文表头 | 英文字段 | 类型 | 服务端 |
|---------|---------|------|-------|
| 古宝id | nGubaoID | int | 【S】 |
| 古宝备注 | — | string | — (策划备注) |
| 消耗道具 | nCostGoodsID | int | 【S】 |
| 消耗数量 | nCostGoodsNum | int | 【S】 |
| 星级 | nStarLevel | int | 【S】 |
| 战力 | nPower | int | 【S】 |
| 属性1~6 | szProp1~6 | string "ID;值" | 【S】 |
| 效果类型 | nEffectType | int | 【S】1属性/2特权/3成就 |
| 任务类型 | nTaskType | int | 【S】成就类事件ID |
| 可完成次数 | nMaxCount | int | 【S】 |
| 效果属性 | szEffectProp | string "ID;值" | 【S】 |
| 描述 | — | string | — (UI 文案) |

### 7.3 GubaoEnchant.csv

| 中文表头 | 英文字段 | 类型 | 服务端 |
|---------|---------|------|-------|
| 古宝id | nGubaoID | int | 【S】 |
| 古宝备注 | — | string | — |
| 消耗道具 | nCostGoodsID | int | 【S】 |
| 消耗数量 | nCostGoodsNum | int | 【S】 |
| 等级 | nEnchantLevel | int | 【S】 |
| 星级要求 | nRequiredStarLevel | int | 【S】 |
| 战力 | nPower | int | 【S】 |
| 属性1~6 | szProp1~6 | string | 【S】 |
| 效果类型 | nEffectType | int | 【S】 |
| 任务类型 | nTaskType | int | 【S】 |
| 可完成次数 | nMaxCount | int | 【S】 |
| 效果属性 | szEffectProp | string | 【S】 |
| 描述 | — | string | — (UI) |

### 7.4 GubaoSuit.csv

| 中文表头 | 英文字段 | 类型 | 服务端 |
|---------|---------|------|-------|
| 套装id | nSuitID | int | 【S】 |
| 套装名 | szName | string | — (UI) |
| ui排序 | nSortOrder | int | — (UI) |
| 等级 | nSuitLevel | int | 【S】 |
| 古宝id | szMemberIDs | string "1;2;3;4;5" | 【S】 |
| 星级要求 | nRequiredStarLevel | int | 【S】 |
| 效果 | nEffectID | int | 【S】套装特殊效果编号，0=无，Lua 实现 |
| 战力 | nPower | int | 【S】 |
| 属性1~3 | szProp1~3 | string | 【S】 |
| 描述 | — | string | — (UI) |

---

## 8. 集成点 — 需要修改的现有文件

| # | 文件 | 修改内容 |
|---|------|----------|
| 1 | `CommonMsg/DGlobalGameMsg.h` | 添加 `MSG_MODULEID_GUBAO`（在 MSG_MODULEID_CUSTOMBROADCAST 之后） |
| 2 | `CommonMsg/DEntityProp.h` | 添加 `ENTITYPART_PERSON_GUBAO`（在 ENTITYPART_PERSON_CUSTOMBROADCAST 之后） |
| 3 | `CommonMsg/DGlobalMacro.h` | 添加 `MAX_GUBAO_DATALEN=320`；`emPersonPower` 中添加 `emPersonPower_GubaoPower`（在 emPersonPower_Max 之前） |
| 4 | `Common/IGameDatabaseDef.h` | **4 处**结构体中都添加 `BYTE byGubaoData[MAX_GUBAO_DATALEN]`（搜索 `byCustomBroadcastData` 定位 4 处锚点：line 1874 / 2002 / 3915 / 8372）|
| 5 | `Common/DEntityBuild.h` | `STransMapPersonContext` 中添加 `BYTE byGubaoData[MAX_GUBAO_DATALEN]` |
| 6 | `Server/ZoneServer/Include/IZoneServiceProvider.h` | 添加前向声明 + `virtual IGubaoServer* GetGubaoServer(void) = 0;` |
| 7 | `Server/ZoneServer/Src/ZoneServiceProvider.h` | 添加 `IGubaoServer* m_pGubaoServer` 成员 + override |
| 8 | `Server/ZoneServer/Src/ZoneServiceProvider.cpp` | Create 中 `CreateGubaoServerProc()`；Release 中 `SAFE_RELEASE` |
| 9 | `Server/EntityServer/Src/EntityServer.cpp` | `BuildPerson()` **两个重载**（`new` 版 line 628、`reuse` 版 line 1937）都添加古宝部件的创建+`FiltPersonContext`+`AddEntityPart`（参考 `ENTITYPART_PERSON_CUSTOMBROADCAST` 在 1883 / 2940 的写法）|
| 10 | `Server/EnterManager/Src/SaveActorToVan.cpp` | `SaveActorToVan()` 中添加 `ExportDBContext`；`ExportTransContext()` 中添加 `ExportMapContext` |
| 11 | `Server/EntityServer/Src/Person.cpp` | `GetEmPersonPower` lambda 中添加 `emPersonPower_GubaoPower` |
| 12 | `Server/EntityServer/Src/PersonPropBank.cpp` | `CalcBattlePower()` 中添加古宝战力 |
| 13 | `Bin/Server/Data/Lua/common/TransManager.lua` | 添加 `nGubaoPower` 战力统计 |
| 14 | `Server/LuaServer/Src/GameEngineAPI.cpp` | 导出 Lua API (GubaoAddAchieveCount等) |
| 15 | `Server/LuaServer/Src/lua_GameExternAPI.h` | 声明 Lua API 函数 |
| 16 | OSS日志定义文件 | 添加资源消耗/获得途径枚举 |
| 17 | `Server/EntityServer/Src/PersonPacketSkepPart.cpp` | 获得物品时增加古宝碎片检测回调 |
| 18 | `CommonMsg/DGlobalMisc.h` | `E_PACK_TYPE` 枚举中在 `PACK_TYPE_WONDERLAND2` 之后、`PACK_TYPE_MAX` 之前添加 `PACK_TYPE_GUBAO`；新增 `#define MAX_GUBAO_PACKET_SIZE 50` |
| 19 | `Server/EntityServer/Src/PersonPacketSkepPart.cpp` | (a) `MAX_PACKET_TOTAL_SIZE` 累加 `MAX_GUBAO_PACKET_SIZE`；(b) `PACK_SIZE[]` 追加 `MAX_GUBAO_PACKET_SIZE`；(c) `PACK_NAME[]` 追加 `_GT("古宝")`。**不需要新增 switch case** —— `GetGoodsUIDAryByPackType` / `GetGoodsUIDArySize` 的 switch 在 `PACK_TYPE_BADGE` 之后走 `default` 分支（`m_arrPacket[eType]`），`PACK_TYPE_GUBAO` 归入该分支；现有按 `for nType < PACK_TYPE_MAX` 的初始化/遍历会自动覆盖新类型（见 L120-L128、L1052、L4589） |
| 20 | `Server/LuaServer/Src/lua_ServerAPI.cpp` / `Social/LuaService/Src/lua_SocialAPI.cpp` / `Cluster/LoginServer/Src/lua_LoginAPI.cpp` | 导出 `PACK_TYPE_GUBAO` 常量（参照 `PACK_TYPE_WONDERLAND2` 的三处 `tolua_constant`） |
| 21 | `Bin/LWClient/LuaScript/Lua/Client/EntityClient/EntityPart/PacketPart.lua` | `PACK_NAME` 表追加 `[PACK_TYPE_GUBAO] = _GT("古宝")`（注释中的背包列表同步） |
| 22 | `Bin/LWClient/protocol/AllProtocol.txt` + `Bin/LWClient/LuaScript/Lua/Protocol/AllProtocol.lua` | 追加 `PACK_TYPE_GUBAO = 22` 常量（客户端协议同步） |
| 23 | `Server/EntityServer/Src/BroadcastConsole.cpp` | `CBroadcastConsole` 构造函数中 `g_BuildPartToOtherClient[ENTITYPART_PERSON_GUBAO] = 2`（**古宝仅自身可见，不广播**）——搜索 `g_BuildPartToOtherClient` 定位，在最后一项初始化之后、`m_reuseTickDiff1` 之前添加 |
| 24 | `Server/EntityServer/Src/EntityServer.cpp` `FiltPersonContext()` | **两处** switch-case 都要加（**Offline 模式** line 5554 附近、**ShootZone 模式** line 5864/6228 附近），参考 `ENTITYPART_PERSON_CUSTOMBROADCAST` 的 5887 / 6251 写法，`pszDest = pSrc->byGubaoData; nDestLen = sizeof(pSrc->byGubaoData);` |
| 25 | `Server/Server.sln` | 添加 `GubaoServer` 项目引用（参考 `CustomBroadcastServer` 已有的 sln 条目） |
| 26 | `Server/LuaServer/Src/lua_ServerAPI.cpp` | `tolua_constant` 显式导出 `emPersonPower_GubaoPower`——搜索 `emPersonPower_Max` tolua_constant 所在行，在其上方一行添加（与集成点 #14 导出的业务 API 是两回事：#14 是 `GubaoAddAchieveCount` 等函数，#26 是枚举常量）|

### 8.1 背包部件（`CPersonPacketSkepPart`）影响分析

新增 `PACK_TYPE_GUBAO` 对背包部件的影响**已逐处核实**，具体如下：

| 位置 | 现状 | 是否需要改 | 原因 |
|------|------|-----------|------|
| `m_arrPacket[PACK_TYPE_MAX]` ([PersonPacketSkepPart.h:504](Server/EntityServer/Src/PersonPacketSkepPart.h#L504)) | 按枚举大小的静态数组 | ✗ 自动扩容 | `PACK_TYPE_MAX` +1，数组自动多一槽 |
| `m_delayAutoDecomposeEquip[PACK_TYPE_MAX]` ([PersonPacketSkepPart.h:514](Server/EntityServer/Src/PersonPacketSkepPart.h#L514)) | 同上 | ✗ 自动扩容 | 古宝走独立的 Lua 队列 `gGubaoDecomposeQueue`，不使用此数组；多一槽位空着无副作用 |
| 初始化循环 ([PersonPacketSkepPart.cpp:120-128](Server/EntityServer/Src/PersonPacketSkepPart.cpp#L120-L128)) | `for (nType = PACK_TYPE_PET; nType < PACK_TYPE_MAX)` resize；`for (nType = PACK_TYPE_NORMAL; nType < PACK_TYPE_MAX)` 清队列 | ✗ 自动覆盖 | 循环上界是 `PACK_TYPE_MAX`，自动把 `PACK_TYPE_GUBAO` 纳入 |
| `GetGoodsUIDAryByPackType` switch ([PersonPacketSkepPart.cpp:915-958](Server/EntityServer/Src/PersonPacketSkepPart.cpp#L915-L958)) | switch 仅枚举到 `PACK_TYPE_BADGE`，其后 `default` 走 `m_arrPacket[eType]` | ✗ 无需加 case | `PACK_TYPE_GUBAO` 命中 default |
| `GetGoodsUIDArySize` switch ([PersonPacketSkepPart.cpp:964-1007](Server/EntityServer/Src/PersonPacketSkepPart.cpp#L964-L1007)) | 同上 | ✗ 无需加 case | 同上 |
| `FillEmptyPlace` / `CountEmptyPlace` / 其他按 `nPackType` 参数运行的通用接口 | 按传入参数运行 | ✗ 无需改 | 调用方（GubaoPart）显式传 `PACK_TYPE_GUBAO` 即可 |
| 获得物品回调点（集成点 #17） | 需要在背包"入袋"路径插入 `CGubaoPart::OnGoodsObtained()` 调用 | ✓ **需改** | 拦截古宝碎片落袋，判断 ≥6 星转入自动分解 Lua 队列 |
| `PACK_SIZE[]` / `PACK_NAME[]` / `MAX_PACKET_TOTAL_SIZE`（集成点 #19） | 按 `PACK_TYPE_MAX` 枚举一一对应 | ✓ **需改** | 必须追加一项，否则下标越界 |

**结论**：除集成点 #17（背包入袋回调）与 #19（三个 per-type 表）之外，背包部件的其它逻辑（分配槽位、查询、堆叠、存取接口）都是"按 PACK_TYPE 参数化"写的，新增类型自动被覆盖。

---

## 9. OSS 日志设计

### 9.1 资源消耗途径

| 枚举 | 场景 |
|------|------|
| `OssResDel_GubaoActivate` | 激活消耗碎片 |
| `OssResDel_GubaoStarUp` | 升星消耗碎片/通用材料 |
| `OssResDel_GubaoEnchant` | 注灵消耗材料 |
| `OssResDel_GubaoAutoDecompose` | 自动分解消耗碎片 |
| `OssResAdd_GubaoAutoDecompose` | 自动分解获得通用材料 |

---

## 10. 新建文件清单

| 文件 | 说明 |
|------|------|
| `CommonMsg/GubaoDef.h` | 数据结构+消息定义 |
| `Server/GubaoServer/Include/IGubaoServer.h` | 接口 |
| `Server/GubaoServer/Src/stdafx.h/.cpp` | 预编译头 |
| `Server/GubaoServer/Src/GubaoServer.h/.cpp` | 服务器主类 |
| `Server/GubaoServer/Src/GubaoPart.h/.cpp` | 核心组件 |
| `Server/GubaoServer/Src/GubaoScheme.h/.cpp` | 配置管理 |
| `Server/GubaoServer/Build/GubaoServer.vcxproj` | VS项目 |
| `Bin/Server/Data/Scp/GubaoBase.csv` | 基础配置表 |
| `Bin/Server/Data/Scp/GubaoStar.csv` | 升星配置表 |
| `Bin/Server/Data/Scp/GubaoEnchant.csv` | 注灵配置表 |
| `Bin/Server/Data/Scp/GubaoSuit.csv` | 套装配置表 |
| `Bin/Server/Data/Lua/Gubao/GubaoServer.lua` | Lua主入口 |
| `Bin/Server/Data/Lua/Gubao/GubaoEffect.lua` | 成就效果事件监听 |
| `Bin/Server/Data/Lua/Gubao/GubaoAutoDecompose.lua` | 自动分解延迟合并 |
| `Bin/Server/Data/Lua/Gubao/GubaoCfg.lua` | 任务类型映射表 |

---

## 11. 验证方案

1. **编译验证**: 使用 `/build-with-vs2022` 编译 GubaoServer 模块 + ZoneServer
2. **功能验证**:
   - 激活古宝：扣碎片（PACK_TYPE_GUBAO）、星级变1、属性生效
   - 升星：1-5星消耗碎片、6+消耗通用材料（均在 PACK_TYPE_GUBAO 背包中扣除），属性累加正确
   - 注灵：受星级限制，注灵材料在 PACK_TYPE_GUBAO 中扣除，属性累加正确
   - 套装：成员全部达标后自动激活，只生效最高等级
   - 自动分解：古宝达到 5 星后，获得该古宝 1-5 星消耗碎片时直接分解为通用材料（均在 PACK_TYPE_GUBAO 背包内完成扣/加，延迟 5 秒合并，飘字"已自动分解古宝碎片，获得普通古沙*N"）；未到 5 星的碎片正常落袋
   - 古宝背包容量：`PACK_TYPE_GUBAO` 容量 50，45 种古宝碎片 + 5 种通用材料，格子不溢出
   - 一键激活：批量操作正确
   - 成就效果：击杀妖王后计数增加、属性生效
   - 战力：各维度战力正确累加
3. **持久化验证**: 下线重登数据不丢失，切图数据完整
4. **OSS日志验证**: 各操作日志记录完整
