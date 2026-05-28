---
name: db-field-compat-shim
description: 服务端 DBREQ 结构体已新增某模块字段（byXxxData[MAX_*_DATALEN]）但 DB 存储过程（dbs）滞后导致登录失败/存档错位时使用。通过 wire 层字节剪裁 shim，在不改动 DB 协议结构体、不改动功能 Part 的前提下让服务端与旧 dbs 兼容，DB 就绪后改宏开关重编即可回滚。
version: 1.1.0
author: Claude Code
tags:
  - database
  - compat
  - login
  - shim
---

# DB 字段兼容 Shim（结构体新增字段先行、dbs 滞后）

## 适用场景（触发条件）

同时满足以下几点：

1. 服务端 `Common/IGameDatabaseDef.h` 里的 `DBREQ_RESULT_SELECTACTOR` / `DBREQ_PARAM_SAVEACTOR` **直接或间接**新增了一段定长字节字段（常见形如 `BYTE byXxxData[MAX_XXX_DATALEN]`）。
2. DB 存储过程（`DBProcedure.dbs`）还没加上对应列的读写，DB 返回/接收的包体长度仍是旧版。
3. 玩家登录失败，常见症状：
   - `DBRetSinkSelectActor.cpp:OnReturn` 里 `nOutLen < sizeof(DBREQ_RESULT_SELECTACTOR)` 踩 `CancelSolidLock` + `Kickout`。
   - `ConnectStateLogin.cpp` 里 `nNeedDataSize = sizeof(DBREQ_RESULT_SELECTACTOR) + pMsg->nGoodsQty * sizeof(DBREQ_TABLE_GOODS)` 尺寸断言失败。
   - 日志出现 "读取角色数据返回数据大小不合法" / "0xAFFDCCB4"。
4. 想让服务端独立先联调（UI/协议/流程），DB 团队后续补 dbs。

## 不适用

- 结构体变更同时伴随语义变化（字段含义改、长度变）——不能用此技能，必须走正式升级流程。
- 新字段位于结构体末尾且后续没有变长尾部、且 DB 返回可以整体少读——有些旧路径通过 `if(nOutLen < sizeof(...))` 直接拒绝，仍需此技能。
- 跨服传输路径（`STransMapPersonContext`）不经 DB，不需要 shim。

## 两种布局模式

**模式 A（顶层字段）**：新字段 `byXxxData` 直接定义在 `DBREQ_RESULT_SELECTACTOR` / `DBREQ_PARAM_SAVEACTOR` 末尾，邻近字段是 `nGoodsQty`。这是技能原始设计的常见情形。

**模式 B（嵌套字段）**：新字段定义在子结构体中（如 `DBREQ_EQUIPHOLE_INFO`），而子结构体作为成员（如 `equipHole`/`sEquipHole`）嵌入顶层结构体中间。此时：
- 缺失的 50 字节位于**包体中部**而非尾部，shim 必须做 mid-buffer 插入/剔除
- 需要同时获取子结构体成员偏移和内嵌字段偏移
- 旧布局下 `nGoodsQty` 位置 = 正常新布局下 `nGoodsQty` 位置 - `MAX_XXX_DATALEN`

两种模式的核心 offset 计算差异：

| 模式 | 新字段偏移 | 旧布局 nGoodsQty 偏移 |
|------|-----------|----------------------|
| A | `offsetof(TOP, byXxxData)` | `offsetof(TOP, nGoodsQty) - kLen` |
| B | `offsetof(TOP, subMember) + offsetof(SUB, byXxxData)` | `offsetof(TOP, nGoodsQty) - kLen`（同 A） |

## 核心思路

**wire-level 字节剪裁双向 shim**：

- **读路径**：DB 返回旧布局 → shim 在内存里把缺失的 `MAX_XXX_DATALEN` 字节补成 0，得到新布局 → 下游按新结构体正常解析。
- **写路径**：服务端用新布局填完 `DBREQ_PARAM_SAVEACTOR` → shim 在发送给 DB 前把 `byXxxData` 那段剔除 → DB 按旧布局写入。

宏开关 `XXX_DB_COMPAT_MODE` 默认 1，DB 就绪后改 0 重编即可。**不修改**：
- `IGameDatabaseDef.h` 里的结构体定义（保持最终形态）
- 功能 Part 的 Create/Parse/Export（保持最终逻辑）
- DB 协议 ID

## 执行步骤

### 1. 定位关键偏移 + 验证字段名

