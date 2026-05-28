---
name: 事件系统速查
description: rktEventEngine 订阅/退订/投票/触发 API、EventID 定义规范、UI 层 SubControlExecute 机制
type: reference
originSessionId: bf3a8cf1-e496-48a1-95f0-553621de653d
---
# 事件系统速查（L2）

## 核心 API

```lua
-- 订阅（handler 签名: function(self, event, srctype, srcid, ...) ）
rktEventEngine.SubscribeExecute(eventID, srctype, srcid, handler, selfObj)
rktEventEngine.UnSubscribeExecute(eventID, srctype, srcid, handler, selfObj)

-- 触发（同步执行所有已订阅的 handler）
rktEventEngine.FireEvent(event, srctype, srcid, ...)
-- 第 3 参数 srcid 是事件路由过滤用：0=广播给所有订阅者，非 0=精确匹配特定 srcid 的订阅者
-- 第 4 个起 ... 才是真正的数据参数

-- 投票（可否决，handler 返回 false 阻止）
rktEventEngine.SubscribeVote(eventID, srctype, srcid, handler, selfObj)
rktEventEngine.UnSubscribeVote(eventID, srctype, srcid, handler, selfObj)
rktEventEngine.FireVote(event, srctype, srcid, ...) -- 返回 bool
```

## 回调参数映射

FireExecute 内部有两段分发：
```lua
function FireExecute(event, srctype, srcid, ...)
    if 0 ~= srcid then fireExecute(event, srctype, srcid, ...) end  -- 特定 srcid
    fireExecute(event, srctype, 0, ...)                               -- 全量广播
end
```

回调接收参数顺序：`handler(o.obj, event, srctype, srcid, ...)`

**陷阱示例 — srcid 和数据混淆**：
```lua
-- ❌ 错误：数据传到了 srcid 位置
FireEvent(EVENT_ID, SOURCE_TYPE, data)
-- FireExecute 第二段把 srcid 覆盖为 0，数据丢失
-- 回调 handler(event, srctype, 0)  → 取不到 data

-- ✅ 正确：数据放到 ... vararg 位置
FireEvent(EVENT_ID, SOURCE_TYPE, 0, data)
-- 回调 handler(event, srctype, 0, data)  → data 正确
-- SubscribeExecute 的回调签名需对应: (_, _, _, data) 三个下划线跳过 event/srctype/srcid
```

## 三级寻址

事件ID → 源类型 → 源ID（用于精确过滤事件来源）

## EventID 规范

- **定义位置**：统一在 `Lua/Common/EventDef.lua`
- **分段管理**：每个模块预留 10 个 ID
- **禁止**：在模块文件内定义全局 EventID

## 典型流程

```
协议到达 → Client Handler 更新数据 → FireEvent(EventID.XXX_CHANGED)
    → UI 层 SubscribeExecute 收到 → 刷新界面
```

## UI 层快捷机制

`SubControlExecute`：UI 基类提供的子控件事件分发，减少手动 Subscribe 代码

## 注意事项

- 订阅必须有对应退订（通常在 Uninitialize/OnDetach 中）
- FireEvent 参数与 handler 参数一一对应，无自动打包
- 避免在 FireEvent 回调中再 FireEvent 同一事件（循环触发）

## 深度知识 → L3 / Skill

- 事件系统详细 API → 调用 `event-system` skill
- [EventID 分段分配表](event/eventid-allocation.md) — 记忆独有
