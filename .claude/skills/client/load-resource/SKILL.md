---
name: load-resource
description: 在 Lua 中克隆/销毁 GameObject、异步加载预制体时使用——列出 rkt.GResources 正确接口及配对规则，避免泄漏资源。图片加载直接用 UIFunction 接口，不在此 skill 范围
---

# 资源加载接口速查

> 图片/精灵加载直接使用 `UIFunction.SetImageSprite` 等接口，不需要关注底层 LoadAsync。

## 接口决策表

| 需求 | 接口 | 说明 |
|------|------|------|
| 同步克隆已有 GameObject | `rkt.GResources.InstantiateGameObject` | 源对象已存在时使用（如 Controls 中的模板节点） |
| 异步获取 GameObject（自带对象池） | `rkt.GResources.FetchGameObjectAsync` | 加载路径上的 prefab + 实例化，优先从池中取 |
| 异步加载任意资源（材质/Object） | `rkt.GResources.LoadAsync` | 非 GameObject 类资源 |
| 销毁 UIControl 子窗体 | `item:Destroy()` | **最常用**，内部包含 DestroyGameObject + OnDestroy |

---

## rkt.GResources 核心接口

### InstantiateGameObject — 同步克隆

```lua
local newObj = rkt.GResources.InstantiateGameObject(sourceGameObject)
newObj.transform:SetParent(parentNode, false)
```

适用：源 GameObject 已存在（如 prefab 模板节点在 Controls 中）。

### FetchGameObjectAsync — 异步获取 GameObject（对象池）

```lua
rkt.GResources.FetchGameObjectAsync(prefabPath, callBack, userData, priority)
-- callBack : function(path, gameObject, userData)
```

```lua
rkt.GResources.FetchGameObjectAsync(prefabPath,
    function(path, obj, ud)
        if not obj then return end
        if tolua.isnull(parentNode) then
            rkt.GResources.RecycleGameObject(obj)
            return
        end
        obj.transform:SetParent(parentNode, false)
    end, "", AssetLoadPriority.GuiNormal)
```

**回调中必须检查父节点是否已销毁**，已销毁时立即 `RecycleGameObject`。

### RecycleGameObject — 回收到对象池

```lua
rkt.GResources.RecycleGameObject(gameObject)
```

与 `FetchGameObjectAsync` 配对使用。

### DestroyGameObject — 彻底销毁

```lua
rkt.GResources.DestroyGameObject(gameObject)
```

与 `InstantiateGameObject` 配对使用。**不要用** `UnityEngine.Object.Destroy`。

### LoadAsync — 异步加载资源

```lua
rkt.GResources.LoadAsync(assetPath, assetType, callBack, userData, priority)
-- assetType : typeof(Material) / typeof(UnityEngine.Sprite) / typeof(GameObject) 等
-- callBack  : function(path, asset, userData)
-- priority  : AssetLoadPriority.GuiNormal / AssetLoadPriority.ImmLoad
```

---

## 克隆/销毁配对规则

| 创建方式 | 销毁方式 |
|---------|---------|
| `rkt.GResources.InstantiateGameObject` | `rkt.GResources.DestroyGameObject` |
| `rkt.GResources.FetchGameObjectAsync` | `rkt.GResources.RecycleGameObject` |

**禁止混用**，否则会导致对象池泄漏或重复销毁。

---

## UIControl / UISubPanel 销毁规则

`UIControl:Destroy()` 内部实现：
```lua
function UIControl:Destroy()
    -- 1. 反注册事件
    -- 2. rkt.GResources.DestroyGameObject(self.transform.gameObject)
    --    ↑ 内部自动调用 OnDestroy
end
```

**正确做法**：直接调 `item:Destroy()`，内部自动处理 GameObject 销毁 + OnDestroy 回调。

**禁止做法**：
```lua
-- 错误！手动拆开调
item:OnDestroy()
rkt.GResources.DestroyGameObject(item.gameObject)

-- 错误！用 Unity 接口
UnityEngine.Object.Destroy(item.gameObject)
```

**批量清理示例**：
```lua
function MyWindow:ClearItems()
    for _, item in ipairs(self.m_tItems) do
        item:Destroy()
    end
    self.m_tItems = {}
end
```

---

## 资源引用计数

```lua
rkt.GResources.AddReferenceCount(assetPath)   -- 手动增加引用，防止被卸载
rkt.GResources.DecReferenceCount(assetPath)   -- 减少引用
rkt.GResources.SetReleaseWaitTime(pathTable, releaseWaitTime)  -- 设置释放等待时间
```

**释放等待时间枚举：**
- `ReleaseWaitTime.RELEASE_WAIT_PERSISTENT` — 常驻不卸载
- `ReleaseWaitTime.RELEASE_WAIT_LEVELUNLOAD` — 场景卸载时释放
- `ReleaseWaitTime.RELEASE_WAIT_DEFAULT` — 默认等待时间后释放

---

## 注意事项

- **异步回调中必须检查组件/节点是否已销毁**：`if tolua.isnull(node) then return end`
- **UIControl 子窗体销毁用 `item:Destroy()`**，不要手动拆开 OnDestroy + DestroyGameObject
- **销毁方式必须与创建方式配对**，Fetch 的用 Recycle，Instantiate 的用 Destroy
- **禁止用 `UnityEngine.Object.Instantiate` / `UnityEngine.Object.Destroy`**，统一用 rkt.GResources 接口
