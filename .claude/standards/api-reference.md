# API 参考文档

## 目录

- [核心接口](#核心接口)
- [服务器接口](#服务器接口)
- [实体组件接口](#实体组件接口)
- [消息接口](#消息接口)
- [配置接口](#配置接口)
- [工具类接口](#工具类接口)

## 核心接口

### IZoneServiceProvider

服务提供者接口，集中管理所有服务器服务。

**位置**: `Common/ZoneServiceProvider.h`

```cpp
class IZoneServiceProvider {
public:
    // 场景服务器
    virtual IZoneServer* GetZoneServer() = 0;
    virtual IEntityServer* GetEntityServer() = 0;
    virtual IPathFindServer* GetPathFindServer() = 0;
    virtual ILuaServer* GetLuaServer() = 0;
    virtual IFacadeServer* GetFacadeServer() = 0;
    virtual IShareServer* GetShareServer() = 0;
    virtual ICommonServer* GetCommonServer() = 0;

    // 功能服务器
    virtual IBuffServer* GetBuffServer() = 0;
    virtual ISkillServer* GetSkillServer() = 0;
    virtual IChatServer* GetChatServer() = 0;
    virtual IClanServer* GetClanServer() = 0;
    virtual ITaskServer* GetTaskServer() = 0;
    virtual IPetServer* GetPetServer() = 0;
    virtual ITeamServer* GetTeamServer() = 0;

    // 更多服务器接口...
};

// 全局访问点
extern IZoneServiceProvider* gZoneServiceProvider;
```

**使用示例**:
```cpp
// 获取寻路服务
IPathFindServer* pPathFindServer = gZoneServiceProvider->GetPathFindServer();
if (pPathFindServer) {
    pPathFindServer->FindPath(startPos, endPos, callback);
}
```

## 服务器接口

### IZoneServer

场景服务器主接口。

**位置**: `Common/IZoneServer.h`

```cpp
class IZoneServer : public IServer {
public:
    // 场景管理
    virtual IScene* CreateScene(SceneID sceneID) = 0;
    virtual void DestroyScene(SceneID sceneID) = 0;
    virtual IScene* GetScene(SceneID sceneID) = 0;

    // 实体管理
    virtual IEntity* CreateEntity(EntityType type) = 0;
    virtual void DestroyEntity(EntityID entityID) = 0;
    virtual IEntity* GetEntity(EntityID entityID) = 0;

    // 广播
    virtual void Broadcast(SceneID sceneID, IBuffer* buffer) = 0;
    virtual void BroadcastAround(SceneID sceneID, const Vector3& pos,
                                 float radius, IBuffer* buffer) = 0;
};
```

### IEntityServer

实体管理服务器接口。

**位置**: `Common/IEntityServer.h`

```cpp
class IEntityServer : public IServer {
public:
    // 创建实体
    virtual IPerson* CreatePerson() = 0;
    virtual IMonster* CreateMonster() = 0;
    virtual IPet* CreatePet() = 0;
    virtual IItem* CreateItem() = 0;

    // 回收实体
    virtual void Recycle(IEntity* pEntity) = 0;

    // 实体查询
    virtual IEntity* FindEntity(EntityID entityID) = 0;
    virtual void GetEntitiesInScene(SceneID sceneID,
                                     std::vector<IEntity*>& entities) = 0;
};
```

### IPathFindServer

寻路服务器接口。

**位置**: `Common/IPathFindServer.h`

```cpp
class IPathFindServer : public IServer {
public:
    // 寻路
    virtual bool FindPath(const Vector3& start, const Vector3& end,
                          std::vector<Vector3>& path) = 0;

    // 高度查询
    virtual float GetHeight(float x, float z) = 0;

    // 障碍检测
    virtual bool IsObstacle(const Vector3& pos) = 0;

    // 导航网格
    virtual bool LoadNavMesh(const char* sceneName) = 0;
    virtual void UnloadNavMesh(const char* sceneName) = 0;
};
```

**使用示例**:
```cpp
IPathFindServer* pPathFind = gZoneServiceProvider->GetPathFindServer();
std::vector<Vector3> path;
if (pPathFind->FindPath(startPos, endPos, path)) {
    // 沿路径移动
    for (const Vector3& point : path) {
        MoveTo(point);
    }
}
```

### IFacadeServer

统一API门面接口。

**位置**: `Common/IFacadeServer.h`

```cpp
class IFacadeServer : public IServer {
public:
    // 数据库操作
    virtual bool DBQuery(const char* sql, DBCallback callback,
                         void* userData) = 0;
    virtual bool DBExecute(const char* sql) = 0;

    // 网络通信
    virtual bool SendToClient(int clientID, IBuffer* buffer) = 0;
    virtual bool SendToServer(int serverID, IBuffer* buffer) = 0;

    // 日志
    virtual void Log(LogLevel level, const char* format, ...) = 0;

    // 时间
    virtual uint64_t GetTickCount() = 0;
    virtual const char* GetTimeString() = 0;

    // 配置
    virtual ISchemeCenter* GetSchemeCenter() = 0;
};
```

**使用示例**:
```cpp
IFacadeServer* pFacade = gZoneServiceProvider->GetFacadeServer();

// 数据库查询
pFacade->DBQuery("SELECT * FROM player WHERE id=%d", playerID,
                 [](void* userData, ResultSet* result) {
    // 处理查询结果
}, this);

// 发送消息
IBuffer* pBuffer = BufferPool->Allocate();
pBuffer->WriteInt(123);
pFacade->SendToClient(clientID, pBuffer);

// 记录日志
pFacade->Log(LogLevel_Info, "Player %d logged in", playerID);
```

## 实体组件接口

### IEntity

实体基类接口。

**位置**: `Common/IEntity.h`

```cpp
class IEntity {
public:
    // 基本属性
    virtual EntityID GetID() const = 0;
    virtual EntityType GetType() const = 0;
    virtual const Vector3& GetPosition() const = 0;
    virtual void SetPosition(const Vector3& pos) = 0;

    // 场景
    virtual SceneID GetSceneID() const = 0;
    virtual void SetSceneID(SceneID sceneID) = 0;

    // 组件管理
    virtual bool AddPart(IEntityPart* pPart) = 0;
    virtual bool RemovePart(PartType type) = 0;
    virtual IEntityPart* QueryPart(PartType type) = 0;

    // 生命周期
    virtual bool Initialize() = 0;
    virtual void Release() = 0;
    virtual void OnTick() = 0;
};
```

### IEntityPart

实体组件基类接口。

**位置**: `Common/IEntityPart.h`

```cpp
class IEntityPart {
public:
    IEntityPart(IEntity* pEntity);
    virtual ~IEntityPart();

    // 获取所属实体
    virtual IEntity* GetEntity() const;

    // 组件类型
    virtual PartType GetType() const = 0;

    // 生命周期
    virtual bool Initialize() = 0;
    virtual void Release() = 0;
    virtual void OnTick() = 0;

    // 激活/停用
    virtual void Activate() = 0;
    virtual void Deactivate() = 0;

    // 序列化
    virtual void Serialize(IBuffer* buffer) = 0;
    virtual void Deserialize(IBuffer* buffer) = 0;
};
```

**常用组件接口**:

```cpp
// 移动组件
class IMovePart : public IEntityPart {
public:
    virtual void MoveTo(const Vector3& pos) = 0;
    virtual void StopMove() = 0;
    virtual bool IsMoving() const = 0;
    virtual const Vector3& GetDestination() const = 0;
};

// 战斗组件
class IFightPart : public IEntityPart {
public:
    virtual void Attack(IEntity* pTarget) = 0;
    virtual void UseSkill(SkillID skillID, IEntity* pTarget) = 0;
    virtual void TakeDamage(int damage, IEntity* pAttacker) = 0;
    virtual int GetHP() const = 0;
    virtual int GetMaxHP() const = 0;
};

// 背包组件
class IBagPart : public IEntityPart {
public:
    virtual bool AddItem(ItemID itemID, int count) = 0;
    virtual bool RemoveItem(ItemID itemID, int count) = 0;
    virtual int GetItemCount(ItemID itemID) const = 0;
    virtual int GetBagSize() const = 0;
    virtual bool IsFull() const = 0;
};

// 装备组件
class IEquipPart : public IEntityPart {
public:
    virtual bool Equip(ItemID itemID, EquipSlot slot) = 0;
    virtual bool Unequip(EquipSlot slot) = 0;
    virtual ItemID GetEquipItem(EquipSlot slot) const = 0;
    virtual int GetAttribute(AttributeType type) const = 0;
};
```

**使用示例**:
```cpp
// 创建玩家并添加组件
IPerson* pPlayer = EntityServer->CreatePerson();
pPlayer->AddPart(new MovePart(pPlayer));
pPlayer->AddPart(new FightPart(pPlayer));
pPlayer->AddPart(new BagPart(pPlayer));
pPlayer->AddPart(new EquipPart(pPlayer));

// 使用组件
IMovePart* pMovePart = pPlayer->QueryPart<IMovePart>();
if (pMovePart) {
    pMovePart->MoveTo(targetPos);
}

IBagPart* pBagPart = pPlayer->QueryPart<IBagPart>();
if (pBagPart) {
    pBagPart->AddItem(itemID, 1);
}
```

## 消息接口

### IMessage

消息基类接口。

**位置**: `CommonMsg/IMessage.h`

```cpp
class IMessage {
public:
    virtual ~IMessage() {}

    // 序列化
    virtual void Serialize(IBuffer* buffer) = 0;
    virtual void Deserialize(IBuffer* buffer) = 0;

    // 消息ID
    virtual MessageID GetMessageID() const = 0;
};
```

### IMessageHandler

客户端消息处理器接口。

**位置**: `Common/IMessageHandler.h`

```cpp
class IMessageHandler {
public:
    virtual ~IMessageHandler() {}

    // 处理消息
    virtual void OnMessage(IBuffer* buffer) = 0;

    // 获取模块ID
    virtual ModuleID GetModuleID() const = 0;
};
```

### ITransmitHandler

服务器间消息转发处理器接口。

**位置**: `Common/ITransmitHandler.h`

```cpp
class ITransmitHandler {
public:
    virtual ~ITransmitHandler() {}

    // 处理服务器间消息
    virtual void OnTransmitMessage(ServerID fromServer, IBuffer* buffer) = 0;
};
```

### IMessageDispatch

消息分发器接口。

**位置**: `Common/IMessageDispatch.h`

```cpp
class IMessageDispatch {
public:
    // 注册消息处理器
    virtual void RegisterHandler(ModuleID module, IMessageHandler* handler) = 0;
    virtual void UnregisterHandler(ModuleID module) = 0;

    // 注册转发处理器
    virtual void RegisterTransmitHandler(ModuleID module,
                                         ITransmitHandler* handler) = 0;

    // 处理消息
    virtual void HandleClientMessage(MessageID msgID, IBuffer* buffer) = 0;
    virtual void HandleBridgeMessage(MessageID msgID, IBuffer* buffer) = 0;
};
```

**使用示例**:
```cpp
// 自定义消息
class MyRequest : public IMessage {
public:
    int param1;
    float param2;

    virtual void Serialize(IBuffer* buffer) override {
        buffer->WriteInt(param1);
        buffer->WriteFloat(param2);
    }

    virtual void Deserialize(IBuffer* buffer) override {
        param1 = buffer->ReadInt();
        param2 = buffer->ReadFloat();
    }

    virtual MessageID GetMessageID() const override {
        return MSG_MyRequest;
    }
};

// 自定义消息处理器
class MyHandler : public IMessageHandler {
public:
    virtual void OnMessage(IBuffer* buffer) override {
        MyRequest request;
        request.Deserialize(buffer);
        // 处理请求...
    }

    virtual ModuleID GetModuleID() const override {
        return ModuleID_MyModule;
    }
};

// 注册消息处理器
MessageDispatch->RegisterHandler(ModuleID_MyModule, new MyHandler());
```

## 配置接口

### ISchemeCenter

配置中心接口。

**位置**: `Common/ISchemeCenter.h`

```cpp
class ISchemeCenter {
public:
    // 加载配置
    virtual bool LoadFromFile(const char* filename) = 0;
    virtual bool ReloadFromFile(const char* filename) = 0;

    // 获取配置
    virtual ISchemeBuff* GetBuffScheme() = 0;
    virtual ISchemeSkill* GetSkillScheme() = 0;
    virtual ISchemeEntity* GetEntityScheme() = 0;
    virtual ISchemeMapInfo* GetMapInfoScheme() = 0;
    virtual ISchemeMonster* GetMonsterScheme() = 0;

    // 更多配置接口...
};

// 配置更新通知接口
class ISchemeUpdateSink {
public:
    virtual ~ISchemeUpdateSink() {}

    // 配置更新通知
    virtual void OnSchemeUpdate(SchemeType type) = 0;
};
```

### ISchemeBuff

BUFF配置接口。

**位置**: `Common/ISchemeBuff.h`

```cpp
class ISchemeBuff {
public:
    // 获取BUFF配置
    virtual const SchemeBuffData* GetBuff(BuffID buffID) const = 0;

    // 获取所有BUFF
    virtual const std::map<BuffID, SchemeBuffData*>& GetAllBuffs() const = 0;

    // 查询BUFF
    virtual bool HasBuff(BuffID buffID) const = 0;
    virtual int GetBuffCount() const = 0;
};

struct SchemeBuffData {
    BuffID buffID;
    char name[64];
    int duration;
    int effectType;
    int effectValue;
    // 更多字段...
};
```

**使用示例**:
```cpp
// 获取BUFF配置
ISchemeCenter* pScheme = gZoneServiceProvider->GetFacadeServer()->GetSchemeCenter();
ISchemeBuff* pBuffScheme = pScheme->GetBuffScheme();

// 查询BUFF
const SchemeBuffData* pBuff = pBuffScheme->GetBuff(buffID);
if (pBuff) {
    printf("Buff: %s, Duration: %d\n", pBuff->name, pBuff->duration);
}

// 订阅配置更新
class MyServer : public IServer, public ISchemeUpdateSink {
public:
    virtual void OnSchemeUpdate(SchemeType type) override {
        if (type == SchemeType_Buff) {
            // BUFF配置已更新，重新加载
            ReloadBuffConfig();
        }
    }
};
```

## 工具类接口

### IBuffer

缓冲区接口，用于消息序列化。

**位置**: `Common/IBuffer.h`

```cpp
class IBuffer {
public:
    // 基本类型读写
    virtual void WriteInt8(int8_t value) = 0;
    virtual void WriteInt16(int16_t value) = 0;
    virtual void WriteInt32(int32_t value) = 0;
    virtual void WriteUInt8(uint8_t value) = 0;
    virtual void WriteUInt16(uint16_t value) = 0;
    virtual void WriteUInt32(uint32_t value) = 0;
    virtual void WriteFloat(float value) = 0;
    virtual void WriteDouble(double value) = 0;
    virtual void WriteBool(bool value) = 0;

    // 字符串读写
    virtual void WriteString(const char* str) = 0;
    virtual void ReadString(char* buffer, int maxLength) = 0;

    // 数组读写
    virtual void WriteBytes(const void* data, int length) = 0;
    virtual void ReadBytes(void* data, int length) = 0;

    // 消息ID
    virtual void SetMessageID(MessageID msgID) = 0;
    virtual MessageID GetMessageID() const = 0;

    // 缓冲区管理
    virtual int GetSize() const = 0;
    virtual int GetReadPos() const = 0;
    virtual int GetWritePos() const = 0;
    virtual void Reset() = 0;
};
```

### IEventEngine

事件引擎接口。

**位置**: `Common/IEventEngine.h`

```cpp
class IEventEngine {
public:
    // 订阅事件
    virtual void Subscribe(EventType type, IEventSink* sink) = 0;

    // 取消订阅
    virtual void Unsubscribe(EventType type, IEventSink* sink) = 0;

    // 发布事件
    virtual void Publish(EventType type, IEventArgs* args) = 0;
};

class IEventSink {
public:
    virtual ~IEventSink() {}

    // 事件处理
    virtual void OnEvent(EventType type, IEventArgs* args) = 0;
};

class IEventArgs {
public:
    virtual ~IEventArgs() {}
};
```

**使用示例**:
```cpp
// 自定义事件参数
class PlayerLoginEventArgs : public IEventArgs {
public:
    int playerID;
    char playerName[64];
};

// 自定义事件接收器
class MyEventSink : public IEventSink {
public:
    virtual void OnEvent(EventType type, IEventArgs* args) override {
        if (type == Event_PlayerLogin) {
            PlayerLoginEventArgs* pArgs = (PlayerLoginEventArgs*)args;
            printf("Player %d logged in\n", pArgs->playerID);
        }
    }
};

// 订阅和发布事件
IEventEngine* pEvent = GetEventEngine();
MyEventSink* pSink = new MyEventSink();
pEvent->Subscribe(Event_PlayerLogin, pSink);

// 发布事件
PlayerLoginEventArgs args;
args.playerID = 123;
strcpy_s(args.playerName, "Player123");
pEvent->Publish(Event_PlayerLogin, &args);
```

### ILogSystem

日志系统接口。

**位置**: `Common/ILogSystem.h`

```cpp
class ILogSystem {
public:
    // 日志级别
    enum LogLevel {
        LogLevel_Debug = 0,
        LogLevel_Info = 1,
        LogLevel_Warn = 2,
        LogLevel_Error = 3,
    };

    // 输出日志
    virtual void Log(LogLevel level, const char* format, ...) = 0;

    // 设置日志级别
    virtual void SetLogLevel(LogLevel level) = 0;

    // 设置日志文件
    virtual void SetLogFile(const char* filename) = 0;
};
```

**使用示例**:
```cpp
// 获取日志系统
ILogSystem* pLog = GetLogSystem();

// 输出日志
pLog->Log(ILogSystem::LogLevel_Debug, "Debug message");
pLog->Log(ILogSystem::LogLevel_Info, "Info message");
pLog->Log(ILogSystem::LogLevel_Warn, "Warning message");
pLog->Log(ILogSystem::LogLevel_Error, "Error message");

// 使用宏简化
LOG_DEBUG("Debug message: %d", value);
LOG_INFO("Info message: %s", str);
LOG_WARN("Warning message: %f", value);
LOG_ERROR("Error message: %s", error);
```
