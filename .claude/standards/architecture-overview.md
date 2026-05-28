# 架构设计文档

## 目录

- [系统架构概览](#系统架构概览)
- [核心设计模式](#核心设计模式)
- [服务器集群架构](#服务器集群架构)
- [消息流转机制](#消息流转机制)
- [实体组件系统](#实体组件系统)
- [配置管理系统](#配置管理系统)
- [数据持久化](#数据持久化)

## 系统架构概览

LONGWU采用微服务架构，将大型MMO服务器拆分为150+个独立模块，通过消息机制协同工作。

### 架构分层

```
┌─────────────────────────────────────────────────────────┐
│                    客户端层                                │
└────────────────────┬────────────────────────────────────┘
                     │
┌────────────────────▼────────────────────────────────────┐
│              GatewayServer (网关层)                       │
│         连接管理 · 负载均衡 · 消息转发                      │
└────────────────────┬────────────────────────────────────┘
                     │
┌────────────────────▼────────────────────────────────────┐
│              CenterServer (中心层)                        │
│         全局协调 · 路由管理 · 状态同步                     │
└──────────────┬─────────────────────┬───────────────────┘
               │                     │
┌──────────────▼──────┐   ┌──────────▼──────────────────┐
│  场景服务器集群       │   │  社交服务器集群              │
│  (Server/)          │   │  (Social/)                  │
│  - ZoneServer       │   │  - ClanService             │
│  - EntityServer     │   │  - FriendService           │
│  - 功能服务器群      │   │  - ChatService             │
│  (90+ 模块)          │   │  (40+ 服务)                 │
└─────────────────────┘   └──────────────────────────────┘
               │
┌──────────────▼──────────────────────────────────────────┐
│              集群通信模块 (Cluster/)                      │
│  - BridgeServer (跨服务器通信)                            │
│  - DBEngine (数据库引擎)                                  │
│  - LoginServer (登录服务)                                 │
│  (20+ 网络服务)                                           │
└───────────────────────────────────────────────────────────┘
```

## 核心设计模式

### 1. 服务提供者模式 (ServiceProvider)

**目的**: 统一管理所有服务器服务，实现模块解耦

**核心接口**:
```cpp
// 核心服务提供者接口
class IZoneServiceProvider {
public:
    virtual IZoneServer* GetZoneServer() = 0;
    virtual IEntityServer* GetEntityServer() = 0;
    virtual IPathFindServer* GetPathFindServer() = 0;
    // ... 更多服务接口
};

// 全局访问点
IZoneServiceProvider* gZoneServiceProvider;
```

**优势**:
- 模块间依赖接口而非实现
- 支持DLL动态加载
- 便于单元测试和模块替换

### 2. 实体-组件-部分架构 (Entity-Component-Part)

**目的**: 实现游戏实体的灵活组合和动态扩展

**核心层次**:
```
IEntity (实体基类)
  ├── IPerson (玩家)
  ├── IMonster (怪物)
  ├── IPet (宠物)
  └── IItem (物品)
        │
        ├── IPart (组件基类)
        │   ├── IMovePart (移动组件)
        │   ├── IFightPart (战斗组件)
        │   ├── IBagPart (背包组件)
        │   ├── IEquipPart (装备组件)
        │   └── ... 更多组件
```

**使用示例**:
```cpp
// 创建玩家并添加组件
IPerson* pPlayer = EntityServer->CreatePerson();
pPlayer->AddPart(new MovePart());
pPlayer->AddPart(new FightPart());
pPlayer->AddPart(new BagPart());

// 运行时动态移除组件
pPlayer->RemovePart<FightPart>();
```

### 3. 消息分发模式

**目的**: 实现高效的消息路由和处理

**核心组件**:
```cpp
// 消息分发器
class IMessageDispatch {
public:
    // 注册消息处理器
    virtual void RegisterHandler(ModuleID module, IMessageHandler* handler) = 0;
    
    // 处理客户端消息
    virtual void HandleClientMessage(MessageID msgID, IBuffer* buffer) = 0;
    
    // 处理服务器间消息
    virtual void HandleBridgeMessage(MessageID msgID, IBuffer* buffer) = 0;
};

// 消息处理器接口
class IMessageHandler {
public:
    virtual void OnMessage(IBuffer* buffer) = 0;
};
```

### 4. 对象池模式

**目的**: 优化内存分配，减少GC压力

**实现机制**:
```cpp
// 实体回收系统
class RecycleSystem {
public:
    // 回收实体到对象池
    void Recycle(IEntity* entity) {
        entity->Reset();
        m_pool.push_back(entity);
    }
    
    // 从对象池获取实体
    IEntity* Allocate(EntityType type) {
        if (!m_pool.empty()) {
            IEntity* entity = m_pool.back();
            m_pool.pop_back();
            return entity;
        }
        return CreateNewEntity(type);
    }
};
```

### 5. 观察者模式

**目的**: 实现事件驱动的松耦合通信

**事件引擎**:
```cpp
// 事件引擎
class EventEngine {
public:
    // 订阅事件
    void Subscribe(EventType type, IEventSink* sink);
    
    // 发布事件
    void Publish(EventType type, IEventArgs* args);
    
    // 取消订阅
    void Unsubscribe(EventType type, IEventSink* sink);
};
```

## 服务器集群架构

### 场景服务器集群 (Server/)

**职责**: 游戏逻辑核心，处理实时交互

**核心模块**:

| 模块名称 | 职责描述 | 依赖关系 |
|---------|---------|---------|
| ZoneServer | 主场景服务器，托管游戏场景 | 依赖所有功能服务器 |
| EntityServer | 实体管理，对象池 | 被所有模块依赖 |
| ZoneManager | 场景管理，空间索引 | 依赖ZoneServer |
| PathFindServer | 3D寻路系统 | 独立模块 |
| LuaServer | 脚本引擎，热更新 | 独立模块 |
| FacadeServer | 统一API门面 | 封装底层服务 |
| ShareServer | 跨服务器数据共享 | 依赖BridgeConnector |
| CommonServer | 跨场景通用功能 | 依赖ShareServer |

**功能服务器群**:
- BuffServer: BUFF效果管理
- SkillServer: 技能系统
- ChatServer: 聊天系统
- ClanServer: 帮派系统
- TaskServer: 任务系统
- PetServer: 宠物系统
- TeamServer: 组队系统

### 集群通信模块 (Cluster/)

**职责**: 基础设施，处理网络通信和分布式服务

**核心模块**:

| 模块名称 | 职责描述 |
|---------|---------|
| LoginServer | 用户认证，登录流程 |
| GatewayServer | 连接入口，负载均衡 |
| CenterServer | 全局协调，路由管理 |
| BridgeServer | 跨服务器通信桥梁 |
| DBEngine | 数据库引擎，异步操作 |
| DBHttpServer | HTTP接口服务 |
| WorldServer | 全局游戏世界状态 |
| VoiceGateway/VoiceServer | 语音通信 |
| WebServerConnector | 外部系统集成 |

### 社交服务器模块 (Social/)

**职责**: 玩家间社交交互

**核心服务**:

| 服务名称 | 职责描述 |
|---------|---------|
| SocialServer | 社交服务器主进程 |
| ClanService | 帮派管理 |
| FriendService | 好友关系 |
| ChatService | 多频道聊天 |
| TeamService | 组队管理 |
| MatchService | 玩家匹配 |
| MarryService | 结婚系统 |

### 管理器模块 (Manager/)

**职责**: 运维管理和监控

**核心服务**:

| 服务名称 | 职责描述 |
|---------|---------|
| RootManagerServer | 根管理服务器 |
| MainManagerServer | 主管理服务器 |
| ManagerServer | 执行管理指令 |
| ManagerConnector | 管理连接器 |
| MgrRunService | 启停控制 |

## 消息流转机制

### 客户端消息流程

```
1. Client 发送请求
   ↓
2. GatewayServer 接收并验证
   ↓
3. 路由到 ZoneServer (根据服务器ID)
   ↓
4. MessageDispatch 按模块ID分发
   ↓
5. IMessageHandler 处理业务逻辑
   ↓
6. 功能服务器模块执行
   ↓
7. 返回响应 -> GatewayServer -> Client
```

### 服务器间消息

```
ZoneServer (发送方)
   ↓
BridgeConnector
   ↓
BridgeServer (路由)
   ↓
目标服务器 (接收方)
   ↓
ITransmitHandler 处理
```

### 跨集群通信

```
Server集群 ↔ TransportService ↔ Social集群
                     ↕
                 Cluster集群
```

## 实体组件系统

### 组件生命周期

```
1. 实体创建
   EntityServer->CreatePerson()
   ↓
2. 组件初始化
   IEntityPart->Initialize()
   ↓
3. 激活组件
   IEntityPart->Activate()
   ↓
4. 运行时更新
   IEntityPart->OnTick()
   ↓
5. 组件停用
   IEntityPart->Deactivate()
   ↓
6. 组件销毁
   IEntityPart->Release()
```

### 组件通信

```cpp
// 方式1: 通过实体获取组件
IMovePart* pMovePart = pEntity->QueryPart<IMovePart>();
if (pMovePart) {
    pMovePart->MoveTo(position);
}

// 方式2: 通过消息系统
EventEngine->Publish(Event_Move, new MoveEventArgs(entityID, position));
```

## 配置管理系统

### SchemeCenter 架构

```
配置文件 (CSV/XML)
   ↓
SchemeCenter (配置中心)
   ↓
ISchemeUpdateSink (更新通知)
   ↓
各服务器模块 (使用配置)
```

### 配置加载流程

```cpp
// 1. 启动时加载
SchemeCenter->LoadFromFile("config/buff.csv");

// 2. 订阅配置更新
BuffServer->RegisterSchemeUpdateSink(this);

// 3. 接收更新通知
void OnSchemeUpdate(SchemeType type) {
    if (type == SchemeType_Buff) {
        // 重新加载BUFF配置
        m_buffMap = SchemeCenter->GetBuffScheme();
    }
}
```

## 数据持久化

### 数据库操作流程

```
服务器模块
   ↓
DBEngine (异步请求)
   ↓
数据库 (MySQL/SQL Server)
   ↓
回调函数
   ↓
服务器模块 (处理结果)
```

### 数据缓存策略

```
内存缓存 (SchemeCenter)
   ↑   ↓
数据库 ← DBEngine
```

**缓存更新**:
- 主动查询: 先查缓存，未命中查数据库
- 配置更新: 通过ISchemeUpdateSink通知
- 定时刷新: 后台线程定期更新热点数据

## 扩展性设计

### 新增功能服务器

1. 创建服务器模块目录
2. 实现I*Server接口
3. 在ZoneServiceProvider中注册
4. 在ZoneServer中初始化

### 添加新消息

1. 在CommonMsg中定义消息结构
2. 在MessageDispatch中注册ModuleID
3. 实现IMessageHandler处理器
4. 在对应服务器中注册处理器

### 扩展实体组件

1. 继承IEntityPart基类
2. 实现必要接口方法
3. 在实体类中注册
4. 在组件工厂中注册

## 性能优化

### 对象池优化

- 所有实体使用对象池复用
- 组件使用独立对象池
- 避免频繁内存分配

### 消息优化

- 使用自定义二进制协议
- 消息缓冲池复用
- 批量消息处理

### 寻路优化

- 导航网格缓存
- A*算法优化
- 多线程寻路

### 数据库优化

- 异步操作，避免阻塞
- 连接池复用
- 批量操作
