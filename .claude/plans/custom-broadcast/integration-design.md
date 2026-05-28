# 自定义广播事件集成设计文档

## 1. 概述

### 1.1 功能说明

将现有的 `CustomBroadcastServer` 功能与游戏事件系统集成，使玩家在登录、进图、击杀玩家、复活等事件触发时，能够使用已幻化的自定义广播内容进行广播。

### 1.2 设计目标

1. 复用现有 `CustomBroadcast.csv` 配置表的 `dwTypeID` 字段作为触发类型标识
2. 触发类型即子类型，不限制 GroupID
3. 社交服通过 `ZoneServerBroadcast` 调用场景服Lua函数，场景服查询玩家自定义广播数据并执行广播
4. 有幻化时：优先使用自定义内容，无自定义内容则使用配置表默认内容
5. 无幻化时：使用原有系统广播逻辑

### 1.3 适用范围

**触发事件类型**（对应配置表中的 `dwTypeID`）：

| 触发类型 | TypeID | 配置标识 | 说明 |
|---------|--------|----------|------|
| 登录广播 | 1 | dwTypeID=1 | 玩家登录游戏时触发 |
| 进图广播 | 2 | dwTypeID=2 | 玩家进入地图时触发 |
| 击杀玩家广播 | 3 | dwTypeID=3 | 玩家击杀其他玩家时触发 |
| 复活广播 | 4 | dwTypeID=4 | 玩家复活时触发 |

### 1.4 关键点说明

**触发源分类**：

| 广播类型 | 触发源 | 是否需要跨服 | 说明 |
|---------|--------|-------------|------|
| 登录广播 | 社交服 | 是 | 登录流程在社交服处理，需通过 `ZoneServerBroadcast` 调用场景服 |
| 进图广播 | 场景服 | 否 | 玩家进入地图在场景服本地触发，直接调用部件接口 |
| 击杀广播 | 场景服 | 否 | PVP击杀在场景服本地触发，直接调用部件接口 |
| 复活广播 | 场景服 | 否 | 玩家复活在场景服本地触发，直接调用部件接口 |

**跨服通信场景（仅登录广播）**：
- 登录事件在社交服触发
- 玩家的自定义广播部件数据存储在场景服
- 社交服无法直接访问玩家的部件数据
- 解决方案：社交服通过 `ZoneServerBroadcast` 调用场景服Lua函数

**本地触发场景（进图/击杀/复活）**：
- 事件在场景服本地触发
- 直接调用 `LuaCustomBroadcastGetContent` 获取广播内容
- 通过 `SendCustomBroadcastNotify` 发送广播给客户端

## 2. 架构设计

### 2.1 整体架构

#### 2.1.1 登录广播（跨服通信）

```
┌─────────────────────────────────────────────────────────────────────────┐
│                          社交服 (SocialServer)                           │
│  ┌─────────────────────────────────────────────────────────────────┐    │
│  │  PersonPowerLoginBroad_Social (登录广播)                        │    │
│  │    - 检查玩家战力排名                                            │    │
│  │    - 构造参数并序列化                                            │    │
│  └──────────────────────────┬──────────────────────────────────────┘    │
└─────────────────────────────┼───────────────────────────────────────────┘
                              │
                              │ ZoneServerBroadcast("OnCustomBroadcastQuery", nil, strMsg)
                              ▼
┌─────────────────────────────────────────────────────────────────────────┐
│                          场景服 (ZoneServer)                             │
│  ┌─────────────────────────────────────────────────────────────────┐    │
│  │  OnCustomBroadcastQuery(strMsg)                                 │    │
│  │    1. 解析参数，获取玩家                                         │    │
│  │    2. 调用 LuaCustomBroadcastGetContent() 查询幻化广播           │    │
│  │    3. 有幻化 → SendCustomBroadcastNotify()                       │    │
│  │    4. 无幻化 → 不处理（走原系统逻辑）                              │    │
│  └─────────────────────────────────────────────────────────────────┘    │
└─────────────────────────────────────────────────────────────────────────┘
```

#### 2.1.2 进图/击杀/复活广播（场景服本地触发）

```
┌─────────────────────────────────────────────────────────────────────────┐
│                          场景服 (ZoneServer)                             │
│                                                                         │
│  ┌──────────────────┐  ┌──────────────────┐  ┌──────────────────┐       │
│  │ 进图广播         │  │ 击杀广播         │  │ 复活广播         │       │
│  │ CustomBroadcast  │  │ EvenKill.lua     │  │ (待实现)         │       │
│  │ _OnEnterZone()   │  │                  │  │                  │       │
│  └────────┬─────────┘  └────────┬─────────┘  └────────┬─────────┘       │
│           │                     │                     │                  │
│           └─────────────────────┼─────────────────────┘                  │
│                                 ▼                                        │
│  ┌─────────────────────────────────────────────────────────────────┐    │
│  │  LuaCustomBroadcastGetContent(nActor, dwTypeID, dwSubType)      │    │
│  │    - 查询玩家部件数据                                            │    │
│  │    - 返回自定义广播内容或nil                                     │    │
│  └─────────────────────────────┬────────────────────────────────────┘    │
│                                ▼                                         │
│  ┌─────────────────────────────────────────────────────────────────┐    │
│  │  SendCustomBroadcastNotify(dwWorldID, dwTypeID, dwDBID, szText) │    │
│  │    - 封装 MSG_CHAT_CUSTOMBROADCAST_NOTIFY 消息                   │    │
│  │    - 广播给场景内所有玩家                                        │    │
│  └─────────────────────────────────────────────────────────────────┘    │
└─────────────────────────────────────────────────────────────────────────┘
```

### 2.2 消息流转流程

#### 2.2.1 登录广播流程（跨服）

```
登录事件触发
     │
     ▼
┌─────────────────────────────────────────────────────────────────────────┐
│ 社交服: PersonPowerLoginBroad_Social                                    │
│   1. 检查玩家战力排名                                                    │
│   2. 构造参数表 tData = {dwPDBID, dwTypeID=1, ...}                      │
│   3. 序列化为字符串 strMsg = tableToString(tData)                       │
│   4. 调用 ZoneServerBroadcast("OnCustomBroadcastQuery", nil, strMsg)    │
└─────────────────────────────┬───────────────────────────────────────────┘
                              │
                              ▼
┌─────────────────────────────────────────────────────────────────────────┐
│ 场景服: OnCustomBroadcastQuery(strMsg)                                  │
│   1. 解析参数 tData = stringToTable(strMsg)                             │
│   2. 根据 dwPDBID 获取玩家 nActor                                       │
│   3. 调用 LuaCustomBroadcastGetContent(nActor, dwTypeID)               │
│   4. 判断返回结果:                                                       │
│      - nil → 不处理（走原系统广播）                                      │
│      - 字符串 → SendCustomBroadcastNotify()                             │
└─────────────────────────────────────────────────────────────────────────┘
```

#### 2.2.2 本地触发流程（进图/击杀/复活）

```
事件触发（进图/击杀/复活）
     │
     ▼
┌─────────────────────────────────────────────────────────────────────────┐
│ 场景服: 事件处理函数                                                     │
│   1. 确定触发类型 dwTypeID 和子类型 dwSubType                           │
│   2. 调用 LuaCustomBroadcastGetContent(nActor, dwTypeID, dwSubType)    │
│   3. 判断返回结果:                                                       │
│      - nil → 执行原系统广播                                             │
│      - 字符串 → 格式化内容，调用 SendCustomBroadcastNotify()            │
└─────────────────────────────────────────────────────────────────────────┘
```

### 2.3 模块划分

| 模块 | 职责 |
|------|------|
| SocialServer Lua | **仅登录广播**：事件触发点，构造参数并调用 ZoneServerBroadcast |
| ZoneServer Lua | 接收跨服调用（登录）；本地事件处理（进图/击杀/复活）；查询部件数据，执行广播 |
| CustomBroadcastPart | 提供广播内容查询接口（C++） |
| LuaCustomBroadcastGetContent | Lua到C++的桥接函数 |
| SendCustomBroadcastNotify | 统一广播发送函数，封装 MSG_CHAT_CUSTOMBROADCAST_NOTIFY |

## 3. 详细设计

### 3.1 枚举定义

在 `CustomBroadcastDef.h` 中新增枚举：

```cpp
// tolua_begin
// 自定义广播触发类型（直接对应配置表 dwTypeID）
enum ECustomBroadcastTriggerType
{
    CB_TRIGGER_LOGIN        = 1,  // 登录广播 (TypeID=1)
    CB_TRIGGER_ENTER_MAP    = 2,  // 进图广播 (TypeID=2)
    CB_TRIGGER_KILL_PLAYER  = 3,  // 击杀玩家广播 (TypeID=3)
    CB_TRIGGER_RELIVE       = 4,  // 复活广播 (TypeID=4)
};

// 广播查询结果
enum ECustomBroadcastQueryResult
{
    CB_QUERY_NO_MORPH       = 0,  // 无幻化，使用原系统广播
    CB_QUERY_HAS_CUSTOM     = 1,  // 有幻化且有自定义内容
    CB_QUERY_USE_DEFAULT    = 2,  // 有幻化但无自定义内容，使用默认
    CB_QUERY_IN_COOLDOWN    = 3,  // CD中，不进行广播
};
// tolua_end
```

**CD控制说明**：
- `dwLastUpdateTime`：记录最近一次广播的时间戳，存储在 `SCustomBroadcastActiveSubTypeData` 中
- CD判断逻辑：`当前时间 - dwLastUpdateTime >= nBroadcastCD` 时才允许广播
- 每次成功广播后更新 `dwLastUpdateTime`

### 3.2 消息协议定义

#### 3.2.1 场景服 → 客户端：自定义广播通知

在 `DChatMessage.h` 中新增消息定义：

```cpp
///////////////////////////////////////////////////////////////////
// 自定义广播通知 场景服 --> 客户端
// 用于客户端接收自定义广播内容并展示
#define MSG_CHAT_CUSTOMBROADCAST_NOTIFY            32
struct SMsgChatCustomBroadcastNotify
{
    DWORD   dwSenderDBID;               // 发送者DBID（客户端需要，用于显示玩家信息）
    DWORD   dwTypeID;                   // 触发类型ID（客户端识别广播类型：1=登录,2=进图,3=击杀,4=复活）
    BYTE    byTipsType;                 // 消息类型（与 SMsgChatSystemTips 一致）
    DWORD   dwPos;                      // 消息位置（与 SMsgChatSystemTips 一致）
    int     nCount;                     // 内容长度
    tchar   szText[0];                  // 广播内容

    SMsgChatCustomBroadcastNotify(void)
    {
        memset(this, 0, sizeof(*this));
    }
};
```

**字段说明**：

| 字段 | 类型 | 说明 |
|------|------|------|
| `dwSenderDBID` | DWORD | 发送者玩家DBID，客户端用于获取玩家头像、名字等信息 |
| `dwTypeID` | DWORD | 触发类型ID，客户端识别广播类型并做不同展示效果 |
| `byTipsType` | BYTE | 消息类型，参考 `SMsgChatSystemTips` |
| `dwPos` | DWORD | 消息位置标识，如 `InfoPos_ScreenTopAD + InfoPos_ChatWindow` |
| `nCount` | int | 广播内容长度 |
| `szText` | tchar[] | 广播内容文本 |

**客户端使用**：
- 根据 `dwSenderDBID` 获取发送者头像、名字等信息
- 根据 `dwTypeID` 区分不同广播类型，展示不同特效或UI
- `dwTypeID=1`：登录广播，可展示登录特效
- `dwTypeID=2`：进图广播，可展示地图相关特效
- `dwTypeID=3`：击杀玩家广播，可展示击杀特效
- `dwTypeID=4`：复活广播，可展示复活特效

#### 3.2.2 IChatServer 接口扩展

在 `Server/ChatServer/Include/IChatServer.h` 中新增方法：

```cpp
struct IChatServer
{
    // ... 现有方法 ...

    /** 广播自定义广播通知消息
    @param dwWorldID     游戏世界ID
    @param dwSenderDBID  发送者DBID
    @param dwTypeID      触发类型ID
    @param byTipsType    消息类型
    @param dwPos         消息位置
    @param text          消息文本
    */
    virtual void worldBroadcastCustomNotify(DWORD dwWorldID, DWORD dwSenderDBID, DWORD dwTypeID, BYTE byTipsType, DWORD dwPos, const tchar* text) = 0;
};
```

#### 3.2.3 ChatServer 实现

在 `Server/ChatServer/Src/ChatServer.cpp` 中实现接口：

