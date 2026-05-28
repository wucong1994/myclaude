# 架构设计规范

本文档定义 LONGWU 项目的架构设计原则和模式，确保模块间的一致性和可维护性。

## 目录

- [核心设计原则](#核心设计原则)
- [服务提供者模式](#服务提供者模式)
- [实体组件部件架构](#实体组件部件架构)
- [消息分发系统](#消息分发系统)
- [配置管理系统](#配置管理系统)
- [对象池模式](#对象池模式)
- [数据库异步操作](#数据库异步操作)
- [事件驱动架构](#事件驱动架构)

---

## 核心设计原则

### 1. 接口隔离原则

**所有模块依赖接口而非实现**，通过纯虚接口定义契约：

```cpp
// ✅ 正确示例 - 纯虚接口
struct IBuffServer
{
    // 生命周期管理
    virtual void Release() = NULL;

    // BUFF操作
    virtual bool Add(DWORD dwBuffID, DWORD dwLevel, LONGLONG uidAdd, DWORD dwTime = 0) = NULL;
    virtual bool Remove(DWORD dwBuffID, int nLevel, LONGLONG uidAdd) = NULL;

    // 部件工厂
    virtual IBuffPart* CreateBuffPart() = NULL;

    // 配置访问
    virtual SBuffSchemeInfo* GetBuffSchemeInfo(DWORD dwBuffID) = NULL;
};

// ❌ 错误示例 - 暴露实现细节
struct IBuffServer
{
    virtual void Release() = NULL;

    // 不应暴露内部数据结构
    virtual std::map<DWORD, CBuff*>& GetBuffMap() = NULL;

    // 不应暴露具体类型
    virtual CBuffRecycle* GetRecyclePool() = NULL;
};
```

### 2. 依赖注入原则

**通过服务提供者获取依赖**，避免硬编码：

```cpp
// ✅ 正确示例 - 通过服务提供者获取依赖
void CSkillPart::UseSkill(DWORD dwSkillID)
{
    // 获取BUFF服务器
    IBuffServer* pBuffServer = gZoneServiceProvider->GetBuffServer();
    if (pBuffServer == nullptr) {
        return;
    }

    // 使用服务
    pBuffServer->Add(dwBuffID, dwLevel, m_pMaster->GetUID(), dwTime);
}

// ❌ 错误示例 - 直接依赖具体实现
void CSkillPart::UseSkill(DWORD dwSkillID)
{
    // 硬编码依赖具体类
    extern CBuffServer* g_pBuffServer;
    g_pBuffServer->Add(dwBuffID, dwLevel, m_pMaster->GetUID(), dwTime);
}
```

### 3. 单一职责原则

**每个模块只负责一个功能领域**：

```cpp
// ✅ 正确示例 - 职责单一
class CBuffServer
{
    // 只负责BUFF管理
public:
    IBuffPart* CreateBuffPart();
    bool ValidateBuffID(DWORD dwBuffID);
    SBuffSchemeInfo* GetBuffScheme(DWORD dwBuffID);
};

class CSkillManager
{
    // 只负责技能管理
public:
    ISkillPart* CreateSkillPart();
    bool CanUseSkill(DWORD dwSkillID);
    void ExecuteSkill(ICreature* pCaster, ICreature* pTarget, DWORD dwSkillID);
};

// ❌ 错误示例 - 职责混乱
class CGameServer
{
    // 负责过多职责
public:
    void AddBuff(/*...*/);
    void UseSkill(/*...*/);
    void UpdateTask(/*...*/);
    void ProcessChat(/*...*/);
    void ManageTeam(/*...*/);
    // ... 太多不相关的功能
};
```

---

## 服务提供者模式

### 核心接口定义

**IZoneServiceProvider** 是整个系统的中枢，提供对所有服务的访问：

```cpp
// Server/ZoneServer/Include/IZoneServiceProvider.h
struct IZoneServiceProvider
{
    // ===== 基础设施层 =====
    virtual LPCTSTR GetWorkDir(void) = NULL;
    virtual TimerAxis* GetTimeAxis(void) = NULL;
    virtual ThreadPool* GetGlobalThreadPool(void) = NULL;

    // ===== 引擎层 =====
    virtual ISchemeEngine* GetSchemeEngine(void) = NULL;
    virtual IEventEngine* GetEventEngine(void) = NULL;
    virtual ILuaEngine* GetLuaEngine(void) = NULL;
    virtual IDBEngine* GetDBEngine(void) = NULL;

    // ===== 核心服务层 =====
    virtual IEntityServer* GetEntityServer(void) = NULL;
    virtual IZoneManager* GetZoneManager(void) = NULL;
    virtual IMessageDispatch* GetMessageDispatch(void) = NULL;

    // ===== 功能服务层 (90+ 服务) =====
    virtual IBuffServer* GetBuffServer(void) = NULL;
    virtual ISkillManager* GetSkillManager(void) = NULL;
    virtual ITaskServer* GetTaskServer(void) = NULL;
    virtual IClanServer* GetClanServer(void) = NULL;
    virtual ITeamServer* GetTeamServer(void) = NULL;
    // ... 80+ 更多服务接口
};

// 全局访问宏
#define gZoneServiceProvider  ((IZoneServiceProvider*)getGlobal())
```

### 实现示例

```cpp
// Server/ZoneServer/Src/ZoneServiceProvider.h
class CZoneServiceProvider : public IZoneServiceProvider
{
public:
    CZoneServiceProvider();
    ~CZoneServiceProvider();

    // 初始化所有服务
    bool LaunchService();

    // 释放所有服务
    void ReleaseService();

    // 实现接口
    virtual IBuffServer* GetBuffServer(void) override { return m_pBuffServer; }
    virtual ISkillManager* GetSkillManager(void) override { return m_pSkillManager; }
    // ... 实现所有 getter

private:
    // 服务实例指针
    IBuffServer* m_pBuffServer;
    ISkillManager* m_pSkillManager;
    ITaskServer* m_pTaskServer;
    // ... 所有服务成员变量
};

// Server/ZoneServer/Src/ZoneServiceProvider.cpp
bool CZoneServiceProvider::LaunchService()
{
    // ===== 创建基础服务 =====
    TraceLn(ModuleNone, _NGT(">>>>>>>>>>>>>>>>>>>>>>>>开始创建EntityServer..."));
    m_pEntityServer = CreateEntityServerProc();
    if (m_pEntityServer == nullptr) {
        ErrorLn(ModuleNone, _NGT("创建EntityServer失败"));
        return false;
    }
    TraceLn(ModuleNone, _NGT(">>>>>>>>>>>>>>>>>>>>>>>>>>创建EntityServer成功"));

    // ===== 创建功能服务 =====
    TraceLn(ModuleNone, _NGT(">>>>>>>>>>>>>>>>>>>>>>>>开始创建BuffServer..."));
    m_pBuffServer = CreateBuffServerProc();
    if (m_pBuffServer == nullptr) {
        ErrorLn(ModuleNone, _NGT("创建BuffServer失败"));
        return false;
    }
    TraceLn(ModuleNone, _NGT(">>>>>>>>>>>>>>>>>>>>>>>>>>创建BuffServer成功"));

    // ... 创建其他服务

    return true;
}

void CZoneServiceProvider::ReleaseService()
{
    // 按照依赖顺序释放（后创建的先释放）
    SafeRelease(m_pBuffServer);
    TraceLn(ModuleNone, _NGT("BuffServer已释放"));

    SafeRelease(m_pEntityServer);
    TraceLn(ModuleNone, _NGT("EntityServer已释放"));

    // ... 释放其他服务
}
```

### 添加新服务

添加新服务需要修改 3 个位置：

```cpp
// 1. 在 IZoneServiceProvider.h 中添加接口
struct IZoneServiceProvider
{
    // ... 其他服务
    virtual IMyFeatureServer* GetMyFeatureServer(void) = NULL;
};

// 2. 在 CZoneServiceProvider.h 中添加成员
class CZoneServiceProvider : public IZoneServiceProvider
{
public:
    virtual IMyFeatureServer* GetMyFeatureServer(void) override;

private:
    IMyFeatureServer* m_pMyFeatureServer;
};

// 3. 在 CZoneServiceProvider.cpp 中实现
CZoneServiceProvider::CZoneServiceProvider()
    : m_pMyFeatureServer(nullptr)
    // ... 其他成员初始化
{
}

bool CZoneServiceProvider::LaunchService()
{
    // ... 其他服务创建

    // 注意：新增模块只能加在 "新增模块只能加在上面" 注释的上方
    TraceLn(ModuleNone, _NGT(">>>>>>>>>>>>>>>>>>>>>>>>开始创建MyFeatureServer..."));
    m_pMyFeatureServer = CreateMyFeatureServerProc();
    if (m_pMyFeatureServer == nullptr) {
        ErrorLn(ModuleNone, _NGT("创建MyFeatureServer失败"));
        return false;
    }
    TraceLn(ModuleNone, _NGT(">>>>>>>>>>>>>>>>>>>>>>>>>>创建MyFeatureServer成功"));

    return true;
}

void CZoneServiceProvider::ReleaseService()
{
    // 注意：新增模块只能加在 "新增模块只能加在上面" 注释的上方
    SafeRelease(m_pMyFeatureServer);
    TraceLn(ModuleNone, _NGT("MyFeatureServer已释放"));

    // ... 其他服务释放
}

IMyFeatureServer* CZoneServiceProvider::GetMyFeatureServer(void)
{
    return m_pMyFeatureServer;
}
```

---

## 实体组件部件架构

### 架构层次

```
IEntity (实体接口)
  ├── IPerson (玩家)
  ├── IMonster (怪物)
  ├── IPet (宠物)
  └── IItem (物品)
        │
        └─ IEntityPart (部件接口)
              ├── IBuffPart (BUFF部件)
              ├── ISkillPart (技能部件)
              ├── IMovePart (移动部件)
              ├── IEquipPart (装备部件)
              └── ... 更多部件
```

### IEntity 核心接口

```cpp
// Common/IEntity.h
struct IEntity
{
    // ===== 标识信息 =====
    virtual LPCTSTR GetName(void) = NULL;
    virtual LONGLONG GetUID(void) = NULL;
    virtual DWORD GetTypeID(void) = NULL;
    virtual CEntityClass* GetEntityClass(void) = NULL;

    // ===== 位置信息 =====
    virtual DWORD GetZoneID(void) = NULL;
    virtual DWORD GetMapID(void) = NULL;
    virtual const Vector3& Get3DPos() const = NULL;
    virtual void SetAngle(float angle) = NULL;

    // ===== 生命周期 =====
    virtual void Restore(void) = NULL;
    virtual void Active(void) = NULL;
    virtual void Freeze(void) = NULL;

    // ===== 部件管理 =====
    virtual IEntityPart* QueryPart(DWORD dwPartID) = NULL;
    virtual bool AddPart(DWORD dwPartID, IEntityPart* pPart) = NULL;
    virtual bool RemovePart(DWORD dwPartID) = NULL;

    // ===== 消息处理 =====
    virtual int OnMessage(DWORD dwMsgID, PCBUF pszMsg, int nLen) = NULL;
};
```

### 实体类型检查

**性能优化：使用内联函数和位标志**：

```cpp
// Common/IEntity.h
enum EntityClass
{
    tEntity_Class_None = 0,
    tEntity_Class_Person = 1,          // 玩家
    tEntity_Class_Monster = 2,         // 怪物
    tEntity_Class_Pet = 3,             // 宠物
    tEntity_Class_Equipment = 4,       // 装备
    tEntity_Class_Leechdom = 5,        // 药品
    tEntity_Class_Tank = 6,            // 坦克

    // 复合标志
    tEntity_IsClass_Creature = 0x0100, // 生物（玩家+怪物）
    tEntity_IsClass_Goods = 0x0200,    // 物品（装备+药品）
};

class CEntityClass
{
public:
    inline void SetClass(DWORD dwClass)
    {
        m_dwFlag = dwClass;

        // 设置复合标志
        if (dwClass == tEntity_Class_Person || dwClass == tEntity_Class_Monster) {
            m_dwFlag |= tEntity_IsClass_Creature;
        } else if (dwClass == tEntity_Class_Equipment || dwClass == tEntity_Class_Leechdom) {
            m_dwFlag |= tEntity_IsClass_Goods;
        }
    }

    // 性能关键：内联类型检查（约占服务器总开销的1%）
    inline bool IsPerson() const { return ((m_dwFlag & 0xff) == tEntity_Class_Person); }
    inline bool IsMonster() const { return ((m_dwFlag & 0xff) == tEntity_Class_Monster); }
    inline bool IsPet() const { return ((m_dwFlag & 0xff) == tEntity_Class_Pet); }
    inline bool IsCreature() const { return (m_dwFlag & tEntity_IsClass_Creature) != 0; }
    inline bool IsGoods() const { return (m_dwFlag & tEntity_IsClass_Goods) != 0; }

private:
    DWORD m_dwFlag;
};

// ✅ 正确使用
void ProcessEntity(IEntity* pEntity)
{
    if (pEntity->GetEntityClass()->IsPerson()) {
        IPerson* pPerson = static_cast<IPerson*>(pEntity);
        // 处理玩家逻辑
    }
}
```

### IEntityPart 生命周期

**标准生命周期方法**，所有部件必须实现：

```cpp
// Common/IEntityPart.h
struct IEntityPart
{
    /**
     * @brief 创建部件
     * @param pMaster 部件的主人（实体）
     * @param pszData 初始化数据（数据库加载或新建）
     * @param nLen 数据长度
     * @param nLoginMode 登录模式：
     *        - loginXlogout_Mode_Offline: 离线登录（从数据库）
     *        - loginXlogout_Mode_ShootZone: 同进程切场景
     *        - loginXlogout_Mode_StarTrek: 跨进程切场景
     * @return true 创建成功
     */
    virtual bool Create(ICreature* pMaster, PCBUF pszData, int nLen, int nLoginMode) = NULL;

    /**
     * @brief 释放部件，会释放内存
     */
    virtual void Release(void) = NULL;

    /**
     * @brief 还原部件，不释放内存，只将状态还原到创建时
     */
    virtual void Restore(void) = NULL;

    /**
     * @brief 激活部件（上线/进入场景）
     */
    virtual bool Active(PCBUF pszContext, int nLen) = NULL;

    /**
     * @brief 冻结部件（下线/离开场景）
     */
    virtual bool Freeze(PCBUF pszContext, int nLen) = NULL;

    /**
     * @brief 获取部件ID
     */
    virtual DWORD GetPartID(void) = NULL;

    /**
     * @brief 获取主人
     */
    virtual ICreature* GetMaster(void) = NULL;

    // ===== 三种上下文导出 =====

    /**
     * @brief 导出数据库存盘数据（下线存档）
     */
    virtual bool ExportDBContext(PBUF pszContext, int &nLen) = NULL;

    /**
     * @brief 导出地图上下文（同进程切场景）
     */
    virtual bool ExportMapContext(PBUF pszContext, int &nLen) = NULL;

    /**
     * @brief 导出跨进程上下文（跨进程切场景）
     */
    virtual bool ExportRenewContext(PBUF pszContext, int &nLen) = NULL;

    /**
     * @brief 导入跨进程上下文
     */
    virtual bool ImportRenewContext(PCBUF pszContext, int nLen) = NULL;

    // ===== 客户端数据同步 =====

    /**
     * @brief 构建发送给客户端的数据
     * @param bSelf true=发给自己，false=发给其他玩家
     */
    virtual bool BuildClientSelf(bool bSelf, PBUF pContext,
                                 const WORD nContextLen, WORD &nLen) = NULL;

    // ===== 事件通知 =====

    /**
     * @brief 切换场景通知
     * @param bBefore true=切换前，false=切换后
     * @param dwNewZoneID 新场景ID
     * @param ptNewPos 新坐标
     */
    virtual void OnChangeZone(bool bBefore, DWORD dwNewZoneID, Vector3 ptNewPos) = NULL;

    /**
     * @brief 消息处理
     */
    virtual int OnMessage(DWORD dwMsgID, PCBUF pszMsg, int nLen) = NULL;
};
```

### 部件实现示例

```cpp
// Server/BuffServer/Src/BuffPart.h
class CBuffPart : public IBuffPart
{
public:
    CBuffPart();

    // IEntityPart 接口实现
    virtual bool Create(ICreature* pMaster, PCBUF pszData, int nLen, int nLoginMode) override;
    virtual void Release() override;
    virtual void Restore() override;
    virtual DWORD GetPartID() override { return ENTITYPART_CREATURE_BUFF; }
    virtual ICreature* GetMaster() override { return m_pMaster; }

    virtual bool Active(PCBUF pszContext, int nLen) override;
    virtual bool Freeze(PCBUF pszContext, int nLen) override;

    virtual bool ExportDBContext(PBUF pszContext, int &nLen) override;
    virtual bool ExportMapContext(PBUF pszContext, int &nLen) override;
    virtual bool ExportRenewContext(PBUF pszContext, int &nLen) override;
    virtual bool ImportRenewContext(PCBUF pszContext, int nLen) override;

    virtual bool BuildClientSelf(bool bSelf, PBUF pContext,
                                const WORD nContextLen, WORD &nLen) override;

    virtual void OnChangeZone(bool bBefore, DWORD dwNewZoneID, Vector3 ptNewPos) override;
    virtual int OnMessage(DWORD dwMsgID, PCBUF pszMsg, int nLen) override;

    // IBuffPart 扩展接口
    virtual bool Add(DWORD dwBuffID, DWORD dwLevel, LONGLONG uidAdd, DWORD dwTime = 0) override;
    virtual bool Remove(DWORD dwBuffID, int nLevel, LONGLONG uidAdd) override;

private:
    ~CBuffPart();                               // 禁止栈对象
    CBuffPart(const CBuffPart&) = delete;       // 禁止拷贝
    CBuffPart& operator=(const CBuffPart&) = delete;

    void Clear();
    bool ParseBuffPartInfo(PCBUF pszData, int nLen, bool bLogin);

private:
    IPerson* m_pMaster;                         // 主人
    std::list<CBuff*> m_listBuff;               // BUFF列表
    DWORD m_dwBuffIndex;                        // BUFF索引计数器
};

// Server/BuffServer/Src/BuffPart.cpp
bool CBuffPart::Create(ICreature* pMaster, PCBUF pszData, int nLen, int nLoginMode)
{
    // 1. 验证参数
    if (pMaster == nullptr || !pMaster->GetEntityClass()->IsPerson()) {
        ErrorLn(0, _NGT("【CBuffPart::Create】实体对象不存在或不是人"));
        return false;
    }

    if (pszData == nullptr) {
        ErrorLn(0, _NGT("【CBuffPart::Create】传入指针为空"));
        return false;
    }

    // 2. 保存主人指针
    m_pMaster = static_cast<IPerson*>(pMaster);

    // 3. 解析数据
    bool bLogin = (nLoginMode == loginXlogout_Mode_Offline);
    if (!ParseBuffPartInfo(pszData, nLen, bLogin)) {
        ErrorLn(0, _NGT("【CBuffPart::Create】解析数据出错"));
        return false;
    }

    return true;
}

void CBuffPart::Release()
{
    Restore();
    delete this;
}

void CBuffPart::Restore()
{
    // 清理所有BUFF
    for (auto pBuff : m_listBuff) {
        SafeRelease(pBuff);
    }
    m_listBuff.clear();

    Clear();
}

void CBuffPart::Clear()
{
    m_pMaster = nullptr;
    m_dwBuffIndex = 0;
}
```

### 三种上下文导出

**数据库上下文、地图上下文、跨进程上下文**有不同用途：

```cpp
#pragma pack(push, 1)

// 数据库上下文 - 下线存档（最小数据）
struct stBuffDBContext
{
    WORD wBuffID;                // 2 bytes
    BYTE byLevel;                // 1 byte
    WORD wLeftTime;              // 2 bytes (秒)
    // 总计: 5 bytes
};

// 地图上下文 - 同进程切场景（中等数据）
struct stBuffMapContext
{
    WORD wBuffID;                // 2 bytes
    BYTE byLevel;                // 1 byte
    int nLeftTime;               // 4 bytes (毫秒)
    BYTE nPropClass;             // 1 byte
    // 总计: 8 bytes
};

#pragma pack(pop)

// 导出数据库上下文（最精简）
bool CBuffPart::ExportDBContext(PBUF pszContext, int &nLen)
{
    if (m_pMaster == nullptr) {
        nLen = 0;
        return true;
    }

    // 最多保存 16 个BUFF
    const int MAX_DB_BUFF = 16;
    int nNeedSize = sizeof(DWORD) + MAX_DB_BUFF * sizeof(stBuffDBContext);

    if (nLen < nNeedSize) {
        ErrorLn(0, _NGT("CBuffPart::ExportDBContext 缓冲区太小"));
        return false;
    }

    PBUF pBuffer = pszContext;

    // 写入当前时间
    *(DWORD*)pBuffer = GetCurrentTime();
    pBuffer += sizeof(DWORD);

    // 写入BUFF数据
    int nCount = 0;
    for (auto pBuff : m_listBuff) {
        if (nCount >= MAX_DB_BUFF) break;

        stBuffDBContext* pData = (stBuffDBContext*)pBuffer;
        pData->wBuffID = (WORD)pBuff->GetBuffID();
        pData->byLevel = (BYTE)pBuff->GetLevel();
        pData->wLeftTime = (WORD)(pBuff->GetLeftTime() / 1000);  // 转为秒

        pBuffer += sizeof(stBuffDBContext);
        nCount++;
    }

    nLen = sizeof(DWORD) + nCount * sizeof(stBuffDBContext);
    return true;
}

// 导出地图上下文（中等数据）
bool CBuffPart::ExportMapContext(PBUF pszContext, int &nLen)
{
    // 最多保存 32 个BUFF
    const int MAX_MAP_BUFF = 32;
    int nNeedSize = MAX_MAP_BUFF * sizeof(stBuffMapContext);

    if (nLen < nNeedSize) {
        ErrorLn(0, _NGT("CBuffPart::ExportMapContext 缓冲区太小"));
        return false;
    }

    PBUF pBuffer = pszContext;
    int nCount = 0;

    for (auto pBuff : m_listBuff) {
        if (nCount >= MAX_MAP_BUFF) break;

        stBuffMapContext* pData = (stBuffMapContext*)pBuffer;
        pData->wBuffID = (WORD)pBuff->GetBuffID();
        pData->byLevel = (BYTE)pBuff->GetLevel();
        pData->nLeftTime = pBuff->GetLeftTime();  // 毫秒
        pData->nPropClass = (BYTE)pBuff->GetPropClass();

        pBuffer += sizeof(stBuffMapContext);
        nCount++;
    }

    nLen = nCount * sizeof(stBuffMapContext);
    return true;
}

// 跨进程上下文 - 包含完整数据
bool CBuffPart::ExportRenewContext(PBUF pszContext, int &nLen)
{
    // 跨进程传输，包含所有必要数据
    return ExportMapContext(pszContext, nLen);
}

bool CBuffPart::ImportRenewContext(PCBUF pszContext, int nLen)
{
    // 导入跨进程数据，重建BUFF状态
    return ParseBuffPartInfo(pszContext, nLen, false);
}
```

---

## 消息分发系统

### 三层消息架构

```
客户端消息 → IMessageHandler → 功能服务器
服务器消息 → ITransmitHandler → 功能服务器
内部事件   → IEventExecuteSink → 功能服务器
```

### IMessageDispatch 核心接口

```cpp
// Common/IMessageDispatch.h
struct IMessageDispatch
{
    /**
     * @brief 分发客户端消息
     * @param pPerson 发送消息的玩家
     * @param buf 消息缓冲区
     * @param len 消息长度
     */
    virtual void dispatchMessage(IPerson* pPerson, PCBUF buf, size_t len) = NULL;

    /**
     * @brief 注册客户端消息处理器
     * @param moduleId 模块ID（MSG_MODULEID_XXX）
     * @param handler 消息处理器
     */
    virtual void registerMessageHandler(ulong moduleId, IMessageHandler* handler) = NULL;

    /**
     * @brief 注销客户端消息处理器
     */
    virtual void unregisterMessageHandler(ulong moduleId) = NULL;

    /**
     * @brief 分发服务器间消息
     * @param server 源服务器ID
     * @param buf 消息缓冲区
     * @param len 消息长度
     */
    virtual void dispatchTransmit(DWORD server, PCBUF buf, size_t len) = NULL;

    /**
     * @brief 注册服务器间消息处理器
     */
    virtual void registerTransmitHandler(ulong moduleId, ITransmitHandler* handler) = NULL;

    /**
     * @brief 消息频率限制
     * @param moduleId 模块ID
     * @param actionId 动作ID
     * @param nFreezeTime 冻结时间(毫秒)
     * @param bTip 是否提示玩家
     * @return true 消息被限制
     */
    virtual bool RecvMessageFreeze(ulong moduleId, ulong actionId,
                                   int nFreezeTime, bool bTip = true) = NULL;
};
```

### IMessageHandler 实现

```cpp
// Common/IMessageHandler.h
struct IMessageHandler
{
    /**
     * @brief 处理客户端消息
     * @param pPerson 发送消息的玩家
     * @param actionId 动作ID（消息子类型）
     * @param head 消息头
     * @param data 消息数据
     * @param len 数据长度
     */
    virtual void onMessage(IPerson* pPerson, ulong actionId,
                          SGameMsgHead* head, PCBUF data, size_t len) = NULL;
};

// ✅ 实现示例 - ManualServer
class CManualServer : public IManualServer, public IMessageHandler
{
public:
    bool Create();
    void Release() override;

    // IMessageHandler 实现
    void onMessage(IPerson* pPerson, ulong actionId,
                  SGameMsgHead* head, PCBUF data, size_t len) override;

    // ... 其他接口
};

bool CManualServer::Create()
{
    // 注册消息处理器
    IMessageDispatch* pMsgDispatch = gZoneServiceProvider->GetMessageDispatch();
    if (pMsgDispatch == nullptr) {
        return false;
    }

    pMsgDispatch->registerMessageHandler(MSG_MODULEID_MANUAL,
                                        static_cast<IMessageHandler*>(this));

    return true;
}

void CManualServer::Release()
{
    // 注销消息处理器
    IMessageDispatch* pMsgDispatch = gZoneServiceProvider->GetMessageDispatch();
    if (pMsgDispatch != nullptr) {
        pMsgDispatch->unregisterMessageHandler(MSG_MODULEID_MANUAL);
    }

    delete this;
}

void CManualServer::onMessage(IPerson* pPerson, ulong actionId,
                             SGameMsgHead* head, PCBUF data, size_t len)
{
    if (pPerson == nullptr) {
        return;
    }

    // 根据 actionId 分发到具体处理函数
    switch (actionId) {
        case MANUAL_ACTION_ACTIVATE:
            OnActivateManual(pPerson, data, len);
            break;

        case MANUAL_ACTION_UPGRADE:
            OnUpgradeManual(pPerson, data, len);
            break;

        default:
            WarningLn(0, _NGT("未知的Manual消息: %lu"), actionId);
            break;
    }
}
```

### 模块ID定义

```cpp
// CommonMsg/DGlobalGameMsg.h
enum
{
    MSG_MODULEID_NONE = 0,

    // 核心模块
    MSG_MODULEID_ENTITY = 1,
    MSG_MODULEID_ZONE = 2,
    MSG_MODULEID_MOVE = 3,

    // 功能模块
    MSG_MODULEID_BUFF = 10,
    MSG_MODULEID_SKILL = 11,
    MSG_MODULEID_TASK = 12,
    MSG_MODULEID_MANUAL = 13,
    MSG_MODULEID_CLAN = 14,
    MSG_MODULEID_TEAM = 15,
    // ... 更多模块

    MSG_MODULEID_MAXID,  // 必须是最后一个
};
```

### 消息流转示例

```
1. 客户端发送: [ModuleID=13][ActionID=1][Data=...]

2. GatewayServer 转发到 ZoneServer

3. ZoneServer → MessageDispatch::dispatchMessage()
   ↓
   查找 moduleId=13 的 handler
   ↓
4. 找到 CManualServer::onMessage()
   ↓
5. CManualServer 根据 actionId=1 调用 OnActivateManual()
   ↓
6. OnActivateManual() 处理业务逻辑
   ↓
7. 返回响应给客户端
```

---

## 配置管理系统

### ISchemeEngine 核心接口

```cpp
// Common/ISchemeEngine.h
struct ISchemeEngine
{
    /**
     * @brief 加载配置文件
     * @param szFileName 配置文件路径（相对于Data目录）
     * @param pSink 更新通知接收器
     * @param bUpdate 是否支持热更新
     * @return true 加载成功
     */
    virtual bool LoadScheme(const tchar* szFileName,
                           ISchemeUpdateSink* pSink,
                           bool bUpdate = false) = NULL;

    /**
     * @brief 重新加载配置文件
     */
    virtual bool ReloadScheme(const tchar* szFileName) = NULL;

    /**
     * @brief 卸载配置文件
     */
    virtual void UnloadScheme(const tchar* szFileName) = NULL;
};
```

### ISchemeUpdateSink 实现

```cpp
// Common/ISchemeUpdateSink.h
struct ISchemeUpdateSink
{
    /**
     * @brief CSV配置加载时通知
     */
    virtual bool OnSchemeLoad(ICSVReader* pCSVReader, const tchar* szFileName) = NULL;

    /**
     * @brief XML配置加载时通知
     */
    virtual bool OnSchemeLoad(TiXmlDocument* pTiXmlDocument, const tchar* szFileName) = NULL;

    /**
     * @brief CSV配置动态更新时通知
     */
    virtual bool OnSchemeUpdate(ICSVReader* pCSVReader, const tchar* szFileName) = NULL;

    /**
     * @brief XML配置动态更新时通知
     */
    virtual bool OnSchemeUpdate(TiXmlDocument* pTiXmlDocument, const tchar* szFileName) = NULL;
};

// ✅ 实现示例 - BuffScheme
#include "Singleton.h"

class CBuffScheme : public ISchemeUpdateSink, public Singleton<CBuffScheme>
{
public:
    CBuffScheme(void);
    virtual ~CBuffScheme(void);

    // 加载所有BUFF配置
    bool LoadScheme();

    // 释放所有配置
    void Close(void);

    // 查询接口
    const SBuffSchemeInfo* GetBuffScheme(DWORD dwBuffID) const;

    // ISchemeUpdateSink 接口
    virtual bool OnSchemeLoad(ICSVReader* pCSVReader, const tchar* szFileName) override;
    virtual bool OnSchemeLoad(TiXmlDocument* pTiXmlDocument, const tchar* szFileName) override;
    virtual bool OnSchemeUpdate(ICSVReader* pCSVReader, const tchar* szFileName) override;
    virtual bool OnSchemeUpdate(TiXmlDocument* pTiXmlDocument, const tchar* szFileName) override;

private:
    bool OnReadBuffScheme(ICSVReader* pCSVReader);

private:
    TMAP_BUFFSCHEMEINFO m_mapBuffScheme;
};

// 实现
bool CBuffScheme::LoadScheme()
{
    ISchemeEngine* pSchemeEngine = gZoneServiceProvider->GetSchemeEngine();
    if (pSchemeEngine == nullptr) {
        ErrorLn(0, _NGT("获取SchemeEngine失败"));
        return false;
    }

    // 加载BUFF配置文件
    if (!pSchemeEngine->LoadScheme(_NGT("Scp/Buff.csv"),
                                   (ISchemeUpdateSink*)this,
                                   true))  // true=支持热更新
    {
        ErrorLn(0, _NGT("加载Buff配置文件失败"));
        return false;
    }

    return true;
}

bool CBuffScheme::OnSchemeLoad(ICSVReader* pCSVReader, const tchar* szFileName)
{
    if (pCSVReader == nullptr || szFileName == nullptr) {
        return false;
    }

    // 根据文件名分发到不同的读取函数
    if (_tcsicmp(szFileName, _NGT("Scp/Buff.csv")) == 0) {
        return OnReadBuffScheme(pCSVReader);
    }

    return false;
}

bool CBuffScheme::OnSchemeUpdate(ICSVReader* pCSVReader, const tchar* szFileName)
{
    // 热更新：重新加载
    return OnSchemeLoad(pCSVReader, szFileName);
}

bool CBuffScheme::OnReadBuffScheme(ICSVReader* pCSVReader)
{
    // 清空旧数据
    m_mapBuffScheme.clear();

    int nRecordCount = pCSVReader->GetRecordCount();

    for (int nRow = 0; nRow < nRecordCount; ++nRow) {
        int nCol = 0;

        SBuffSchemeInfo scheme;
        memset(&scheme, 0, sizeof(scheme));

        // 读取字段（使用列索引递增）
        scheme.dwBuffID = (DWORD)pCSVReader->GetInt(nRow, nCol++);

        tchar szBuffer[256] = {0};
        pCSVReader->GetString(nRow, nCol++, szBuffer, sizeof(szBuffer));
        _tcsncpy_s(scheme.szName, sizeof(scheme.szName) / sizeof(tchar),
                  szBuffer, _TRUNCATE);

        scheme.dwReplaceRule = (DWORD)pCSVReader->GetInt(nRow, nCol++);
        scheme.dwFlag = (DWORD)pCSVReader->GetInt(nRow, nCol++);
        // ... 读取更多字段

        // 存储到map
        m_mapBuffScheme[scheme.dwBuffID] = scheme;
    }

    TraceLn(0, _NGT("加载BUFF配置成功，共 %d 条"), nRecordCount);
    return true;
}

const SBuffSchemeInfo* CBuffScheme::GetBuffScheme(DWORD dwBuffID) const
{
    auto it = m_mapBuffScheme.find(dwBuffID);
    if (it != m_mapBuffScheme.end()) {
        return &it->second;
    }
    return nullptr;
}

// 使用方式
const SBuffSchemeInfo* pScheme = CBuffScheme::getInstance().GetBuffScheme(buffID);
if (pScheme) {
    // 使用配置数据
}
```

---

## 对象池模式

**避免频繁内存分配**，提高性能：

```cpp
// ✅ 对象池实现示例
class CBuffRecycle
{
public:
    CBuffRecycle()
        : m_nMaxRecycleCount(100)
    {
    }

    ~CBuffRecycle()
    {
        // 清空对象池
        for (auto pBuff : m_vecRecyclePool) {
            safeDelete(pBuff);
        }
        m_vecRecyclePool.clear();
    }

    /**
     * @brief 从对象池获取对象
     * @return CBuff* 对象指针，nullptr表示对象池为空
     */
    CBuff* PopFromRecycle()
    {
        if (m_vecRecyclePool.empty()) {
            return nullptr;
        }

        CBuff* pBuff = m_vecRecyclePool.back();
        m_vecRecyclePool.pop_back();
        return pBuff;
    }

    /**
     * @brief 归还对象到对象池
     * @param pBuff 要归还的对象
     */
    void PushToRecycle(CBuff* pBuff)
    {
        if (pBuff == nullptr) {
            return;
        }

        // 对象池已满，直接删除
        if (m_vecRecyclePool.size() >= m_nMaxRecycleCount) {
            safeDelete(pBuff);
            return;
        }

        // 重置对象状态
        pBuff->Reset();

        // 加入对象池
        m_vecRecyclePool.push_back(pBuff);
    }

    /**
     * @brief 设置对象池最大容量
     */
    void SetMaxRecycleCount(size_t nCount)
    {
        m_nMaxRecycleCount = nCount;
    }

private:
    std::vector<CBuff*> m_vecRecyclePool;
    size_t m_nMaxRecycleCount;
};

// 使用对象池
class CBuffServer : public IBuffServer
{
private:
    CBuffRecycle m_BuffRecycle;

public:
    CBuff* CreateBuff(DWORD dwBuffID)
    {
        // 1. 尝试从对象池获取
        CBuff* pBuff = m_BuffRecycle.PopFromRecycle();

        // 2. 对象池为空，创建新对象
        if (pBuff == nullptr) {
            pBuff = new CBuff();
        }

        // 3. 初始化对象
        pBuff->Initialize(dwBuffID);

        return pBuff;
    }

    void DestroyBuff(CBuff* pBuff)
    {
        if (pBuff) {
            // 归还到对象池（而不是直接删除）
            m_BuffRecycle.PushToRecycle(pBuff);
        }
    }
};
```

---

## 数据库异步操作

### IDBRetSink 回调模式

```cpp
// Common/IDBRetSink.h
struct IDBRetSink
{
    /**
     * @brief 数据库操作返回回调
     * @param nCmdID 命令ID（用于匹配请求和响应）
     * @param nDBRetCode 返回码（0=成功）
     * @param pszDBRetDesc 错误描述
     * @param nQueueIndex 队列索引
     * @param pOutData 返回数据
     * @param nOutLen 数据长度
     */
    virtual void OnReturn(int nCmdID, int nDBRetCode, tchar* pszDBRetDesc,
                         int nQueueIndex, PCBUF pOutData, int nOutLen) = NULL;
};

// ✅ 实现示例 - ManualPart 数据库回调
class CManualPart : public IManualPart
{
    // 数据库回调接收器
    class CDBRetSink : public IDBRetSink
    {
    public:
        void OnReturn(int nCmdID, int nDBRetCode, tchar* pszDBRetDesc,
                     int nQueueIndex, PCBUF pOutData, int nOutLen) override;
    };

    static CDBRetSink m_dbRetSink;

public:
    // 发起数据库操作
    void LoadManualDataFromDB();
    void SaveManualDataToDB();

private:
    std::unordered_map<DWORD, int> m_mapManualCard;  // 激活的卡牌
};

// 静态实例
CManualPart::CDBRetSink CManualPart::m_dbRetSink;

void CManualPart::LoadManualDataFromDB()
{
    IDBEngine* pDBEngine = gZoneServiceProvider->GetDBEngine();
    if (pDBEngine == nullptr) {
        return;
    }

    // 准备输入参数
    LONGLONG playerUID = m_pMaster->GetUID();

    // 异步调用存储过程
    pDBEngine->ExecProc(
        "SP_LoadManualData",        // 存储过程名
        &m_dbRetSink,                // 回调接收器
        CMD_LOAD_MANUAL_DATA,        // 命令ID
        1,                           // 参数个数
        playerUID                    // 参数
    );

    TraceLn(0, _NGT("请求加载Manual数据，玩家UID=%lld"), playerUID);
}

void CManualPart::CDBRetSink::OnReturn(int nCmdID, int nDBRetCode, tchar* pszDBRetDesc,
                                       int nQueueIndex, PCBUF pOutData, int nOutLen)
{
    // 1. 检查返回码
    if (nDBRetCode != 0) {
        ErrorLn(0, _NGT("数据库操作失败, CmdID=%d, RetCode=%d, Desc=%s"),
               nCmdID, nDBRetCode, pszDBRetDesc);
        return;
    }

    // 2. 根据命令ID分发
    switch (nCmdID) {
        case CMD_LOAD_MANUAL_DATA:
            OnLoadManualDataReturn(pOutData, nOutLen);
            break;

        case CMD_SAVE_MANUAL_DATA:
            OnSaveManualDataReturn(pOutData, nOutLen);
            break;

        default:
            WarningLn(0, _NGT("未知的DB命令ID: %d"), nCmdID);
            break;
    }
}

void CManualPart::CDBRetSink::OnLoadManualDataReturn(PCBUF pOutData, int nOutLen)
{
    // 3. 解析返回数据
    if (pOutData == nullptr || nOutLen <= 0) {
        // 新玩家，没有数据
        return;
    }

    // 4. 反序列化数据
    // ... 解析 pOutData 并填充 m_mapManualCard

    TraceLn(0, _NGT("Manual数据加载成功"));
}
```

---

## 事件驱动架构

### IEventExecuteSink 接口

```cpp
// Common/IEventExecuteSink.h
struct IEventExecuteSink
{
    /**
     * @brief 执行事件
     * @param wEventID 事件ID
     * @param bSrcType 源类型
     * @param dwSrcID 源ID
     * @param pszContext 上下文数据
     * @param nLen 数据长度
     */
    virtual void OnExecute(WORD wEventID, BYTE bSrcType, DWORD dwSrcID,
                          PCBUF pszContext, int nLen) = NULL;
};

// ✅ 实现示例 - BuffPart 监听事件
class CBuffPart : public IBuffPart, public IEventExecuteSink
{
public:
    bool Create(ICreature* pMaster, PCBUF pszData, int nLen, int nLoginMode) override;
    void Release() override;

    // IEventExecuteSink 实现
    void OnExecute(WORD wEventID, BYTE bSrcType, DWORD dwSrcID,
                  PCBUF pszContext, int nLen) override;

private:
    void OnPlayerLogin();
    void OnPlayerLogout();
    void OnPlayerLevelUp(int nOldLevel, int nNewLevel);
    void OnZoneChange(DWORD dwOldZoneID, DWORD dwNewZoneID);
};

bool CBuffPart::Create(ICreature* pMaster, PCBUF pszData, int nLen, int nLoginMode)
{
    // ... 创建逻辑

    // 注册事件监听
    IEventEngine* pEventEngine = gZoneServiceProvider->GetEventEngine();
    if (pEventEngine) {
        pEventEngine->RegisterEventSink(EVENT_LOGIN,
                                       static_cast<IEventExecuteSink*>(this));
        pEventEngine->RegisterEventSink(EVENT_LOGOUT,
                                       static_cast<IEventExecuteSink*>(this));
        pEventEngine->RegisterEventSink(EVENT_LEVELUP,
                                       static_cast<IEventExecuteSink*>(this));
        pEventEngine->RegisterEventSink(EVENT_ZONE_CHANGE,
                                       static_cast<IEventExecuteSink*>(this));
    }

    return true;
}

void CBuffPart::Release()
{
    // 注销事件监听
    IEventEngine* pEventEngine = gZoneServiceProvider->GetEventEngine();
    if (pEventEngine) {
        pEventEngine->UnregisterEventSink(EVENT_LOGIN,
                                         static_cast<IEventExecuteSink*>(this));
        pEventEngine->UnregisterEventSink(EVENT_LOGOUT,
                                         static_cast<IEventExecuteSink*>(this));
        pEventEngine->UnregisterEventSink(EVENT_LEVELUP,
                                         static_cast<IEventExecuteSink*>(this));
        pEventEngine->UnregisterEventSink(EVENT_ZONE_CHANGE,
                                         static_cast<IEventExecuteSink*>(this));
    }

    // ... 释放逻辑
}

void CBuffPart::OnExecute(WORD wEventID, BYTE bSrcType, DWORD dwSrcID,
                         PCBUF pszContext, int nLen)
{
    switch (wEventID) {
        case EVENT_LOGIN:
            OnPlayerLogin();
            break;

        case EVENT_LOGOUT:
            OnPlayerLogout();
            break;

        case EVENT_LEVELUP:
            {
                // 解析事件参数
                if (nLen >= sizeof(int) * 2) {
                    int nOldLevel = *(int*)pszContext;
                    int nNewLevel = *((int*)pszContext + 1);
                    OnPlayerLevelUp(nOldLevel, nNewLevel);
                }
            }
            break;

        case EVENT_ZONE_CHANGE:
            {
                if (nLen >= sizeof(DWORD) * 2) {
                    DWORD dwOldZoneID = *(DWORD*)pszContext;
                    DWORD dwNewZoneID = *((DWORD*)pszContext + 1);
                    OnZoneChange(dwOldZoneID, dwNewZoneID);
                }
            }
            break;

        default:
            break;
    }
}
```

### 常用事件定义

```cpp
// CommonMsg/DGlobalEvent.h
enum
{
    EVENT_NONE = 0,

    // 玩家生命周期事件
    EVENT_LOGIN = 1,                // 玩家登录
    EVENT_LOGOUT = 2,               // 玩家登出
    EVENT_CREATE_PERSON = 3,        // 创建角色
    EVENT_DELETE_PERSON = 4,        // 删除角色

    // 玩家属性事件
    EVENT_LEVELUP = 10,             // 升级
    EVENT_EXP_CHANGE = 11,          // 经验变化
    EVENT_HP_CHANGE = 12,           // 生命值变化
    EVENT_MP_CHANGE = 13,           // 魔法值变化

    // 场景事件
    EVENT_ZONE_CHANGE = 20,         // 切换场景
    EVENT_ENTER_ECTYPE = 21,        // 进入副本
    EVENT_LEAVE_ECTYPE = 22,        // 离开副本

    // 战斗事件
    EVENT_KILL_MONSTER = 30,        // 击杀怪物
    EVENT_PLAYER_DEAD = 31,         // 玩家死亡
    EVENT_USE_SKILL = 32,           // 使用技能
    EVENT_ADD_BUFF = 33,            // 添加BUFF
    EVENT_REMOVE_BUFF = 34,         // 移除BUFF

    // 任务事件
    EVENT_TASK_ACCEPT = 40,         // 接受任务
    EVENT_TASK_COMPLETE = 41,       // 完成任务
    EVENT_TASK_ABANDON = 42,        // 放弃任务

    // ... 更多事件
};
```

---

## 架构最佳实践总结

### 设计原则检查清单

- [ ] 所有模块通过接口访问，不直接依赖具体类
- [ ] 通过 IZoneServiceProvider 获取服务，不使用全局变量
- [ ] 所有部件实现完整的生命周期方法
- [ ] 导出三种上下文（DB、Map、Renew）
- [ ] 消息处理器在 Create() 中注册，Release() 中注销
- [ ] 数据库操作使用异步回调，不阻塞主线程
- [ ] 使用对象池管理频繁创建/销毁的对象
- [ ] 配置数据使用 Singleton 模式，支持热更新
- [ ] 事件监听器正确注册和注销，避免野指针
- [ ] 模块ID和部件ID在公共头文件中定义

### 性能优化指南

1. **对象池**：避免频繁 new/delete
2. **内联函数**：类型检查等高频操作使用 inline
3. **预分配**：容器使用 reserve() 预分配空间
4. **引用传递**：大对象使用 const 引用传递
5. **缓存结果**：重复计算的结果缓存起来
6. **异步操作**：数据库、网络IO 使用异步
7. **批量处理**：消息批量发送，减少系统调用

---

**参考代码**: BuffServer、SkillServer、ManualServer、EntityServer、ZoneServiceProvider
