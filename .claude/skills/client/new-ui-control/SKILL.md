---
name: new-ui-control
description: 新建 UIControl 列表 Cell 或子控件时使用——输出完整代码模板，包含 Attach、SetData、事件绑定。
---

# UIControl 模板

**适用场景：** 列表 Cell、父窗口内已有节点的子控件（同步，prefab 已存在于场景中）

**文件位置：** 与父窗口同目录，命名加 `Widget` / `Item` 后缀，如 `EquipItem.lua`

**父窗口使用方式：**
```lua
local go = UnityEngine.Object.Instantiate(self.Controls.m_XxxCell.gameObject)
go.transform:SetParent(self.Controls.m_ListNode, false)
local item = MyWidget:new()
item:Attach(go)
item:SetData(data)
```

## 代码模板

```lua
-- ============================================================
-- <功能描述>（UIControl）
-- ============================================================

local MyWidget = UIControl:new { windowName = "MyWidget" }

-- 父窗口克隆 GameObject 后调用，绑定序列化组件（同步执行）
function MyWidget:Attach(obj)
    UIControl.Attach(self, obj)
    -- 序列化工具自动生成的绑定代码
    -- self.Controls.m_NameTxt    -- Text
    -- self.Controls.m_IconImg    -- Image
    -- self.Controls.m_SelectBtn  -- Button

    self:AddListener(self.Controls.m_SelectBtn, "onClick", self.OnClickSelect, self)
end

-- 父窗口调用：item:SetData(data) 刷新显示
-- 禁止父窗口直接操作 Cell 内部组件
function MyWidget:SetData(data)
    self.m_data = data
    -- self.Controls.m_NameTxt.text = data.szName or ""
    -- UIFunction.SetImageSprite(self.Controls.m_IconImg, data.szIconPath)
end

-- Show/Hide 无特殊逻辑不重写，基类 UIControl 已实现

-- 父窗口 OnDestroy 中逐一调用
function MyWidget:OnDestroy()
    UIControl.OnDestroy(self)
end

-- ── 内部方法 ──────────────────────────────────────────────

function MyWidget:OnClickSelect()
    if self.m_data and self.m_data.onSelect then
        self.m_data.onSelect(self.m_data.nID)
    end
end

return MyWidget
```

## 关键规则

- **Attach 只做一次**：`new` + `Attach` 在父窗口 `Attach`/`OnAttach` 中执行一次，保存到 `self.m_xxx`。只要父 Window 未销毁，后续刷新只调 `SetData`，**禁止**在每次 RefreshView 中重新 `new` + `Attach`
- **销毁用 `item:Destroy()`**：UIControl:Destroy() 内部已包含 `rkt.GResources.DestroyGameObject` + `OnDestroy` 回调，**禁止**外部手动调 `OnDestroy()` + `DestroyGameObject()`，直接调 `item:Destroy()` 即可
- **Show/Hide 无特殊逻辑不要重写**：基类 `UIControl:Show()` / `UIControl:Hide()` 内含防重入、事件注销等逻辑。如需重写必须调用基类 `UIControl.Show(self)` / `UIControl.Hide(self)`，**禁止**直接 `self.gameObject:SetActive()`
- **重写父类函数必须调用基类**：凡是重写 `Attach`/`OnDestroy`/`Show`/`Hide` 等父类已有的函数，函数体内必须调用对应基类方法（如 `UIControl.Attach(self, obj)`、`UIControl.OnDestroy(self)`）
- **事件订阅用 `SubControlExecute`/`UnSubControlExecute`**：基类在 Show 时自动调 `SubControlExecute`，Hide/Destroy 时自动调 `UnSubControlExecute`。事件订阅写在这两个函数中，**不要在 Attach/OnDestroy 中手动 Subscribe/UnSubscribe**
- `AddListener` 第一个参数是**组件本身**，不是 `.gameObject`
- 父窗口**禁止**直接操作 Cell 内部组件，数据通过 `SetData` 传入
