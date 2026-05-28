---
name: event-system
description: 使用 rktEventEngine 订阅/发送事件时使用——列出正确的调用方式、参数格式和 UI 层 SubControlExecute 机制
---

# 事件系统规范

## rktEventEngine 核心接口

> 全部用**点号**调用（`.`），不是冒号（`:`）。

### 订阅事件

```lua
rktEventEngine.SubscribeExecute(event, srctype, srcid, handler, receiver)
```

### 反订阅事件

```lua
rktEventEngine.UnSubscribeExecute(event, srctype, srcid, handler, receiver)
```

### 发送事件

```lua
rktEventEngine.FireEvent(event, srctype, srcid)
```

## 参数说明

| 参数 | 类型 | 说明 |
|------|------|------|
| `event` | number | 事件ID（定义在 `EventDef.lua`） |
| `srctype` | number | 来源类型（`SOURCE_TYPE_SYSTEM` / `SOURCE_TYPE_PERSON` / `SOURCE_TYPE_SKEP` 等） |
| `srcid` | number | 来源ID（通常为 `0`） |
| `handler` | function | 回调函数引用（**不要用 `handler()` 包裹**） |
| `receiver` | table | 回调接收者（通常为 `self`） |

## handler 参数写法

**正确**：直接传函数引用 + self

```lua
rktEventEngine.SubscribeExecute(EVENT_XXX, SOURCE_TYPE_SYSTEM, 0, self.OnDataUpdate, self)
rktEventEngine.UnSubscribeExecute(EVENT_XXX, SOURCE_TYPE_SYSTEM, 0, self.OnDataUpdate, self)
```

**错误**：用 `handler()` 包裹（每次创建新闭包，反注册匹配不上）

```lua
-- 错误！Subscribe 和 UnSubscribe 的 handler 不是同一个引用
rktEventEngine.SubscribeExecute(EVENT_XXX, SOURCE_TYPE_SYSTEM, 0, handler(self, self.OnDataUpdate), self)
```

## UI 层事件订阅机制

UIControl / UISubPanel / UIWindow 基类提供 `SubControlExecute` / `UnSubControlExecute`，**Show 时自动调用注册，Hide/Destroy 时自动调用反注册**。

```lua
function MyWidget:SubControlExecute()
    rktEventEngine.SubscribeExecute(EVENT_XXX, SOURCE_TYPE_SYSTEM, 0, self.OnDataUpdate, self)
end

function MyWidget:UnSubControlExecute()
    rktEventEngine.UnSubscribeExecute(EVENT_XXX, SOURCE_TYPE_SYSTEM, 0, self.OnDataUpdate, self)
end

function MyWidget:OnDataUpdate()
    -- 刷新界面
end
```

**不要在 Attach/OnDestroy 中手动 Subscribe/UnSubscribe**，统一用 `SubControlExecute` 机制。

UIWindow 额外有 `SubscribeWinExecute` / `UnSubscribeWinExecute`（Show/Hide 时自动调用），功能相同。

## Client 层事件订阅

Client 在 `Subscribe` / `UnSubscribe` 中注册，`Initalize` 调 Subscribe，`Destroy` 调 UnSubscribe：

```lua
function MyClient:Subscribe()
    rktEventEngine.SubscribeExecute(EVENT_XXX, SOURCE_TYPE_SKEP, 0, self.OnGoodsChange, self)
end

function MyClient:UnSubscribe()
    rktEventEngine.UnSubscribeExecute(EVENT_XXX, SOURCE_TYPE_SKEP, 0, self.OnGoodsChange, self)
end
```

## 事件定义

新事件在 `Lua/Common/EventDef.lua` 中定义，ID 按模块分段预留（每段10个）：

```lua
EVENT_CUSTOM_BROADCAST_DATA_UPDATE = 931216  -- 定制传闻数据更新
```

## 注意事项

- **点号调用**：`rktEventEngine.SubscribeExecute`（不是冒号）
- **handler 直接引用**：`self.OnXxx, self`（不用 `handler()` 包裹）
- **Subscribe/UnSubscribe 成对**：参数完全一致才能正确反注册
- **sourceType 匹配**：订阅的 srctype 必须与 FireEvent 的 srctype 一致
- **数据变化事件由 Part 发**（有 Part 时），Client 不发数据变化事件