```cpp
void ChatServer::worldBroadcastCustomNotify(DWORD dwWorldID, DWORD dwSenderDBID, DWORD dwTypeID, BYTE byTipsType, DWORD dwPos, const tchar* text)
{
    if (text == NULL || text[0] == _T('\0'))
    {
        WarningLn(ModuleNone, _NGT("【CustomBroadcast】广播内容为空"));
        return;
    }

    // 根据WorldID判断广播范围
    if (dwWorldID == 0)
    {
        // 本地游戏世界广播，直接构造消息发送给客户端
        IGatewayConnectorManager* mgr = gZoneServiceProvider->GetGatewayConnectorManager();
        if (!mgr) return;

        // 构造客户端消息
        SMsgChatCustomBroadcastNotify msg;
        msg.dwSenderDBID = dwSenderDBID;
        msg.dwTypeID = dwTypeID;
        msg.byTipsType = byTipsType;
        msg.dwPos = dwPos;
        msg.nCount = (int)(_tcslen(text) * sizeof(tchar));

        obuf1024 ob;
        FillData(ob, MSG_MODULEID_CHAT, MSG_CHAT_CUSTOMBROADCAST_NOTIFY, 0, 0);
        ob << msg;
        ob.push_back(text, msg.nCount);

        // 获取所有在线玩家并广播
        IZoneManager* pZoneManager = gZoneServiceProvider->GetZoneManager();
        if (!pZoneManager) return;
        IEntityWorld* pEntityWorld = pZoneManager->GetEntityWorld();
        if (!pEntityWorld) return;

        LONGLONG uidArray[4096];
        int nCount = 4096;
        DWORD clientIDArray[2048];
        int nClientCount = 0;
        pEntityWorld->GetAllPerson(0, uidArray, nCount);

        for (int i = 0; i < nCount && i < 4096; i++)
        {
            IPerson* pPerson = (IPerson*)pEntityWorld->Get(uidArray[i], tEntity_Class_Person);
            if (pPerson == NULL) continue;
            ITerminalConnectTunnel* pTunnel = pPerson->GetTerminalConnectTunnel();
            if (pTunnel == NULL || pTunnel->IsDisconnect()) continue;
            clientIDArray[nClientCount] = pTunnel->GetClientID();
            nClientCount++;
            if (nClientCount >= 2048) break;
        }

        if (nClientCount > 0)
        {
            mgr->Broadcast(clientIDArray, nClientCount, ob.data(), ob.size());
        }
    }
    else
    {
        // 跨服广播，委托社交服务器处理
        // 使用专用的 ChatMsg_BroadcastCustomNotify_Data 消息类型
        obuf1024 obSocial;
        fillChatData_Zone2Chat(obSocial, ChatMsg_BroadcastCustomNotify_Data);
        obSocial << dwWorldID << dwSenderDBID << dwTypeID << byTipsType << dwPos << text;
        sendDataToChatServer(obSocial.data(), obSocial.size());
    }
}
```

