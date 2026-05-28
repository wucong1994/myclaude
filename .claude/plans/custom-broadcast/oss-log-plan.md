# CustomBroadcastPart 数据库日志添加方案

## 上下文

CustomBroadcastPart（自定义播报系统）当前已实现三个核心接口：
- **UpgradeSubType** - 升级子类型（消耗道具提升等级，增加自定义次数）
- **ActivateSuit** - 激活套装（基于已激活子类型数量动态激活套装属性）
- **SetCustomContent** - 设置自定义内容（在剩余次数允许的前提下设置自定义文本）

这三个接口执行成功后都会影响玩家的游戏数据和属性，但目前缺少运营日志记录。需要增加文字类数据库日志，用于运营统计、问题追溯和数据分析。

代码库已有完善的OSS日志系统（Operating Support System），支持异步写入、多类型分类。文字日志系统位于 `IOSSLogServer::TrackGameNote` 接口。

---

## 方案设计

### 一、日志记录方案

#### 1.1 使用现有的文字日志接口

**接口：** `IOSSLogServer::TrackGameNote`

**参数说明：**
```cpp
void TrackGameNote(
    int nNoteTrackType,    // 日志类型：ENoteTrackType_Person (人物系统)
    DWORD dwIndex,         // 玩家PDBID
    LPCTSTR pszNote,       // 日志描述文本（最大1024字符）
    int nGameWorldID = 0   // 游戏世界ID（可选）
);
```

**日志类型选择：** `ENoteTrackType_Person` (人物系统日志)
- 三个接口都是玩家维度的操作
- 索引字段 `dwIndex` 传玩家PDBID

#### 1.2 日志记录时机

在每个接口函数**返回true之前**记录日志（确保操作成功）：

```cpp
bool CCustomBroadcastPart::UpgradeSubType(...)
{
    // ... 现有业务逻辑 ...

    if (操作成功)
    {
        // 记录日志
        RecordOperationLog(...);

        return true;
    }
    return false;
}
```

#### 1.3 日志内容格式

**格式设计：**
```
[操作类型] 播报组ID={值}, 类型ID={值}, [关键参数], 结果: [关键信息]
```

**具体内容示例：**

1. **UpgradeSubType**
   ```
   [自定义播报升级] 播报组ID=1, 类型ID=5, 原等级=2, 新等级=3,
   消耗道具ID=10001, 消耗数量=50, 新增自定义次数=5
   ```

2. **ActivateSuit**
   ```
   [自定义播报套装激活] 播报组ID=2, 原套装ID=0, 新套装ID=1001,
   已激活子类型数量=3
   ```

3. **SetCustomContent**
   ```
   [自定义播报设置内容] 播报组ID=3, 类型ID=8,
   自定义内容="我的播报内容", 剩余次数=4
   ```

---

### 二、实现计划

#### 2.1 新增辅助方法

**位置：** `CustomBroadcastPart.h` (私有区域)

```cpp
private:
    // 记录操作日志到数据库
    void RecordOperationLog(const tchar* pszLogContent);
```

**实现位置：** `CustomBroadcastPart.cpp`

```cpp
void CCustomBroadcastPart::RecordOperationLog(const tchar* pszLogContent)
{
    if (pszLogContent == nullptr || pszLogContent[0] == _NGT('\0'))
        return;

    // 获取OSS日志服务器
    auto pOSSLogServer = gZoneServiceProvider->GetOSSLogServer();
    if (pOSSLogServer == nullptr)
    {
        ErrorLn(ModuleNone, _NGT("[CCustomBroadcastPart::RecordOperationLog] 获取OSSLogServer失败"));
        return;
    }

    // 获取玩家PDBID
    DWORD dwPDBID = m_pMaster->GetNumProp(CREATURE_PROP_PDBID);

    // 记录文字日志（异步写入）
    pOSSLogServer->TrackGameNote(
        ENoteTrackType_Person,  // 人物系统日志
        dwPDBID,                // 玩家PDBID
        pszLogContent           // 日志内容
    );
}
```

#### 2.2 修改三个接口

##### **UpgradeSubType 修改**

**位置：** `CustomBroadcastPart.cpp` 的 `UpgradeSubType` 方法（返回true前）

```cpp
// 现有代码（返回true前增加）
if (pdwOutLevel)
{
    *pdwOutLevel = pSubType->dwLevel;
}

// ===== 新增日志记录 =====
{
    ostrbuf strLog;
    strLog << _NGT("[自定义播报升级] 播报组ID=") << dwGroupID
           << _NGT(", 类型ID=") << dwTypeID
           << _NGT(", 原等级=") << dwOldLevel
           << _NGT(", 新等级=") << pSubType->dwLevel
           << _NGT(", 消耗道具ID=") << pScheme->dwLevelUpCostID
           << _NGT(", 消耗数量=") << pScheme->dwLevelUpCostCount
           << _NGT(", 新增自定义次数=") << pScheme->dwAddCustomTimes;

    RecordOperationLog(strLog.c_str());
}
// ===== 日志记录结束 =====

return true;
```

