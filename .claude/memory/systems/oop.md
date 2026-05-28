---
name: OOP 基础速查
description: CObject 继承模型、Metatable 机制、new/delete 创建销毁、Initialize/Uninitialize 约定
type: reference
originSessionId: bf3a8cf1-e496-48a1-95f0-553621de653d
---
# OOP 基础速查（L2）

## 类定义（Common/class.lua）

```lua
local MyClass = CObject:new()

function MyClass:Initialize()
    -- 初始化逻辑（构造后自动调用或手动调用）
end

function MyClass:Uninitialize()
    -- 清理逻辑（销毁前调用）
end
```

## 创建与销毁

```lua
local obj = MyClass:new()    -- 创建实例，Metatable 链继承
obj:delete()                 -- 销毁，触发 Uninitialize
```

## 继承链

```
CObject → 业务基类 → 具体类
```

通过 Metatable `__index` 实现原型链继承，子类访问不到的字段自动向父类查找。

## 注意事项

- `new()` 返回新 table，设 Metatable 指向当前类
- 所有类共享一个 `new` 实现（在 CObject 中）
- 子类 override 父方法时可用 `self.__super.Method(self, ...)` 调父类（需确认项目具体实现）
- `delete()` 会递归调用继承链上的 `Uninitialize`