```bash
# 找到新字段位置
grep -n "byXxxData\[MAX_XXX_DATALEN\]" Common/IGameDatabaseDef.h
grep -n "MAX_XXX_DATALEN" CommonMsg/DGlobalMacro.h

# ⚠️ 验证字段名：新字段所在的子结构体在顶层结构体中的成员名
# 例如：byHoleHorcruxEquipEx 不在顶层结构体，而在 DBREQ_EQUIPHOLE_INFO 中
# DBREQ_RESULT_SELECTACTOR 用 "equipHole"（不是 "sEquipHole"）
# DBREQ_RESULT_ORDERINFO_SELECTACTOR 用 "sEquipHole"（不要混淆）
grep -n "DBREQ_EQUIPHOLE_INFO" Common/IGameDatabaseDef.h

# 确认新字段后面的"邻居字段"是什么
# - 模式 A（顶层）：byXxxData 后紧跟 short nGoodsQty
# - 模式 B（嵌套）：子结构体成员的后一个字段确定旧布局 nGoodsQty 位置
grep -n "nGoodsQty" Common/IGameDatabaseDef.h
```

### 2. 新建兼容头与实现

在 `CommonMsg/` 下新建 `XxxDBCompat.h`（**仅声明函数，不依赖 `IGameDatabaseDef.h`**，避免通过 PCH 引入前向声明冲突）：

```cpp
// XxxDBCompat.h
#ifndef _XXX_DB_COMPAT_H_
#define _XXX_DB_COMPAT_H_

#include "Common.h"
#include <vector>

// 兼容开关：DB 就绪后改 0 并重编
#define XXX_DB_COMPAT_MODE 1

// 检测旧布局包体（无 byXxxData 字段）
bool XxxDBCompat_IsOldLayout_SelectActor(PCBUF pIn, int nInLen);

// 读路径：旧布局 → 新布局（补 MAX_XXX_DATALEN 字节 0）
bool XxxDBCompat_ExpandRead_SelectActor(PCBUF pIn, int nInLen, std::vector<BYTE>& outBuf);

// 写路径：新布局 → 旧布局（剔除 MAX_XXX_DATALEN 字节）
bool XxxDBCompat_ShrinkWrite_SaveActor(PCBUF pIn, int nInLen, std::vector<BYTE>& outBuf);

#endif
```

在 `Server/EnterManager/Src/` 下新建 `XxxDBCompat.cpp`（注意：此文件必须也包含 PCH，因为 EnterManager 项目所有 .cpp 使用预编译头）：

```cpp
#include "stdafx.h"
#include "XxxDBCompat.h"
#include "IGameDatabaseDef.h"
#include <cstring>

#if XXX_DB_COMPAT_MODE

using namespace rkt;

// ─── 偏移计算：使用 static 函数而非 static const 变量 ───
// 原因：stdafx.h 通过 DEntityBuild.h 引入了 DBREQ_RESULT_SELECTACTOR 的
// 前向声明，如果新字段不在顶层结构体而在子结构体中，compile-time offsetof
// 可能在 v140 工具集下因前向声明遮蔽而失败。用运行时函数避免此问题。

// byXxxData 在 DB 包体中的偏移（= 子结构体成员偏移 + 子结构体内字段偏移）
static size_t GetOffXxxInSelectActor()
{
    // 模式 A（顶层字段）：byXxxData 直接在 DBREQ_RESULT_SELECTACTOR 中
    // return (size_t)&((DBREQ_RESULT_SELECTACTOR*)0)->byXxxData;

    // 模式 B（嵌套字段）：byXxxData 在子结构体中（如 DBREQ_EQUIPHOLE_INFO）
    // ⚠️ 务必确认字段名：DBREQ_RESULT_SELECTACTOR 里是 "equipHole"
    //    DBREQ_RESULT_ORDERINFO_SELECTACTOR 里是 "sEquipHole"
    return (size_t)&((DBREQ_RESULT_SELECTACTOR*)0)->subMember
        + (size_t)&((SUB_STRUCT*)0)->byXxxData;
}

// 旧布局下 nGoodsQty 位置（= 新布局 nGoodsQty 位置 - MAX_XXX_DATALEN）
static size_t GetOffOldGoodsQtyInSelectActor()
{
    return (size_t)&((DBREQ_RESULT_SELECTACTOR*)0)->nGoodsQty
        - MAX_XXX_DATALEN;
}

// byXxxData 在 DBREQ_PARAM_SAVEACTOR 中的偏移
static size_t GetOffXxxInSaveActor()
{
    // 模式 A：return (size_t)&((DBREQ_PARAM_SAVEACTOR*)0)->byXxxData;
    
    // 模式 B（嵌套）：
    return (size_t)&((DBREQ_PARAM_SAVEACTOR*)0)->subMember
        + (size_t)&((SUB_STRUCT*)0)->byXxxData;
}

bool XxxDBCompat_IsOldLayout_SelectActor(PCBUF pIn, int nInLen)
{
    if (pIn == NULL || nInLen <= 0) return false;

    size_t offQty = GetOffOldGoodsQtyInSelectActor();
    if (nInLen < (int)(offQty + sizeof(short))) return false;

    short nOldGoodsQty = *reinterpret_cast<const short*>(pIn + offQty);
    if (nOldGoodsQty < 0) return false;

    int nOldExpect = (int)(sizeof(DBREQ_RESULT_SELECTACTOR) - MAX_XXX_DATALEN)
        + (int)(nOldGoodsQty * sizeof(DBREQ_TABLE_GOODS));
    return nInLen == nOldExpect;
}

bool XxxDBCompat_ExpandRead_SelectActor(PCBUF pIn, int nInLen, std::vector<BYTE>& outBuf)
{
    if (!XxxDBCompat_IsOldLayout_SelectActor(pIn, nInLen))
        return false;

    // 在 byXxxData 位置插入 MAX_XXX_DATALEN 字节的 0
    size_t nFront = GetOffXxxInSelectActor();
    size_t kLen   = MAX_XXX_DATALEN;
    size_t nRear  = (size_t)nInLen - nFront;

    outBuf.assign(nFront + kLen + nRear, 0);
    memcpy(outBuf.data(),                 pIn,          nFront);
    memcpy(outBuf.data() + nFront + kLen, pIn + nFront, nRear);
    return true;
}

bool XxxDBCompat_ShrinkWrite_SaveActor(PCBUF pIn, int nInLen, std::vector<BYTE>& outBuf)
{
    if (pIn == NULL || nInLen <= 0) return false;
    if (nInLen < (int)sizeof(DBREQ_PARAM_SAVEACTOR)) return false;

    // 在 byXxxData 位置剔除 MAX_XXX_DATALEN 字节
    size_t nOff  = GetOffXxxInSaveActor();
    size_t kLen  = MAX_XXX_DATALEN;
    int nTail    = nInLen - (int)nOff - (int)kLen;
    if (nTail < 0) return false;

    outBuf.assign(nOff + nTail, 0);
    memcpy(outBuf.data(),        pIn,                nOff);
    memcpy(outBuf.data() + nOff, pIn + nOff + kLen,  nTail);
    return true;
}

#endif // XXX_DB_COMPAT_MODE
```

