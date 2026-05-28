# 数据库操作规范

本文档定义 LONGWU 项目的数据库操作规范，确保数据一致性和系统性能。

## 目录

- [异步回调模式](#异步回调模式)
- [IDBRetSink 实现规范](#idbretsink-实现规范)
- [数据持久化规范](#数据持久化规范)
- [OSS 日志规范](#oss-日志规范)
- [数据安全规范](#数据安全规范)
- [性能优化规范](#性能优化规范)

---

## 异步回调模式

### 核心原则

**所有数据库操作必须异步执行**，避免阻塞游戏主线程：

```cpp
// ❌ 错误示例 - 同步阻塞
void CManualPart::LoadData()
{
    // 阻塞等待数据库返回 - 会卡住整个服务器！
    SManualData* pData = DBEngine->SyncQueryManualData(m_pMaster->GetUID());
    // ...
}

// ✅ 正确示例 - 异步回调
void CManualPart::LoadData()
{
    IDBEngine* pDBEngine = gZoneServiceProvider->GetDBEngine();
    if (pDBEngine == nullptr) {
        return;
    }

    // 异步调用，立即返回
    pDBEngine->ExecProc(
        "SP_LoadManualData",          // 存储过程名
        &m_dbRetSink,                 // 回调接收器
        CMD_LOAD_MANUAL_DATA,         // 命令ID
        1,                            // 参数个数
        m_pMaster->GetUID()           // 玩家UID
    );

    // 主线程继续执行其他任务
    // 数据库操作完成后会回调 m_dbRetSink.OnReturn()
}
```

### 异步操作流程

```
1. 游戏逻辑发起数据库请求
   CManualPart::LoadData()
   ↓
2. DBEngine 将请求加入队列
   pDBEngine->ExecProc(...)
   ↓
3. 数据库线程异步处理
   [独立线程] 执行存储过程
   ↓
4. 操作完成，回调通知
   CDBRetSink::OnReturn(...)
   ↓
5. 游戏逻辑处理结果
   OnLoadManualDataReturn(pOutData, nOutLen)
```

---

## IDBRetSink 实现规范

### 标准实现模式

```cpp
// Common/IDBRetSink.h
struct IDBRetSink
{
    /**
     * @brief 数据库操作返回回调
     * @param nCmdID 命令ID（匹配请求与响应）
     * @param nDBRetCode 数据库返回码（0=成功，非0=失败）
     * @param pszDBRetDesc 错误描述字符串
     * @param nQueueIndex 队列索引
     * @param pOutData 输出数据缓冲区
     * @param nOutLen 数据长度
     */
    virtual void OnReturn(int nCmdID, int nDBRetCode, tchar* pszDBRetDesc,
                         int nQueueIndex, PCBUF pOutData, int nOutLen) = NULL;
};

// ✅ 正确实现 - ManualPart
class CManualPart : public IManualPart
{
    // 内嵌数据库回调类
    class CDBRetSink : public IDBRetSink
    {
    public:
        void OnReturn(int nCmdID, int nDBRetCode, tchar* pszDBRetDesc,
                     int nQueueIndex, PCBUF pOutData, int nOutLen) override;

    private:
        void OnLoadManualDataReturn(PCBUF pOutData, int nOutLen);
        void OnSaveManualDataReturn(PCBUF pOutData, int nOutLen);
    };

    // 静态实例（单例，所有 ManualPart 共享）
    static CDBRetSink m_dbRetSink;

public:
    void LoadManualDataFromDB();
    void SaveManualDataToDB();

private:
    std::unordered_map<DWORD, int> m_mapManualCard;
};

// 实现文件 (ManualPart.cpp)

// 定义静态实例
CManualPart::CDBRetSink CManualPart::m_dbRetSink;

// 发起数据库请求
void CManualPart::LoadManualDataFromDB()
{
    IDBEngine* pDBEngine = gZoneServiceProvider->GetDBEngine();
    if (pDBEngine == nullptr) {
        ErrorLn(0, _NGT("获取DBEngine失败"));
        return;
    }

    LONGLONG playerUID = m_pMaster->GetUID();

    // 调用存储过程
    pDBEngine->ExecProc(
        "SP_LoadManualData",          // 存储过程名
        &m_dbRetSink,                 // 静态回调接收器
        CMD_LOAD_MANUAL_DATA,         // 命令ID
        1,                            // 参数数量
        playerUID                     // 参数：玩家UID
    );

    TraceLn(0, _NGT("【ManualPart】请求加载数据，UID=%lld"), playerUID);
}

void CManualPart::SaveManualDataToDB()
{
    IDBEngine* pDBEngine = gZoneServiceProvider->GetDBEngine();
    if (pDBEngine == nullptr) {
        return;
    }

    // 序列化数据
    BYTE byBuffer[1024] = {0};
    int nLen = SerializeManualData(byBuffer, sizeof(byBuffer));

    LONGLONG playerUID = m_pMaster->GetUID();

    // 调用存储过程（带二进制数据）
    pDBEngine->ExecProc(
        "SP_SaveManualData",
        &m_dbRetSink,
        CMD_SAVE_MANUAL_DATA,
        3,                            // 3个参数
        playerUID,                    // 参数1: 玩家UID
        byBuffer,                     // 参数2: 数据缓冲区
        nLen                          // 参数3: 数据长度
    );

    TraceLn(0, _NGT("【ManualPart】请求保存数据，UID=%lld"), playerUID);
}

// 回调接口实现
void CManualPart::CDBRetSink::OnReturn(int nCmdID, int nDBRetCode, tchar* pszDBRetDesc,
                                       int nQueueIndex, PCBUF pOutData, int nOutLen)
{
    // ===== 1. 检查返回码 =====
    if (nDBRetCode != 0) {
        ErrorLn(0, _NGT("【ManualPart】数据库操作失败 CmdID=%d RetCode=%d Desc=%s"),
               nCmdID, nDBRetCode, pszDBRetDesc ? pszDBRetDesc : _NGT("无"));
        return;
    }

    // ===== 2. 根据命令ID分发 =====
    switch (nCmdID) {
        case CMD_LOAD_MANUAL_DATA:
            OnLoadManualDataReturn(pOutData, nOutLen);
            break;

        case CMD_SAVE_MANUAL_DATA:
            OnSaveManualDataReturn(pOutData, nOutLen);
            break;

        default:
            WarningLn(0, _NGT("【ManualPart】未知的DB命令ID: %d"), nCmdID);
            break;
    }
}

void CManualPart::CDBRetSink::OnLoadManualDataReturn(PCBUF pOutData, int nOutLen)
{
    // ===== 3. 检查数据有效性 =====
    if (pOutData == nullptr || nOutLen <= 0) {
        // 新玩家，没有存档数据
        TraceLn(0, _NGT("【ManualPart】没有历史数据，使用默认值"));
        return;
    }

    // ===== 4. 反序列化数据 =====
    // 注意：这里无法直接访问 CManualPart 实例成员
    // 需要通过全局数据或其他方式关联

    // 方案1: 解析数据，触发事件
    // 方案2: 存储到临时全局表，等待玩家上线时读取

    TraceLn(0, _NGT("【ManualPart】数据加载成功，长度=%d"), nOutLen);
}

void CManualPart::CDBRetSink::OnSaveManualDataReturn(PCBUF pOutData, int nOutLen)
{
    // 保存操作通常不需要处理返回数据
    TraceLn(0, _NGT("【ManualPart】数据保存成功"));
}
```

### 命令ID定义

```cpp
// Server/ManualServer/Src/ManualServer.h
enum ManualDBCommand
{
    CMD_LOAD_MANUAL_DATA = 1,         // 加载Manual数据
    CMD_SAVE_MANUAL_DATA = 2,         // 保存Manual数据
    CMD_UPDATE_MANUAL_CARD = 3,       // 更新单个卡牌
    CMD_DELETE_MANUAL_DATA = 4,       // 删除Manual数据
};
```

### 存储过程参数

```cpp
// ✅ 正确示例 - 各种参数类型
void ExampleDBCalls()
{
    IDBEngine* pDBEngine = gZoneServiceProvider->GetDBEngine();

    // 单个整数参数
    pDBEngine->ExecProc("SP_GetPlayerLevel", &m_dbRetSink, CMD_GET_LEVEL,
                       1, playerUID);

    // 多个基本类型参数
    pDBEngine->ExecProc("SP_AddExp", &m_dbRetSink, CMD_ADD_EXP,
                       2, playerUID, expValue);

    // 字符串参数
    tchar szPlayerName[64] = _NGT("张三");
    pDBEngine->ExecProc("SP_CreatePlayer", &m_dbRetSink, CMD_CREATE_PLAYER,
                       2, playerUID, szPlayerName);

    // 二进制数据参数
    BYTE byBuffer[1024] = {0};
    int nLen = SerializeData(byBuffer, sizeof(byBuffer));
    pDBEngine->ExecProc("SP_SaveBinaryData", &m_dbRetSink, CMD_SAVE_DATA,
                       3, playerUID, byBuffer, nLen);

    // 混合参数
    pDBEngine->ExecProc("SP_UpdatePlayerData", &m_dbRetSink, CMD_UPDATE,
                       4, playerUID, szPlayerName, expValue, byBuffer);
}
```

---

## 数据持久化规范

### 三种持久化上下文

**数据库上下文、地图上下文、跨进程上下文**：

```cpp
#pragma pack(push, 1)

// ===== 数据库上下文 (DB Context) =====
// 用途：下线存档，长期持久化
// 特点：最精简，只保存必要数据
struct stManualDBContext
{
    DWORD dwCardID;                   // 卡牌ID
    WORD wLevel;                      // 等级
    // 总计: 6 bytes
};

// ===== 地图上下文 (Map Context) =====
// 用途：同进程切场景
// 特点：包含运行时数据，更完整
struct stManualMapContext
{
    DWORD dwCardID;                   // 卡牌ID
    WORD wLevel;                      // 等级
    DWORD dwActivateTime;             // 激活时间
    BYTE byQuality;                   // 品质
    // 总计: 11 bytes
};

// ===== 跨进程上下文 (Renew Context) =====
// 用途：跨服务器传输
// 特点：包含完整状态，可重建对象
struct stManualRenewContext
{
    DWORD dwCardID;
    WORD wLevel;
    DWORD dwActivateTime;
    BYTE byQuality;
    DWORD dwExp;                      // 经验值
    // 总计: 15 bytes
};

#pragma pack(pop)

// ===== 导出实现 =====
bool CManualPart::ExportDBContext(PBUF pszContext, int &nLen)
{
    // 最多保存 50 张卡牌
    const int MAX_DB_CARDS = 50;
    int nNeedSize = MAX_DB_CARDS * sizeof(stManualDBContext);

    if (nLen < nNeedSize) {
        ErrorLn(0, _NGT("缓冲区太小"));
        return false;
    }

    PBUF pBuffer = pszContext;
    int nCount = 0;

    for (auto& pair : m_mapManualCard) {
        if (nCount >= MAX_DB_CARDS) break;

        stManualDBContext* pData = (stManualDBContext*)pBuffer;
        pData->dwCardID = pair.first;
        pData->wLevel = (WORD)pair.second;

        pBuffer += sizeof(stManualDBContext);
        nCount++;
    }

    nLen = nCount * sizeof(stManualDBContext);
    return true;
}

bool CManualPart::ExportMapContext(PBUF pszContext, int &nLen)
{
    // 地图上下文：包含更多运行时数据
    const int MAX_MAP_CARDS = 100;
    int nNeedSize = MAX_MAP_CARDS * sizeof(stManualMapContext);

    if (nLen < nNeedSize) {
        return false;
    }

    PBUF pBuffer = pszContext;
    int nCount = 0;

    for (auto& pair : m_mapManualCard) {
        if (nCount >= MAX_MAP_CARDS) break;

        stManualMapContext* pData = (stManualMapContext*)pBuffer;
        pData->dwCardID = pair.first;
        pData->wLevel = (WORD)pair.second;
        pData->dwActivateTime = GetCardActivateTime(pair.first);
        pData->byQuality = GetCardQuality(pair.first);

        pBuffer += sizeof(stManualMapContext);
        nCount++;
    }

    nLen = nCount * sizeof(stManualMapContext);
    return true;
}

bool CManualPart::ExportRenewContext(PBUF pszContext, int &nLen)
{
    // 跨进程上下文：完整数据，可重建对象
    return ExportMapContext(pszContext, nLen);  // 通常与 MapContext 相同或更详细
}

bool CManualPart::ImportRenewContext(PCBUF pszContext, int nLen)
{
    // 导入跨进程数据，重建状态
    m_mapManualCard.clear();

    if (pszContext == nullptr || nLen <= 0) {
        return true;
    }

    int nCardCount = nLen / sizeof(stManualMapContext);
    const stManualMapContext* pData = (const stManualMapContext*)pszContext;

    for (int i = 0; i < nCardCount; ++i) {
        m_mapManualCard[pData[i].dwCardID] = pData[i].wLevel;
        // 恢复其他状态...
    }

    return true;
}
```

### 数据库存储过程定义

```sql
-- Manager/DBProcedure.dbs

-- ===== 加载Manual数据 =====
CREATE PROCEDURE SP_LoadManualData
    @PlayerUID BIGINT
AS
BEGIN
    SELECT CardID, Level, ActivateTime, Quality
    FROM tbl_Manual
    WHERE PlayerUID = @PlayerUID
END

-- ===== 保存Manual数据 =====
CREATE PROCEDURE SP_SaveManualData
    @PlayerUID BIGINT,
    @BinaryData VARBINARY(MAX)
AS
BEGIN
    -- 先删除旧数据
    DELETE FROM tbl_Manual WHERE PlayerUID = @PlayerUID

    -- 插入新数据（需要在C++/存储过程中解析二进制数据）
    -- 这里简化处理，实际可能需要临时表或循环插入
END

-- ===== 更新单张卡牌 =====
CREATE PROCEDURE SP_UpdateManualCard
    @PlayerUID BIGINT,
    @CardID INT,
    @Level INT
AS
BEGIN
    IF EXISTS(SELECT 1 FROM tbl_Manual WHERE PlayerUID = @PlayerUID AND CardID = @CardID)
    BEGIN
        UPDATE tbl_Manual
        SET Level = @Level, UpdateTime = GETDATE()
        WHERE PlayerUID = @PlayerUID AND CardID = @CardID
    END
    ELSE
    BEGIN
        INSERT INTO tbl_Manual (PlayerUID, CardID, Level, ActivateTime, UpdateTime)
        VALUES (@PlayerUID, @CardID, @Level, GETDATE(), GETDATE())
    END
END
```

---

## OSS 日志规范

### OSS 日志类型

```cpp
// ===== OSS 日志函数 =====
void WriteDBLog(BYTE byType, const tchar* szLog);

// 日志类型定义
enum OSSLogType
{
    OSS_LOG_EXP = 1,                  // 经验日志
    OSS_LOG_YUANBAO = 2,              // 元宝日志
    OSS_LOG_ZUAN = 3,                 // 钻石日志
    OSS_LOG_ITEM = 4,                 // 物品日志
    OSS_LOG_SMELT = 5,                // 强化日志
    OSS_LOG_ACTIVITY = 6,             // 活动日志
    OSS_LOG_CHARGE = 7,               // 充值日志
    OSS_LOG_SPECIAL = 8,              // 特殊事件日志
};
```

### Lua OSS 日志

```lua
-- ===== Lua OSS 日志函数 =====
OssExpLog(nActor, nExpGain, szReason)
OssYuanBaoLog(nActor, nAmount, szReason)
OssZuanLog(nActor, nAmount, szReason)
OssSmeltLog(nActor, nEquipType, nActionType, nEquipPos, szDesc)
OssActivityLog(nActor, nActivityID, nActionType, szDesc)

-- ✅ 正确使用
function GiveTaskReward(nActorID, nExp, nYuanBao)
    -- 给予经验
    AddActorExp(nActorID, nExp)
    OssExpLog(nActorID, nExp, "任务奖励")

    -- 给予元宝
    AddActorYuanBao(nActorID, nYuanBao)
    OssYuanBaoLog(nActorID, nYuanBao, "任务奖励")
end

function ConsumeDiamond(nActorID, nAmount, szReason)
    -- 扣除钻石
    if ReduceActorZuan(nActorID, nAmount) then
        -- 记录日志（负数表示扣除）
        OssZuanLog(nActorID, -nAmount, szReason)
        return true
    end
    return false
end

function EquipmentSmelt(nActorID, nEquipPlace)
    -- 强化装备
    if SetBadgeSmeltLv(nActorID, nEquipPlace, nNewLevel) then
        -- 记录强化日志
        OssSmeltLog(nActorID,
                   EQUIP_TYPE_BADGE,           -- 装备类型
                   EQUIP_MAKE_BADGE_UPLV,      -- 操作类型
                   nEquipPlace,                -- 装备位置
                   "徽章装备强化成功")
    end
end
```

### OSS 日志格式

```cpp
// ✅ 正确的日志格式
void CManualPart::OnActivateCard(DWORD dwCardID, WORD wLevel)
{
    // 格式: [时间]|[玩家UID]|[操作类型]|[详细信息]
    tchar szLog[512] = {0};
    _stprintf_s(szLog, sizeof(szLog) / sizeof(tchar),
               _NGT("%lld|激活卡牌|CardID=%u|Level=%u|Time=%u"),
               m_pMaster->GetUID(),
               dwCardID,
               wLevel,
               GetCurrentTime());

    WriteDBLog(OSS_LOG_SPECIAL, szLog);
}

void CBuffPart::OnAddBuff(DWORD dwBuffID, DWORD dwLevel, LONGLONG uidAdd)
{
    tchar szLog[512] = {0};
    _stprintf_s(szLog, sizeof(szLog) / sizeof(tchar),
               _NGT("%lld|添加BUFF|BuffID=%u|Level=%u|AddUID=%lld|Time=%u"),
               m_pMaster->GetUID(),
               dwBuffID,
               dwLevel,
               uidAdd,
               GetCurrentTime());

    WriteDBLog(OSS_LOG_SPECIAL, szLog);
}
```

---

## 数据安全规范

### 事务处理

```cpp
// ✅ 正确示例 - 关键操作使用事务
void CManualPart::UpgradeCard(DWORD dwCardID)
{
    IDBEngine* pDBEngine = gZoneServiceProvider->GetDBEngine();

    // 开始事务
    pDBEngine->BeginTransaction();

    // 操作1: 扣除材料
    bool bSuccess = pDBEngine->ExecProc("SP_ConsumeMaterial", &m_dbRetSink,
                                       CMD_CONSUME_MATERIAL, 2, playerUID, dwCardID);

    if (!bSuccess) {
        pDBEngine->RollbackTransaction();
        return;
    }

    // 操作2: 升级卡牌
    bSuccess = pDBEngine->ExecProc("SP_UpgradeCard", &m_dbRetSink,
                                  CMD_UPGRADE_CARD, 2, playerUID, dwCardID);

    if (!bSuccess) {
        pDBEngine->RollbackTransaction();
        return;
    }

    // 提交事务
    pDBEngine->CommitTransaction();
}
```

### 数据校验

```cpp
// ✅ 正确示例 - 数据导入前校验
bool CManualPart::ImportRenewContext(PCBUF pszContext, int nLen)
{
    // 1. 检查数据有效性
    if (pszContext == nullptr || nLen <= 0) {
        return true;  // 空数据，合法
    }

    // 2. 检查数据长度
    if (nLen % sizeof(stManualMapContext) != 0) {
        ErrorLn(0, _NGT("【ManualPart】数据长度不正确: %d"), nLen);
        return false;
    }

    // 3. 检查数据合法性
    int nCardCount = nLen / sizeof(stManualMapContext);
    const stManualMapContext* pData = (const stManualMapContext*)pszContext;

    for (int i = 0; i < nCardCount; ++i) {
        // 检查卡牌ID是否合法
        if (!IsValidCardID(pData[i].dwCardID)) {
            ErrorLn(0, _NGT("【ManualPart】非法的CardID: %u"), pData[i].dwCardID);
            return false;
        }

        // 检查等级范围
        if (pData[i].wLevel == 0 || pData[i].wLevel > MAX_CARD_LEVEL) {
            ErrorLn(0, _NGT("【ManualPart】非法的等级: %u"), pData[i].wLevel);
            return false;
        }
    }

    // 4. 导入数据
    m_mapManualCard.clear();
    for (int i = 0; i < nCardCount; ++i) {
        m_mapManualCard[pData[i].dwCardID] = pData[i].wLevel;
    }

    TraceLn(0, _NGT("【ManualPart】数据导入成功，卡牌数量=%d"), nCardCount);
    return true;
}
```

### 防止SQL注入

```cpp
// ✅ 正确示例 - 使用参数化查询（存储过程）
void CManualPart::QueryCardByName(const tchar* szCardName)
{
    IDBEngine* pDBEngine = gZoneServiceProvider->GetDBEngine();

    // 参数化查询，防止SQL注入
    pDBEngine->ExecProc("SP_QueryCardByName", &m_dbRetSink,
                       CMD_QUERY_CARD, 1, szCardName);
}

-- 对应的存储过程
CREATE PROCEDURE SP_QueryCardByName
    @CardName NVARCHAR(64)
AS
BEGIN
    SELECT * FROM tbl_Cards WHERE CardName = @CardName
END

// ❌ 错误示例 - 字符串拼接SQL（易受SQL注入攻击）
void CManualPart::QueryCardByName(const tchar* szCardName)
{
    tchar szSQL[256];
    _stprintf_s(szSQL, sizeof(szSQL) / sizeof(tchar),
               _NGT("SELECT * FROM tbl_Cards WHERE CardName = '%s'"),
               szCardName);  // 危险！如果 szCardName = "'; DROP TABLE tbl_Cards; --"

    pDBEngine->ExecSQL(szSQL, &m_dbRetSink, CMD_QUERY_CARD);
}
```

---

## 性能优化规范

### 批量操作

```cpp
// ✅ 正确示例 - 批量保存
void CManualPart::SaveAllCardsToDatabase()
{
    // 1. 序列化所有卡牌数据到一个缓冲区
    const int MAX_BUFFER_SIZE = 10240;
    BYTE byBuffer[MAX_BUFFER_SIZE] = {0};
    PBUF pBuffer = byBuffer;
    int nTotalLen = 0;

    for (auto& pair : m_mapManualCard) {
        if (nTotalLen + sizeof(stManualDBContext) > MAX_BUFFER_SIZE) {
            break;  // 缓冲区满
        }

        stManualDBContext* pData = (stManualDBContext*)pBuffer;
        pData->dwCardID = pair.first;
        pData->wLevel = (WORD)pair.second;

        pBuffer += sizeof(stManualDBContext);
        nTotalLen += sizeof(stManualDBContext);
    }

    // 2. 一次性保存所有数据
    IDBEngine* pDBEngine = gZoneServiceProvider->GetDBEngine();
    pDBEngine->ExecProc("SP_BatchSaveCards", &m_dbRetSink,
                       CMD_BATCH_SAVE, 3,
                       m_pMaster->GetUID(), byBuffer, nTotalLen);
}

// ❌ 错误示例 - 逐个保存（性能差）
void CManualPart::SaveAllCardsToDatabase()
{
    // 每张卡牌一次数据库调用 - 如果有100张卡牌，就是100次！
    for (auto& pair : m_mapManualCard) {
        IDBEngine* pDBEngine = gZoneServiceProvider->GetDBEngine();
        pDBEngine->ExecProc("SP_SaveSingleCard", &m_dbRetSink,
                           CMD_SAVE_SINGLE, 3,
                           m_pMaster->GetUID(), pair.first, pair.second);
    }
}
```

### 缓存机制

```cpp
// ✅ 正确示例 - 内存缓存，定期落盘
class CManualPart : public IManualPart
{
private:
    std::unordered_map<DWORD, int> m_mapManualCard;  // 内存缓存
    bool m_bDirty;                                    // 脏标记
    DWORD m_dwLastSaveTime;                           // 上次保存时间

public:
    void ActivateCard(DWORD dwCardID)
    {
        // 修改内存数据
        m_mapManualCard[dwCardID] = 1;

        // 标记为脏数据
        m_bDirty = true;

        // 不立即保存到数据库
    }

    void OnTick()
    {
        // 每60秒检查一次
        DWORD dwCurrentTime = GetCurrentTime();
        if (dwCurrentTime - m_dwLastSaveTime < 60000) {
            return;
        }

        // 有脏数据才保存
        if (m_bDirty) {
            SaveAllCardsToDatabase();
            m_bDirty = false;
            m_dwLastSaveTime = dwCurrentTime;
        }
    }

    void OnPlayerLogout()
    {
        // 下线时强制保存
        if (m_bDirty) {
            SaveAllCardsToDatabase();
            m_bDirty = false;
        }
    }
};
```

### 查询优化

```cpp
// ✅ 正确示例 - 减少查询次数
void CManualPart::LoadAllData()
{
    IDBEngine* pDBEngine = gZoneServiceProvider->GetDBEngine();

    // 一次性加载所有相关数据
    pDBEngine->ExecProc("SP_LoadAllManualData", &m_dbRetSink,
                       CMD_LOAD_ALL, 1, m_pMaster->GetUID());
}

-- 对应存储过程：一次返回所有数据
CREATE PROCEDURE SP_LoadAllManualData
    @PlayerUID BIGINT
AS
BEGIN
    -- 返回多个结果集
    SELECT CardID, Level FROM tbl_ManualCards WHERE PlayerUID = @PlayerUID
    SELECT SuitID, IsActive FROM tbl_ManualSuits WHERE PlayerUID = @PlayerUID
    SELECT AttributeID, Value FROM tbl_ManualAttributes WHERE PlayerUID = @PlayerUID
END

// ❌ 错误示例 - 多次查询
void CManualPart::LoadAllData()
{
    // 分别查询3次
    pDBEngine->ExecProc("SP_LoadCards", &m_dbRetSink, CMD_LOAD_CARDS, 1, playerUID);
    pDBEngine->ExecProc("SP_LoadSuits", &m_dbRetSink, CMD_LOAD_SUITS, 1, playerUID);
    pDBEngine->ExecProc("SP_LoadAttributes", &m_dbRetSink, CMD_LOAD_ATTRS, 1, playerUID);
}
```

### 索引优化

```sql
-- ===== 数据库表设计 =====
CREATE TABLE tbl_Manual
(
    PlayerUID BIGINT NOT NULL,
    CardID INT NOT NULL,
    Level INT NOT NULL,
    ActivateTime DATETIME NOT NULL,
    UpdateTime DATETIME NOT NULL,

    -- 主键（聚集索引）
    CONSTRAINT PK_Manual PRIMARY KEY CLUSTERED (PlayerUID, CardID)
)

-- 常用查询的非聚集索引
CREATE NONCLUSTERED INDEX IX_Manual_ActivateTime
ON tbl_Manual (ActivateTime) INCLUDE (PlayerUID, CardID, Level)

CREATE NONCLUSTERED INDEX IX_Manual_Level
ON tbl_Manual (Level) INCLUDE (PlayerUID, CardID)
```

---

## 最佳实践检查清单

### 数据库操作

- [ ] 所有数据库操作使用异步回调
- [ ] IDBRetSink 实现检查返回码
- [ ] 命令ID唯一且有意义
- [ ] 存储过程使用参数化查询
- [ ] 关键操作使用事务保证原子性
- [ ] 敏感操作记录 OSS 日志

### 数据持久化

- [ ] 实现三种上下文导出
- [ ] 数据序列化使用 #pragma pack(1)
- [ ] 导入数据前进行校验
- [ ] 缓冲区大小检查，防止溢出
- [ ] 下线时强制保存脏数据
- [ ] 定期自动保存避免数据丢失

### 性能优化

- [ ] 使用批量操作减少数据库调用
- [ ] 内存缓存，定期落盘
- [ ] 一次查询返回多个结果集
- [ ] 数据库表添加合适的索引
- [ ] 避免在主线程等待数据库响应
- [ ] 查询结果缓存，避免重复查询

### 安全性

- [ ] 使用存储过程防止SQL注入
- [ ] 数据校验防止非法数据
- [ ] 敏感操作记录审计日志
- [ ] 事务回滚处理错误情况
- [ ] 并发控制防止数据竞态

---

**参考代码**: ManualPart, BuffPart, CustomBroadcastPart, DBEngine
**参考文档**: Manager/DBProcedure.dbs
