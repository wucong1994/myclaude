---
name: EventID 分段分配表
description: EventDef.lua 中 EventID 的模块分段预留规则和已知分段范围
type: reference
originSessionId: bf3a8cf1-e496-48a1-95f0-553621de653d
---
# EventID 分段分配表（L3）

## 分配规则

- 所有客户端事件ID统一在 `Lua/Common/EventDef.lua` 定义
- 每个模块预留 10 个 ID
- 禁止在模块文件内定义全局 EventID
- 新增 EventID 时查找当前最大值，在对应模块段内追加

## 分段结构

> 具体分段范围需要读取 EventDef.lua 确认。工作中发现新分段时追加到此表。

| 模块 | ID 范围 | 说明 |
|------|---------|------|
| _(待填充)_ | _(工作中从 EventDef.lua 读取后补充)_ | |

## 使用方式

```lua
-- 定义（在 EventDef.lua 中）
EventID.BROADCAST_CUSTOM_CHANGED = 下一个可用 ID

-- 触发
rktEventEngine:FireEvent(EventID.BROADCAST_CUSTOM_CHANGED, data)

-- 订阅
rktEventEngine:SubscribeExecute(EventID.BROADCAST_CUSTOM_CHANGED, self.OnChanged, self)
```

> 此文件为增量填充式：每次使用 EventDef.lua 时，将发现的分段信息补充到表中
