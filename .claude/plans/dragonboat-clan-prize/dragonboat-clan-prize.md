# 龙舟助力 - 帮会排名奖励个人助力值门槛

## 背景
活动结束后发放帮会排名奖励时，需要额外判断每个帮会成员的个人助力值是否达到配置门槛。未达标者不发放奖励道具，但发送提示邮件。同时在客户端帮会排行榜界面和奖励预览界面增加红字警告提示。

## 修改文件

### 1. 配置表 - 六份 DragonBoatCfg.lua
每个活动批次新增字段 `nClanPrizeNeedScore`（帮会排名奖励所需个人助力值）：

**服务端：**
- `Bin/Server/Data/Lua_Cehua/DragonBoatCfg.lua` — 批次 [1001]、[4002]
- `Bin/Server/Data/Lua_Cehua/DragonBoatCfg_G.lua` — 批次 [1001]、[1101]-[1105]、[4002]

**社交服：**
- `Bin/Social/Data/Lua_Cehua/DragonBoatCfg.lua` — 批次 [1001]、[4002]
- `Bin/Social/Data/Lua_Cehua/DragonBoatCfg_G.lua` — 批次 [1001]、[1101]-[1105]、[4002]

**客户端：**
- `Bin/LWClient/LuaScript/Lua/Lua_CeHua/DragonBoatCfg.lua` — 批次 [1001]、[4002]
- `Bin/LWClient/LuaScript/Lua/Lua_CeHua/DragonBoatCfg_G.lua` — 批次 [1001]、[1101]-[1105]、[4002]

在 `clanprizedesc` 字段下方添加：`nClanPrizeNeedScore = 0, -- 帮会排名奖励需要个人助力值（0=不检查）`

### 2. 服务端逻辑 - DragonBoatService.lua
**文件：** `Bin/Social/Data/Lua/Huodong/DragonBoatService.lua`

**函数：** `DragonBoat_SendClanRankPrize_PN`

修改帮会成员遍历逻辑：
- 从 `tCfg` 读取 `nClanPrizeNeedScore`（用 `or 0` 兜底）
- 对每个 `tClanMemberScore[nClanID][nDBID] > 0` 的成员：
  - **达标**（score >= nClanPrizeNeedScore 或 nClanPrizeNeedScore == 0）：发邮件带奖励道具（现有逻辑不变）
  - **不达标**（score < nClanPrizeNeedScore 且 score > 0）：发纯文字邮件，不带道具
    - 邮件标题：`%1帮会排名奖励`（同现网）
    - 邮件内容：`你好！您所在帮会在本次%1中排名第%2名，您的个人助力值不足%3，无法获得本次排名奖励。`
    - 参数：`DragonBoat.szHDName`、`nRank`、`nClanPrizeNeedScore`

### 3. 客户端 UI - DragonBoatWdt.lua
**文件：** `Bin/LWClient/LuaScript/Lua/GuiSystem/WindowList/DragonBoat/DragonBoatWdt.lua`

#### OnUpdateRankClan（帮会榜刷新）
- 条件：帮会已上榜（`nRank > 0`）且 `nActorScore < nClanPrizeNeedScore`
- 文本控件：`self.Controls.m_TextClanWarn`（龙舟预制内专用控件）
- 内容：`个人助力值大于%1才可获奖！`
- 颜色：红色

#### OnUpdateRankActor（个人榜刷新）
- 切换到个人榜时主动隐藏 `m_TextClanWarn`，避免警告残留

### 4. 客户端 UI - PreviewRewardWindow.lua
**文件：** `Bin/LWClient/LuaScript/Lua/GuiSystem/WindowList/PreviewRewardWindow.lua`

**注意：** 此窗口和预制均为多活动通用组件，不能添加龙舟专用控件。

**函数：** `RefreshOrderUI` 中 `SubClan` 分支

实现方式：
- 用局部变量 `szDescText` 默认为原配置描述文字
- 仅在龙舟活动 + 帮会上榜 + 个人助力值不足时，覆盖为红色警告
- 最终统一赋值给通用控件 `m_DescText`

```
szDescText = StrsCat(orderdes, orderscorec)  -- 默认原描述
if DragonBoat and 帮会上榜 and 个人不足 then
    szDescText = "<color=#FF0000>个人助力值大于%1才可获奖！</color>"
end
m_DescText.text = szDescText
```

三种场景表现：
- 帮会未上榜 → 显示原 `orderdes` + `orderscorec` 描述
- 帮会上榜 + 个人达标 → 显示原描述
- 帮会上榜 + 个人不足 → 显示红色门槛警告

## 关键设计点
- `nClanPrizeNeedScore or 0` 保证向后兼容，值为0或nil时不检查门槛
- 客户端通过 `IGame.DragonBoatClient:GetHDConfig()` 获取门槛值，无需新增服务端→客户端通信
- 纯文字邮件使用空的 SLuaArray 调用 `LuaSendSystemMailMultiGoodByDBID`
- PreviewRewardWindow 为通用组件，通过 `mActivityType` 判断活动类型做条件分支，不影响其他活动
- DragonBoatWdt 在个人榜刷新函数中主动隐藏警告控件，防止页签切换时残留

## 提交记录
1. `c5f379b` — 配置表(4份) + 服务端邮件逻辑 + DragonBoatWdt UI
2. `bbfed9e` — PreviewRewardWindow 警告（m_PointsText方案，后被替换）
3. `3116cea` — 社交服 DragonBoatCfg 补齐 nClanPrizeNeedScore（2份）
4. `545d3f3` — DragonBoatWdt 个人榜隐藏警告
5. `c0758b0` — PreviewRewardWindow 改用 m_DescText 显示警告