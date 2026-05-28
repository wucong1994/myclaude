# C++ 编码规范

本文档定义 LONGWU 项目的 C++ 编码规范，基于对现有代码库的深入分析总结而成。

## 目录

- [命名规范](#命名规范)
- [内存管理规范](#内存管理规范)
- [字符串处理规范](#字符串处理规范)
- [错误处理规范](#错误处理规范)
- [二进制序列化规范](#二进制序列化规范)
- [文件组织规范](#文件组织规范)
- [注释规范](#注释规范)
- [常见模式](#常见模式)

---

## 命名规范

### 类名 (Class Names)

使用大驼峰命名法 (PascalCase)，前缀规则：

- **接口类**: `I` 前缀
- **具体实现类**: `C` 前缀
- **结构体**: `S` 前缀

```cpp
// ✅ 正确示例
struct IBuffServer;              // 接口
class CBuffServer;               // 实现类
struct SBuffSchemeInfo;          // 数据结构
class CEntityClass;              // 工具类

// ❌ 错误示例
class BuffServer;                // 缺少前缀
struct buffSchemeInfo;           // 小驼峰
class IBuffServerImpl;           // 接口不应有 Impl 后缀
```

### 函数名 (Function Names)

使用大驼峰命名法，动词开头，清晰表达意图：

```cpp
// ✅ 正确示例
virtual bool Create(ICreature* pMaster, PCBUF pszData, int nLen, int nLoginMode);
virtual void Release(void);
virtual DWORD GetPartID(void);
virtual ICreature* GetMaster(void);
virtual bool ExportDBContext(PBUF pszContext, int &nLen);

// Getter/Setter 模式
int GetPlayerID() const;
void SetPosition(const Vector3& pos);
bool IsActive() const;

// 查询方法
bool HasBuff(DWORD dwBuffID, int nLevel) const;
bool CanUseskill(DWORD dwSkillID) const;

// ❌ 错误示例
void create();                   // 首字母小写
int player_id();                 // 下划线分隔
bool check(int);                 // 动词不明确
```

### 变量命名 (Variable Names)

#### 成员变量 (Member Variables)

使用 `m_` 前缀 + 类型前缀 + 小驼峰：

```cpp
class CBuffPart
{
private:
    // 基本类型
    int m_nBuffCount;                    // int 用 n
    DWORD m_dwBuffIndex;                 // DWORD 用 dw
    WORD m_wBuffLevel;                   // WORD 用 w
    BYTE m_byBuffFlags;                  // BYTE 用 by
    bool m_bActive;                      // bool 用 b
    float m_fDuration;                   // float 用 f

    // 指针类型
    IPerson* m_pMaster;                  // 指针用 p
    CBuff* m_pCurrentBuff;

    // 字符串
    tchar m_szName[96];                  // 定长字符串用 sz

    // 容器类型
    std::list<CBuff*> m_listBuff;        // list 用 list
    std::vector<DWORD> m_vecBuffID;      // vector 用 vec
    std::map<DWORD, SBuffInfo> m_mapBuffInfo;  // map 用 map
    std::unordered_map<DWORD, int> m_umapData; // unordered_map 用 umap
};
```

#### 局部变量 (Local Variables)

使用类型前缀 + 小驼峰（无 m_ 前缀）：

```cpp
void CBuffPart::AddBuff(DWORD dwBuffID, int nLevel)
{
    // 基本类型
    int nBuffIndex = 0;
    DWORD dwCurrentTime = GetCurrentTime();
    bool bSuccess = false;

    // 指针
    CBuff* pBuff = nullptr;
    IPerson* pPlayer = GetMaster();

    // 字符串
    tchar szBuffName[64] = {0};

    // 临时容器
    std::vector<DWORD> vecBuffList;
}
```

#### 函数参数 (Function Parameters)

使用类型前缀 + 小驼峰（无 m_ 前缀），与局部变量规则相同：

```cpp
// ✅ 正确示例
bool AddBuff(DWORD dwBuffID, DWORD dwLevel, LONGLONG uidAdd, DWORD dwTime = 0);
void OnMessage(IPerson* pPerson, ulong actionId, SGameMsgHead* head, PCBUF pData, size_t len);
bool ExportDBContext(PBUF pszContext, int &nLen);

// ❌ 错误示例
bool AddBuff(DWORD BuffID, DWORD Level);           // 缺少类型前缀
void OnMessage(IPerson* person, ulong action);     // 缺少类型前缀
```

### 常量命名 (Constants)

#### 枚举值 (Enum Values)

使用 `E` 或 `t` 前缀，全大写或大驼峰，下划线分隔：

```cpp
// ✅ 匿名枚举 - 轻量级常量
enum
{
    ETimerEventID_ClanInvalidBuff = 0,      // E前缀 + 下划线分隔
    ETimerEventID_InitBuff = 1,
    EOnTimer_InitBuffCounter = 10,
};

enum
{
    tStarTrek_Flag_RunOnDie = 0x0001,       // t前缀 + 位标志
    tStarTrek_Flag_RunOnEctype = 0x0002,
    tStarTrek_Flag_CannotVeto = 0x0008,
};

// ✅ 作用域枚举 (C++11) - 类型安全
enum class StarTrek_Result : int
{
    Unknown = 0,
    Succeed = 1,
    ParameterError,
    NoSupport,
    DisconBridge,
    StateError,
    Max__,                                  // 哨兵值，双下划线后缀
};

// 使用方式
StarTrek_Result result = StarTrek_Result::Succeed;
if (result == StarTrek_Result::Succeed) { /*...*/ }
```

#### 宏定义 (Macros)

全大写，下划线分隔：

```cpp
// ✅ 正确示例
#define MAX_PLAYER_COUNT 1000
#define DEFAULT_MOVE_SPEED 5.0f
#define BUFF_MAX_COUNT 32

// 部件ID常量
#define ENTITYPART_CREATURE_SKILL      100
#define ENTITYPART_CREATURE_BUFF       101
#define ENTITYPART_CREATURE_MANUAL     102

// ❌ 错误示例
#define MaxPlayerCount 1000              // 不是全大写
#define max_buff_count 32                // 小写
```

### 类型定义 (Type Definitions)

#### Typedef 和 Using

```cpp
// ✅ 容器类型定义 - T前缀 + MAP/LIST/VEC
typedef std::unordered_map<DWORD, SBuffSchemeInfo> TMAP_BUFFSCHEMEINFO;
typedef std::list<CBuff*> TLIST_BUFF;
typedef std::vector<DWORD> TVEC_BUFFID;

// ✅ 函数指针类型 - proc前缀 + 大驼峰
typedef IBuffServer* (RKT_CDECL *procCreateBuffServer)(void);

// ✅ 使用别名 (C++11)
using BuffMap = std::unordered_map<DWORD, CBuff*>;
using BuffList = std::list<CBuff*>;
```

### 命名空间 (Namespaces)

使用小写，简短有意义：

```cpp
// ✅ 正确示例
namespace rkt {
    // 基础库命名空间
}

namespace game {
    // 游戏逻辑命名空间
}

// ❌ 错误示例
namespace RKT { }                        // 不应大写
namespace game_server_logic { }         // 过长
```

---

## 内存管理规范

### 安全释放宏

**必须使用项目定义的安全释放宏**，不要直接使用 delete 或 Release()：

```cpp
// 定义 (Base/Base/Include/Common.h)
#define safeDelete(ptr)      if ((ptr)) {delete (ptr); (ptr) = 0;}
#define safeDeleteArray(ptr) if ((ptr)) {delete[] (ptr); (ptr) = 0;}
#define safeRelease(ptr)     if ((ptr)) {(ptr)->release(); (ptr) = 0;}
#define SafeRelease(ptr)     if(ptr){ (ptr)->Release(); (ptr) = 0;}

// ✅ 正确使用
void CBuffPart::Release()
{
    SafeRelease(m_pCurrentBuff);         // 大写 R 的 Release()
    safeDelete(m_pTempData);             // 单个对象
    safeDeleteArray(m_pBuffArray);       // 数组

    delete this;                         // 最后删除自己
}

// ❌ 错误示例
void CBuffPart::Release()
{
    if (m_pCurrentBuff) {
        delete m_pCurrentBuff;           // 不安全：未置空
        // m_pCurrentBuff = nullptr;     // 容易遗漏
    }
}
```

### 对象池模式

对于频繁创建/销毁的对象，使用对象池：

```cpp
// ✅ 正确示例 - BuffServer 对象池
class CBuffServer
{
private:
    CBuffRecycle m_BuffRecycle;          // 对象池管理器

public:
    CBuff* CreateBuff(DWORD dwBuffID)
    {
        // 优先从对象池获取
        CBuff* pBuff = m_BuffRecycle.PopFromRecycle();
        if (pBuff == nullptr) {
            pBuff = new CBuff();         // 对象池空，创建新对象
        }

        pBuff->Initialize(dwBuffID);
        return pBuff;
    }

    void DestroyBuff(CBuff* pBuff)
    {
        if (pBuff) {
            pBuff->Reset();              // 重置状态
            m_BuffRecycle.PushToRecycle(pBuff);  // 归还对象池
        }
    }
};

// 对象池管理器示例
class CBuffRecycle
{
private:
    std::vector<CBuff*> m_vecRecyclePool;

public:
    CBuff* PopFromRecycle()
    {
        if (m_vecRecyclePool.empty()) {
            return nullptr;
        }

        CBuff* pBuff = m_vecRecyclePool.back();
        m_vecRecyclePool.pop_back();
        return pBuff;
    }

    void PushToRecycle(CBuff* pBuff)
    {
        if (pBuff && m_vecRecyclePool.size() < MAX_RECYCLE_COUNT) {
            m_vecRecyclePool.push_back(pBuff);
        } else {
            safeDelete(pBuff);           // 对象池已满，直接删除
        }
    }
};
```

### AutoPtr 智能指针

使用 AutoPtr 管理接口对象生命周期：

```cpp
// ✅ 正确示例
void ProcessEntity()
{
    // AutoPtr 自动调用 Release()
    AutoPtr<IEntity> pEntity(EntityServer->CreateEntity());

    if (pEntity.get()) {
        pEntity->SetPosition(pos);
        pEntity->Update();
    }

    // 作用域结束，自动调用 pEntity->Release()
}

// 转移所有权
AutoPtr<IEntity> CreateAndInitEntity()
{
    AutoPtr<IEntity> pEntity(EntityServer->CreateEntity());
    pEntity->Initialize();
    return pEntity;                      // 移动语义，转移所有权
}

// ❌ 错误示例 - 容易忘记释放
void ProcessEntity()
{
    IEntity* pEntity = EntityServer->CreateEntity();
    if (pEntity) {
        pEntity->SetPosition(pos);
        pEntity->Update();
        // 忘记调用 pEntity->Release() - 内存泄漏！
    }
}
```

### 移动语义 (C++11)

对于大型数据结构，使用移动构造/赋值：

```cpp
// ✅ 正确示例 - 数据包移动语义
struct PeronDataPkg
{
    PBUF pTransContext;
    int nTransContextLen;
    // ... 更多字段

    // 移动构造
    PeronDataPkg(PeronDataPkg&& rhs)
        : pTransContext(rhs.pTransContext)
        , nTransContextLen(rhs.nTransContextLen)
    {
        // 转移所有权，源对象置空
        rhs.pTransContext = nullptr;
        rhs.nTransContextLen = 0;
    }

    // 移动赋值
    PeronDataPkg& operator=(PeronDataPkg&& rhs)
    {
        if (this == &rhs) return *this;

        // 清理现有资源
        safeDeleteArray(pTransContext);

        // 转移所有权
        pTransContext = rhs.pTransContext;
        nTransContextLen = rhs.nTransContextLen;

        rhs.pTransContext = nullptr;
        rhs.nTransContextLen = 0;

        return *this;
    }

    // 禁止拷贝
    PeronDataPkg(const PeronDataPkg&) = delete;
    PeronDataPkg& operator=(const PeronDataPkg&) = delete;

    ~PeronDataPkg()
    {
        safeDeleteArray(pTransContext);
    }
};
```

### 内存初始化

**必须初始化所有变量**，特别是结构体：

```cpp
// ✅ 正确示例
void CBuffPart::Create(ICreature* pMaster, PCBUF pszData, int nLen, int nLoginMode)
{
    // 方法1: memset 初始化结构体
    SBuffSchemeInfo scheme;
    memset(&scheme, 0, sizeof(scheme));

    // 方法2: 数组初始化
    tchar szBuffer[256] = {0};

    // 方法3: 成员初始化列表（构造函数）
    m_pMaster = nullptr;
    m_nBuffCount = 0;
    m_dwBuffIndex = 0;
}

// ❌ 错误示例
void CBuffPart::Create(ICreature* pMaster, PCBUF pszData, int nLen, int nLoginMode)
{
    SBuffSchemeInfo scheme;              // 未初始化，包含随机值
    tchar szBuffer[256];                 // 未初始化
}
```

---

## 字符串处理规范

### 字符类型选择

项目支持 Unicode 和 MBCS，使用 `tchar` 实现跨平台：

```cpp
// 类型定义 (Base/Base/Include/Common.h)
#ifdef UNICODE
    #define tchar rkt::wchar            // wchar_t
    #define tstring rkt::mwstring       // std::wstring
#else
    #define tchar rkt::mchar            // char
    #define tstring rkt::mstring        // std::string
#endif

// ✅ 正确示例 - 使用 tchar 保证兼容性
struct SBuffSchemeInfo
{
    tchar szName[96];                   // 跨平台字符串
    tchar szDesc[256];
};

void PrintMessage(const tchar* pszMsg)
{
    TraceLn(0, pszMsg);
}

// 字符串字面量宏
#define _NGT(x) _T(x)                   // Non-translatable text
TraceLn(0, _NGT("玩家 %s 获得 BUFF"), szPlayerName);

// ❌ 错误示例 - 硬编码 char 或 wchar_t
struct SBuffSchemeInfo
{
    char szName[96];                    // 不跨平台
    wchar_t szDesc[256];                // 不跨平台
};
```

### 字符串缓冲区安全

**必须检查缓冲区大小**，防止溢出：

```cpp
// ✅ 正确示例
bool CBuffPart::ParseBuffName(ICSVReader* pCSVReader, int nRow, int nCol)
{
    tchar szBuffer[256] = {0};
    int nLen = _countof(szBuffer);
    pCSVReader->GetString(nRow, nCol, szBuffer, nLen);

    if (nLen <= 0) {
        szBuffer[0] = '\0';
        return false;
    }

    // 安全拷贝，预留 \0 空间
    _tcsncpy_s(m_szBuffName, _countof(m_szBuffName),
               szBuffer, _TRUNCATE);

    return true;
}

// ❌ 错误示例 - 不安全的字符串操作
bool CBuffPart::ParseBuffName(ICSVReader* pCSVReader, int nRow, int nCol)
{
    tchar szBuffer[256];                // 未初始化
    pCSVReader->GetString(nRow, nCol, szBuffer, 1000);  // bufLen > 实际大小

    strcpy(m_szBuffName, szBuffer);     // 不检查长度，可能溢出
}
```

### tchar 缓冲区长度：sizeof 与 _countof（强制规则）

**本项目使用 Unicode 字符集（`tchar` = `wchar_t` = 2字节）。凡是接受 tchar 字符数（元素个数）的函数参数，必须使用 `_countof`，严禁使用 `sizeof`。**

`sizeof(tchar[N])` = N × 2（字节数），`_countof(tchar[N])` = N（元素个数）。在 Unicode 下两者相差一倍，传错会导致写入量翻倍，造成缓冲区溢出。

```cpp
tchar szBuffer[64] = {0};

// ✅ 正确：传元素个数
_tcsncpy(szDest, szSrc, _countof(szDest));
_tcscpy_s(szDest, _countof(szDest), szSrc);
StrsCat(szBuffer, _countof(szBuffer), _NGT("%1%2"), szA, szB);
tsnprintf(szBuffer, _countof(szBuffer), _NGT("name=%s"), szName);
pCSVReader->GetString(nRow, nCol, szBuffer, _countof(szBuffer));
pPart->GetBroadcastContent(nTypeID, szBuffer, _countof(szBuffer));

// ❌ 错误：sizeof 在 Unicode 下是字节数，传给接受字符数的函数会溢出
_tcsncpy(szDest, szSrc, sizeof(szDest));         // 写入量翻倍！
StrsCat(szBuffer, sizeof(szBuffer), ...);         // 写入量翻倍！
pPart->GetBroadcastContent(nTypeID, szBuffer, sizeof(szBuffer)); // 写入量翻倍！
```

**判断原则：**
- 函数参数名含 `Len`/`Count`/`Size` 且操作 tchar → 用 `_countof`
- `_tcsncpy`、`_tcscpy_s`、`tsnprintf`、`StrsCat`、`GetString` 等 tchar 系列函数 → 用 `_countof`
- `memcpy`、`memset` 等操作原始字节的函数 → 用 `sizeof`
- **不确定时，一律用 `_countof`，因为 ANSI 下 `_countof` == `sizeof`，不会出错；但 Unicode 下 `sizeof` 一定会出错**

### UTF-8 和多字节字符

**中文字符占用多个字节**，缓冲区大小要考虑多字节：

```cpp
// ✅ 正确示例 - 为 UTF-8 中文预留空间
#pragma pack(push, 1)
struct SBuffSchemeInfo
{
    DWORD dwBuffID;
    tchar szName[96];                   // 原64字节 → 96字节
    // 中文 UTF-8: 1个字符 = 3字节
    // 64 / 3 ≈ 21个中文字符
    // 96 / 3 = 32个中文字符

    tchar szDesc[384];                  // 原256字节 → 384字节
};
#pragma pack(pop)

// 代码页选择
#ifdef RKT_UTF8
    #define RKT_CODEPAGE CP_UTF8
#elif defined(USE_CP_936)
    #define RKT_CODEPAGE CP_ACP         // Windows ANSI (Chinese GB2312)
#else
    #define RKT_CODEPAGE GetACP()       // 系统默认
#endif
```

### 字符串工具函数

```cpp
// ✅ 项目提供的安全字符串函数
#define isValidString(s)  ((s) && (*(s) != 0))

// 使用示例
bool ProcessPlayerName(const tchar* pszName)
{
    if (!isValidString(pszName)) {
        ErrorLn(0, _NGT("玩家名称无效"));
        return false;
    }

    // 字符串长度
    size_t nLen = _tcslen(pszName);
    if (nLen > MAX_NAME_LENGTH) {
        return false;
    }

    return true;
}
```

---

## 错误处理规范

### 返回值模式

#### Level 1: 布尔返回值

用于简单的成功/失败判断：

```cpp
// ✅ 正确示例
virtual bool Add(DWORD dwBuffID, DWORD dwLevel, LONGLONG uidAdd, DWORD dwTime = 0);
virtual bool Create(ICreature* pMaster, PCBUF pszData, int nLen, int nLoginMode);
virtual bool ExportDBContext(PBUF pszContext, int &nLen);

// 调用方式
if (!buffPart->Add(buffID, level, addUID, time)) {
    ErrorLn(0, _NGT("添加BUFF失败"));
    return false;
}
```

#### Level 2: 错误码返回

用于需要区分多种错误情况：

```cpp
// ✅ 正确示例
enum class BuffAddResult : int
{
    Success = 0,
    InvalidID = 1,
    MaxCountReached = 2,
    ConflictBuff = 3,
    LevelTooLow = 4,
};

BuffAddResult AddBuff(DWORD dwBuffID, DWORD dwLevel)
{
    if (!IsValidBuffID(dwBuffID)) {
        return BuffAddResult::InvalidID;
    }

    if (m_listBuff.size() >= MAX_BUFF_COUNT) {
        return BuffAddResult::MaxCountReached;
    }

    // ... 更多检查

    return BuffAddResult::Success;
}

// 调用方式
BuffAddResult result = buffPart->AddBuff(buffID, level);
if (result != BuffAddResult::Success) {
    switch (result) {
        case BuffAddResult::InvalidID:
            NotifyPlayer("无效的BUFF ID");
            break;
        case BuffAddResult::MaxCountReached:
            NotifyPlayer("BUFF数量已达上限");
            break;
        // ... 其他错误
    }
}
```

#### Level 3: 查询方法返回特殊值

```cpp
// ✅ 正确示例
// 返回 -1 表示错误，0 表示永久，正数表示剩余时间
virtual int GetBuffLeftTime(DWORD dwBuffID, int nLevel, LONGLONG uidAdd);

int nLeftTime = buffPart->GetBuffLeftTime(buffID, level, addUID);
if (nLeftTime < 0) {
    // BUFF不存在或错误
} else if (nLeftTime == 0) {
    // 永久BUFF
} else {
    // nLeftTime 秒后过期
}
```

### 日志和跟踪

**使用项目定义的日志宏**：

```cpp
// 日志级别定义
TraceLn(moduleID, message, ...);         // 一般日志
WarningLn(moduleID, message, ...);       // 警告
ErrorLn(moduleID, message, ...);         // 错误

// ✅ 正确示例
void CBuffPart::Create(ICreature* pMaster, PCBUF pszData, int nLen, int nLoginMode)
{
    if (pMaster == nullptr || !pMaster->GetEntityClass()->IsPerson()) {
        ErrorLn(0, _NGT("【CBuffPart::Create】实体对象不存在或不是人"));
        return false;
    }

    if (pszData == nullptr) {
        ErrorLn(0, _NGT("【CBuffPart::Create】传入指针为空"));
        return false;
    }

    TraceLn(0, _NGT("【CBuffPart::Create】创建成功，玩家ID=%lld"),
            pMaster->GetUID());
}
```

### 断言

在调试版本中使用断言检查不应发生的情况：

```cpp
#include <assert.h>

void CBuffPart::Update()
{
    // 断言：主人指针必须有效
    assert(m_pMaster != nullptr);

    // 断言：BUFF数量不应超过最大值
    assert(m_listBuff.size() <= MAX_BUFF_COUNT);

    // ... 更新逻辑
}
```

---

## 二进制序列化规范

### #pragma pack 对齐

**网络消息结构必须使用 1 字节对齐**：

```cpp
// ✅ 正确示例 - 网络消息结构
#pragma pack(push, 1)  // 保存当前对齐，设置为1字节对齐

struct stBuffDBContext
{
    WORD    wBuffID;               // 2 bytes
    BYTE    byLevel;               // 1 byte
    WORD    wLeftTime;             // 2 bytes
    // 总计: 5 bytes (无填充)
};

struct stBuffMapContext
{
    WORD    wBuffID;               // 2 bytes
    BYTE    byLevel;               // 1 byte
    int     nLeftTime;             // 4 bytes
    BYTE    nPropClass;            // 1 byte
    // 总计: 8 bytes (无填充)
};

#pragma pack(pop)      // 恢复之前的对齐设置

// 使用
bool CBuffPart::ExportDBContext(PBUF pszContext, int &nLen)
{
    if (pszContext == nullptr) {
        ErrorLn(0, _NGT("CBuffPart::ExportDBContext 传入的指针为空"));
        return false;
    }

    // 计算需要的空间
    int nNeedSize = sizeof(DWORD) + m_listBuff.size() * sizeof(stBuffDBContext);
    if (nLen < nNeedSize) {
        ErrorLn(0, _NGT("缓冲区太小"));
        return false;
    }

    // 写入数据
    PBUF pBuffer = pszContext;

    // 写入系统时间
    *(DWORD*)pBuffer = GetCurrentTime();
    pBuffer += sizeof(DWORD);

    // 写入BUFF数据
    for (auto pBuff : m_listBuff) {
        stBuffDBContext* pData = (stBuffDBContext*)pBuffer;
        pData->wBuffID = (WORD)pBuff->GetBuffID();
        pData->byLevel = (BYTE)pBuff->GetLevel();
        pData->wLeftTime = (WORD)pBuff->GetLeftTime();
        pBuffer += sizeof(stBuffDBContext);
    }

    nLen = nNeedSize;
    return true;
}
```

### 常见错误

```cpp
// ❌ 错误示例1: 忘记 pack(pop)
#pragma pack(push, 1)
struct stNetworkMessage { /*...*/ };
// 忘记 pack(pop) - 影响后续结构体对齐！

// ❌ 错误示例2: 使用默认对齐
struct stNetworkMessage      // 没有 #pragma pack(push, 1)
{
    WORD wID;                // 2 bytes
    BYTE byLevel;            // 1 byte
    // 编译器填充 1 byte
    int nValue;              // 4 bytes
    // 总计: 8 bytes (包含填充) - 与客户端不一致！
};

// ❌ 错误示例3: 在 pack 前包含会修改对齐的头文件
#include "SomeHeader.h"      // 可能改变 pack 状态
#pragma pack(push, 1)
struct stNetworkMessage { /*...*/ };
#pragma pack(pop)            // 恢复的是错误的对齐！
```

### 数据结构定义位置

```cpp
// CommonMsg/BuffDef.h - BUFF系统数据定义
#ifndef __BUFFDEF_H__
#define __BUFFDEF_H__

#include "Common.h"
#include "DGlobalMacro.h"

#pragma pack(push, 1)

// tolua_begin - Lua 绑定标记
// tolua_end

/*------------BUFF系统配置表键值定义----------------------*/
#define BUFF_MAX_COUNT 32

/*------------BUFF系统数据库结构----------------------*/
struct stBuffDBContext
{
    WORD    wBuffID;
    BYTE    byLevel;
    WORD    wLeftTime;
};

#pragma pack(pop)

#endif // __BUFFDEF_H__
```

---

## 文件组织规范

### 预编译头文件

**所有 .cpp 文件必须首先包含 stdafx.h**：

```cpp
// ✅ 正确示例 - BuffPart.cpp
#include "stdafx.h"              // 第一行！
#include "BuffPart.h"
#include "BuffScheme.h"
#include "BuffServer.h"

// 实现代码...
```

### stdafx.h 内容规范

```cpp
/************************************************************************************************
** 文件名:  Server/BuffServer/Src/stdafx.h
** 版  权:  (C) 深圳冰川网络技术有限公司
** 创建人:  XXX
** 日  期:  2024-01-01
** 描  述:  Buff系统预编译头文件
***********************************************************************************************/
#pragma once

// ===== Windows 版本定义 =====
#ifndef WINVER
#define WINVER 0x0501                    // Windows XP或更高版本
#endif

#ifndef _WIN32_WINNT
#define _WIN32_WINNT 0x0501
#endif

#define WIN32_LEAN_AND_MEAN              // 排除极少使用的Windows头内容

// ===== Windows 头文件 =====
#include <windows.h>

// ===== 标准库 =====
#include <map>
#include <vector>
#include <list>
#include <unordered_map>
using namespace std;

// ===== 项目公共库 =====
#include "Base.h"
#include "Api.h"
#pragma comment(lib, MAKE_DLL_LIB_NAME(Base))
using namespace rkt;

// ===== 公共头文件 =====
#include "DGlobalGame.h"
#include "DGlobalEvent.h"
#include "DGlobalMessage.h"
#include "IZoneManager.h"
#include "IZoneServiceProvider.h"
#include "IGameDatabaseDef.h"
#include "IDBEngine.h"
#include "IEntityServer.h"
#include "IBuffServer.h"               // 本模块接口
#include "TraceModuleId.h"
#include "AutoPtr.h"

// ===== 安全释放宏 =====
#ifndef SAFE_RELEASE
#define SAFE_RELEASE(p)        { if((p) != NULL) { (p)->Release(); (p)=NULL; } }
#endif

#ifndef SAFE_DELETE
#define SAFE_DELETE(p)         { if((p) != NULL) { delete (p);     (p)=NULL; } }
#endif

#ifndef SAFE_DELETEARRAY
#define SAFE_DELETEARRAY(p)    { if((p) != NULL) { delete [](p);   (p)=NULL; } }
#endif

#ifndef SAFE_RESTORE
#define SAFE_RESTORE(p)        { if((p) != NULL) { (p)->Restore(); (p)=NULL; } }
#endif
```

### 头文件保护

**使用 #ifndef/#define 保护**，不使用 #pragma once（兼容性考虑）：

```cpp
// ✅ 正确示例 - IBuffServer.h
#ifndef _IBUFFSERVER_H_
#define _IBUFFSERVER_H_

// 头文件内容
struct IBuffServer
{
    // ...
};

#endif // _IBUFFSERVER_H_

// ❌ 错误示例 - 仅使用 #pragma once
#pragma once                     // 不推荐，兼容性问题
struct IBuffServer { /*...*/ };
```

### 目录结构

每个服务器模块遵循标准三文件夹结构：

```
Server/BuffServer/
├── Build/                       # 构建文件
│   ├── BuffServer.vcxproj
│   └── BuffServer.vcxproj.filters
├── Include/                     # 公共接口
│   └── IBuffServer.h
└── Src/                         # 实现代码
    ├── stdafx.h                 # 预编译头
    ├── stdafx.cpp
    ├── BuffServer.h             # 服务器实现
    ├── BuffServer.cpp
    ├── BuffPart.h               # 部件实现
    ├── BuffPart.cpp
    ├── BuffScheme.h             # 配置管理
    └── BuffScheme.cpp
```

---

## 注释规范

### 文件头注释

```cpp
/************************************************************************************************
** 文件名:  Server/BuffServer/Src/BuffPart.cpp
** 版  权:  (C) 深圳冰川网络技术有限公司
** 创建人:  张三
** 日  期:  2024-01-01 10:30
** 描  述:  BUFF部件实现，管理玩家身上的BUFF效果
** 修改记录:
**   2024-01-15  李四  修复BUFF叠加计算错误
**   2024-02-01  王五  优化BUFF刷新性能
***********************************************************************************************/
```

### 类/结构体注释

```cpp
/**
 * @brief BUFF部件类
 * @details 继承自IBuffPart，管理玩家身上的所有BUFF效果
 *          包括BUFF的添加、移除、更新、序列化等功能
 */
class CBuffPart : public IBuffPart
{
    // ...
};

/**
 * @brief BUFF配置信息
 * @details 从CSV配置文件加载的BUFF静态数据
 */
struct SBuffSchemeInfo
{
    DWORD dwBuffID;              ///< BUFF唯一ID
    tchar szName[96];            ///< BUFF名称
    DWORD dwReplaceRule;         ///< 替换规则：0=不可叠加，1=可叠加，2=覆盖
    // ...
};
```

### 函数注释

```cpp
/**
 * @brief 添加BUFF到玩家
 * @param dwBuffID BUFF配置ID
 * @param dwLevel BUFF等级 (1-10)
 * @param uidAdd 添加者的UID，用于识别BUFF来源
 * @param dwTime BUFF持续时间(毫秒)，0表示永久
 * @return true 添加成功
 * @return false 添加失败（达到上限、ID无效等）
 */
virtual bool Add(DWORD dwBuffID, DWORD dwLevel, LONGLONG uidAdd, DWORD dwTime = 0);

/**
 * @brief 导出数据库存盘数据
 * @param[out] pszContext 输出缓冲区
 * @param[in,out] nLen 输入=缓冲区大小，输出=实际数据大小
 * @return true 导出成功
 * @return false 缓冲区太小或其他错误
 */
virtual bool ExportDBContext(PBUF pszContext, int &nLen);
```

### 行内注释

```cpp
void CBuffPart::Update()
{
    // 遍历所有BUFF，更新剩余时间
    for (auto it = m_listBuff.begin(); it != m_listBuff.end(); )
    {
        CBuff* pBuff = *it;

        // 更新BUFF剩余时间
        pBuff->DecreaseTime(FRAME_INTERVAL);

        // BUFF已过期，移除
        if (pBuff->IsExpired()) {
            it = m_listBuff.erase(it);
            SafeRelease(pBuff);
            continue;
        }

        ++it;
    }
}
```

### 特殊标记注释

```cpp
// TODO: 需要优化BUFF查找算法，当前O(n)复杂度
// FIXME: BUFF叠加计算存在边界情况bug
// NOTE: 该函数会触发客户端UI更新
// HACK: 临时解决方案，等待策划确认最终规则
// XXX: 此处代码逻辑不明确，需要重构
```

---

## 常见模式

### 单例模式

```cpp
// ✅ 配置管理单例
#include "Singleton.h"

class CBuffScheme : public ISchemeUpdateSink, public Singleton<CBuffScheme>
{
public:
    CBuffScheme(void);
    virtual ~CBuffScheme(void);

    bool LoadScheme();
    void Close(void);

private:
    TMAP_BUFFSCHEMEINFO m_mapBuffScheme;
};

// 使用方式
CBuffScheme::getInstance().LoadScheme();         // 引用
CBuffScheme::getInstancePtr()->Close();          // 指针
```

### 工厂模式

```cpp
// ✅ 服务器工厂
#if defined(_LIB) || defined(BUFFSERVER_STATIC_LIB)
    // 静态链接
    #pragma comment(lib, MAKE_LIB_NAME(BuffServer))
    extern "C" IBuffServer* CreateBuffServer(void);
    #define CreateBuffServerProc CreateBuffServer
#else
    // 动态链接
    typedef IBuffServer* (RKT_CDECL *procCreateBuffServer)(void);
    #define CreateBuffServerProc DllApi<procCreateBuffServer>::load(\
        MAKE_DLL_NAME(BuffServer), "CreateBuffServer")
#endif

// 使用方式
IBuffServer* pBuffServer = CreateBuffServerProc();
if (pBuffServer == nullptr) {
    ErrorLn(0, _NGT("创建BuffServer失败"));
    return false;
}
```

### 迭代器安全删除

```cpp
// ✅ 正确示例 - 安全删除列表元素
void CBuffPart::RemoveExpiredBuffs()
{
    for (auto it = m_listBuff.begin(); it != m_listBuff.end(); )
    {
        CBuff* pBuff = *it;

        if (pBuff->IsExpired()) {
            it = m_listBuff.erase(it);  // erase返回下一个迭代器
            SafeRelease(pBuff);
        } else {
            ++it;                        // 手动前进
        }
    }
}

// ❌ 错误示例 - 迭代器失效
void CBuffPart::RemoveExpiredBuffs()
{
    for (auto it = m_listBuff.begin(); it != m_listBuff.end(); ++it)
    {
        if ((*it)->IsExpired()) {
            m_listBuff.erase(it);        // it失效！
            // ++it 访问失效迭代器 - 崩溃！
        }
    }
}
```

---

## 配置表属性解析规范

### 属性列标准解析模式

配置表（CSV）中属性列的格式为 `属性ID;属性值;属性类型`（分号分隔的三元组）。解析时**必须使用 `parseIntArray` + `ParserSchemePropID`** 标准模式。

**标准模式（参考 PerfectSuitScheme、CustomBroadcastScheme）：**

```cpp
#include "FacadeServer.h"  // CFacadeAPI::ConvertProperty

// 解析属性列
tchar szContent[256];
int nLen = _countof(szContent);
int arrAddValue[3] = {0};  // [0]=属性ID, [1]=属性值, [2]=属性类型

nLen = _countof(szContent);
if (pCSVReader->GetString(row, col++, szContent, nLen))
{
    memset(arrAddValue, 0, sizeof(arrAddValue));
    if (nLen != 0)
    {
        parseIntArray<int>(szContent, arrAddValue, _countof(arrAddValue));
    }

    WORD wPropID = ParserSchemePropID(arrAddValue[0], arrAddValue[2]);
    if (wPropID > 0)
    {
        info.m_Prop.wPropID = wPropID;
        info.m_Prop.nPropValue = arrAddValue[1];
        info.m_Prop.byDescType = arrAddValue[2];
    }
}
```

### 属性ID转换函数

每个 Scheme 类中需要实现 `ParserSchemePropID`，将配置表中的属性ID转换为程序内部使用的属性ID：

```cpp
WORD CSchemeXXX::ParserSchemePropID(int nPropID, int nType)
{
    if (0 >= nPropID) return 0;

    DWORD wID(0);
    switch (nType)
    {
    case 0: // 普通属性 → 调用 ConvertProperty 转换
        wID = CFacadeAPI::ConvertProperty((DWORD)nPropID);
        break;
    case 1: // 全局属性 → 直接使用
        wID = nPropID;
        break;
    default:
        break;
    }
    return (WORD)wID;
}
```

### 禁止的做法

```cpp
// ❌ 禁止：手动查找分隔符解析属性
const tchar* pDelim = _tcschr(szValue, ';');
wPropID = (WORD)_tstoi(szPropID);

// ❌ 禁止：直接使用配置属性ID而不做转换
scheme.wPropID = (WORD)pCSVReader->GetInt(row, col++);

// ✅ 正确：使用 parseIntArray 解析 + ParserSchemePropID 转换
parseIntArray<int>(szContent, arrAddValue, 3);
WORD wPropID = ParserSchemePropID(arrAddValue[0], arrAddValue[2]);
```

---

## 检查清单

开发新模块时，按以下清单检查代码规范：

- [ ] 类名使用 I/C/S 前缀
- [ ] 函数名使用大驼峰
- [ ] 成员变量使用 m_ 前缀 + 类型前缀
- [ ] 使用 SafeDelete/SafeRelease 宏
- [ ] 使用 tchar/tstring 而非 char/wchar_t
- [ ] 网络结构使用 #pragma pack(push, 1) / pack(pop)
- [ ] 所有 .cpp 文件以 #include "stdafx.h" 开头
- [ ] 头文件使用 #ifndef/#define 保护
- [ ] 初始化所有变量（memset、{0}）
- [ ] 字符串操作检查缓冲区大小
- [ ] tchar 缓冲区长度参数使用 `_countof` 而非 `sizeof`（Unicode 下 sizeof 是字节数，会导致溢出）
- [ ] 返回值检查是否为 nullptr
- [ ] 日志使用 TraceLn/ErrorLn
- [ ] 文件头包含版权和描述注释

---

**参考代码**: BuffServer、SkillServer、ManualServer、CustomBroadcastServer
