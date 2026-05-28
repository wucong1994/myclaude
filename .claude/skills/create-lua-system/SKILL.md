---
name: create-lua-system
description: 创建新的 Lua 游戏系统模块
version: 1.0.0
author: Claude Code
tags:
  - lua
  - gameplay
  - script
  - system
---

# 创建新的 Lua 游戏系统

根据 LONGWU 项目的 Lua 架构，创建一个新的游戏系统模块。

## 输入参数

- `system_name`: 系统名称（如 Badge、Marriage、Arena）
- `system_desc`: 系统描述（中文）
- `system_type`: 系统类型
  - `server`: 服务器逻辑系统（带请求处理）
  - `task`: 任务模板系统
  - `activity`: 活动系统（继承 HuoDongModule）
  - `manager`: 管理器系统

## 执行步骤

### 1. 创建目录结构

```
Bin/Server/Data/Lua/<SystemName>/
├── <SystemName>Server.lua       # 主逻辑
├── <SystemName>Config.lua       # 配置访问
└── <SystemName>UI.lua           # UI 交互（可选）

Bin/Server/Data/Lua_Cehua/
└── <SystemName>Cfg.lua          # 策划配置
```

### 2. 生成主逻辑文件

**ServerSystem 模板**：
```lua
-----------------------------------------------------------------------------------------------------
-- 文件名: <SystemName>Server.lua
-- 描  述: <系统描述>
-----------------------------------------------------------------------------------------------------

RequireVersionFile("common/class.lua")
RequireVersionFile("common/LuaEvent.lua")

-- 全局数据缓存
g<SystemName>DataCache = {}

-- 常量定义
local MAX_<SYSTEM_NAME>_COUNT = 100

-- 请求函数注册
gNormalRequestFun["Request<SystemName>Action"] = 1
gPublicRequestFun["Request<SystemName>Action"] = 1

-- 请求处理函数
function Request<SystemName>Action(param1, param2)
    -- 1. 功能开关验证
    if not LuaFuncIsOpen(VersionFuncID_<SystemName>) then
        return
    end

    -- 2. 参数验证
    if not param1 or param1 <= 0 then
        return
    end

    -- 3. 获取请求玩家
    local nActor = GetRequestSerialNo()
    if not nActor or nActor == 0 then
        return
    end

    -- 4. 业务逻辑处理
    -- ...

    -- 5. 通知客户端
    ClientRunScript(nActor, StrsCat("ZC_<SystemName>_Success(%1)", param1))
end

-- 事件处理
local function OnPlayerLogin(nActorID)
    -- 处理玩家登录
end

g_luaEventPublisher:Subscribe(LUA_EVENT_ACTOR_LOGIN, OnPlayerLogin)
```

**Activity 模板**：
```lua
-----------------------------------------------------------------------------------------------------
-- 文件名: <SystemName>HD.lua
-- 描  述: <系统描述>活动
-----------------------------------------------------------------------------------------------------

RequireVersionFile("huodong/HuoDongBack/HuoDongModule.lua")

-- 继承活动基类
<SystemName>HD = HuoDongModule:new {}

function <SystemName>HD:CanCreate()
    if IsPublicGameWorld() then
        return false, _NGT("【<系统描述>】公共区不能开启活动")
    end
    return true
end

function <SystemName>HD:Begin()
    emphasis(0, "【活动后台 - <系统描述>】开始", self.nID, self.strName)
    -- 活动开始逻辑
end

function <SystemName>HD:End()
    emphasis(0, "【活动后台 - <系统描述>】结束", self.nID, self.strName)
    -- 活动结束逻辑
end
```

### 3. 生成配置文件

```lua
-----------------------------------------------------------------------------------------------------
-- 文件名: <SystemName>Cfg.lua
-- 描  述: <系统描述>配置数据
-----------------------------------------------------------------------------------------------------

g<SystemName>Cfg = {
    [1] = {
        nID = 1,
        szName = "配置项1",
        nValue = 100,
    },
    [2] = {
        nID = 2,
        szName = "配置项2",
        nValue = 200,
    },
}

-- 配置访问函数
function Get<SystemName>Config(nID)
    return g<SystemName>Cfg[nID]
end
```

### 4. 注册到初始化脚本

在 `initcommon.lua` 或对应的初始化脚本中添加：
```lua
RequireVersionFile("<SystemName>/<SystemName>Server.lua")
```

## 自动化选项

- [x] 根据系统类型生成对应模板
- [x] 自动注册请求函数
- [x] 自动订阅常用事件
- [x] 生成配置文件框架
- [x] 符合 Lua 编码规范

## 输出

生成完整的 Lua 游戏系统，包括：
- 主逻辑文件
- 配置文件
- 请求处理框架
- 事件处理框架
- OSS 日志集成
