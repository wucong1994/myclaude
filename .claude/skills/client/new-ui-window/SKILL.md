---
name: new-ui-window
description: 新建 UIWindow 主窗口时使用——输出完整代码模板，包含生命周期方法、事件绑定、注册说明。
---

# UIWindow 模板

**文件位置：** `Lua/GuiSystem/WindowList/<功能目录>/<WindowName>.lua`

**注册（两处）：**
```lua
-- GuiWindowList.lua
WindowList["MyWindow"] = { script = "GuiSystem/WindowList/<目录>/MyWindow", layer = "WindowLayer" }

-- GuiAssetList.lua
AssetList["MyWindow"] = { prefab = "Assets/..../MyWindow.prefab" }
```

## 代码模板

```lua
-- ============================================================
-- <功能描述>（UIWindow）
-- ============================================================

local MyWindow = UIWindow:new { windowName = "MyWindow" }

-- prefab 实例化完成后调用，绑定序列化组件
function MyWindow:OnAttach(obj)
    UIWindow.OnAttach(self, obj)
    -- 序列化工具自动生成的绑定代码（勿手写，由工具生成）
    -- self.Controls.m_CloseBtn     -- Button
    -- self.Controls.m_TitleTxt     -- Text

    -- 不支持序列化的组件：从已序列化节点手动取
    -- self.m_slider = self.Controls.m_SliderNode:GetComponent(typeof(UnityEngine.UI.Slider))

    self:AddListener(self.Controls.m_CloseBtn, "onClick", self.OnClickClose, self)
end

-- UIManager:ShowWindow("MyWindow") 时触发
-- prefab 可能尚未加载，用 self:isLoaded() 判断
function MyWindow:Show()
    if not self:isLoaded() then return end
    self:RefreshView()
end

function MyWindow:Hide()
end

function MyWindow:OnDestroy()
end

-- UIWindow 框架在 Show 后自动调用
function MyWindow:SubscribeWinExecute()
    -- rktEventEngine:SubscribeExecute(EVENT_XXX, SOURCE_TYPE_SYSTEM, 0, handler(self, self.OnXxxEvent), self)
end

-- UIWindow 框架在 Hide 后自动调用
function MyWindow:UnSubscribeWinExecute()
    -- rktEventEngine:UnSubscribeExecute(EVENT_XXX, SOURCE_TYPE_SYSTEM, 0, handler(self, self.OnXxxEvent))
end

-- ── 内部方法 ──────────────────────────────────────────────

function MyWindow:RefreshView()
end

function MyWindow:OnClickClose()
    UIManager:HideWindow("MyWindow")
end

return MyWindow
```

## 关键规则

- **重写父类函数必须调用基类**：凡是重写 `OnAttach`/`OnDestroy`/`Show`/`Hide`/`SubscribeWinExecute`/`UnSubscribeWinExecute` 等父类已有的函数，函数体内必须调用对应基类方法（如 `UIWindow.OnDestroy(self)`、`UIWindow.Show(self, true)`）
- **新建窗口前必须询问用户**：是否使用通用窗口框架（`AddCommonWindowToThisWindow`）。不是所有窗口都有通用框架，弹窗类通常自带关闭按钮，不用通用框架
- **新建窗口前必须询问用户层级**：`OnAttach` 第三参数指定层级，非默认层级时写 `UIWindow.OnAttach(self, obj, UIManager._MainHUDLayer)`。可选：`_BackgroundLayer` / `_MainHUDLayer` / `_WindowLayer`（默认，不传即可）/ `_SpecialTopLayer`
- `AddListener` 第一个参数是**组件本身**，不是 `.gameObject`
- `Show()` 时 prefab 可能未加载，未加载逻辑移到 `OnAttach` 末尾执行
- UI 事件销毁时框架自动清理，无需手动 RemoveListener
- UI 层级选项：`BackgroundLayer` → `MainHUDLayer` → `WindowLayer`（默认）→ `SpecialTopLayer`
- **Prefab 命名**：可以不带下划线，如 `CustomWindow.prefab`、`BroadcastConfirmWindow.prefab`
