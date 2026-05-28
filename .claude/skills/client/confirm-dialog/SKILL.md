---
name: confirm-dialog
description: 需要弹出二次确认弹窗时使用——列出 ConfirmPopWindow 和 CommonConfirmWindow 的接口、参数和选型决策，避免编造弹窗函数
---

# 二次确认弹窗规范

项目已有两套确认弹窗，**禁止自行创建弹窗或编造函数名**。

## 选型决策表

| 需求 | 推荐弹窗 | 说明 |
|------|---------|------|
| 通用确认/取消 | `ConfirmPopWindow` | **最常用**，支持单/双按钮、倒计时、复选框 |
| 带"不再提示"持久化 | `CommonConfirmWindow` | 专用于需要记住用户选择的场景 |
| 单按钮确认（无取消） | `ConfirmPopWindow` | `btnCnt = 1` |
| 倒计时自动确认 | `ConfirmPopWindow` | `autoConFirmTime` 参数 |

---

## ConfirmPopWindow（通用弹窗）

```lua
UIManager.ConfirmPopWindow:ShowDiglog(data)
```

**data 参数结构：**

| 字段 | 类型 | 默认值 | 说明 |
|------|------|--------|------|
| `content` | string | `""` | 内容文本（必填） |
| `btnCnt` | number | `2` | 按钮数（1=单按钮，2=双按钮） |
| `confirmBtnTxt` | string | `_GT("确  认")` | 确认按钮文本 |
| `cancelBtnTxt` | string | `_GT("取  消")` | 取消按钮文本 |
| `confirmCallBack` | function | nil | 确认回调 |
| `cancelCallBack` | function | nil | 取消回调 |
| `closeCallBack` | function | nil | 关闭(X)回调 |
| `confirmArg` | any | nil | 确认回调参数 |
| `cancleArg` | any | nil | 取消回调参数 |
| `tglText` | string | nil | 复选框文本（nil=不显示） |
| `tglIsOn` | bool | false | 复选框初始状态 |
| `tglCallBack` | function | nil | 复选框回调 |
| `liveTime` | number | 0 | 自动关闭时间（毫秒，0=不关闭） |
| `autoConFirmTime` | number | nil | 确认倒计时（秒），按钮显示"确认(N)" |
| `screenZhedang` | bool | false | 遮挡背景点击 |
| `title` | string | 默认提示图 | 标题图片路径（相对 TextureGUIPath） |
| `alignment` | TextAnchor | MiddleCenter | 内容对齐方式 |

**典型用法：**

```lua
-- 简单确认
UIManager.ConfirmPopWindow:ShowDiglog({
    content = _GT("确定要执行此操作吗？"),
    confirmCallBack = function() DoSomething() end,
})

-- 带自定义按钮文字
UIManager.ConfirmPopWindow:ShowDiglog({
    content = _GT("是否花费100钻石购买？"),
    confirmBtnTxt = _GT("购买"),
    cancelBtnTxt  = _GT("取消"),
    confirmCallBack = function() Buy() end,
})

-- 单按钮
UIManager.ConfirmPopWindow:ShowDiglog({
    content = _GT("操作成功！"),
    btnCnt = 1,
})

-- 带倒计时自动确认
UIManager.ConfirmPopWindow:ShowDiglog({
    content = _GT("10秒后自动确认"),
    autoConFirmTime = 10,
    confirmCallBack = function() AutoAction() end,
})

-- 带复选框
UIManager.ConfirmPopWindow:ShowDiglog({
    content = _GT("是否继续？"),
    tglText = _GT("不再提示"),
    confirmCallBack = function()
        local bChecked = UIManager.ConfirmPopWindow:GetToggleIsOn()
        -- 处理勾选状态
    end,
})
```

---

## CommonConfirmWindow（不再提示弹窗）

```lua
UIManager.CommonConfirmWindow:ShowConfirmInfo(pData)
```

**pData 参数结构：**

| 字段 | 类型 | 默认值 | 说明 |
|------|------|--------|------|
| `content` | string | `""` | 内容文本（必填） |
| `confirmBtnText` | string | `_GT("确  认")` | 确认按钮文本 |
| `cancelBtnText` | string | `_GT("取  消")` | 取消按钮文本 |
| `confirmCallBack` | function | nil | 确认回调 |
| `cancelCallBack` | function | nil | 取消回调 |
| `bMarkShow` | bool | false | 显示"不再提示"复选框 |
| `markText` | string | `_GT("不再提示")` | 复选框文本 |
| `getMarkCallBack` | function | nil | 读取状态回调（返回1=已勾选） |
| `setMarkCallBack` | function | nil | 写入状态回调（参数1=勾选） |
| `screenZhedang` | bool | false | 遮挡背景点击 |
| `title` | string | 默认提示图 | 标题图片路径 |

**典型用法：**

```lua
-- 带"不再提示"持久化
UIManager.CommonConfirmWindow:ShowConfirmInfo({
    content = _GT("是否前往商店？"),
    confirmBtnText = _GT("前往"),
    bMarkShow = true,
    markText = _GT("本次登陆不再提示"),
    confirmCallBack = function() OpenShop() return true end,
    getMarkCallBack = function() return MyClient:GetTipState() end,
    setMarkCallBack = function(n) MyClient:SetTipState(n) end,
})
```

---

## 注意事项

- **优先用 `ConfirmPopWindow`**，除非需要"不再提示"持久化功能
- `confirmCallBack` 返回 `true` 表示回调处理成功（CommonConfirmWindow 用于防重复触发）
- **禁止编造函数名**：不存在 `ShowTwoButtonDialog`、`ShowMessageBox` 等函数
- 内容文本用 `_GT()` 包裹，按钮文字用 `_GT()` 包裹
