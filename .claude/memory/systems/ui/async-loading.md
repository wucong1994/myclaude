---
name: UI 异步加载模式详解
description: UIWindow/UISubPanel 异步加载的完整时序、SetData+pending 模式的标准实现、外部驱动型窗口模式
type: reference
originSessionId: bf3a8cf1-e496-48a1-95f0-553621de653d
---
# UI 异步加载模式详解（L3）

## 标准 SetData + Pending 模式

```lua
function MyWindow:SetData(data)
    self.m_pendingData = data
    if self:isLoaded() then
        self:_ApplyData()
    end
    -- 未加载时存入 pending，等 OnAttach 处理
end

function MyWindow:OnAttach()
    -- ... 绑定 UI 组件 ...
    if self.m_pendingData then
        self:_ApplyData()
    end
end

function MyWindow:_ApplyData()
    local data = self.m_pendingData
    self.m_pendingData = nil
    -- 实际刷新 UI 逻辑
end
```

## 外部驱动型窗口（如广播队列）

```lua
-- 先入队数据，再 Show 触发加载
function SpeakerWindow:EnqueueBroadcast(data)
    table.insert(self.m_tQueue, data)
    UIManager:Show("SpeakerWindow")
end

function SpeakerWindow:OnAttach()
    -- ... 绑定完成 ...
    self:_TryPlayNext()  -- OnAttach 末尾启动播放
end
```

## 禁止模式（反面案例）

```lua
-- 错误：Show 后直接调业务方法
UIManager:Show("MyWindow")
UIManager:GetWindow("MyWindow"):DoSomething()  -- prefab 可能未加载！

-- 错误：ShowOrFetchSubPanel 后直接操作子面板
self.m_subPanel:ShowOrFetchSubPanel()
self.m_subPanel:SelectGroup(1)  -- 子面板可能还在加载！
```

> 待补充：实际项目中更多异步模式案例（工作中发现时追加）