**注意事项**：
- 头文件不要包含 `IGameDatabaseDef.h`，只放函数声明即可。这样任何包含该头文件的编译单元都不会触发前向声明冲突。
- `.cpp` 使用 `stdafx.h`（PCH），因为 EnterManager 项目配置了预编译头。PCH 已包含 `IGameDatabaseDef.h`（在 `stdafx.h` 的 `DEntityBuild.h` 之后），所以 `.cpp` 可以额外显式 `#include "IGameDatabaseDef.h"` 以确认完整定义可见。
- `using namespace rkt;` 必须写在 `.cpp` 中（PCH 的 `stdafx.h` 已有此声明，但如果从 PCH 缓存取不到，显式声明确保可访问 `DBREQ_*` 类型）。
- 所有新建 `.h/.cpp` 必须 UTF-8 BOM + CRLF 编码，否则 VS2022 v140 工具集报 `C4819` 警告并当成 `C2220` 错误。
- `sizeof(DBREQ_RESULT_SELECTACTOR)` 在两种布局模式下都返回完整尺寸（含 `byXxxData`）。旧布局的预期长度需要减去 `MAX_XXX_DATALEN`。
- 把新文件加入编译：编辑 EnterManager 的 `vcxproj` + `vcxproj.filters`，`<CharacterSet>Unicode</CharacterSet>` 必须保持。

### 3. 插桩读路径

文件：`Server/EnterManager/Src/DBRetSinkSelectActor.cpp`
文件：`Server/EnterManager/Src/DBRetSinkSelectActorForTrek.cpp`（跨区登录，同步处理）

在 `if(nOutLen < sizeof(DBREQ_RESULT_SELECTACTOR) || pOutData == NULL)` **之前**插入：

```cpp
#if XXX_DB_COMPAT_MODE
    std::vector<BYTE> vCompatBuf;
    if (XxxDBCompat_ExpandRead(pOutData, nOutLen, vCompatBuf))
    {
        pOutData = (PCBUF)vCompatBuf.data();
        nOutLen  = (int)vCompatBuf.size();
    }
#endif
    // 原有尺寸校验逻辑不变
    if (nOutLen < sizeof(DBREQ_RESULT_SELECTACTOR) || pOutData == NULL) { ... }
```

**关键点**：`vCompatBuf` 必须声明在调用 `OnMessage` 的**同一作用域**，保证下游消费完成前不被析构。

### 4. 插桩写路径

文件：`Server/EnterManager/Src/SaveActorToVan.cpp`（或实际调用 `pDBEngine->Request(GAMEDB_REQUEST_SAVEACTOR, ...)` 的位置）

在发送前：

