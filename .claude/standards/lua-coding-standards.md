# Lua 脚本编码规范

本文档定义 LONGWU 项目的 Lua 脚本编码规范，基于对 2,359+ Lua 脚本的深入分析。

## 目录

- [命名规范](#命名规范)
- [文件组织规范](#文件组织规范)
- [OOP 编程规范](#oop-编程规范)
- [事件系统规范](#事件系统规范)
- [请求处理规范](#请求处理规范)
- [配置管理规范](#配置管理规范)
- [错误处理规范](#错误处理规范)
- [C++/Lua 交互规范](#clua-交互规范)

---

## 命名规范

### 文件命名

| 模式 | 用途 | 示例 |
|------|------|------|
| `*Server.lua` | 服务器主逻辑 | `ClanServer.lua`, `BadgeServer.lua` |
| `*Cfg.lua` / `*Config.lua` | 配置数据 | `ChargeCfg.lua`, `ClanConfig.lua` |
| `*Manager.lua` | 管理器 | `HuoDongActiveMgr.lua`, `TaskManager.lua` |
| `Frame*.lua` | 任务模板 | `FrameKillAndCount.lua`, `FrameCollectItem.lua` |
| `Condition*.lua` | 任务条件 | `ConditionCheckKillMonster.lua` |
| `Action*.lua` | 任务动作 | `ActionShieldOthers.lua`, `ActionTeleport.lua` |
| `Prize*.lua` | 奖励系统 | `PrizeFirst.lua`, `PrizeExp.lua` |

### 变量命名

```lua
-- ✅ 正确示例
-- 局部变量：小驼峰
local nActorID = GetRequestSerialNo()
local szPlayerName = GetActorName(nActorID)
local bSuccess = true
local tData = {}
local fDuration = 3.5

-- 全局变量：大驼峰或大写下划线
gCurChargeMultipleHDTab = {}
MAX_BUFF_COUNT = 32
EResAddReason_DoneTask = 1

-- 函数名：大驼峰
function GetBuffLeftTime(nBuffID, nLevel)
    -- ...
end

-- 类/模块名：大驼峰
ClanServer = Object:new {}
ChargeMultipleHD = HuoDongModule:new {}

-- ❌ 错误示例
local ActorId = 123                    -- 局部变量不应大驼峰
local player_name = "张三"             -- 不使用下划线
function get_buff_time()               -- 函数不使用下划线
```

### 前缀规范

| 前缀 | 类型 | 示例 |
|------|------|------|
| `n` | number (整数) | `nActorID`, `nLevel` |
| `sz` | string | `szPlayerName`, `szMessage` |
| `b` | boolean | `bSuccess`, `bActive` |
| `t` | table | `tData`, `tConfig` |
| `f` | float | `fDuration`, `fSpeed` |
| `dw` | DWORD | `dwBuffID`, `dwSkillID` |
| `p` | 指针/对象 | `pEntity`, `pBuff` |
| `g` | global | `gZoneServiceProvider` |

---

## 文件组织规范

### 目录结构

```
Bin/Server/Data/Lua/
├── common/                    # 核心框架（不应修改）
│   ├── class.lua              # OOP 基类
│   ├── LuaEvent.lua           # 事件系统
│   ├── helpfunc.lua           # 工具函数库 (166KB)
│   ├── global.lua             # 全局常量
│   └── initcommon.lua         # 初始化脚本
│
├── Task/                      # 任务系统 (~65 文件)
│   ├── TaskFrame/             # 任务模板
│   │   ├── FrameKillAndCount.lua
│   │   ├── FrameCollectItem.lua
│   │   └── FrameDialogNpc.lua
│   ├── TaskBase/              # 条件/动作/奖励
│   │   ├── Condition/
│   │   ├── Action/
│   │   └── Prize/
│   └── TaskServer.lua         # 主逻辑
│
├── Clan/                      # 帮会系统 (~40 文件)
│   ├── ClanServer.lua         # 主逻辑
│   ├── ClanUI.lua             # UI 集成
│   └── ClanConfig.lua         # 配置
│
├── Ectype/                    # 副本系统 (~120 文件)
│   ├── EctypeServer.lua
│   └── [EctypeName]/          # 各副本独立目录
│
├── Charge/                    # 充值系统 (~20 文件)
│   ├── ChargeMultipleServer.lua
│   └── ChargeMultipleCfg.lua
│
└── huodong/                   # 活动系统 (200+ 文件)
    ├── HuoDongBack/
    │   └── HuoDongModule.lua  # 活动基类
    └── [ActivityName]/        # 各活动独立目录

Bin/Server/Data/Lua_Cehua/     # 策划配置（数值）
├── ClanCfg.lua
├── ChargeCfg.lua
└── ... (数百个配置文件)
```

### 文件模板

```lua
-----------------------------------------------------------------------------------------------------
-- 文件名: ClanServer.lua
-- 版  权: (C) 深圳冰川网络技术有限公司
-- 创建人: 张三
-- 日  期: 2024-01-01
-- 描  述: 帮会系统服务器端主逻辑
-- 修改记录:
--   2024-01-15  李四  修复帮会升级bug
--   2024-02-01  王五  优化帮会列表查询性能
-----------------------------------------------------------------------------------------------------

-- ===== 依赖加载 =====
RequireVersionFile("common/class.lua")
RequireVersionFile("common/LuaEvent.lua")

-- ===== 全局变量定义 =====
gClanDataCache = {}                    -- 帮会数据缓存
gClanMemberCache = {}                  -- 成员数据缓存

-- ===== 常量定义 =====
local CLAN_MAX_MEMBER = 100            -- 最大成员数
local CLAN_CREATE_COST = 1000000       -- 创建费用

-- ===== 请求函数注册 =====
gNormalRequestFun["RequestCreateClan"] = 1
gNormalRequestFun["RequestJoinClan"] = 1

-- ===== 请求处理函数 =====
function RequestCreateClan(szClanName, nClanType)
    -- 实现逻辑...
end

-- ===== 内部辅助函数 =====
local function CheckClanNameValid(szName)
    -- 实现逻辑...
end

-- ===== 事件处理 =====
local function OnPlayerLogin(nActorID)
    -- 实现逻辑...
end

-- 订阅事件
g_luaEventPublisher:Subscribe(LUA_EVENT_ACTOR_LOGIN, OnPlayerLogin)
```

---

## OOP 编程规范

### 基于元表的类系统

```lua
-- ===== 基类定义 (common/class.lua 已提供) =====
Object = {}

function Object:new(o)
    o = o or {}

    -- 深拷贝表成员（避免引用共享）
    if o.parent == nil then
        for key, value in self do
            if type(value) == 'table' and key ~= 'parent' then
                if o[key] == nil or o[key] == value then
                    o[key] = {}
                    copy_table(o[key], value)
                end
            end
        end

        -- 设置元表链
        o.parent = self
        setmetatable(o, {__index = self})
    end

    return o
end

-- ===== 派生类示例 =====
-- ✅ 正确示例 - 活动模块基类
HuoDongModule = Object:new {
    -- 配置数据（从数据库加载）
    tCfg = {},
    tData = {},

    -- 活动属性
    nID = 0,                           -- 活动ID
    nModuleID = 0,                     -- 模块类型ID
    strName = "",                      -- 活动名称
    nTimeSt = 0,                       -- 开始时间
    nTimeEd = 0,                       -- 结束时间

    -- 运行时数据
    tDateTrigger = {},                 -- 定时器句柄
}

-- 初始化方法
function HuoDongModule:Init(tCfg, tData)
    -- 深拷贝配置数据
    copy_table(self.tCfg, tCfg)
    copy_table(self.tData, tData)

    self.nID = tData.nID
    self.nModuleID = tData.nModuleID
    self.strName = tCfg.strName
    self.nTimeSt = tData.nTimeSt
    self.nTimeEd = tData.nTimeEd
end

-- 钩子方法（子类重写）
function HuoDongModule:CanCreate()
    return true
end

function HuoDongModule:Begin()
    return true
end

function HuoDongModule:End()
    return true
end

-- 查询方法
function HuoDongModule:IsTimeBegin()
    return os.time() >= self.nTimeSt and os.time() < self.nTimeEd
end

-- ===== 具体子类 =====
ChargeMultipleHD = HuoDongModule:new {}

-- 重写验证方法
function ChargeMultipleHD:CanCreate()
    -- 公共区不允许开启
    if IsPublicGameWorld() then
        return false, _NGT("【充值多倍送】公共区不能开启活动")
    end

    -- 验证配置批次ID
    local nBatchID = tonumber(self.tData.strValue)
    if not gChargeMultipleCfg[nBatchID] then
        return false, _NGT("【充值多倍送】没有配置对应批次")
    end

    return true
end

-- 重写开始方法
function ChargeMultipleHD:Begin()
    emphasis(0, "【活动后台 - 充值多倍送】开始", self.nID, self.strName)

    local nGameWorldID = LuaGetThisGameWorldID()
    gCurChargeMultipleHDTab[nGameWorldID] = {
        nHDID = self.nID,
        nBatchID = tonumber(self.tData.strValue),
        nBeginTime = self:GetTimeBegin(),
        nEndTime = self:GetTimeEnd(),
    }

    ChargeMultiple_OnBegin()
end

-- 重写结束方法
function ChargeMultipleHD:End()
    emphasis(0, "【活动后台 - 充值多倍送】结束", self.nID, self.strName)

    gCurChargeMultipleHDTab = {}
    ChargeMultiple_OnEnd()
end

-- ===== 创建实例 =====
-- 使用 new() 函数创建实例
local function CreateChargeMultipleActivity(tCfg, tData)
    local activity = new(ChargeMultipleHD, {})
    activity:Init(tCfg, tData)

    -- 验证是否可以创建
    local bOk, szErr = activity:CanCreate()
    if not bOk then
        error(0, szErr)
        return nil
    end

    return activity
end

-- ===== 销毁实例 =====
-- 使用 delete() 函数销毁
local function DestroyActivity(activity)
    if activity then
        delete(activity)  -- 调用 destroy() 链（如果有）
    end
end
```

---

## 事件系统规范

### 发布-订阅模式

```lua
-- ===== 事件发布器 (common/LuaEvent.lua 已提供) =====
Publisher = Object:new {
    global_event_id = 0,
    subscriber_list = {},
}

-- 订阅事件
function Publisher:Subscribe(event_id, subscriber, param)
    if self.subscriber_list[event_id] == nil then
        self.subscriber_list[event_id] = {}
    end

    self.subscriber_list[event_id][subscriber] = param or 1

    -- 记录函数名用于调试
    for i, v in _G do
        if type(v) == "function" and v == subscriber then
            gLuaEventFuncMap[v] = i
        end
    end
end

-- 触发事件
function Publisher:FireEvent(event_id, ...)
    if self.subscriber_list[event_id] == nil then return end

    local param_list = {0}

    -- 收集可变参数
    for i in arg do
        table.insert(param_list, arg[i])
    end

    -- 调用所有订阅者
    for subscriber, value in self.subscriber_list[event_id] do
        param_list[1] = subscriber
        param_list[table.getn(param_list)] = value
        SafeCall(unpack(param_list))
    end
end

-- 全局事件发布器
g_luaEventPublisher = new(Publisher, {})

-- ===== 事件ID定义 (global.lua) =====
LUA_EVENT_ACTOR_LOGIN = 1              -- 玩家登录
LUA_EVENT_ACTOR_LOGOUT = 2             -- 玩家登出
LUA_EVENT_TASK_DATA_LOADED = 3         -- 任务数据加载完成
LUA_EVENT_ACTOR_LEVELUP = 4            -- 玩家升级
LUA_EVENT_PACKET_FULL = 14             -- 背包满
LUA_EVENT_LOT_KILL_COUNT = 15          -- 连杀计数
LUA_EVENT_ECTYPE_CREATED = 31          -- 副本创建
LUA_EVENT_ECTYPE_DESTROYED = 35        -- 副本销毁
-- ... 50+ 其他事件

-- ===== 使用示例 =====

-- ✅ 订阅事件
local function OnPlayerLevelUp(nActorID, nOldLevel, nNewLevel, nParam)
    -- nParam 是订阅时传入的参数
    emphasis(0, "【玩家升级】", nActorID, nOldLevel, "→", nNewLevel)

    -- 检查帮会升级奖励
    local nClanID = GetActorProperty(nActorID, CREATURE_PROP_CLANID)
    if nClanID and nClanID > 0 then
        CheckClanLevelUpReward(nActorID, nClanID, nNewLevel)
    end
end

-- 订阅升级事件，传入自定义参数 1
g_luaEventPublisher:Subscribe(LUA_EVENT_ACTOR_LEVELUP, OnPlayerLevelUp, 1)

-- ✅ 触发事件
local function TriggerLevelUp(nActorID)
    local nOldLevel = GetActorLevel(nActorID)
    local nNewLevel = nOldLevel + 1

    -- 更新等级
    SetActorLevel(nActorID, nNewLevel)

    -- 触发事件（通知所有订阅者）
    g_luaEventPublisher:FireEvent(LUA_EVENT_ACTOR_LEVELUP,
                                  nActorID, nOldLevel, nNewLevel)
end

-- ✅ 取消订阅
g_luaEventPublisher:Unsubscribe(LUA_EVENT_ACTOR_LEVELUP, OnPlayerLevelUp)
```

---

## 请求处理规范

### 请求函数注册

```lua
-- ===== 注册表定义 (NormalFunRegister.lua / PublicFunRegister.lua) =====
gNormalRequestFun = {}                 -- 普通区请求
gPublicRequestFun = {}                 -- 公共区请求

-- ===== 注册请求函数 =====
-- BadgeServer.lua
gNormalRequestFun["RequestBadgeSmelt"] = 1
gPublicRequestFun["RequestBadgeSmelt"] = 1         -- 公共区也可用
gNormalRequestFun["RequestBadgeOneKeySmelt"] = 1
gPublicRequestFun["RequestBadgeOneKeySmelt"] = 1

-- ===== 请求处理函数标准模板 =====
function RequestBadgeSmelt(nEquipPlace)
    -- ===== 1. 功能开关验证 =====
    if not LuaFuncIsOpen(VersionFuncID_Badge) then
        return
    end

    -- ===== 2. 参数验证 =====
    if not nEquipPlace or nEquipPlace < PERSON_EQUIPPLACE_BADGE_OUTER1 then
        error(0, "[徽章装备强化] 无效的装备位置", nEquipPlace)
        return
    end

    -- ===== 3. 获取请求玩家 =====
    local nActor = GetRequestSerialNo()
    if not nActor or nActor == 0 then
        return
    end

    -- ===== 4. 获取装备信息 =====
    local nEquipUID = EquipGetGoodsUIDByPos(nActor, nEquipPlace)
    if not nEquipUID or nEquipUID == 0 then
        NotifyClientMessage(TipType_Operate, nActor,
                          _GT("该位置没有装备"),
                          InfoPos_ActorUnder)
        return
    end

    -- ===== 5. 获取装备属性 =====
    local HoleProp = tolua.cast(GetBadgeHoleInfo(nActor, nEquipPlace), "SBadgeHole")
    if not HoleProp then
        error(0, "[徽章装备强化] 获取装备孔信息失败")
        return
    end

    -- ===== 6. 业务逻辑检查 =====
    if HoleProp.nSmeltLv >= BADGE_SMELT_LEVEL_MAX then
        NotifyClientMessage(TipType_Operate, nActor,
                          _GT("当前装备已达最高强化等级"),
                          InfoPos_ActorUnder)
        return
    end

    -- ===== 7. 获取配置 =====
    local nextLvScheme = GetBadgeEquipSmeltScheme(nEquipPlace, HoleProp.nSmeltLv + 1)
    if not nextLvScheme then
        error(0, "[徽章装备强化] 配置不存在", nEquipPlace, HoleProp.nSmeltLv + 1)
        return
    end

    -- ===== 8. 计算消耗 =====
    local tCostGoods = BadgeSmelt_CalcCostInfo(nActor, nextLvScheme)

    -- ===== 9. 检查资源 =====
    if not AutoBuy_CheckCondition(nActor, tCostGoods, 0) then
        NotifyClientMessage(TipType_Operate, nActor,
                          _GT("材料不足，强化失败"),
                          InfoPos_ActorUnder)
        return
    end

    -- ===== 10. 扣除资源 =====
    if not AutoBuy_ExeConsume(nActor, tCostGoods, 0,
                            _NGT("徽章装备强化"),
                            OssResDel_FAFEquipSmelt) then
        error(0, "[徽章装备强化] 扣除物品失败")
        return
    end

    -- ===== 11. 更新装备 =====
    if not SetBadgeSmeltLv(nActor, nEquipPlace, HoleProp.nSmeltLv + 1) then
        error(0, "[徽章装备强化] 设置升级属性失败")
        return
    end

    -- ===== 12. 记录日志 =====
    OssSmeltLog(nActor, EQUIP_TYPE_BADGE, EQUIP_MAKE_BADGE_UPLV,
               nEquipPlace, "徽章装备强化成功")

    -- ===== 13. 通知客户端 =====
    ClientRunScript(nActor, StrsCat("ZC_BadgeEquipSmelt_Success(%1,%2)",
                                   nEquipPlace, nextLvScheme.nSmeltLv))

    -- ===== 14. 触发相关事件 =====
    g_luaEventPublisher:FireEvent(LUA_EVENT_BADGE_SMELT_SUCCESS,
                                  nActor, nEquipPlace, nextLvScheme.nSmeltLv)
end
```

---

## 配置管理规范

### 配置文件组织

```lua
-- ===== Lua_Cehua/ChargeCfg.lua =====
-- 配置数据表，由策划维护

-- 充值档位配置
gChargeGradeCfg = {
    [1] = {nID = 1, nAmount = 600, nGiveAmount = 60, szName = "小额充值"},
    [2] = {nID = 2, nAmount = 3000, nGiveAmount = 300, szName = "中额充值"},
    [3] = {nID = 3, nAmount = 10000, nGiveAmount = 2000, szName = "大额充值"},
}

-- 充值多倍送配置
gChargeMultipleCfg = {
    [1] = {
        nBatchID = 1,
        nMultiple = 2,                 -- 2倍
        szDesc = "充值双倍返还",
    },
    [2] = {
        nBatchID = 2,
        nMultiple = 3,                 -- 3倍
        szDesc = "充值三倍返还",
    },
}

-- VIP等级配置
gVIPLevelCfg = {
    [1] = {nLevel = 1, nNeedCharge = 100, tPrivilege = {1, 2, 3}},
    [2] = {nLevel = 2, nNeedCharge = 500, tPrivilege = {1, 2, 3, 4, 5}},
    -- ...
}

-- ===== 配置访问函数 =====
function GetChargeGradeConfig(nGradeID)
    return gChargeGradeCfg[nGradeID]
end

function GetChargeMultipleConfig(nBatchID)
    return gChargeMultipleCfg[nBatchID]
end

function GetVIPLevelConfig(nLevel)
    return gVIPLevelCfg[nLevel]
end

-- ===== 配置验证 =====
local function ValidateChargeConfig()
    -- 验证配置完整性
    for nID, tCfg in gChargeGradeCfg do
        if not tCfg.nAmount or tCfg.nAmount <= 0 then
            error(0, "充值配置无效", nID)
            return false
        end
    end

    return true
end

-- 服务器启动时验证
if not ValidateChargeConfig() then
    error(0, "充值配置验证失败")
end
```

---

## 错误处理规范

### 日志级别

```lua
-- ===== 日志函数 =====
error(moduleID, message, ...)          -- 严重错误
warning(moduleID, message, ...)        -- 警告
emphasis(level, message, ...)          -- 强调信息
-- TraceLn 在 Lua 中不常用，主要在 C++ 中使用

-- ✅ 正确示例
function ProcessPlayerCharge(nActorID, nChargeID)
    -- 严重错误：数据不一致
    if not nActorID or nActorID == 0 then
        error(0, "【充值处理】玩家ID无效", nActorID)
        return
    end

    -- 警告：非致命问题
    local nVIPLevel = GetActorVIPLevel(nActorID)
    if nVIPLevel >= MAX_VIP_LEVEL then
        warning(0, "【充值处理】玩家VIP已达上限", nActorID, nVIPLevel)
    end

    -- 强调：重要操作日志
    emphasis(0, "【充值处理】玩家充值成功", nActorID, nChargeID)
end
```

### OSS 日志规范

```lua
-- ===== OSS 日志函数 =====
OssSmeltLog(nActor, nEquipType, nActionType, nEquipPos, szDesc)
OssExpLog(nActor, nExpGain, szReason)
OssZuanLog(nActor, nAmount, szReason)
OssYuanBaoLog(nActor, nAmount, szReason)

-- ✅ 正确示例
function GiveExpReward(nActorID, nExp, szReason)
    -- 增加经验
    local bSuccess = AddActorExp(nActorID, nExp)

    if bSuccess then
        -- 记录 OSS 日志
        OssExpLog(nActorID, nExp, szReason)
    end
end

function ConsumeZuan(nActorID, nAmount, szReason)
    -- 扣除钻石
    local bSuccess = ReduceActorZuan(nActorID, nAmount)

    if bSuccess then
        -- 记录 OSS 日志（负数表示扣除）
        OssZuanLog(nActorID, -nAmount, szReason)
    end
end
```

### 玩家提示

```lua
-- ===== 消息提示类型 =====
TipType_Operate = 1                    -- 操作提示
TipType_System = 2                     -- 系统消息
TipType_Success = 3                    -- 成功提示

-- ===== 提示位置 =====
InfoPos_ActorUnder = 1                 -- 角色下方
InfoPos_Center = 2                     -- 屏幕中央
InfoPos_Screen = 3                     -- 全屏提示

-- ✅ 正确示例
function NotifyPlayer(nActorID, szMessage, nType, nPos)
    NotifyClientMessage(nType or TipType_Operate,
                       nActorID,
                       szMessage,
                       nPos or InfoPos_ActorUnder)
end

-- 操作失败提示
NotifyPlayer(nActorID, _GT("材料不足，强化失败"))

-- 成功提示
NotifyPlayer(nActorID, _GT("强化成功！"), TipType_Success, InfoPos_Center)

-- 系统公告
NotifyPlayer(nActorID, _GT("服务器将在10分钟后维护"), TipType_System, InfoPos_Screen)
```

---

## C++/Lua 交互规范

### C++ 导出的 Lua 函数

```lua
-- ===== 实体属性访问 =====
GetActorProperty(nActor, propertyID)   -- 获取属性
SetActorProperty(nActor, propertyID, value)  -- 设置属性
GetActorLevel(nActor)                  -- 获取等级
GetActorName(nActor)                   -- 获取名字

-- ===== 装备操作 =====
EquipGetGoodsUIDByPos(nActor, nPos)    -- 获取装备UID
GetBadgeHoleInfo(nActor, nPos)         -- 获取装备信息
SetBadgeSmeltLv(nActor, nPos, nLevel)  -- 设置强化等级

-- ===== 数据持久化 =====
GetOwnData(nActor, category, id, slot) -- 读取玩家数据
SetOwnData(nActor, category, id, slot, value)  -- 保存玩家数据

-- ===== 资源管理 =====
AutoBuy_CheckCondition(nActor, tCostList, nMode)  -- 检查资源
AutoBuy_ExeConsume(nActor, tCostList, nMode, szDesc, nLogType)  -- 扣除资源

-- ===== 客户端通信 =====
ClientRunScript(nActor, szScript)      -- 执行客户端Lua
NotifyClientMessage(nType, nActor, szMsg, nPos)  -- 发送消息

-- ===== 跨服务器调用 =====
SocialServerRemoteCall(szFunc, callback, ...)  -- 调用社交服务器
BroadcastBridgeCall(worldID, endpoint, func, ...)  -- 广播调用

-- ===== 时间和世界 =====
os.time()                              -- 当前时间戳
LuaGetThisGameWorldID()               -- 当前世界ID
LuaGetPublicGameWorldID()             -- 公共世界ID
GetCurZoneSvrHardID()                 -- 场景服务器硬件ID

-- ===== 字符串工具 =====
StrsCat(format, ...)                   -- 格式化字符串
_GT(str)                               -- 标记为可翻译
_NGT(str)                              -- 标记为不翻译
```

### 数据持久化示例

```lua
-- ===== PlayData 分类 =====
PLAYDATA_TASK = 0                      -- 任务数据
PLAYDATA_OTHER = 1                     -- 其他数据
PLAYDATA_DAILY = 2                     -- 每日数据

-- ✅ 任务进度保存
function FrameKillAndCount:OnKillMonster(nMonsterID)
    local counter_info = self.temp_data[nMonsterID]

    -- 读取当前击杀数
    local nCount = GetOwnData(self.actor, PLAYDATA_TASK,
                             self.id, counter_info[4])
    nCount = nCount + 1

    -- 保存新的击杀数
    SetOwnData(self.actor, PLAYDATA_TASK,
              self.id, counter_info[4], nCount)

    -- 更新内存缓存
    counter_info[1] = nCount

    -- 通知玩家
    local szMsg = StrsCat(_GT("%1: 击杀%2(%3/%4)"),
                         self.name,
                         GetMonsterName(nMonsterID),
                         nCount,
                         counter_info[2])
    NotifyClientMessage(TipType_Operate, self.actor, szMsg, InfoPos_ActorUnder)

    -- 检查是否完成
    if nCount >= counter_info[2] then
        self:Update()
    end
end
```

---

## 最佳实践检查清单

### 代码质量

- [ ] 所有函数添加了注释说明用途
- [ ] 使用类型前缀（n/sz/b/t/f）
- [ ] 大驼峰函数名，小驼峰变量名
- [ ] 局部变量使用 `local`
- [ ] 避免全局变量污染
- [ ] 表成员使用 `self.xxx` 而非 `self["xxx"]`

### 功能实现

- [ ] 请求函数进行了完整的参数验证
- [ ] 业务逻辑检查在资源扣除之前
- [ ] 操作成功后记录 OSS 日志
- [ ] 重要操作发送客户端通知
- [ ] 数据修改后触发相关事件
- [ ] 配置数据集中在 Lua_Cehua/ 目录

### 性能优化

- [ ] 避免在循环中调用 C++ 函数
- [ ] 使用缓存避免重复计算
- [ ] 大表使用 pairs/ipairs 而非 for i=1,#t
- [ ] 字符串拼接使用 StrsCat 而非 .. 操作符

### 错误处理

- [ ] 关键路径使用 error() 记录错误
- [ ] 非致命问题使用 warning()
- [ ] 重要操作使用 emphasis()
- [ ] 所有 C++ 调用检查返回值
- [ ] 操作失败提示玩家原因

---

**参考代码**: PerfectCharge.lua, ClanServer.lua, BadgeServer.lua, TaskServer.lua, HuoDongModule.lua
