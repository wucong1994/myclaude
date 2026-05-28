---
name: new-ui-subpanel
description: 新建 UISubPanel 异步子面板时使用——输出完整代码模板，包含异步加载、SetData 缓存、生命周期。
---

# UISubPanel 模板

**适用场景：** 子窗体 prefab 需要异步加载（区别于 UIControl 的同步挂载）

**文件位置：** 与父窗口同目录

**父窗口使用方式（OnAttach 中）：**
```lua
self.m_xxxPanel = MySubPanel:new()
self.m_xxxPanel:SetSubPanelAssetPath(GuiAssetList.MyModule.MySubPanel)
self.m_xxxPanel:SetSubPanelParentNode(self.Controls.m_RightNode)
-- 需要显示时调用：
self.m_xxxPanel:ShowOrFetchSubPanel()
self.m_xxxPanel:SetData({ ... })
-- 销毁时：
self.m_xxxPanel:Destroy()
self.m_xxxPanel = nil
```

## 代码模板

```lua
-- ============================================================
-- <功能描述>（UISubPanel）
-- ============================================================

local MySubPanel = UISubPanel:new { windowName = "MySubPanel" }

-- prefab 异步加载完成后调用，绑定序列化组件
function MySubPanel:Attach()
    -- 序列化工具自动生成的绑定代码
    -- self.Controls.m_TitleTxt    -- Text
    -- self.Controls.m_ConfirmBtn  -- Button

    self:AddListener(self.Controls.m_ConfirmBtn, "onClick", self.OnClickConfirm, self)

    -- Attach 完成后处理已缓存的数据
    if self.m_pendingData then
        self:RefreshView(self.m_pendingData)
        self.m_pendingData = nil
    end
end

-- 外部调用入口，prefab 未加载时缓存，Attach 后再执行
function MySubPanel:SetData(data)
    if not self:isLoaded() then
        self.m_pendingData = data
        return
    end
    self:RefreshView(data)
end

-- Show/Hide 无特殊逻辑不重写，基类 UISubPanel 已实现

function MySubPanel:OnDestroy()
    UISubPanel.OnDestroy(self)
end

-- ── 内部方法 ──────────────────────────────────────────────

function MySubPanel:RefreshView(data)
    if not data then return end
    -- self.Controls.m_TitleTxt.text = data.szTitle or ""
end

function MySubPanel:OnClickConfirm()
end

return MySubPanel
```

## 关键规则

- **Attach 只做一次**：UISubPanel 的 `new` + `SetSubPanelAssetPath` + `SetSubPanelParentNode` 在父窗口 `OnAttach` 中执行一次。只要父 Window 未销毁，后续刷新只调 `SetData`/`ShowOrFetchSubPanel`，**禁止**重新创建实例
- **重写父类函数必须调用基类**：凡是重写 `Attach`/`OnDestroy`/`Show`/`Hide` 等父类已有的函数，函数体内必须调用对应基类方法（如 `UISubPanel.OnDestroy(self)`）
- **Show/Hide 无特殊逻辑不要重写**：基类已含防重入、事件注销等逻辑。如需重写必须调用基类 `UISubPanel.Show(self)` / `UISubPanel.Hide(self)`，**禁止**直接 `self.gameObject:SetActive()`
- **事件订阅用 `SubControlExecute`/`UnSubControlExecute`**：基类在 Show 时自动调 `SubControlExecute`，Hide/Destroy 时自动调 `UnSubControlExecute`。事件订阅写在这两个函数中，**不要在 Attach/OnDestroy 中手动 Subscribe/UnSubscribe**
- `SetData` 必须判断 `isLoaded()`，未加载时缓存到 `m_pendingData`，在 `Attach` 末尾处理
- **销毁用 `panel:Destroy()`**：UISubPanel:Destroy() 内部已包含 `rkt.GResources.DestroyGameObject` + `OnDestroy` 回调，**禁止**外部手动调 `panel:OnDestroy()`
- 显示前必须先调 `SetSubPanelAssetPath` 和 `SetSubPanelParentNode`，再调 `ShowOrFetchSubPanel`
- **资源路径定义在 `GuiAssetList.lua`**：在末尾添加模块子表 `this.MyModule = { MyPanel = this.GuiRootPrefabPath .. "MyModule/MyPanel.prefab" }`，代码中用 `GuiAssetList.MyModule.MyPanel` 引用，**禁止**在 Window 代码中硬编码路径字符串
