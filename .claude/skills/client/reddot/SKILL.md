---
name: reddot
description: 新增功能模块的红点时使用——列出 SysRedDotsMgr 注册方式、主界面入口红点配置、UI 显示接口，确保红点链路完整
---

# 红点系统规范

> 以下仅整理了**主界面右下角入口**（`MainRightBottom`）的红点配置流程。其他位置（右上角、中间底部等）的红点机制类似但表名和事件不同，待后续补充。

## 新增模块红点完整步骤（主界面右下角）

新功能需要在主界面右下角入口显示红点时，按以下 5 步配置，**缺一不可**：

### 第1步：SysRedDotsMgr 注册红点项

在 `Lua/GuiSystem/SysRedDotsMgr.lua` 的 `MainRightBottom.Layout` 中添加：

```lua
SysRedDotsMgr.MainRightBottom = {
    Layout = {
        -- ...已有模块...
        [_GT("我的模块")] = {flag = false, pos = LayoutPos.RightTop},
    }
}
```

**key 必须与 `MainRBLayoutCfg.lua` 中的 `layout` 字段完全一致。**

### 第2步：GameHelp:MainRightIsCanUpGrade 添加判断

在 `Lua/Client/GameHelp.lua` 的 `MainRightIsCanUpGrade` 函数中添加新 index：

```lua
elseif nIndex == 33 then
    return IGame.MyClient:HasUpgradable()
```

**index 顺序递增，不能重复。**

### 第3步：FunName_TransName 映射

在 `Lua/GuiSystem/WindowList/MainRightBottomWindow.lua` 的 `FunName_TransName` 表中添加：

```lua
FunName_TransName = {
    -- ...已有模块...
    [_GT("我的模块")] = 33,  -- 与 MainRightIsCanUpGrade 的 index 一致
}
```

### 第4步：EventIdToLayoutName 事件映射

在同文件的 `EventIdToLayoutName` 表中添加事件触发：

```lua
EventIdToLayoutName = {
    -- ...已有模块...
    [_GT("我的模块")] = {EVENT_MY_DATA_UPDATE,},
}
```

### 第5步：MainRightBottomWindow 注册事件

在 `SubscribeWinExecute` 和 `UnSubscribeWinExecute` 中添加事件订阅：

```lua
-- Subscribe
rktEventEngine.SubscribeExecute(EVENT_MY_DATA_UPDATE, SOURCE_TYPE_SYSTEM, 0, self.OnEventRefreshRedDot, self)

-- UnSubscribe
rktEventEngine.UnSubscribeExecute(EVENT_MY_DATA_UPDATE, SOURCE_TYPE_SYSTEM, 0, self.OnEventRefreshRedDot, self)
```

**注意 SOURCE_TYPE 与 Client 中 FireEvent 的 sourceType 一致。**

---

## Client 侧红点缓存

**原则**：外部（主界面等）查红点读缓存，不实时计算；内部（界面详情）用具体逻辑判断。

```lua
-- 缓存变量
local m_bHasUpgradable = false

-- 刷新缓存（协议回调/物品变化等触发）
function MyClient:RefreshRedDotCache()
    m_bHasUpgradable = self:_CalcHasUpgradable()
    SysRedDotsMgr.UpdateSysRedDot("MainRightBottom", _GT("我的模块"), m_bHasUpgradable)
end

-- 外部查询（读缓存，如 GameHelp:MainRightIsCanUpGrade）
function MyClient:HasUpgradableCache()
    return m_bHasUpgradable
end

-- 内部计算（不对外调用）
function MyClient:_CalcHasUpgradable()
    -- 遍历判断逻辑...
end
```

**刷新时机**（每个协议回调 FireEvent 后调用 `RefreshRedDotCache`）：
- 升级/激活/幻化等协议返回
- 物品数量变化（影响消耗判断）
- 登录数据初始化

**界面内红点**：打开界面时用具体逻辑实时判断（如 `IsTypeBroadcastUpgradable`），不走缓存。

## 物品变化监听（GoodsChangeConfig）

红点涉及物品消耗判断时，需要监听物品增减来刷新缓存。**不要直接监听事件**，通过 `Lua_CeHua/GoodsChangeConfig.lua` 配置表分发：

### 第1步：注册回调

在 `gGoodsAddCallBack` 和 `gGoodsRemoveCallBack` 两个表中添加同一 index：

```lua
-- gGoodsAddCallBack
[67] = "IGame.MyClient:OnEventGoodsChange(%1)",   -- 模块名 物品变化

-- gGoodsRemoveCallBack（同 index）
[67] = "IGame.MyClient:OnEventGoodsChange(%1)",   -- 模块名 物品变化
```

index 顺序递增，不能重复。

### 第2步：Client 添加回调函数

```lua
function MyClient:OnEventGoodsChange(nGoodsID)
    self:RefreshRedDotCache()
end
```

### 第3步：物品关联（策划配）

在物品表（Leechdom.csv / Equipment.csv）中配置物品 ID 关联到功能 ID。此步由策划负责，代码侧不需要额外处理。

### 机制说明

`GoodsChangeClient` 监听 `EVENT_SKEP_ADD_GOODS` / `EVENT_SKEP_REMOVE_GOODS` → 按物品 ID 查关联功能 ID → 调用 `gGoodsAddCallBack[功能ID]` / `gGoodsRemoveCallBack[功能ID]` 回调字符串。

---

## UI 侧红点显示

### 方式1：UIFunction.ShowRedDotImg（自动生成红点组件）

```lua
UIFunction.ShowRedDotImg(parentTransform, bShow)
-- parentTransform: Transform（不是 GameObject）
-- bShow: bool
```

适用：UIControl Item 上的红点，不需要预设红点组件。

### 方式2：SysRedDotsMgr.RefreshRedDot（批量刷新）

```lua
-- 在 Window 的事件回调中批量刷新 Toggle/按钮红点
function MyWindow:RefreshRedDot(_, _, _, evtData)
    local redDotObjs = {
        [_GT("子项1")] = self.m_Tgls[1],
        [_GT("子项2")] = self.m_Tgls[2],
    }
    SysRedDotsMgr.RefreshRedDot(redDotObjs, "MyModule", evtData)
end
```

适用：Window 内多个 Toggle 页签红点，由红点系统统一管理。

---

## 红点系统调用链

```
数据变更 → Client FireEvent
    ↓
MainRightBottomWindow:OnEventRefreshRedDot 收到事件
    ↓
FindLayoutNameFormEventId(eventId) 查 EventIdToLayoutName
    ↓
标记 m_tCacheIndexRefreshRedDot[layoutName] = true
    ↓
协程遍历 FunName_TransName
    ↓
GameHelp:MainRightIsCanUpGrade(index) 判断红点状态
    ↓
SysRedDotsMgr.UpdateSysRedDot("MainRightBottom", layoutName, flag)
    ↓
REDDOT_UI_EVENT_MAIN_RIGHT_BOTTOM 事件触发
    ↓
主界面入口按钮显示/隐藏红点
```

---

## 注意事项

- **key 一致**：`MainRBLayoutCfg.layout` = `SysRedDotsMgr.Layout` key = `FunName_TransName` key = `EventIdToLayoutName` key，全部用 `_GT("模块名")`
- **index 唯一**：`FunName_TransName` 的 value 与 `MainRightIsCanUpGrade` 的 nIndex 一一对应
- **SOURCE_TYPE 匹配**：事件订阅的 sourceType 必须与 FireEvent 的一致
- **Subscribe/UnSubscribe 成对**：订阅和反订阅都要加，防泄漏