> **重要修正（v2.1）**：跨服分支原先错误地复用了 `ChatMsg_BroadcastSystemTipsByID`
> 消息类型，导致参数协议不匹配。详见 [3.2.6 跨服自定义广播Bug修复方案](#326-跨服自定义广播bug修复方案)。

#### 3.2.4 GameEngineAPI 导出

在 `Server/LuaServer/Src/GameEngineAPI.h` 中声明：

```cpp
/** 广播自定义广播通知消息
@param dwWorldID     游戏世界ID
@param dwSenderDBID  发送者DBID
@param dwTypeID      触发类型ID
@param byTipsType    消息类型
@param dwPos         消息位置
@param text          消息文本
*/
void worldBroadcastCustomNotify(DWORD dwWorldID, DWORD dwSenderDBID, DWORD dwTypeID, BYTE byTipsType, DWORD dwPos, const tchar* text);
```

在 `Server/LuaServer/Src/GameEngineAPI.cpp` 中实现：

```cpp
void worldBroadcastCustomNotify(DWORD dwWorldID, DWORD dwSenderDBID, DWORD dwTypeID, BYTE byTipsType, DWORD dwPos, const tchar* text)
{
    IChatServer* pChatServer = gZoneServiceProvider->GetChatServer();
    if (pChatServer == NULL)
        return;

    pChatServer->worldBroadcastCustomNotify(dwWorldID, dwSenderDBID, dwTypeID, byTipsType, dwPos, text);
}
```

**tolua 自动绑定**：编译 LuaServer 后，tolua 会自动生成 `lua_ServerAPI.cpp` 中的绑定代码，Lua 即可调用。

#### 3.2.5 跨服自定义广播消息协议

##### 3.2.5.1 新增消息类型

在 `CommonMsg/DChatMessage.h` 的 `ChatMsg` 枚举末尾新增：

```cpp
    // 同步灵境聊天消息
    ChatMsg_BroadcastWonderland_Data,

    // 跨服自定义广播通知（场景服 → 社交服 → 客户端）
    ChatMsg_BroadcastCustomNotify_Data,
};
```

##### 3.2.5.2 参数协议定义

**场景服 → 社交服**（`ChatMsg_BroadcastCustomNotify_Data`）：

```
fillChatData_Zone2Chat(ob, ChatMsg_BroadcastCustomNotify_Data);
ob << dwWorldID << dwSenderDBID << dwTypeID << byTipsType << dwPos << text;
```

| 序号 | 字段 | 类型 | 说明 |
|------|------|------|------|
| 1 | `dwWorldID` | DWORD | 目标游戏世界ID（0=所有世界） |
| 2 | `dwSenderDBID` | DWORD | 发送者玩家DBID |
| 3 | `dwTypeID` | DWORD | 触发类型ID（1=登录,2=进图,3=击杀,4=复活） |
| 4 | `byTipsType` | BYTE | 消息展示类型（TipsType） |
| 5 | `dwPos` | DWORD | 消息位置标志位（InfoPos 组合） |
| 6 | `text` | tchar* | 广播文本内容 |

##### 3.2.5.3 社交服接收处理

在 `Social/ChatService/Src/ChatService.cpp` 的消息分发 `switch` 中新增 `case`：

```cpp
case ChatMsg_BroadcastCustomNotify_Data:
    {
        if (len > sizeof(DWORD) + sizeof(DWORD) + sizeof(DWORD) + sizeof(BYTE) + sizeof(DWORD))
        {
            DWORD dwWorldID = 0;
            DWORD dwSenderDBID = 0;
            DWORD dwTypeID = 0;
            BYTE byTipsType = 0;
            DWORD dwPos = 0;
            const tchar* text = NULL;

            ibuffer ibuf(data, len);
            ibuf >> dwWorldID >> dwSenderDBID >> dwTypeID >> byTipsType >> dwPos >> text;
            if (!ibuf) return;

            broadcastCustomNotifyToClients(dwWorldID, dwSenderDBID, dwTypeID, byTipsType, dwPos, text);
        }
    }
    break;
```

##### 3.2.5.4 社交服转发实现

在 `Social/ChatService/Src/ChatService.cpp` 中新增函数：

```cpp
void ChatService::broadcastCustomNotifyToClients(DWORD dwWorldID, DWORD dwSenderDBID,
    DWORD dwTypeID, BYTE byTipsType, DWORD dwPos, const tchar* text)
{
    if (text == NULL || text[0] == _T('\0'))
        return;

    // 构造发给客户端的 MSG_CHAT_CUSTOMBROADCAST_NOTIFY 消息
    SMsgChatCustomBroadcastNotify msg;
    msg.dwSenderDBID = dwSenderDBID;
    msg.dwTypeID = dwTypeID;
    msg.byTipsType = byTipsType;
    msg.dwPos = dwPos;
    msg.nCount = (int)(_tcslen(text) * sizeof(tchar));

    obuf2048 ob;
    SGameMsgHead head;
    head.SrcEndPoint = MSG_ENDPOINT_SOCIAL;
    head.DestEndPoint = MSG_ENDPOINT_CLIENT;
    head.wKeyModule = MSG_MODULEID_CHAT;
    head.wKeyAction = MSG_CHAT_CUSTOMBROADCAST_NOTIFY;
    ob.push_back(&head, sizeof(head));
    ob.push_back(&msg, sizeof(msg));
    ob.push_back(text, msg.nCount);

    // 获取目标世界的在线玩家列表并广播
    std::vector<DWORD> vecDBIDs;
    getOnlinePlayersByWorldID(dwWorldID, vecDBIDs);

    if (!vecDBIDs.empty())
    {
        gGlobalSocialServer->GetShareReceiver()->Broadcast2Client(
            &vecDBIDs[0], vecDBIDs.size(), ob.data(), ob.size());
    }
}
```

**关键点**：
- 社交服收到 `ChatMsg_BroadcastCustomNotify_Data` 后，构造完整的 `SMsgChatCustomBroadcastNotify` 客户端消息
- 通过 `Broadcast2Client` 转发给目标世界的所有在线客户端
- 参数协议与接收端完全匹配，不存在字段错位问题

##### 3.2.5.5 跨服广播消息流

```
┌──────────────┐     ChatMsg_BroadcastCustomNotify_Data     ┌──────────────┐
│  场景服        │ ─────────────────────────────────────────> │  社交服        │
│  ChatServer    │     dwWorldID, dwSenderDBID, dwTypeID,    │  ChatService   │
│                │     byTipsType, dwPos, text               │                │
└──────────────┘                                             └───────┬────────┘
                                                                     │
                                                                     │ 构造 SMsgChatCustomBroadcastNotify
                                                                     │ MSG_CHAT_CUSTOMBROADCAST_NOTIFY
                                                                     │
                                                                     ▼
                                                             ┌──────────────┐
                                                             │  客户端        │
                                                             │  解析并展示     │
                                                             └──────────────┘
```

#### 3.2.6 跨服自定义广播Bug修复方案

##### 3.2.6.1 Bug 描述

**问题位置**：`Server/ChatServer/Src/ChatServer.cpp` 第 2077-2084 行

`worldBroadcastCustomNotify` 函数在 `dwWorldID != 0`（跨服广播）分支中存在严重的协议不匹配问题。

**原始错误代码**：

```cpp
else
{
    // 跨服广播，委托社交服务器处理
    obuf1024 obSocial;
    fillChatData_Zone2Chat(obSocial, ChatMsg_BroadcastSystemTipsByID);  // ← 错误：复用了系统提示消息类型
    obSocial << dwWorldID << dwSenderDBID << dwTypeID << byTipsType << dwPos << text;  // ← 6个参数
    sendDataToChatServer(obSocial.data(), obSocial.size());
}
```

##### 3.2.6.2 Bug 根因分析

**发送端**（场景服 ChatServer）序列化 **6 个参数**：

| 序号 | 字段 | 类型 | 大小 |
|------|------|------|------|
| 1 | `dwWorldID` | DWORD | 4 字节 |
| 2 | `dwSenderDBID` | DWORD | 4 字节 |
| 3 | `dwTypeID` | DWORD | 4 字节 |
| 4 | `byTipsType` | BYTE | **1 字节** |
| 5 | `dwPos` | DWORD | 4 字节 |
| 6 | `text` | tchar* | 变长 |

**接收端**（社交服 ChatService `ChatMsg_BroadcastSystemTipsByID` case）反序列化 **8 个参数**：

| 序号 | 字段 | 类型 | 大小 |
|------|------|------|------|
| 1 | `worldId` | DWORD | 4 字节 |
| 2 | `type` | TipsType | 4 字节 |
| 3 | `id` | ulong | 4 字节 |
| 4 | `channel` | ulong | **4 字节** |
| 5 | `pos` | InfoPos | 4 字节 |
| 6 | `nMinLevel` | int | 4 字节 |
| 7 | `nMaxLevel` | int | 4 字节 |
| 8 | `text` | tchar* | 变长 |

**三重不匹配**：

1. **参数数量不匹配**：发送 6 个，接收读 8 个
2. **参数语义不匹配**：`dwSenderDBID` 被当作 `type`（TipsType）读取，`dwTypeID` 被当作 `id` 读取，以此类推全部错位
3. **参数类型大小不匹配**：第 4 个参数发送端为 `BYTE`（1 字节），接收端为 `ulong`（4 字节），从此处开始字节流偏移完全错乱

##### 3.2.6.3 Bug 实际后果

由于第 4 个参数的类型大小不匹配（BYTE vs ulong），`ibuffer` 反序列化从该位置开始偏移错乱。后续字段读取均为垃圾数据，`ibuf` 的内部校验大概率失败，导致：

```cpp
ibuf >> worldId >> type >> id >> channel >> pos >> nMinLevel >> nMaxLevel >> text;
if (!ibuf) return;  // ← 此处直接返回，消息被静默丢弃
```

**结论**：当 `dwWorldID != 0` 时，跨服自定义广播**完全不生效**，消息在社交服被静默丢弃，客户端收不到任何广播。

##### 3.2.6.4 修复方案

**方案**：新增专用消息类型 `ChatMsg_BroadcastCustomNotify_Data`

不再复用 `ChatMsg_BroadcastSystemTipsByID`，而是定义独立的消息类型，在社交服新增对应的 `case` 处理。具体实现见 [3.2.5 跨服自定义广播消息协议](#325-跨服自定义广播消息协议)。

**修改点汇总**：

| 文件 | 修改内容 |
|------|---------|
| `CommonMsg/DChatMessage.h` | 枚举新增 `ChatMsg_BroadcastCustomNotify_Data` |
| `Server/ChatServer/Src/ChatServer.cpp` | `worldBroadcastCustomNotify` 跨服分支改用 `ChatMsg_BroadcastCustomNotify_Data` |
| `Social/ChatService/Src/ChatService.h` | 新增 `broadcastCustomNotifyToClients()` 方法声明 |
| `Social/ChatService/Src/ChatService.cpp` | 消息分发 switch 新增 `case ChatMsg_BroadcastCustomNotify_Data`；新增 `broadcastCustomNotifyToClients()` 实现 |

##### 3.2.6.5 为什么不修复参数使其匹配 ChatMsg_BroadcastSystemTipsByID？

考虑过直接对齐参数：

```cpp
// 方案B（不采用）：对齐参数到 ChatMsg_BroadcastSystemTipsByID 协议
obSocial << dwWorldID << (TipsType)byTipsType << (ulong)dwSenderDBID
         << (ulong)ChatChannel_System << (InfoPos)dwPos
         << (int)0 << (int)PERSON_MAX_LEVEL << text;
```

**不采用的原因**：
1. `ChatMsg_BroadcastSystemTipsByID` 的接收处理走 `broadcastSystemTipsById()`，最终构造的是 `SMsgChatSystemTips` 消息发给客户端，而不是 `SMsgChatCustomBroadcastNotify`。客户端收到的消息类型不对，无法按自定义广播方式展示（缺少 `dwSenderDBID`、`dwTypeID` 等字段）
2. 语义混乱，`dwSenderDBID` 被填入 `id` 字段（本义是消息ID），`dwTypeID` 信息丢失
3. 后续维护困难，任一方修改参数都会导致再次不匹配

**因此采用新增专用消息类型的方案**，协议独立、语义清晰、互不干扰。

### 3.3 接口设计

#### 3.3.1 C++接口

在 `ICustomBroadcastPart` 接口中新增方法：

```cpp
// ICustomBroadcastServer.h
class ICustomBroadcastPart
{
public:
    // ... 现有方法 ...

    /**
     * @brief 获取触发类型对应的广播内容
     * @param nTypeID 触发类型/子类型ID（ECustomBroadcastTriggerType）
     * @param szContentOut [out] 输出的广播内容
     * @param nMaxLen 缓冲区最大长度
     * @return ECustomBroadcastQueryResult 查询结果
     */
    virtual int GetBroadcastContent(int nTypeID, char* szContentOut, int nMaxLen) = 0;
};
```

#### 3.3.2 Lua接口（场景服）

```cpp
// GameEntityAPI.h
//////////////////////////////////////////////自定义广播事件集成API//////////////////////////////////////////

// 获取玩家自定义广播内容
// 返回值: NULL表示无幻化，使用原系统广播；非NULL返回广播内容
const char* LuaCustomBroadcastGetContent(int nActor, DWORD dwTypeID);

//////////////////////////////////////////////自定义广播事件集成API结束//////////////////////////////////////////

// GameEntityAPI.cpp
const char* LuaCustomBroadcastGetContent(int nActor, DWORD dwTypeID)
{
    IPerson* pPerson = (IPerson*)gZoneServiceProvider->GetZoneManager()->GetEntityWorld()->Get((DWORD)nActor, tEntity_Class_Person);
    if (!pPerson)
    {
        return NULL;
    }
    
    ICustomBroadcastPart* pPart = (ICustomBroadcastPart*)pPerson->GetEntityPart(PART_ID_CUSTOMBROADCAST);
    if (!pPart)
    {
        return NULL;
    }
    
    static char s_szContent[MAX_CUSTOMBROADCAST_CONTENT_LEN];
    
    int nResult = pPart->GetBroadcastContent((int)dwTypeID, s_szContent, sizeof(s_szContent));
    if (nResult == CB_QUERY_NO_MORPH)
    {
        return NULL;
    }
    
    return s_szContent;
}
```

### 3.4 核心逻辑实现

#### 3.4.1 配置表扩展（CustomBroadcast.csv）

在 `CustomBroadcast.csv` 中新增 `nBroadcastCD` 字段，用于控制每个广播类型的冷却时间：

| 字段名 | 类型 | 说明 |
|--------|------|------|
| `nBroadcastCD` | int | 广播冷却时间（秒），0表示无冷却 |

**配置示例**：
```csv
广播组ID,广播类型ID,...,广播冷却时间,删除
#$dwGroupID(key),dwTypeID(key),...,nBroadcastCD,[]
int,int,...,int,
1,1,...,300,    # 登录广播CD 300秒（5分钟）
1,2,...,0,      # 进图广播CD由ZoneMatron.csv控制，这里填0
1,3,...,600,    # 击杀广播CD 600秒（10分钟）
1,4,...,300,    # 复活广播CD 300秒
```

**CD控制说明**：
- **进图广播**：CD由 `ZoneMatron.csv` 的 `nCustomBroadcastCD` 字段控制（因为不同地图可能有不同CD）
- **其他广播类型**：CD由 `CustomBroadcast.csv` 的 `nBroadcastCD` 字段控制（同一广播类型全局CD相同）

#### 3.4.2 结构体扩展

在 `SCustomBroadcastSubTypeScheme` 中新增字段：

```cpp
// CustomBroadcastDef.h
struct SCustomBroadcastSubTypeScheme
{
    DWORD dwGroupID;
    DWORD dwTypeID;
    tchar szTypeName[64];
    DWORD dwAttrGroupID;
    DWORD dwLevelUpCostID;
    DWORD dwLevelUpCostCount;
    DWORD dwAddCustomTimes;
    DWORD dwContentLength;
    tchar szDefaultFormat[MAX_CUSTOMBROADCAST_CONTENT_LEN];
    tchar szDefaultContent[MAX_CUSTOMBROADCAST_CONTENT_LEN];
    DWORD nBroadcastCD;        // 广播冷却时间（秒）

    SCustomBroadcastSubTypeScheme()
    {
        memset(this, 0, sizeof(*this));
    }
};
```

**字段说明**：
- `SCustomBroadcastActiveSubTypeData.dwLastUpdateTime`：记录最近一次广播的时间戳，用于CD判断
- `SCustomBroadcastSubTypeScheme.nBroadcastCD`：配置的CD时间（秒）

#### 3.4.3 部件查询实现（带CD检查）

```cpp
// CustomBroadcastPart.cpp

int CCustomBroadcastPart::GetBroadcastContent(int nTypeID, char* szContentOut, int nMaxLen)
{
    if (!szContentOut || nMaxLen <= 0)
        return CB_QUERY_NO_MORPH;

    szContentOut[0] = '\0';

    DWORD dwTargetTypeID = (DWORD)nTypeID;

    // 遍历所有组，查找有幻化且 TypeID 匹配的子类型
    DWORD dwFoundGroupID = 0;
    SCustomBroadcastActiveSubTypeData* pActiveData = nullptr;

    for (DWORD i = 0; i < m_DBData.dwGroupCount && i < MAX_CUSTOMBROADCAST_GROUP; ++i)
    {
        DWORD dwGroupID = m_DBData.groups[i].dwGroupID;
        
        for (DWORD j = 0; j < m_DBData.dwSubTypeCount && j < MAX_CUSTOMBROADCAST_SUBTYPE; ++j)
        {
            SCustomBroadcastActiveSubTypeData& subType = m_DBData.subTypes[j];
            
            if (subType.dwGroupID == dwGroupID && 
                subType.dwTypeID == dwTargetTypeID && 
                subType.bIsMorph == 1)
            {
                dwFoundGroupID = dwGroupID;
                pActiveData = &subType;
                break;
            }
        }
        
        if (pActiveData)
            break;
    }

    if (!pActiveData)
    {
        return CB_QUERY_NO_MORPH;
    }

    // 检查CD时间（非进图广播类型）
    if (nTypeID != CB_TRIGGER_ENTER_MAP)
    {
        const SCustomBroadcastSubTypeScheme* pScheme = 
            CCustomBroadcastScheme::getInstance().GetSubTypeScheme(dwFoundGroupID, dwTargetTypeID);
        
        if (pScheme && pScheme->nBroadcastCD > 0)
        {
            DWORD dwCurTime = (DWORD)time(NULL);
            DWORD dwLastTime = pActiveData->dwLastUpdateTime;
            
            if (dwCurTime - dwLastTime < pScheme->nBroadcastCD)
            {
                // CD未到，不广播
                return CB_QUERY_IN_COOLDOWN;  // 新增返回码：CD中
            }
        }
    }

    // 优先使用玩家自定义内容
    if (pActiveData->szCustomContent[0] != '\0')
    {
        int nLen = min((int)_tcslen(pActiveData->szCustomContent), nMaxLen - 1);
        _tcsncpy_s(szContentOut, nMaxLen, pActiveData->szCustomContent, nLen);
        szContentOut[nLen] = '\0';
        
        // 更新最后广播时间
        pActiveData->dwLastUpdateTime = (DWORD)time(NULL);
        return CB_QUERY_HAS_CUSTOM;
    }

    // 使用配置表默认内容
    const SCustomBroadcastSubTypeScheme* pScheme = 
        CCustomBroadcastScheme::getInstance().GetSubTypeScheme(dwFoundGroupID, dwTargetTypeID);
    if (pScheme && pScheme->szDefaultContent[0] != '\0')
    {
        int nLen = min((int)_tcslen(pScheme->szDefaultContent), nMaxLen - 1);
        _tcsncpy_s(szContentOut, nMaxLen, pScheme->szDefaultContent, nLen);
        szContentOut[nLen] = '\0';
        
        // 更新最后广播时间
        pActiveData->dwLastUpdateTime = (DWORD)time(NULL);
        return CB_QUERY_USE_DEFAULT;
    }

    return CB_QUERY_NO_MORPH;
}
```

#### 3.4.4 新增返回码定义

```cpp
// CustomBroadcastDef.h
#define CB_QUERY_NO_MORPH       0   // 无幻化，使用原系统广播
#define CB_QUERY_HAS_CUSTOM     1   // 有自定义内容
#define CB_QUERY_USE_DEFAULT    2   // 使用默认内容
#define CB_QUERY_IN_COOLDOWN    3   // CD中，不广播
```

### 3.5 社交服集成

#### 3.5.1 登录广播集成

```lua
-- SocialOrderData.lua
function PersonPowerLoginBroad_Social(tData)
    if not tData then return end
    if IsPublicGameWorld() then return end
    
    local data = stringToTable(tData)
    local nDBID = data.nDBID
    local nWorldID = data.nWorldID
    local sName = data.sName
    local nRank = GetOrderItemByPersonDBID(Power_Person_Key, nDBID)
    
    if nRank <= 0 or nRank > 3 then
        return
    end
    
    -- 构造参数
    local tQuery = {
        dwPDBID = nDBID,
        dwTypeID = CB_TRIGGER_LOGIN,  -- 登录广播 TypeID=1
        dwWorldID = nWorldID,
        nRank = nRank,
        sName = sName,
    }
    local strMsg = tableToString(tQuery)
    
    -- 调用场景服执行
    ZoneServerBroadcast("OnCustomBroadcastQuery", nil, strMsg)
end
```

#### 3.5.2 进图广播集成

##### 3.5.2.1 配置表扩展（ZoneMatron.csv）

在 `ZoneMatron.csv` 中新增字段，用于控制进入某个地图是否允许进图广播：

| 字段名 | 类型 | 说明 |
|--------|------|------|
| `nCustomBroadcastCD` | int | 进图广播冷却时间（秒），0表示不允许进图广播，>0表示允许且为CD时间 |

**配置示例**：
```
地图ID,...,进图广播冷却时间,删除
#$lMapID(key),...,nCustomBroadcastCD,[]
int,...,int,
101,...,300,    -- 允许进图广播，CD为300秒（5分钟）
102,...,0,      -- 不允许进图广播
103,...,600,    -- 允许进图广播，CD为600秒（10分钟）
```

##### 3.5.2.2 场景服本地触发实现

进图广播在场景服本地触发，不需要跨服通信。通过 `CreateEnterZoneTrigger` 注册进入地图触发器：

在 `CustomBroadcastServer.lua` 中实现进图广播逻辑：

```lua
--------------------------------------- 进图广播 Begin ---------------------------------------

-- 进图广播CD缓存表：{ [dbid_mapid] = last_broadcast_time }
gCustomBroadcastEnterMapCD = {}

-- 默认CD时间（秒）
CUSTOM_BROADCAST_DEFAULT_ENTER_MAP_CD = 300  -- 5分钟

-- 检查是否可以进行进图广播
-- @param nDBID: 玩家DBID
-- @param nMapID: 地图ID
-- @param nCDTime: 配置的CD时间（秒），0表示不允许
-- @return: true表示可以进行广播，false表示不能
function CustomBroadcast_CanEnterMapBroadcast(nDBID, nMapID, nCDTime)
    -- CD时间为0，不允许进图广播
    if not nCDTime or nCDTime <= 0 then
        return false
    end
    
    -- 构造缓存Key
    local szCacheKey = tostring(nDBID) .. "_" .. tostring(nMapID)
    local nLastTime = gCustomBroadcastEnterMapCD[szCacheKey]
    
    if not nLastTime then
        -- 无记录，可以进行广播
        return true
    end
    
    -- 检查CD时间
    local nCurTime = os.time()
    if nCurTime - nLastTime >= nCDTime then
        -- CD已过，可以广播
        return true
    end
    
    -- CD未过，不能广播
    return false
end

-- 记录进图广播时间
-- @param nDBID: 玩家DBID
-- @param nMapID: 地图ID
function CustomBroadcast_RecordEnterMapBroadcast(nDBID, nMapID)
    local szCacheKey = tostring(nDBID) .. "_" .. tostring(nMapID)
    gCustomBroadcastEnterMapCD[szCacheKey] = os.time()
end

-- 玩家进入地图触发器回调
-- @param nActor: 玩家ActorID
-- @param nDBID: 玩家DBID
-- @param nType: 进入类型（2=传送进入）
-- @param nMapID: 地图ID
-- @param nZoneID: 场景ID
-- @param nActorNum: 场景人数
function CustomBroadcast_OnEnterZone(nActor, nDBID, nType, nMapID, nZoneID, nActorNum)
    -- 只处理玩家进入（nType=2表示传送进入）
    if nType ~= 2 then
        return
    end
    
    -- 获取地图配置中的进图广播CD时间
    local nCDTime = GetZoneMatronCustomBroadcastCD(nMapID)  -- 需要新增的接口
    if not nCDTime or nCDTime <= 0 then
        -- 该地图不允许进图广播
        return
    end
    
    -- 检查CD时间
    if not CustomBroadcast_CanEnterMapBroadcast(nDBID, nMapID, nCDTime) then
        -- CD未到，不广播
        return
    end
    
    -- 获取自定义广播内容
    local szContent = LuaCustomBroadcastGetContent(nActor, CB_TRIGGER_ENTER_MAP)
    
    if szContent then
        -- 有幻化，记录广播时间并发送自定义广播
        CustomBroadcast_RecordEnterMapBroadcast(nDBID, nMapID)
        
        local sPlayerName = GetActorName(nActor)
        local dwWorldID = GetActorFromGameWorldID(nActor)
        
        -- 格式化广播内容
        local szFormatted = FormatEnterMapBroadcastContent(szContent, sPlayerName, nMapID)
        
        -- 发送广播
        SendCustomBroadcastNotify(dwWorldID, CB_TRIGGER_ENTER_MAP, nDBID, szFormatted)
    end
    -- 无幻化时不处理，走原系统逻辑
end

-- 格式化进图广播内容
function FormatEnterMapBroadcastContent(szTemplate, sPlayerName, nMapID)
    local szResult = szTemplate
    -- 替换玩家名占位符
    szResult = string.gsub(szResult, "{name}", sPlayerName)
    -- 替换地图名占位符
    local sMapName = GetMapName(nMapID) or ""
    szResult = string.gsub(szResult, "{map}", sMapName)
    return szResult
end

-- 创建进图触发器
function CustomBroadcast_CreateEnterZoneTrigger()
    if not gCustomBroadcastEnterZoneTrigger then
        gCustomBroadcastEnterZoneTrigger = CreateEnterZoneTrigger("CustomBroadcast_OnEnterZone")
    end
end

-- 初始化进图广播功能
function CustomBroadcast_InitEnterMapBroadcast()
    CustomBroadcast_CreateEnterZoneTrigger()
end

-- 在服务器启动时初始化
CustomBroadcast_InitEnterMapBroadcast()

--------------------------------------- 进图广播 End ---------------------------------------
```

#### 3.5.3 击杀广播集成

##### 3.5.3.1 击杀广播类型说明

击杀广播在 `EvenKill.lua` 中实现，包含以下子类型：

| 广播子类型 | 说明 | 触发条件 |
|-----------|------|---------|
| 击败广播 | 击败玩家时显示 | 地图配置 `nTipsType & 1` |
| 连胜广播 | 连胜数量显示 | 地图配置 `bShowWinTips` |
| 终结世界广播 | 终结他人连斩 | 地图配置 `bShowWroldEndChopTips`，连斩数 >= `nBreakChopNum` |
| 连斩普通广播 | 连斩数量达到配置值 | 地图配置 `nTipsType & 2`，连斩数 >= 2 |
| 连斩世界广播 | 连斩数量达到配置值 | 地图配置 `bShowWroldChopTips`，连斩数 >= 2 |

##### 3.5.3.2 击杀广播子类型枚举

```cpp
// CustomBroadcastDef.h 新增子类型枚举
// 击杀广播子类型（用于 dwSubType 字段）
enum ECustomBroadcastKillSubType
{
    CB_KILL_SUBTYPE_BEATDOWN     = 1,  // 击败广播
    CB_KILL_SUBTYPE_SERIAL_WIN   = 2,  // 连胜广播
    CB_KILL_SUBTYPE_BREAK_CHOP   = 3,  // 终结连斩广播
    CB_KILL_SUBTYPE_SERIAL_CHOP  = 4,  // 连斩普通广播
    CB_KILL_SUBTYPE_WORLD_CHOP   = 5,  // 连斩世界广播
};
```

##### 3.5.3.3 统一广播机制说明

**所有自定义广播统一使用 `MSG_CHAT_CUSTOMBROADCAST_NOTIFY` 消息发送**：

```
┌─────────────────────────────────────────────────────────────────┐
│                      自定义广播统一流程                           │
├─────────────────────────────────────────────────────────────────┤
│  1. LuaCustomBroadcastGetContent() 查询是否有自定义广播          │
│                    │                                            │
│          ┌────────┴────────┐                                   │
│          ▼                 ▼                                    │
│     有自定义广播        无自定义广播                              │
│          │                 │                                    │
│          ▼                 ▼                                    │
│  SendCustomBroadcastNotify()  原系统广播                        │
│          │                                                      │
│          ▼                                                      │
│  worldBroadcastCustomNotify()                                  │
│          │                                                      │
│          ▼                                                      │
│  MSG_CHAT_CUSTOMBROADCAST_NOTIFY                               │
│          │                                                      │
│          ▼                                                      │
│       客户端                                                    │
└─────────────────────────────────────────────────────────────────┘
```

**关键点**：
- 登录广播：社交服触发 → ZoneServerBroadcast → 场景服处理
- 进图广播：社交服触发 → ZoneServerBroadcast → 场景服处理
- **击杀广播：场景服本地触发 → 直接调用 `SendCustomBroadcastNotify`**

##### 3.5.3.4 EvenKill.lua 集成修改

修改 `EvenKill_DealWithBroadcast` 函数，统一使用 `SendCustomBroadcastNotify`：

```lua
-- Bin/Server/Data/Lua/EvenKill/EvenKill.lua

-- 处理各种广播（修改版）
-- 自定义广播统一使用 MSG_CHAT_CUSTOMBROADCAST_NOTIFY 消息发送
function EvenKill_DealWithBroadcast(nMudActor, nDieActor)
    local nMapId = GetActorStaticMapID(nMudActor)
    local nZoneID = GetActorZoneID(nMudActor)
    local nTipsType = gEvenKillCfg.tMapTipsType[nMapId]
    local nCampID = GetCreatureCampID(Serial2UID(nMudActor))
    local tTipsDi = gEvenKillCfg.tMapTipsDi[nMapId] or {}
    local szTipsDi = tTipsDi[nCampID] or "lan"
    
    local pMapInfo = GetZoneMatronSchemeInfo(nMapId)
    if not pMapInfo then
        return
    end
    
    local nKillNumber = EvenKill_GetKillNumber(nMudActor)
    local nMudDBID = Serial2DBID(nMudActor)
    local nDieDBID = Serial2DBID(nDieActor)
    local szMudName = GetActorName(nMudActor)
    local nMudFaceId = GetActorProperty(nMudActor, CREATURE_PROP_FACEID)
    local dwWorldID = GetActorFromGameWorldID(nMudActor)
    
    -- 击败广播
    if nTipsType and NumberAnd(nTipsType, 1) then
        local szLoserName = ""
        local nLoserFaceId = 0
        
        if nDieDBID == 0 then
            -- 怪物
            nDieDBID = Serial2MonsterUID(nDieActor)
            szLoserName = GetMonsterNameByUID(nDieDBID)
            local tInfo = GetMonsterSchemeInfo(nDieDBID)
            if tInfo then
                nLoserFaceId = tInfo.lFaceID
            end
        else
            -- 玩家
            szLoserName = GetActorName(nDieActor)
            nLoserFaceId = GetActorProperty(nDieActor, CREATURE_PROP_FACEID)
        end
        
        -- ===== 自定义广播集成点：击败广播 =====
        local szCustomContent = LuaCustomBroadcastGetContent(nMudActor, CB_TRIGGER_KILL_PLAYER, CB_KILL_SUBTYPE_BEATDOWN)
        if szCustomContent then
            -- 有自定义广播，使用 MSG_CHAT_CUSTOMBROADCAST_NOTIFY 发送
            local szFormatted = FormatKillBroadcastContent(szCustomContent, {
                szKillerName = szMudName,
                szDeadName = szLoserName,
                nKillerFaceID = nMudFaceId,
                nDeadFaceID = nLoserFaceId,
                szTipsDi = szTipsDi,
                nKillNumber = nKillNumber,
            })
            -- 统一使用 SendCustomBroadcastNotify 发送自定义广播
            SendCustomBroadcastNotify(dwWorldID, CB_TRIGGER_KILL_PLAYER, nMudDBID, szFormatted)
        else
            -- 无自定义广播，使用原系统广播
            local runStr = string.format("ZC_ShowBeatDown('%s', %d, '%s', %d, '%s')", 
                szMudName, nMudFaceId, szLoserName, nLoserFaceId, szTipsDi)
            AllClientRunScript(nZoneID, runStr)
        end
    end
    
    -- 连胜广播（纯客户端显示，不涉及服务器广播，保持原逻辑）
    if pMapInfo.bShowWinTips then
        ClientRunScript(nMudActor, "ZC_ShowSerialWin(" .. nKillNumber .. ")")
    end
    
    -- 终结世界广播
    if pMapInfo.bShowWroldEndChopTips then
        -- ===== 自定义广播集成点：终结广播 =====
        local szCustomContent = LuaCustomBroadcastGetContent(nMudActor, CB_TRIGGER_KILL_PLAYER, CB_KILL_SUBTYPE_BREAK_CHOP)
        if szCustomContent then
            -- 有自定义广播，使用 MSG_CHAT_CUSTOMBROADCAST_NOTIFY 发送
            local szFormatted = FormatKillBroadcastContent(szCustomContent, {
                szKillerName = szMudName,
                szDeadName = GetActorName(nDieActor),
                nKillNumber = EvenKill_GetKillNumber(nDieActor),
            })
            -- 统一使用 SendCustomBroadcastNotify 发送自定义广播
            SendCustomBroadcastNotify(dwWorldID, CB_TRIGGER_KILL_PLAYER, nMudDBID, szFormatted)
        else
            -- 无自定义广播，使用原系统广播
            EvenKill_WorldBroadcast(2, nDieActor, nMudActor)
        end
    end
    
    -- 连斩数量为2以上才开始显示
    if nKillNumber <= 1 then
        return
    end

    -- 连斩普通广播
    if gNeedSerialChop[nKillNumber] and nKillNumber <= gEvenKillCfg.nMaxSerialChopNum and nTipsType and NumberAnd(nTipsType, 2) then
        local nChopTipsID = gNeedSerialChop[nKillNumber]
        
        -- ===== 自定义广播集成点：连斩普通广播 =====
        local szCustomContent = LuaCustomBroadcastGetContent(nMudActor, CB_TRIGGER_KILL_PLAYER, CB_KILL_SUBTYPE_SERIAL_CHOP)
        if szCustomContent then
            -- 有自定义广播，使用 MSG_CHAT_CUSTOMBROADCAST_NOTIFY 发送
            local szFormatted = FormatKillBroadcastContent(szCustomContent, {
                szKillerName = szMudName,
                nKillerFaceID = nMudFaceId,
                nKillNumber = nKillNumber,
                nChopTipsID = nChopTipsID,
                szTipsDi = szTipsDi,
            })
            -- 统一使用 SendCustomBroadcastNotify 发送自定义广播
            SendCustomBroadcastNotify(dwWorldID, CB_TRIGGER_KILL_PLAYER, nMudDBID, szFormatted)
        else
            -- 无自定义广播，使用原系统广播
            local runStr = string.format("ZC_ShowSerialChop('%s', %d, %d, %d, '%s')", 
                szMudName, nMudFaceId, nKillNumber, nChopTipsID, szTipsDi)
            AllClientRunScript(nZoneID, runStr)
        end
    end
    
    -- 连斩世界广播
    if pMapInfo.bShowWroldChopTips then
        -- ===== 自定义广播集成点：连斩世界广播 =====
        local szCustomContent = LuaCustomBroadcastGetContent(nMudActor, CB_TRIGGER_KILL_PLAYER, CB_KILL_SUBTYPE_WORLD_CHOP)
        if szCustomContent then
            -- 有自定义广播，使用 MSG_CHAT_CUSTOMBROADCAST_NOTIFY 发送
            local szMapName = GetMapName(nMapId)
            local szFormatted = FormatKillBroadcastContent(szCustomContent, {
                szKillerName = szMudName,
                szMapName = szMapName,
                nKillNumber = nKillNumber,
            })
            -- 统一使用 SendCustomBroadcastNotify 发送自定义广播
            SendCustomBroadcastNotify(dwWorldID, CB_TRIGGER_KILL_PLAYER, nMudDBID, szFormatted)
        else
            -- 无自定义广播，使用原系统广播
            EvenKill_WorldBroadcast(1, nDieActor, nMudActor)
        end
    end
end

-- 格式化击杀广播内容
-- @param szTemplate: 广播模板字符串
-- @param tContext: 上下文参数表
function FormatKillBroadcastContent(szTemplate, tContext)
    local szResult = szTemplate
    -- 替换占位符
    szResult = string.gsub(szResult, "{killer}", tContext.szKillerName or "")
    szResult = string.gsub(szResult, "{dead}", tContext.szDeadName or "")
    szResult = string.gsub(szResult, "{map}", tContext.szMapName or "")
    szResult = string.gsub(szResult, "{killnum}", tostring(tContext.nKillNumber or 0))
    return szResult
end
```

##### 3.5.3.5 Lua导出函数说明

击杀广播复用登录广播相同的接口，无需新增：

```cpp
// GameEntityAPI.h - 已有接口

// 获取广播内容（支持子类型）
const char* LuaCustomBroadcastGetContent(int nActor, int nTypeID, int nSubType);

// 已有接口 - 用于 SendCustomBroadcastNotify
void worldBroadcastCustomNotify(int nWorldID, int nSenderDBID, int nTypeID, 
                                 int nTipType, int nPos, const char* szText);
```

**注意**：击杀广播直接在场景服本地处理，不需要跨服通信，因此不需要调用 `ZoneServerBroadcast`。
```

#### 3.5.4 复活广播集成

复活广播在场景服本地触发，使用 `CreateActorReliveTrigger` 创建复活触发器。

在 `CustomBroadcastServer.lua` 中实现：

```lua
--------------------------------------- 复活广播 Begin ---------------------------------------

-- 复活触发器ID
gCustomBroadcastReliveTrigger = nil

-- 复活触发器回调函数
-- @param actorUID: 玩家UID
-- @param zoneID: 场景ID
-- @param bNormalMode: 复活模式（0=非正常复活，非0=正常复活）
function CustomBroadcast_OnActorRelive(actorUID, zoneID, bNormalMode)
    -- 转换UID为ActorID
    local nActor = UID2Serial(actorUID)
    if not nActor or nActor <= 0 then
        return 0,0,0,0,0
    end
    
    -- 只处理正常复活（回城复活）
    -- bNormalMode: 0=原地复活/非正常复活，非0=正常复活/回城复活
    if bNormalMode == 0 then
        return 0,0,0,0,0
    end
    
    -- 获取玩家DBID
    local dwDBID = UID2DBID(actorUID)
    if not dwDBID or dwDBID <= 0 then
        return 0,0,0,0,0
    end
    
    -- 获取自定义广播内容
    local szContent = LuaCustomBroadcastGetContent(nActor, CB_TRIGGER_RELIVE)
    
    if szContent then
        -- 有幻化，使用自定义广播
        local sPlayerName = GetPlayerName(nActor) or ""
        local szFormatted = FormatReliveBroadcastContent(szContent, sPlayerName)
        
        -- 发送广播（zoneID 即为 WorldID）
        SendCustomBroadcastNotify(zoneID, CB_TRIGGER_RELIVE, dwDBID, szFormatted)
    end
    -- 无幻化时不处理，走原系统逻辑
    
    return 0,0,0,0,0
end

-- 格式化复活广播内容
-- @param szTemplate: 广播模板
-- @param sPlayerName: 玩家名称
-- @return: 格式化后的广播内容
function FormatReliveBroadcastContent(szTemplate, sPlayerName)
    local szResult = szTemplate
    szResult = string.gsub(szResult, "{name}", sPlayerName)
    return szResult
end

-- 创建复活触发器
function CustomBroadcast_CreateReliveTrigger()
    if gCustomBroadcastReliveTrigger then
        -- 已存在，先删除
        DeleteTrigger(gCustomBroadcastReliveTrigger)
        gCustomBroadcastReliveTrigger = nil
    end
    
    -- 创建全局触发器，监听所有玩家复活（actor=0）
    gCustomBroadcastReliveTrigger = CreateActorReliveTrigger("CustomBroadcast_OnActorRelive", 0, false)
    
    if not gCustomBroadcastReliveTrigger or gCustomBroadcastReliveTrigger == 0 then
        LogWrite("[CustomBroadcast] 创建复活触发器失败")
    end
end

-- 初始化复活广播功能
function CustomBroadcast_InitReliveBroadcast()
    CustomBroadcast_CreateReliveTrigger()
end

-- 在服务器启动时初始化
CustomBroadcast_InitReliveBroadcast()

--------------------------------------- 复活广播 End ---------------------------------------
```

### 3.6 场景服处理

#### 3.6.1 接收函数实现

在场景服Lua中定义接收函数：

```lua
-- Bin/Server/Data/Lua/CustomBroadcast/CustomBroadcastServer.lua

-- 接收社交服的自定义广播查询请求
function OnCustomBroadcastQuery(strMsg)
    local tData = stringToTable(strMsg)
    local dwPDBID = tData.dwPDBID
    local dwTypeID = tData.dwTypeID
    local dwWorldID = tData.dwWorldID
    
    -- 根据DBID获取玩家序列号
    local nActor = DBID2Serial(dwPDBID)
    if not nActor or nActor == 0 then
        -- 玩家不在线，无法广播
        return
    end
    
    -- 获取自定义广播内容
    local szContent = LuaCustomBroadcastGetContent(nActor, dwTypeID)
    
    if szContent then
        -- 有幻化，使用自定义广播
        local szFormatted = FormatCustomBroadcastContent(szContent, tData)
        SendCustomBroadcastNotify(dwWorldID, dwTypeID, dwPDBID, szFormatted)
    else
        -- 无幻化，使用原系统广播
        ExecuteOriginalBroadcast(tData)
    end
end

-- 格式化广播内容
function FormatCustomBroadcastContent(szTemplate, tData)
    -- 获取玩家信息
    local nActor = DBID2Serial(tData.dwPDBID)
    local sName = tData.sName or GetActorName(nActor)
    local nLevel = GetActorLevel(nActor)
    
    -- 替换占位符
    local szResult = szTemplate
    szResult = string.gsub(szResult, "%%1", sName)          -- %1 = 玩家名
    szResult = string.gsub(szResult, "%%2", tostring(nLevel)) -- %2 = 等级
    
    -- 根据类型替换其他参数
    if tData.dwTypeID == CB_TRIGGER_ENTER_MAP then
        szResult = string.gsub(szResult, "%%3", tData.sMapName or "")
    elseif tData.dwTypeID == CB_TRIGGER_KILL_PLAYER then
        szResult = string.gsub(szResult, "%%3", tData.sTargetName or "")
    elseif tData.dwTypeID == CB_TRIGGER_LOGIN then
        -- 登录广播可能需要排名信息
        if tData.nRank then
            -- 使用原系统的排名广播
            local gPersonRankBroadCfg = {
                [1] = { sTitle = _GT("武林至尊"), sRank = _GT("一"), sColor = "#fc3535" },
                [2] = { sTitle = _GT("一代宗师"), sRank = _GT("二"), sColor = "#ff51fd" },
                [3] = { sTitle = _GT("江湖豪侠"), sRank = _GT("三"), sColor = "#ff51fd" },
            }
            local tTitle = gPersonRankBroadCfg[tData.nRank]
            if tTitle then
                szResult = string.gsub(szResult, "%%4", tTitle.sTitle)
            end
        end
    end
    
    return szResult
end

-- 发送自定义广播通知（使用新消息）
function SendCustomBroadcastNotify(dwWorldID, dwTypeID, dwSenderDBID, szText)
    -- 广播位置：屏幕顶部广告栏 + 聊天窗口 + 主界面聊天
    local dwPos = InfoPos_ScreenTopAD + InfoPos_ChatWindow + InfoPos_MainChat
    
    -- 调用 C++ 导出接口发送自定义广播通知
    worldBroadcastCustomNotify(dwWorldID, dwSenderDBID, dwTypeID, TipType_SystemTips, dwPos, szText)
end

-- 执行原系统广播
function ExecuteOriginalBroadcast(tData)
    -- 根据类型调用原系统广播逻辑
    if tData.dwTypeID == CB_TRIGGER_LOGIN then
        -- 原登录广播逻辑
        local gPersonRankBroadCfg = {
            [1] = { sTitle = _GT("武林至尊"), sRank = _GT("一"), sColor = "#fc3535" },
            [2] = { sTitle = _GT("一代宗师"), sRank = _GT("二"), sColor = "#ff51fd" },
            [3] = { sTitle = _GT("江湖豪侠"), sRank = _GT("三"), sColor = "#ff51fd" },
        }
        local tTitle = gPersonRankBroadCfg[tData.nRank]
        if tTitle then
            local msg = StrsCat(_GT("%1,<color=%2>战力排名第%3的</color><color=#C59502>[%4]</color>上线了，快来和他一起组队吧！！"), 
                tTitle.sTitle, tTitle.sColor, tTitle.sRank, tData.sName)
            worldBroadcastSystemTipsById(tData.dwWorldID, TipType_SystemTips, 0, 
                ChatChannel_System, InfoPos_ScreenTopAD + InfoPos_ChatWindow + InfoPos_MainChat, msg)
        end
    end
end
```

## 4. 文件修改清单

### 4.1 需要修改的文件

| 文件路径 | 修改内容 |
|---------|---------|
| `CommonMsg/CustomBroadcastDef.h` | 新增 `ECustomBroadcastTriggerType`、`ECustomBroadcastQueryResult`、`ECustomBroadcastKillSubType` 枚举 |
| `CommonMsg/DChatMessage.h` | 新增 `MSG_CHAT_CUSTOMBROADCAST_NOTIFY` 消息ID和 `SMsgChatCustomBroadcastNotify` 结构体；**新增 `ChatMsg_BroadcastCustomNotify_Data` 枚举值** |
| `Server/ChatServer/Include/IChatServer.h` | 新增 `worldBroadcastCustomNotify()` 接口方法 |
| `Server/ChatServer/Src/ChatServer.h` | 新增 `worldBroadcastCustomNotify()` 方法声明 |
| `Server/ChatServer/Src/ChatServer.cpp` | 实现 `worldBroadcastCustomNotify()` 方法（**跨服分支使用 `ChatMsg_BroadcastCustomNotify_Data`**） |
| `Social/ChatService/Src/ChatService.h` | **新增 `broadcastCustomNotifyToClients()` 方法声明** |
| `Social/ChatService/Src/ChatService.cpp` | **新增 `case ChatMsg_BroadcastCustomNotify_Data` 处理；新增 `broadcastCustomNotifyToClients()` 实现** |
| `Server/CustomBroadcastServer/Include/ICustomBroadcastServer.h` | 新增 `GetBroadcastContent()` 接口方法（支持子类型） |
| `Server/CustomBroadcastServer/Src/CustomBroadcastPart.h` | 新增 `GetBroadcastContent()` 方法声明 |
| `Server/CustomBroadcastServer/Src/CustomBroadcastPart.cpp` | 实现 `GetBroadcastContent()` 方法 |
| `Server/LuaServer/Src/GameEntityAPI.h` | 新增 `LuaCustomBroadcastGetContent()` 声明 |
| `Server/LuaServer/Src/GameEntityAPI.cpp` | 实现 `LuaCustomBroadcastGetContent()` |
| `BinPublic/Social/Data/Lua/Misc/SocialOrderData.lua` | 修改 `PersonPowerLoginBroad_Social` 函数（仅登录广播需要跨服） |
| `Bin/Server/Data/Lua/CustomBroadcast/CustomBroadcastServer.lua` | 新增 `OnCustomBroadcastQuery`、`SendCustomBroadcastNotify`、进图广播、击杀广播、复活广播相关函数 |
| `Bin/Server/Data/Lua/EvenKill/EvenKill.lua` | 修改 `EvenKill_DealWithBroadcast` 函数，集成自定义广播 |

### 4.2 需要修改的配置文件

| 文件路径 | 修改内容 |
|---------|---------|
| `BinPublic/Server/Data/Scp/ZoneMatron.csv` | 新增 `nCustomBroadcastCD` 字段（进图广播冷却时间） |
| `Bin/Server/Data/Scp/ZoneMatron.csv` | 新增 `nCustomBroadcastCD` 字段（进图广播冷却时间） |
| `BinPublic/Server/Data/Scp/CustomBroadcast.csv` | 新增 `nBroadcastCD` 字段（广播冷却时间） |
| `Bin/Server/Data/Scp/CustomBroadcast.csv` | 新增 `nBroadcastCD` 字段（广播冷却时间） |

### 4.3 需要修改的结构体定义

| 文件路径 | 修改内容 |
|---------|---------|
| `CommonMsg/CustomBroadcastDef.h` | `SCustomBroadcastSubTypeScheme` 新增 `nBroadcastCD` 字段 |
| `CommonMsg/CustomBroadcastDef.h` | 新增 `CB_QUERY_IN_COOLDOWN` 返回码 |

### 4.4 新增的Lua函数

#### 4.4.1 CustomBroadcastServer.lua 新增函数

| 函数名 | 功能说明 |
|--------|---------|
| `SendCustomBroadcastNotify` | 统一广播发送函数，封装 MSG_CHAT_CUSTOMBROADCAST_NOTIFY |
| `OnCustomBroadcastQuery` | 接收社交服跨服调用（仅登录广播） |
| `CustomBroadcast_CanEnterMapBroadcast` | 检查是否可以进行进图广播（CD检查） |
| `CustomBroadcast_RecordEnterMapBroadcast` | 记录进图广播时间 |
| `CustomBroadcast_OnEnterZone` | 进图触发器回调函数 |
| `FormatEnterMapBroadcastContent` | 格式化进图广播内容 |
| `CustomBroadcast_CreateEnterZoneTrigger` | 创建进图触发器 |
| `CustomBroadcast_InitEnterMapBroadcast` | 初始化进图广播功能 |
| `FormatKillBroadcastContent` | 格式化击杀广播内容 |
| `CustomBroadcast_OnActorRelive` | 复活触发器回调函数 |
| `FormatReliveBroadcastContent` | 格式化复活广播内容 |
| `CustomBroadcast_CreateReliveTrigger` | 创建复活触发器 |
| `CustomBroadcast_InitReliveBroadcast` | 初始化复活广播功能 |

#### 4.4.2 EvenKill.lua 修改说明

修改 `EvenKill_DealWithBroadcast` 函数，在以下位置集成自定义广播：
1. 击败广播（`CB_KILL_SUBTYPE_BEATDOWN`）
2. 终结世界广播（`CB_KILL_SUBTYPE_BREAK_CHOP`）
3. 连斩普通广播（`CB_KILL_SUBTYPE_SERIAL_CHOP`）
4. 连斩世界广播（`CB_KILL_SUBTYPE_WORLD_CHOP`）

## 4.5. 数据库设计说明

### 4.5.1 CD时间戳字段

**重要说明**：`dwLastUpdateTime` 字段**已经存在**于 `SCustomBroadcastActiveSubTypeData` 结构体中（[CustomBroadcastDef.h:57](d:\LW20170101\CommonMsg\CustomBroadcastDef.h#L57)）：

```cpp
struct SCustomBroadcastActiveSubTypeData
{
    DWORD dwGroupID;              // 所属组ID
    DWORD dwTypeID;               // 类型ID
    DWORD dwLevel;
    DWORD dwRemainCustomTimes;    // 剩余可自定义内容次数
    tchar szCustomContent[MAX_CUSTOMBROADCAST_CONTENT_LEN];
    DWORD dwLastUpdateTime;       // 最近一次广播时间 ← 已存在！
    BYTE bIsMorph;                // 是否处于幻化状态
};
```

**字段说明**：
- **用途**：记录每个子类型最近一次广播的时间戳，用于CD判断
- **更新时机**：每次成功广播后更新为当前时间戳（`time(NULL)`）
- **持久化**：通过 `SCustomBroadcastDBData` 的变长序列化自动保存到数据库
- **初始值**：首次激活子类型时初始化为0

### 4.5.2 数据存储机制

**存储结构**：`SCustomBroadcastDBData`（[CustomBroadcastDef.h:66-78](d:\LW20170101\CommonMsg\CustomBroadcastDef.h#L66)）

```cpp
// 数据库数据 - 只存储有激活的组和子类型
struct SCustomBroadcastDBData
{
    DWORD dwGroupCount;                                          // 已激活的组数量
    SCustomBroadcastGroupData groups[MAX_CUSTOMBROADCAST_GROUP]; // 组信息
    DWORD dwSubTypeCount;                                        // 已激活的子类型总数
    SCustomBroadcastActiveSubTypeData subTypes[MAX_CUSTOMBROADCAST_SUBTYPE]; // 子类型信息（包含dwLastUpdateTime）
};
```

**序列化格式**（[CustomBroadcastPart.cpp:308-353](d:\LW20170101\Server\CustomBroadcastServer\Src\CustomBroadcastPart.cpp#L308)）：

```
数据库二进制格式（变长）：
┌────────────────┬────────────────┬─────────────────────┬──────────────────────────┐
│ dwGroupCount   │ dwSubTypeCount │ 组数据数组           │ 子类型数据数组            │
│ (4字节)        │ (4字节)        │ (变长)              │ (变长，包含dwLastUpdateTime)│
└────────────────┴────────────────┴─────────────────────┴──────────────────────────┘
```

**关键点**：
- **变长存储**：只保存已激活的组和子类型，节省数据库空间
- **自动序列化**：`ExportDBContext` 方法负责将 `m_DBData` 序列化为二进制流
- **包含CD字段**：`dwLastUpdateTime` 作为 `SCustomBroadcastActiveSubTypeData` 的一部分自动保存

### 4.5.3 不需要修改数据库

**重要结论**：本功能**不需要修改数据库表结构或存储过程**，原因如下：

1. **字段已存在**：`dwLastUpdateTime` 已经在 `SCustomBroadcastActiveSubTypeData` 结构体中定义
2. **自动序列化**：现有的 `ExportDBContext` 方法会将整个 `m_DBData`（包括 `dwLastUpdateTime`）序列化到数据库
3. **变长格式兼容**：字段在结构体内部，不会破坏现有数据格式

### 4.5.4 老数据兼容性

**场景**：老玩家数据中 `dwLastUpdateTime` 为0或未初始化

**处理策略**：

```cpp
// CustomBroadcastPart.cpp - GetBroadcastContent 方法
int CCustomBroadcastPart::GetBroadcastContent(int nTypeID, char* szContentOut, int nMaxLen)
{
    // ... 查找激活数据

    // CD检查
    if (nTypeID != CB_TRIGGER_ENTER_MAP)
    {
        const SCustomBroadcastSubTypeScheme* pScheme =
            CCustomBroadcastScheme::getInstance().GetSubTypeScheme(dwFoundGroupID, dwTargetTypeID);

        if (pScheme && pScheme->nBroadcastCD > 0)
        {
            DWORD dwCurTime = (DWORD)time(NULL);
            DWORD dwLastTime = pActiveData->dwLastUpdateTime;

            // 兼容处理：dwLastTime=0 表示首次广播，跳过CD检查
            if (dwLastTime > 0 && (dwCurTime - dwLastTime < pScheme->nBroadcastCD))
            {
                return CB_QUERY_IN_COOLDOWN;
            }
        }
    }

    // ... 返回广播内容

    // 更新时间戳（包括首次广播）
    pActiveData->dwLastUpdateTime = (DWORD)time(NULL);
    return CB_QUERY_HAS_CUSTOM;
}
```

**兼容性保证**：
- `dwLastUpdateTime == 0`：首次广播，无CD限制
- `dwLastUpdateTime > 0`：后续广播，正常进行CD检查
- 第一次广播后自动更新时间戳，后续正常工作

## 4.6. 击杀广播子类型说明

### 4.6.1 子类型与配置的关系

**重要说明**：击杀广播的5个子类型（击败、连胜、终结、连斩普通、连斩世界）共用同一个 `dwTypeID=3` 的配置：

| 子类型枚举 | 值 | 说明 | 配置项 |
|-----------|---|------|--------|
| `CB_KILL_SUBTYPE_BEATDOWN` | 1 | 击败广播 | 共用 `dwTypeID=3` 的配置 |
| `CB_KILL_SUBTYPE_SERIAL_WIN` | 2 | 连胜广播 | 共用 `dwTypeID=3` 的配置 |
| `CB_KILL_SUBTYPE_BREAK_CHOP` | 3 | 终结连斩广播 | 共用 `dwTypeID=3` 的配置 |
| `CB_KILL_SUBTYPE_SERIAL_CHOP` | 4 | 连斩普通广播 | 共用 `dwTypeID=3` 的配置 |
| `CB_KILL_SUBTYPE_WORLD_CHOP` | 5 | 连斩世界广播 | 共用 `dwTypeID=3` 的配置 |

**设计理由**：
1. **简化配置**：避免为每个子类型单独配置CD时间和默认内容
2. **统一管理**：所有击杀相关广播使用同一份广播内容和CD控制
3. **灵活格式化**：通过 Lua 的 `FormatKillBroadcastContent` 函数，根据子类型动态替换占位符

**玩家自定义内容**：
- 玩家只需要为 `dwTypeID=3`（击杀广播）设置一份自定义内容
- 该内容会用于所有击杀子类型的广播
- 通过占位符（`{killer}`, `{dead}`, `{map}`, `{killnum}`）实现不同子类型的差异化显示

### 4.6.2 CD控制机制

**击杀广播CD控制**：
- 所有击杀子类型共用同一个CD时间（`CustomBroadcast.csv` 中 `dwTypeID=3` 的 `nBroadcastCD`）
- 任意子类型触发后，更新 `dwLastUpdateTime`
- CD期间，所有击杀子类型的广播都会被抑制

**示例场景**：
```
时间点 0s: 玩家A击败玩家B → 触发击败广播 → 更新 dwLastUpdateTime=0
时间点 5s: 玩家A达成3连斩 → CD未到(5s < 600s) → 不触发连斩广播
时间点 601s: 玩家A再次击败玩家C → CD已过(601s >= 600s) → 触发击败广播
```

## 4.7. 进图广播CD控制机制说明

### 4.7.1 两层CD控制

进图广播采用**双层CD控制机制**：

**第一层：配置层CD（ZoneMatron.csv）**
- 字段：`nCustomBroadcastCD`
- 作用：控制某个地图是否允许进图广播，以及CD时间
- 配置值：
  - `0`：该地图不允许进图广播
  - `> 0`：允许进图广播，CD时间为配置值（秒）

**第二层：Lua缓存层CD（gCustomBroadcastEnterMapCD）**
- 数据结构：`{ [dbid_mapid] = last_broadcast_time }`
- 作用：记录玩家在每个地图的最后广播时间
- 生命周期：服务器运行期间保持，重启后清空

### 4.7.2 CD判断流程

```
玩家进入地图MapA
    │
    ▼
查询 ZoneMatron.csv 获取 nCustomBroadcastCD
    │
    ├─→ = 0   → 该地图不允许广播 → 返回
    │
    ▼
    > 0   → 继续检查Lua缓存层
    │
    ▼
构造缓存Key: "dbid_mapid"
    │
    ▼
查询 gCustomBroadcastEnterMapCD[key]
    │
    ├─→ nil        → 无记录，允许广播
    │
    ├─→ 有记录     → 计算时间差
    │      │
    │      ├─→ 时间差 >= nCustomBroadcastCD → 允许广播
    │      └─→ 时间差 < nCustomBroadcastCD  → CD未到，拒绝广播
    │
    ▼
允许广播 → 记录当前时间到缓存
```

### 4.7.3 缓存清理策略

**问题**：`gCustomBroadcastEnterMapCD` 是全局表，可能无限增长导致内存泄漏

**解决方案**：定时清理过期数据

```lua
-- CustomBroadcastServer.lua

-- 缓存清理配置
CUSTOM_BROADCAST_CACHE_CLEANUP_INTERVAL = 3600  -- 每小时清理一次
CUSTOM_BROADCAST_CACHE_MAX_AGE = 86400          -- 保留24小时内的记录

-- 最后清理时间
gCustomBroadcastCacheLastCleanup = 0

-- 清理过期缓存
function CustomBroadcast_CleanupEnterMapCache()
    local nCurTime = os.time()

    -- 检查是否需要清理
    if nCurTime - gCustomBroadcastCacheLastCleanup < CUSTOM_BROADCAST_CACHE_CLEANUP_INTERVAL then
        return
    end

    -- 清理24小时前的记录
    local nExpireTime = nCurTime - CUSTOM_BROADCAST_CACHE_MAX_AGE
    local nCleanedCount = 0

    for key, lastTime in pairs(gCustomBroadcastEnterMapCD) do
        if lastTime < nExpireTime then
            gCustomBroadcastEnterMapCD[key] = nil
            nCleanedCount = nCleanedCount + 1
        end
    end

    gCustomBroadcastCacheLastCleanup = nCurTime

    if nCleanedCount > 0 then
        TraceLn(0, _NGT("[CustomBroadcast] 清理进图广播缓存，删除 %d 条过期记录"), nCleanedCount)
    end
end

-- 在进图广播检查时调用清理
function CustomBroadcast_OnEnterZone(nActor, nDBID, nType, nMapID, nZoneID, nActorNum)
    -- 定期清理缓存
    CustomBroadcast_CleanupEnterMapCache()

    -- ... 原有逻辑
end
```

### 4.7.4 为什么进图广播不入库？

**原因**：
1. **性能考虑**：进图操作非常频繁，每次都写数据库会严重影响性能
2. **CD容忍度高**：进图广播CD被绕过的影响较小（玩家通过重新登录绕过CD）
3. **地图维度**：进图CD是按"玩家+地图"维度的，数据量巨大，不适合持久化

**其他广播类型为什么入库**？
- 登录广播：频率很低（玩家登录时触发），CD严格（排名广播不应被频繁绕过）
- 击杀广播：频率中等，CD严格（PVP广播具有竞技性质）
- 复活广播：频率中等，CD严格（复活广播具有提示作用）

## 5. 数据流程

### 5.1 登录广播完整流程

```
1. 玩家登录，社交服触发登录事件
         │
         ▼
2. SocialOrderData.lua: PersonPowerLoginBroad_Social()
   - 检查战力排名
   - 构造 tData = {dwPDBID, dwTypeID=1, ...}
   - strMsg = tableToString(tData)
   - ZoneServerBroadcast("OnCustomBroadcastQuery", nil, strMsg)
         │
         ▼
3. 场景服收到Lua调用
   - tData = stringToTable(strMsg)
   - nActor = DBID2Serial(tData.dwPDBID)
   - szContent = LuaCustomBroadcastGetContent(nActor, 1)
         │
         ├──────────────────────────────────────┐
         │                                      │
         ▼                                      ▼
4a. 无幻化 (返回 nil)                    4b. 有幻化 (返回内容)
    │                                      │
    ▼                                      ▼
5a. ExecuteOriginalBroadcast()          5b. FormatCustomBroadcastContent()
    使用原系统排名广播                     FormatCustomBroadcastContent()
                                          SendCustomBroadcastNotify()
```

### 5.2 调用时序图

#### 5.2.1 登录广播（跨服通信）

```
┌──────────┐     ┌──────────┐     ┌──────────┐     ┌──────────┐
│ 登录事件  │     │  社交服  │     │  场景服  │     │  客户端  │
└────┬─────┘     └────┬─────┘     └────┬─────┘     └────┬─────┘
     │                │                │                │
     │  登录触发       │                │                │
     │───────────────>│                │                │
     │                │                │                │
     │                │ ZoneServer     │                │
     │                │ Broadcast      │                │
     │                │ ("OnCustom...")│                │
     │                │───────────────>│                │
     │                │                │                │
     │                │                │ 查询部件       │
     │                │                │ GetBroadcast   │
     │                │                │ Content()      │
     │                │                │                │
     │                │                │ MSG_CHAT_      │
     │                │                │ CUSTOMBROADCAST│
     │                │                │───────────────>│
     │                │                │                │
     │                │                │                │ 显示广播
```

#### 5.2.2 进图/击杀/复活广播（本地触发）

```
┌──────────┐     ┌──────────┐     ┌──────────┐
│ 事件触发  │     │  场景服  │     │  客户端  │
└────┬─────┘     └────┬─────┘     └────┬─────┘
     │                │                │
     │  进图/击杀/复活 │                │
     │───────────────>│                │
     │                │                │
     │                │ 查询部件       │
     │                │ GetBroadcast   │
     │                │ Content()      │
     │                │                │
     │                │ MSG_CHAT_      │
     │                │ CUSTOMBROADCAST│
     │                │───────────────>│
     │                │                │
     │                │                │ 显示广播
```

## 6. 测试方案

### 6.1 单元测试

```cpp
// 测试部件查询接口
void TestGetBroadcastContent()
{
    // 测试无幻化情况
    // 测试有自定义内容情况
    // 测试使用默认内容情况
}
```

### 6.2 集成测试

1. **登录广播测试（跨服）**
   - 玩家未幻化登录广播 → 使用原系统广播
   - 玩家幻化登录广播且有自定义内容 → 显示自定义内容
   - 玩家幻化登录广播但无自定义内容 → 显示配置默认内容

2. **进图广播测试（本地）**
   - 玩家进入允许进图广播的地图 → 触发自定义广播检查
   - 玩家进入不允许进图广播的地图 → 不触发广播
   - CD时间未到 → 不触发广播

3. **击杀广播测试（本地）**
   - 击败玩家 → 触发击败广播
   - 连胜达到条件 → 触发连胜广播
   - 终结连斩 → 触发终结广播
   - 连斩达到条件 → 触发连斩广播

4. **复活广播测试（本地）**
   - 玩家复活 → 触发复活广播检查

5. **跨服通信测试（仅登录）**
   - 验证社交服 `ZoneServerBroadcast` 正确调用
   - 验证场景服 `OnCustomBroadcastQuery` 正确接收
   - 验证广播消息正确发送到客户端

### 6.3 边界测试

1. 玩家离线时发送查询请求 → 不广播
2. 部件不存在 → 使用原系统广播
3. 参数为空 → 正确处理

## 7. 注意事项

### 7.1 ZoneServerBroadcast 限制

- 参数最多8个，超过请使用 `tableToString` 序列化
- 会广播到所有场景服，场景服需要自行判断玩家是否在本服

### 7.2 参数传递

- 使用 `tableToString` 和 `stringToTable` 进行复杂数据传递
- 确保 `dwPDBID` 正确，用于获取玩家

### 7.3 性能考虑

- 查询接口使用内存遍历，效率可控
- 避免频繁的字符串格式化操作

### 7.3 性能优化

#### 7.3.1 部件查询优化

**当前实现**：
```cpp
// 遍历所有组和子类型查找匹配项
for (DWORD i = 0; i < m_DBData.dwGroupCount && i < MAX_CUSTOMBROADCAST_GROUP; ++i)
{
    for (DWORD j = 0; j < m_DBData.dwSubTypeCount && j < MAX_CUSTOMBROADCAST_SUBTYPE; ++j)
    {
        // 匹配逻辑
    }
}
```

**性能分析**：
- **时间复杂度**：O(n*m)，其中 n=组数量，m=子类型数量
- **最坏情况**：`MAX_CUSTOMBROADCAST_GROUP * MAX_CUSTOMBROADCAST_SUBTYPE` 次循环
- **实际影响**：组数量通常≤10，子类型数量≤20，总计≤200次循环，性能可接受

**优化建议**（如果性能成为瓶颈）：
1. **建立索引表**：启动时构建 `map<TypeID, ActiveData*>` 的哈希表，查询O(1)
2. **缓存查询结果**：缓存最近查询的 TypeID 结果，减少重复查询

```cpp
// 优化示例
class CCustomBroadcastPart
{
private:
    // TypeID → ActiveData 的哈希表
    std::unordered_map<DWORD, SCustomBroadcastActiveSubTypeData*> m_mapTypeIDIndex;

    void RebuildIndex()
    {
        m_mapTypeIDIndex.clear();
        for (DWORD i = 0; i < m_DBData.dwGroupCount && i < MAX_CUSTOMBROADCAST_GROUP; ++i)
        {
            DWORD dwGroupID = m_DBData.groups[i].dwGroupID;
            for (DWORD j = 0; j < m_DBData.dwSubTypeCount && j < MAX_CUSTOMBROADCAST_SUBTYPE; ++j)
            {
                SCustomBroadcastActiveSubTypeData& subType = m_DBData.subTypes[j];
                if (subType.dwGroupID == dwGroupID && subType.bIsMorph == 1)
                {
                    m_mapTypeIDIndex[subType.dwTypeID] = &subType;
                }
            }
        }
    }

    int GetBroadcastContent(int nTypeID, char* szContentOut, int nMaxLen)
    {
        // O(1)查询
        auto it = m_mapTypeIDIndex.find((DWORD)nTypeID);
        if (it == m_mapTypeIDIndex.end())
            return CB_QUERY_NO_MORPH;

        SCustomBroadcastActiveSubTypeData* pActiveData = it->second;
        // ... 后续逻辑
    }
};
```

#### 7.3.2 击杀广播性能考虑

**问题场景**：
- PVP地图中，玩家频繁击杀
- 每次击杀调用 `LuaCustomBroadcastGetContent` → C++部件查询 → Lua回调 → 格式化字符串
- 高并发情况下可能影响性能

**优化策略**：

**1. CD预检查**（已实现）
```cpp
// 在C++层先检查CD，CD未到直接返回
if (dwCurTime - dwLastTime < pScheme->nBroadcastCD)
{
    return CB_QUERY_IN_COOLDOWN;
}
```

**2. Lua层提前过滤**
```lua
-- EvenKill.lua 中，在调用 C++ 接口前先检查CD
function EvenKill_ShouldTriggerBroadcast(nActor, dwTypeID)
    -- 本地缓存上次广播时间（可选优化）
    local nLastTime = gKillBroadcastLastTime[nActor] or 0
    local nCurTime = os.time()
    local nCD = 600  -- 从配置读取

    if nCurTime - nLastTime < nCD then
        return false
    end

    return true
end
```

**3. 批量广播优化**（暂不实现，预留）
- 如果同一玩家在短时间内触发多次击杀广播，可以考虑批量合并
- 例如："玩家A在XX地图连续击杀了3名玩家"

#### 7.3.3 进图广播缓存清理

已在 4.7.3 节详细说明：
- 定时清理（每小时）
- 保留24小时内的记录
- 避免内存泄漏

#### 7.3.4 字符串格式化优化

**当前实现**：
```lua
-- 每次都使用 string.gsub 进行替换
szResult = string.gsub(szResult, "{name}", sPlayerName)
szResult = string.gsub(szResult, "{map}", sMapName)
```

**优化建议**：
- 如果广播内容固定（无占位符），可以直接使用原字符串，避免格式化开销
- 缓存常用的格式化结果（如地图名称）

```lua
-- 优化示例
local gMapNameCache = {}

function GetCachedMapName(nMapID)
    if not gMapNameCache[nMapID] then
        gMapNameCache[nMapID] = GetMapName(nMapID) or ""
    end
    return gMapNameCache[nMapID]
end
```

#### 7.3.5 性能监控建议

在关键路径添加性能日志：

```cpp
// CustomBroadcastPart.cpp
int CCustomBroadcastPart::GetBroadcastContent(int nTypeID, char* szContentOut, int nMaxLen)
{
    DWORD dwStartTime = GetTickCount();

    // ... 业务逻辑

    DWORD dwElapsed = GetTickCount() - dwStartTime;
    if (dwElapsed > 10)  // 超过10ms记录日志
    {
        WarningLn(0, _NGT("【CustomBroadcast】查询广播内容耗时过长: %ums, TypeID=%d"), dwElapsed, nTypeID);
    }

    return nResult;
}
```

## 7.4 错误处理策略

### 7.4.1 跨服通信失败处理

**场景**：社交服调用 `ZoneServerBroadcast` 失败

**原因**：
- 场景服未启动或网络故障
- 场景服Lua脚本错误导致 `OnCustomBroadcastQuery` 函数不存在

**处理策略**：
```lua
-- SocialOrderData.lua
function PersonPowerLoginBroad_Social(tData)
    -- ... 前置检查

    -- 调用场景服（带错误处理）
    local bSuccess = ZoneServerBroadcast("OnCustomBroadcastQuery", nil, strMsg)

    if not bSuccess then
        -- 跨服调用失败，降级为原系统广播
        LogWrite("[CustomBroadcast] ZoneServerBroadcast failed, use fallback broadcast")
        ExecuteOriginalLoginBroadcast_Social(tData)
    end
end

-- 降级广播函数
function ExecuteOriginalLoginBroadcast_Social(tData)
    -- 直接使用原系统的登录广播逻辑
    -- ... 原有广播代码
end
```

### 7.4.2 部件数据损坏处理

**场景**：`GetBroadcastContent` 读取到损坏的数据

**原因**：
- 数据库数据异常
- 内存数据被错误修改
- 版本升级导致数据结构不兼容

**处理策略**：
```cpp
int CCustomBroadcastPart::GetBroadcastContent(int nTypeID, char* szContentOut, int nMaxLen)
{
    // 参数验证
    if (!szContentOut || nMaxLen <= 0)
    {
        ErrorLn(0, _NGT("【CustomBroadcast】无效的输出参数"));
        return CB_QUERY_NO_MORPH;
    }

    // 数据完整性检查
    if (m_DBData.dwGroupCount > MAX_CUSTOMBROADCAST_GROUP)
    {
        ErrorLn(0, _NGT("【CustomBroadcast】组数量异常: %u > %u"), m_DBData.dwGroupCount, MAX_CUSTOMBROADCAST_GROUP);
        m_DBData.dwGroupCount = 0;  // 重置为安全值
        return CB_QUERY_NO_MORPH;
    }

    if (m_DBData.dwSubTypeCount > MAX_CUSTOMBROADCAST_SUBTYPE)
    {
        ErrorLn(0, _NGT("【CustomBroadcast】子类型数量异常: %u > %u"), m_DBData.dwSubTypeCount, MAX_CUSTOMBROADCAST_SUBTYPE);
        m_DBData.dwSubTypeCount = 0;
        return CB_QUERY_NO_MORPH;
    }

    // ... 正常逻辑
}
```

### 7.4.3 客户端离线处理

**场景**：发送广播时玩家已掉线

**原因**：
- 网络断开
- 客户端崩溃
- 查询部件数据到发送广播之间玩家离线

**处理策略**：
```cpp
// ChatServer.cpp
void CChatServer::worldBroadcastCustomNotify(...)
{
    if (text == NULL || text[0] == _T('\0'))
    {
        WarningLn(0, _NGT("【CustomBroadcast】广播内容为空"));
        return;
    }

    // 检查WorldID有效性
    if (dwWorldID == 0)
    {
        WarningLn(0, _NGT("【CustomBroadcast】无效的WorldID"));
        return;
    }

    // ... 构造消息

    // 广播消息（内部会处理玩家不在线的情况）
    broadcastToWorld(dwWorldID, MSG_MODULEID_CHAT, MSG_CHAT_CUSTOMBROADCAST_NOTIFY, buff.data(), buff.size());

    // 注意：broadcastToWorld 失败不会抛出异常，直接返回
}
```

### 7.4.4 配置表数据异常处理

**场景**：配置表数据错误

**原因**：
- CD时间配置为负数
- 默认内容为空
- TypeID配置重复

**处理策略**：
```cpp
// CustomBroadcastScheme.cpp
bool CCustomBroadcastScheme::OnReadCustomBroadcast(ICSVReader* pCSVReader)
{
    for (int nRow = 0; nRow < nRecordCount; ++nRow)
    {
        SCustomBroadcastSubTypeScheme scheme;
        // ... 读取字段

        // CD时间验证
        if (scheme.nBroadcastCD < 0)
        {
            WarningLn(0, _NGT("【CustomBroadcast】CD时间配置异常: GroupID=%u, TypeID=%u, CD=%d，已修正为0"),
                scheme.dwGroupID, scheme.dwTypeID, scheme.nBroadcastCD);
            scheme.nBroadcastCD = 0;
        }

        // 默认内容验证
        if (scheme.szDefaultContent[0] == _T('\0'))
        {
            WarningLn(0, _NGT("【CustomBroadcast】默认内容为空: GroupID=%u, TypeID=%u"),
                scheme.dwGroupID, scheme.dwTypeID);
        }

        // TypeID重复检查
        if (m_mapScheme.find(MakeKey(scheme.dwGroupID, scheme.dwTypeID)) != m_mapScheme.end())
        {
            ErrorLn(0, _NGT("【CustomBroadcast】配置项重复: GroupID=%u, TypeID=%u"),
                scheme.dwGroupID, scheme.dwTypeID);
            continue;  // 跳过重复项
        }

        m_mapScheme[MakeKey(scheme.dwGroupID, scheme.dwTypeID)] = scheme;
    }

    return true;
}
```

### 7.4.5 Lua脚本错误处理

**场景**：Lua脚本运行时错误

**原因**：
- 函数不存在
- 参数类型错误
- 除零等运行时异常

**处理策略**：
```lua
-- CustomBroadcastServer.lua

-- 所有导出函数都使用 pcall 包装
function OnCustomBroadcastQuery(strMsg)
    local bSuccess, err = pcall(function()
        -- 原有逻辑
        local tData = stringToTable(strMsg)
        -- ...
    end)

    if not bSuccess then
        LogWrite("[CustomBroadcast] OnCustomBroadcastQuery error: " .. tostring(err))
    end
end

-- 格式化函数也使用 pcall
function FormatCustomBroadcastContent(szTemplate, tData)
    local bSuccess, szResult = pcall(function()
        local szResult = szTemplate
        szResult = string.gsub(szResult, "%%1", tData.sName or "")
        -- ...
        return szResult
    end)

    if bSuccess then
        return szResult
    else
        LogWrite("[CustomBroadcast] FormatCustomBroadcastContent error: " .. tostring(szResult))
        return szTemplate  -- 降级：返回原始模板
    end
end
```

### 7.4.6 错误日志规范

**日志级别**：
- `ErrorLn`：严重错误，导致功能完全失败（如部件不存在、数据库异常）
- `WarningLn`：警告，功能降级（如配置异常、跨服通信失败）
- `TraceLn`：追踪日志，正常业务流程（如广播成功、CD检查）

**日志格式**：
```
[模块名] 操作描述: 详细信息, 关键参数=值
```

**示例**：
```cpp
ErrorLn(0, _NGT("【CustomBroadcast】获取部件失败: ActorID=%d"), nActor);
WarningLn(0, _NGT("【CustomBroadcast】CD未到: TypeID=%d, 剩余=%ds"), dwTypeID, nRemainCD);
TraceLn(0, _NGT("【CustomBroadcast】广播成功: ActorID=%d, TypeID=%d, Content=%s"), nActor, dwTypeID, szContent);
```

## 7.5 向后兼容性

### 7.5.1 客户端版本兼容

**问题**：旧客户端不支持 `MSG_CHAT_CUSTOMBROADCAST_NOTIFY` 消息

**解决方案**：
1. **强制更新**（推荐）：要求客户端必须更新到支持该消息的版本
2. **优雅降级**：服务器检查客户端版本，旧版本使用原系统广播

```cpp
// 优雅降级实现示例
void SendBroadcastWithVersionCheck(IPerson* pPerson, DWORD dwTypeID, const tchar* szContent)
{
    // 获取客户端版本
    DWORD dwClientVersion = pPerson->GetClientVersion();

    if (dwClientVersion >= MIN_VERSION_SUPPORT_CUSTOM_BROADCAST)
    {
        // 新版本：使用自定义广播消息
        SendCustomBroadcastNotify(pPerson->GetGameWorldID(), dwTypeID, pPerson->GetDBID(), szContent);
    }
    else
    {
        // 旧版本：降级为系统广播
        SendSystemBroadcast(pPerson->GetGameWorldID(), szContent);
    }
}
```

### 7.5.2 服务器版本兼容

**场景**：滚动更新（部分服务器先更新，部分服务器后更新）

**问题**：
- 社交服已更新，但场景服未更新 → `ZoneServerBroadcast` 调用的Lua函数不存在
- 场景服已更新，但社交服未更新 → 新功能不会触发

**解决方案**：
1. **功能开关**：通过配置开关控制功能启用
2. **全量更新**：所有服务器同时更新，避免版本不一致

```lua
-- 功能开关示例
ENABLE_CUSTOM_BROADCAST = true  -- 通过配置文件控制

function PersonPowerLoginBroad_Social(tData)
    if not ENABLE_CUSTOM_BROADCAST then
        -- 功能未启用，使用原系统广播
        ExecuteOriginalLoginBroadcast_Social(tData)
        return
    end

    -- 新功能逻辑
    -- ...
end
```

### 7.5.3 数据库兼容

**问题**：老玩家数据没有 `dwLastUpdateTime` 字段

**解决方案**：已在 4.5.5 节说明

```cpp
// 数据加载后检查
bool CCustomBroadcastPart::ImportDBContext(PCBUF data, int len)
{
    // 检查数据长度是否为新版本
    if (len == sizeof(SCustomBroadcastDBData_V1))
    {
        // 旧版本数据，需要升级
        SCustomBroadcastDBData_V1 oldData;
        memcpy(&oldData, data, len);

        // 转换为新版本
        memset(&m_DBData, 0, sizeof(m_DBData));
        // ... 复制旧字段
        // dwLastUpdateTime 初始化为0（首次广播无CD限制）

        TraceLn(0, _NGT("【CustomBroadcast】升级玩家数据: V1 → V2"));
        return true;
    }
    else if (len == sizeof(m_DBData))
    {
        // 新版本数据
        memcpy(&m_DBData, data, len);
        return true;
    }
    else
    {
        ErrorLn(0, _NGT("【CustomBroadcast】数据长度异常: %d"), len);
        return false;
    }
}
```

### 7.5.4 配置表兼容

**问题**：新增字段 `nBroadcastCD`，老配置表没有该列

**解决方案**：
1. **默认值处理**：读取失败时使用默认值
2. **配置表升级脚本**：提供工具批量添加新列

```cpp
// 读取配置时容错
scheme.nBroadcastCD = pCSVReader->GetInt(nRow, nCol++, 0);  // 默认值为0
```

## 7.6 客户端协议说明

### 7.6.1 消息结构详解

**`MSG_CHAT_CUSTOMBROADCAST_NOTIFY` 消息**：

```cpp
struct SMsgChatCustomBroadcastNotify
{
    DWORD   dwSenderDBID;     // 4字节：发送者DBID
    DWORD   dwTypeID;         // 4字节：触发类型ID
    BYTE    byTipsType;       // 1字节：消息类型
    DWORD   dwPos;            // 4字节：消息位置
    int     nCount;           // 4字节：内容长度（字节数）
    tchar   szText[0];        // 变长：广播内容
};
```

**字段详细说明**：

| 字段 | 大小 | 说明 | 客户端用途 |
|------|------|------|-----------|
| `dwSenderDBID` | 4字节 | 发送者玩家DBID | 查询玩家头像、名字、等级等信息，用于展示 |
| `dwTypeID` | 4字节 | 触发类型（1=登录,2=进图,3=击杀,4=复活） | 区分广播类型，展示不同UI样式或特效 |
| `byTipsType` | 1字节 | 消息类型（参考 `SMsgChatSystemTips`） | 控制消息展示方式（弹窗、跑马灯等） |
| `dwPos` | 4字节 | 消息位置标识（屏幕顶部、聊天窗口等） | 控制消息显示位置（可同时显示多个位置） |
| `nCount` | 4字节 | **广播内容的字节长度**（`_tcslen(szText) * sizeof(tchar)`） | 客户端据此读取 `szText` 的长度 |
| `szText` | 变长 | 广播文本内容（UTF-8编码） | 展示给玩家的实际广播内容 |

**重要说明**：
- `nCount` 是**字节数**，不是字符数
- 对于Unicode编码（Windows平台），`nCount = 字符数 * 2`
- 客户端需要根据 `nCount` 正确解析 `szText`

### 7.6.2 客户端处理流程

```cpp
// 客户端伪代码
void OnReceiveCustomBroadcastNotify(PCBUF data, size_t len)
{
    // 1. 解析消息头
    const SMsgChatCustomBroadcastNotify* pMsg = (const SMsgChatCustomBroadcastNotify*)data;

    DWORD dwSenderDBID = pMsg->dwSenderDBID;
    DWORD dwTypeID = pMsg->dwTypeID;
    int nContentLen = pMsg->nCount;

    // 2. 读取变长内容
    const tchar* szText = (const tchar*)(data + sizeof(SMsgChatCustomBroadcastNotify));

    std::wstring strContent;
    strContent.assign(szText, nContentLen / sizeof(tchar));

    // 3. 查询发送者信息
    PlayerInfo senderInfo = QueryPlayerInfo(dwSenderDBID);

    // 4. 根据类型展示不同UI
    switch (dwTypeID)
    {
        case CB_TRIGGER_LOGIN:        // 登录广播
            ShowLoginBroadcast(senderInfo, strContent);
            PlayLoginEffect();
            break;

        case CB_TRIGGER_ENTER_MAP:    // 进图广播
            ShowEnterMapBroadcast(senderInfo, strContent);
            break;

        case CB_TRIGGER_KILL_PLAYER:  // 击杀广播
            ShowKillBroadcast(senderInfo, strContent);
            PlayKillEffect();
            break;

        case CB_TRIGGER_RELIVE:       // 复活广播
            ShowReliveBroadcast(senderInfo, strContent);
            break;

        default:
            // 未知类型，使用通用展示
            ShowGenericBroadcast(strContent);
            break;
    }

    // 5. 根据位置标识显示
    if (pMsg->dwPos & InfoPos_ScreenTopAD)
    {
        // 显示在屏幕顶部跑马灯
        ShowScreenTopMessage(strContent);
    }

    if (pMsg->dwPos & InfoPos_ChatWindow)
    {
        // 显示在聊天窗口
        AddChatMessage(strContent, senderInfo);
    }

    if (pMsg->dwPos & InfoPos_MainChat)
    {
        // 显示在主界面聊天
        AddMainChatMessage(strContent);
    }
}
```

### 7.6.3 客户端UI展示建议

**不同广播类型的UI样式**：

| 广播类型 | 建议展示方式 | 特效 | UI元素 |
|---------|------------|------|--------|
| 登录广播 | 屏幕中央弹窗 + 聊天窗口 | 登录光效、声音提示 | 玩家头像、名字、等级、排名标识 |
| 进图广播 | 聊天窗口 + 屏幕顶部跑马灯 | 无特效或简单过渡 | 玩家头像、地图名称 |
| 击杀广播 | 屏幕中央大号字幕 + 聊天窗口 | 击杀特效、击败音效 | 双方玩家头像、连斩标识 |
| 复活广播 | 聊天窗口 | 无特效 | 玩家头像 |

**示例UI布局**：
```
┌─────────────────────────────────────────┐
│  【登录广播】武林至尊 [玩家名] 上线了！   │  ← 屏幕顶部跑马灯
└─────────────────────────────────────────┘

           ┌──────────────────────┐
           │                      │
           │   [玩家头像]         │
           │   玩家名 Lv.100      │
           │                      │
           │  战力排名第一上线了！ │  ← 屏幕中央弹窗（登录广播）
           │                      │
           │   [确定]             │
           │                      │
           └──────────────────────┘

[聊天窗口]
  系统：武林至尊 [玩家名] 上线了！              ← 聊天记录
```

### 7.6.4 客户端版本要求

**最低版本**：
- 客户端必须支持 `MSG_CHAT_CUSTOMBROADCAST_NOTIFY (ID=32)` 消息
- 建议版本号：`>= 2.0.0`

**版本检查**：
```cpp
// 服务器端
#define MIN_CLIENT_VERSION_CUSTOM_BROADCAST  0x02000000  // 2.0.0

bool IsClientSupportCustomBroadcast(IPerson* pPerson)
{
    DWORD dwClientVersion = pPerson->GetClientVersion();
    return (dwClientVersion >= MIN_CLIENT_VERSION_CUSTOM_BROADCAST);
}
```

### 7.6.5 客户端调试工具

**建议提供GM命令**：
```lua
-- 测试自定义广播
function GM_TestCustomBroadcast(nTypeID, szContent)
    local nActor = GetRequestSerialNo()
    local dwDBID = Serial2DBID(nActor)
    local dwWorldID = GetActorFromGameWorldID(nActor)

    SendCustomBroadcastNotify(dwWorldID, nTypeID, dwDBID, szContent)
end
```

**客户端日志**：
```cpp
// 客户端收到消息时打印日志
LogInfo("[CustomBroadcast] Received: TypeID=%d, Sender=%d, Content=%s",
    dwTypeID, dwSenderDBID, strContent.c_str());
```

## 8. 附录

### 8.1 变更记录

| 版本 | 日期 | 修改人 | 修改内容 |
|------|------|--------|----------|
| v1.0 | 2024-03-30 | AI | 初始版本 |
| v1.1 | 2024-03-30 | AI | 修改为复用现有配置表dwTypeID字段 |
| v1.2 | 2024-03-30 | AI | 简化匹配逻辑，TypeID直接作为触发类型 |
| v1.3 | 2024-03-30 | AI | 修正Lua导出函数风格 |
| v1.4 | 2024-03-30 | AI | 增加跨服通信设计，新增消息定义 |
| v1.5 | 2024-03-30 | AI | 改用ZoneServerBroadcast实现跨服通信 |
| v1.6 | 2024-03-30 | AI | 新增场景服到客户端的广播消息定义(MSG_CHAT_CUSTOMBROADCAST_NOTIFY) |
| v1.7 | 2024-03-30 | AI | 详细说明worldBroadcastCustomNotify接口的IChatServer扩展和实现 |
| v1.8 | 2024-03-30 | AI | 新增进图广播功能设计：ZoneMatron.csv新增CD字段、场景服触发器实现、CD缓存机制 |
| v1.9 | 2024-03-30 | AI | 新增广播CD控制机制：CustomBroadcast.csv新增nBroadcastCD字段、dwLastUpdateTime用于CD判断 |
| v1.10 | 2024-03-30 | AI | 新增进图广播功能设计：EvenKill.lua集成击杀广播，支持击败/连斩/终结等子类型 |
| v1.11 | 2024-03-30 | AI | **重要修正**：修正触发源分类说明，登录广播为跨服触发，进图/击杀/复活为场景服本地触发 |
| v1.12 | 2024-03-30 | AI | 完善复活广播设计：使用 CreateActorReliveTrigger 触发器实现 |
| **v2.0** | **2026-04-02** | **AI** | **重大补充**：新增数据库设计、错误处理、性能优化、客户端协议、向后兼容性共5个章节，完善击杀子类型说明和进图CD机制说明 |
| **v2.1** | **2026-04-03** | **AI** | **Bug修复**：修复 `worldBroadcastCustomNotify` 跨服分支（`dwWorldID!=0`）协议不匹配问题——原先错误复用 `ChatMsg_BroadcastSystemTipsByID` 导致参数数量/类型/语义三重不匹配，消息在社交服被静默丢弃。修复方案：新增专用消息类型 `ChatMsg_BroadcastCustomNotify_Data`，在 `DChatMessage.h` 中注册枚举值，在社交服 `ChatService` 新增对应的 `case` 处理和 `broadcastCustomNotifyToClients()` 转发实现。详见 3.2.5 和 3.2.6 章节 |

### 8.2 参考文档

- `BinPublic/Social/Data/Lua/Wonderland/WonderlandService.lua` - ZoneServerBroadcast使用示例
- `BinPublic/Social/Data/Lua/TownWar/TownWarService.lua` - ZoneServerBroadcast使用示例
- `Bin/Server/Data/Lua/Wonderland/WonderlandServer.lua` - CreateEnterZoneTrigger触发器示例
- `Bin/Server/Data/Lua/huodong/Angerval.lua` - 进图触发器示例
- `Bin/Server/Data/Lua/EvenKill/EvenKill.lua` - 击杀广播实现
- `Server/LuaServer/Src/lua_GameExternAPI.h` - ZoneServerBroadcast实现
- `Server/CustomBroadcastServer/Src/CustomBroadcastPart.cpp` - 部件实现
