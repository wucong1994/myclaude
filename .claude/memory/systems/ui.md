---
name: UI 系统速查
description: UIWindow/UISubPanel/UIControl 三层基类的生命周期、异步加载规则、Controls 序列化规范、AddListener 用法
type: reference
originSessionId: bf3a8cf1-e496-48a1-95f0-553621de653d
---
# UI 系统速查（L2）

## 三层基类

```
UIEventContainer（事件基类）
  ├── UIWindow    — 主窗口，异步加载，UIManager 管理
  ├── UISubPanel  — 子面板，异步加载，手动管理
  └── UIControl   — 同步控件（Cell/Widget），Attach 绑定
```

## 生命周期

### UIWindow
```
Show() → [异步加载prefab] → OnAttach() → OnShow()
Hide() → OnHide()    -- isLoaded() 仍为 true
Close() → OnClose() → OnDetach()
```

### UISubPanel
```
SetSubPanelAssetPath() → SetSubPanelParentNode() → ShowOrFetchSubPanel()
→ [异步加载] → OnAttach() → 取 m_pendingData 处理
```

### UIControl
```
父窗口克隆 GO → Attach(go) → SetData(data) → [同步可用]
```

## 铁律

| 规则 | 说明 |
|------|------|
| Show() 必须每次调 | Hide 后 isLoaded()=true 但不可见，必须再次 Show() |
| Hide() 无需判 isLoaded | UIWindow/UIControl/UISubPanel 的 Hide 内部已容错，直接调用即可 |
| isLoaded() 不等于可见 | 仅表示 prefab 已加载 |
| 异步加载禁直调 | Show()/ShowOrFetchSubPanel() 后不能直接调业务方法 |
| SetData+pending 模式 | 未加载时存 m_pendingData，OnAttach 末尾取出处理 |
| Cell 独立脚本 | 必须是 UIControl 子类，父窗口通过 Attach+SetData 操作 |
| AddListener 参数 | `self:AddListener(组件, "onClick", handler, self)` 第一参数是组件非 gameObject |

## Controls 命名

格式：`m_` + 功能 + 类型后缀
后缀表：`Btn` `Txt` `Img` `Tog` `Scroll` `Node|Panel|Grid|List` `Item|Cell`

## 窗口注册

- `GuiWindowList`：配置窗口脚本路径（继承 UIWindow）
- `GuiAssetList`：配置窗口关联资源

## 层级（低→高）

BackgroundLayer → InputEventLayer → MainHUDLayer → WindowLayer → SpecialTopLayer → OperaLayer → NameLayer → MiniGameUILayer

## 深度知识 → L3 / Skill

- [UI 异步加载模式详解](ui/async-loading.md) — 记忆独有
- UISubPanel → 调用 `new-ui-subpanel` skill | [增量踩坑](ui/subpanel-usage.md)
- UIControl Cell → 调用 `new-ui-control` skill | [增量踩坑](ui/cell-pattern.md)
- UIWindow → 调用 `new-ui-window` skill
- Controls 规范 → 调用 `ui-controls-spec` skill
