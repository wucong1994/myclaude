---
name: 网络协议速查
description: Network:Send/RegHandler/Dispatch 全流程、协议文件禁改规则、跨服通信 Endpoint 选择
type: reference
originSessionId: bf3a8cf1-e496-48a1-95f0-553621de653d
---
# 网络协议速查（L2）

## 消息流

```
发送: Network:Send(msg, MODULE_ID, ACTION_ID, ENDPOINT)
       → rktProtocolCenter 序列化 → TCP →

接收: TCP → NetMessageDispatcher:Dispatch(module, action, body)
       → 各模块注册的 Handler
```

## 发送协议

```lua
local msg = { field1 = value1, field2 = value2 }
IGame.Network:Send(msg, MSG_MODULEID_XXX, MSG_XXX_ACTION, MSG_ENDPOINT_GAME)
-- 跨服协议用 MSG_ENDPOINT_SOCIAL
```

## 注册/注销 Handler

```lua
-- 注册（通常在 Initialize 中）
IGame.Network:RegHandler(MODULE_ID, ACTION_ID, self.OnXxxHandler, self)

-- 注销（必须在 Destroy 中全部反注册）
IGame.Network:UnRegHandler(MODULE_ID, ACTION_ID)
```

## 协议定义

- `AllProtocol.lua` — 自动生成，**禁止手改**
- `ProtocolModuleActionMap.lua` — 自动生成，**禁止手改**
- 协议常量定义在各模块或 Protocol/ 下对应文件

## Endpoint 选择

| Endpoint | 用途 |
|----------|------|
| `MSG_ENDPOINT_GAME` | 游戏服（默认） |
| `MSG_ENDPOINT_SOCIAL` | 跨服/社交服 |

## 注意事项

- Handler 收到的是反序列化后的 table，字段名与协议定义一致
- Destroy 中必须 UnRegHandler 所有已注册的，否则泄漏
- 协议字段名以服务端定义为准，写前 grep 验证

## 深度知识 → L3 / Skill

- Part 协议解析 → 调用 `part-protocol` skill | [增量踩坑](network/binary-reader.md)
