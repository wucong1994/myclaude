---
name: 模块系统速查
description: IGame 按需加载机制、ModuleList 注册、模块 Initialize/Destroy 生命周期、数据清理钩子
type: reference
originSessionId: bf3a8cf1-e496-48a1-95f0-553621de653d
---
# 模块系统速查（L2）

## 按需加载机制

```lua
-- IGame 全局表 + Metatable
-- 访问 IGame.ModuleName 时自动 require 并调用 Initialize()
local client = IGame.XXXClient  -- 首次访问触发加载
```

## 模块注册

所有模块在 `Lua/Client/ModuleList.lua` 中注册：
```lua
ModuleList = {
    { name = "XXXClient", path = "Client/XXX/XXXClient" },
    ...
}
```

## 生命周期

```
首次访问 → require → Initialize()
            ├── 注册协议 Handler (Network:RegHandler)
            ├── 订阅事件 (rktEventEngine:SubscribeExecute)
            └── 加载静态配置

退出登录 → ExitCleanData()    -- 清空动态数据
切换大区 → SwitchAreaCleanData()  -- 清空区域数据
销毁     → Destroy()
            ├── UnRegHandler 所有协议
            ├── UnSubscribeExecute 所有事件
            └── 清空所有数据引用
```

## 初始化顺序（Main.lua）

```
Protocol → Common → Render → Client → GuiSystem → SDK → Login
```

## 新建模块清单

1. `Lua/Client/XXX/XXXClient.lua` — 模块主文件
2. 注册到 `ModuleList.lua`
3. 如需 Part：`Lua/Client/EntityClient/EntityPart/XXXPart.lua`
4. 如需 UI：`Lua/GuiSystem/WindowList/XXX/` 下创建窗口

## 深度知识 → L3 / Skill

- 新建模块完整模板 → 调用 `new-client-module` skill | [增量踩坑](module/new-module-template.md)
