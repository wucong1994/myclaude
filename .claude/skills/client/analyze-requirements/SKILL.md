---
name: analyze-requirements
description: 分析新功能需求时使用——动手写代码前输出客户端数据清单和配置文件草稿，确保字段来源无遗漏
---

# 需求分析规范

分析新功能需求时，**动手写代码前**必须依次输出以下内容：

## 第一步：客户端数据清单

| 字段名 | 类型 | 来源 | 用途 |
|--------|------|------|------|
| `nXxxID` | number | 服务器协议下发 | 唯一标识，用于查配置表 |
| `szName` | string | csv配置表 | UI显示名称 |
| `bIsOpen` | bool | 服务器协议下发 | 控制功能入口红点 |
| `nCount` | number | 服务器协议下发 | 当前数量，实时刷新 |

**来源分类：**
- `服务器协议下发`：需要服务端配合，列出对应协议号
- `csv配置表`：列出 CSV 文件名（新增表调用 `new-csv` skill）
- `lua配置表`：列出 `Lua_CeHua/` 文件名
- `本地计算`：由其他数据派生，无需服务端

## 第二步：生成配置文件草稿

根据数据清单，自动生成对应配置草稿供确认：

**lua配置**（纯客户端参数、UI参数、开关、阈值等，不需要服务端读取）：
```lua
-- 文件：Lua/Lua_CeHua/XxxCfg.lua
-- 加载：CeHuaInit.lua 中添加 RequireVersionFile("Lua_CeHua.XxxCfg")
gXxxCfg = {
    nLimitLevel   = 60,       -- 功能开放等级
    nRuleID       = 0,        -- 对应 CommonGuide.csv 中的规则ID
    -- 列表型数据
    tXxxList = {
        [1] = { nID = 1, szName = "xxx", nValue = 0 },
    },
}
```

**csv配置**（多行数据、需服务端读取、由策划维护的表）：
```
-- 文件名在 DSchemeNameDef 中定义（调用 new-csv skill 生成）
-- 读取：rktScheme:GetSchemeInfoDBC("XxxTable") 或 GetSchemeInfo
中文列名1, 中文列名2, 删除
#$nID(key), szName, []
int, string, string
1, xxx, 删除
```

## 完成标准

确认清单和配置草稿后再进入编码阶段，避免遗漏字段或数据来源对接偏差。
