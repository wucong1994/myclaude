---
name: show-tips
description: 需要在 Lua 代码中显示飘字提示时使用——提供正确接口、参数说明和常见用法示例。
---

# 飘字提示规范

## 正确接口

```lua
IGame.ChatClient:addSystemTips(nTipType, nInfoPos, szText)
```

**不要用** `UIFunction.ShowTips()`——那是旧封装，内部也调此接口，但多一层无意义的封装。

## 参数

| 参数 | 常用值 | 说明 |
|------|--------|------|
| `nTipType` | `TipType_Operate` | 操作反馈类飘字（按钮点击、状态提示等） |
| | `TipType_SystemTips` | 系统通知类飘字（聊天频道消息等） |
| `nInfoPos` | `InfoPos_ActorUnder` | 角色头像下方（最常用） |
| | `InfoPos_ClanChat + InfoPos_MainChat` | 帮会+主聊天频道（语音通知等） |
| `szText` | `_GT("...")` | 玩家可见文本，必须加 `_GT()` |

## 常用写法

```lua
-- 普通操作反馈（最常见）
IGame.ChatClient:addSystemTips(TipType_Operate, InfoPos_ActorUnder, _GT("材料不足"))

-- 带变量拼接
IGame.ChatClient:addSystemTips(TipType_Operate, InfoPos_ActorUnder,
    SPrintf(_GT("收集%1个广播后，可激活属性"), nThreshold, "%d"))

-- 带变量（无格式要求）
IGame.ChatClient:addSystemTips(TipType_Operate, InfoPos_ActorUnder,
    StrsCat(_GT("主题%1不可用"), tostring(nThemeID)))
```

## 注意事项

- `szText` 中的中文必须用 `_GT()` 包裹（参见 `.claude/localization.md`）
- 纯操作反馈统一用 `TipType_Operate` + `InfoPos_ActorUnder`，不要自行组合其他值
- 不要在同一帧连续多次调用，会堆叠飘字