```cpp
#if XXX_DB_COMPAT_MODE
    int nRealLen = nSendLen;
    XxxDBCompat_ShrinkWrite((PBUF)pSendBuf, nRealLen);
    nSendLen = nRealLen;
#endif
    pDBEngine->Request(GAMEDB_REQUEST_SAVEACTOR, pSendBuf, nSendLen, ...);
```

**注意**：若发送缓冲是结构体直引用（`&reqsaveactor`），需要先 memcpy 到栈上/成员 buffer 再 shrink，避免破坏结构体实例。

### 5. 同步 tolua 绑定（若需要）

如果 Lua 侧有读写 `STransMapPersonContext::byXxxData` 的路径（本项目通常跨服才涉及），此 shim 不影响。`DBREQ_*` 结构体一般不暴露给 Lua，跳过。

### 6. 功能 Part 保持不动

确保 `Server/XxxServer/Src/XxxPart.cpp`：
- `ParseXxxPartInfo(nullptr, 0, ...)` 分支返回 true（新玩家/空数据）
- `ExportDBContext` 写出全 0 空数据（初始状态 DB 结构体）

这两条本项目 Gubao/WarPattern 等模块默认就满足，无需改动。

### 7. 编译 + 验证

```bash
cd Bat
_buildserver.bat Release
```

验证 checklist：
- [ ] 旧号登录成功（无古宝/新字段数据，走空数据路径）
- [ ] 角色下线/定时保存不 CancelSolidLock
- [ ] `SELECTACTOR` 日志提示 nGoodsQty 数量与数据库实际一致
- [ ] 跨区登录（Trek 路径）同样 OK

## 回滚步骤（DB 就绪后）

1. 打开 `CommonMsg/XxxDBCompat.h`
2. `#define XXX_DB_COMPAT_MODE 1` → `#define XXX_DB_COMPAT_MODE 0`
3. 重编 EnterManager（宏生效）
4. 重启 ZoneServer
5. 可选彻底清理：删 `XxxDBCompat.h/.cpp` + 两个调用点的 `#if` 块 + 重编

## 常见坑

| 现象 | 原因 | 解决 |
|------|------|------|
| `C2039: 'xxx' is not a member of 'rkt::DBREQ_RESULT_SELECTACTOR'`，指向 `DEntityBuild.h(32)` 的前向声明 | **字段名错误**（最常见）或 v140 前向声明遮蔽 | 先 grep 确认实际字段名：`DBREQ_RESULT_SELECTACTOR` 用 `equipHole`，`DBREQ_RESULT_ORDERINFO_SELECTACTOR` 用 `sEquipHole`。如果字段名正确仍报错，改用 `sizeof` 算术间接计算偏移 |
| `ExpandRead` 返回 true 但后续 `dwUserID` 校验失败 | 偏移算错，前半部分错位 | 模式 A：打日志验证 `offsetof(DBREQ_RESULT_SELECTACTOR, byXxxData)`；模式 B：验证子结构体成员名和子结构体内字段偏移 |
| 写路径看似成功但 DB 侧报字段数错 | 搬移长度算错 | 只剔除 `MAX_XXX_DATALEN` 字节，不多不少；变长尾部长度要用 `nInLen - nOff - kLen` |
| `vCompatBuf` 释放后 `OnMessage` 内取数据访问越界 | 作用域错误 | 把 `std::vector<BYTE>` 提前声明在 `OnMessage` 调用前的同一作用域 |
| 跨服后属性丢失 | 误给 `STransMapPersonContext` 加了 shim | 跨服路径不过 DB，不要加 shim |
| 编译报 `C4819` 警告 → `C2220` 错误 | 文件不是 UTF-8 BOM 或使用了 LF 而非 CRLF | VS2022 v140 工具集严格要求 UTF-8 BOM + CRLF。新建文件后必须用脚本确保编码 |
| `IsOldLayout` 返回 false 导致旧号仍然被踢 | 尺寸计算公式错误，或 nGoodsQty 偏移算错 | 检查 `GetOffOldGoodsQtyInSelectActor()` 的返回值是否正确。调试时临时用 `return true` 验证 |
| 宏开关关闭后依然走 shim 路径 | `#if` 误写成 `#ifdef` | 宏值 0/1 控制必须用 `#if`，不是 `#ifdef` |

## 与其他技能的关系

- 与 `add-server-module.md`：完整新模块包含 DB 持久化设计，dbs 就绪时直接按该技能落地；dbs 滞后再叠加本技能。
- 与 `build-with-vs2022.md`：新增/修改 cpp 文件后必须编译验证，本技能改动集中在 EnterManager 模块。
- 与 C++ 编码规范 `cpp-utf8-bom`：新建的 `.h/.cpp` 必须 UTF-8 with BOM。

## 提交规范

按项目惯例：
1. `git add .`
2. commit message：`XxxDB兼容：wire 层 shim 支持 dbs 滞后场景登录/存档`
3. `git commit`