##### **ActivateSuit 修改**

**位置：** `CustomBroadcastPart.cpp` 的 `ActivateSuit` 方法（返回true前）

```cpp
// 现有代码（返回true前增加）
if (pdwOutSuitID)
{
    *pdwOutSuitID = pGroup->dwActiveSuitID;
}

// ===== 新增日志记录 =====
{
    ostrbuf strLog;
    strLog << _NGT("[自定义播报套装激活] 播报组ID=") << dwGroupID
           << _NGT(", 原套装ID=") << dwOldSuitID
           << _NGT(", 新套装ID=") << pGroup->dwActiveSuitID
           << _NGT(", 已激活子类型数量=") << dwActivateCount;

    RecordOperationLog(strLog.c_str());
}
// ===== 日志记录结束 =====

return true;
```

##### **SetCustomContent 修改**

**位置：** `CustomBroadcastPart.cpp` 的 `SetCustomContent` 方法（返回true前）

```cpp
// 现有代码（设置内容和更新时间后）
pSubType->dwLastUpdateTime = (DWORD)time(nullptr);

// ===== 新增日志记录 =====
{
    ostrbuf strLog;
    strLog << _NGT("[自定义播报设置内容] 播报组ID=") << dwGroupID
           << _NGT(", 类型ID=") << dwTypeID
           << _NGT(", 自定义内容=\"") << pSubType->szCustomContent << _NGT("\"")
           << _NGT(", 剩余次数=") << pSubType->dwRemainCustomTimes;

    RecordOperationLog(strLog.c_str());
}
// ===== 日志记录结束 =====

return true;
```

---

### 三、关键文件

#### 需要修改的文件
1. **CustomBroadcastPart.h** - 添加 `RecordOperationLog` 方法声明
2. **CustomBroadcastPart.cpp** - 实现日志记录方法并在三个接口中调用

#### 涉及的头文件（无需修改，但需要包含）
- `IOSSLogServer.h` - 日志服务器接口（应该已包含）
- `DGlobalMacro.h` - ENoteTrackType枚举定义（应该已包含）

---

### 四、实现特点

#### 4.1 异步机制
- 日志通过 `IVanConnector` 异步写入数据库
- **不会阻塞**游戏服务器主线程
- 失败不影响游戏正常流程

#### 4.2 性能影响
- **极小**：仅增加字符串拼接和一次函数调用
- 数据库写入在后台完成
- 日志失败只会记录错误日志，不会影响玩家操作

#### 4.3 日志查询
运营人员可通过以下条件查询日志：
- **玩家PDBID** - 查看某玩家的所有自定义播报操作
- **日志类型** - 筛选 `ENoteTrackType_Person` 人物系统日志
- **时间范围** - 数据库自动记录时间戳
- **关键字** - 搜索日志内容中的"自定义播报"关键字

---

### 五、验证计划

#### 5.1 单元测试
针对三个接口分别测试：
1. **正常流程** - 验证操作成功且日志正常记录
2. **失败流程** - 验证操作失败时不记录日志
3. **边界条件** - 验证特殊参数（空指针、最大值等）

#### 5.2 数据库验证
1. 启动游戏服务器
2. 触发三个接口操作（通过客户端或GM命令）
3. 查询日志数据库的 `game_log_note` 表
4. 验证字段：
   - `nNoteType = ENoteTrackType_Person`
   - `dwIndex = 玩家PDBID`
   - `szNote` 包含预期的日志内容

#### 5.3 性能测试
1. 高频调用三个接口（例如批量升级）
2. 监控游戏服务器CPU和内存
3. 验证日志写入不会造成性能瓶颈

---

### 六、备选方案（如有特殊需求）

#### 6.1 使用专用日志类型
如果需要单独统计自定义播报的日志，可以：
1. 在 `DGlobalMacro.h` 新增枚举值：
   ```cpp
   ENoteTrackType_CustomBroadcast = 7  // 自定义播报系统
   ```
2. 修改 `RecordOperationLog` 使用新类型

**优点：** 查询时可直接按类型过滤
**缺点：** 需要修改共享头文件，影响范围较大

#### 6.2 批量日志记录
如果后续有批量操作需求（例如批量升级），可以：
1. 缓冲多条日志到内存
2. 达到一定数量（如100条）或时间间隔后批量提交
3. 参考 `LogGameNote.cpp:104-118` 的批量实现

**优点：** 减少数据库写入频率
**缺点：** 实现复杂，当前单次操作场景不需要

---

## 总结

本方案采用现有的OSS文字日志系统，通过新增一个辅助方法 `RecordOperationLog`，在三个接口成功执行后记录详细的操作日志。实现简洁、性能影响极小、异步不阻塞，符合代码库现有的日志记录规范。
