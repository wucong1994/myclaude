---
name: End 匹配详细案例
description: Lua end 匹配错误的具体案例分析和校验方法
type: reference
originSessionId: bf3a8cf1-e496-48a1-95f0-553621de653d
---
# End 匹配详细案例（L3）

## 典型错误案例

```lua
-- 错误代码（多了一个 end）
function Window:OnTick()
    if self.m_bPlaying then          -- if-1
        if self.m_nRemain > 0 then   -- if-2
            self.m_nRemain = self.m_nRemain - 1
        end                          -- end if-2
        end                          -- 多余的 end！
    else                             -- 报错：else 找不到匹配的 if
        self:Hide()
    end
end
```

## 校验方法

### 手工标注法

从最内层开始，每个 `end` 右侧注释对应的开头语句：

```lua
function Window:OnTick()                 -- function
    if self.m_bPlaying then              -- if-1
        if self.m_nRemain > 0 then       -- if-2
            self.m_nRemain = self.m_nRemain - 1
        end                              -- end if-2
    else                                 -- else if-1
        self:Hide()
    end                                  -- end if-1
end                                      -- end function
```

### 快速检查

- 函数体内 `if`/`for`/`while`/`function` 数量 = `end` 数量 - 1（减去函数本身的 end）
- 每个 `else`/`elseif` 必须在同一个 `if` 的 end 之前

## 触发条件

以下情况**必须**做 end-matching 走读：
- 嵌套 ≥ 3 层
- 函数 ≥ 30 行
- 包含 if-elseif-else 链
- 包含嵌套的 for 循环 + if 判断
