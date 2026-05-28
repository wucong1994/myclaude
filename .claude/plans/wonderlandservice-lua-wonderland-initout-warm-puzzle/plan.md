# Wonderland_InitOutRank 重复调用问题修复

## Context

`Wonderland_InitOutRank()` 用于在灵境赛季开启时（由 `Wonderland_DistrictOpen()` 调用），收集分组下各游戏世界的战力排行，合并排序后写入 DB，作为灵丹初始转化的战力阈值基准。

## 问题

`Wonderland_DistrictOpen()` 的重复调用守卫依赖 **内存表 `Wonderland.tDistrict`**。Social 重启后该表清空，`InitOutRank` 被重复调用，用**赛季中**战力覆盖 DB 阈值。

同时存在需处理的反向场景：赛季中新游戏世界加入分组时，新世界也需要获得阈值数据（不应重新计算，而应从已有世界复制）。

## 修改方案

在 `Wonderland_DistrictOpen()` 中（约第 342 行），利用 **`JOIN_TIME == nJoinTime`** 判别赛季身份：

```lua
-- 初始化灵丹排名阈值
-- 检测是否已有游戏世界拥有此赛季的数据（重启恢复场景）
local bNeedInit = true
for _, nCheckWorldID in ipairs(tWorldID) do
    if GetGlobalData(nCheckWorldID, PLAYDATA_GLOBAL_ID, PLAYDATA_OTHER, PLAYDATA_ID_WONDERLAND, WONDERLAND_GLOBAL_JOIN_TIME) == nJoinTime then
        bNeedInit = false
        break
    end
end

if bNeedInit then
    Wonderland_InitOutRank()
end

-- 补齐分组下所有游戏世界的阈值（新加入分组的世界从已有世界复制）
local nSrcWorldID = 0
for _, nCheckWorldID in ipairs(tWorldID) do
    if GetGlobalData(nCheckWorldID, PLAYDATA_GLOBAL_ID, PLAYDATA_OTHER, PLAYDATA_ID_WONDERLAND, WONDERLAND_GLOBAL_LINGDAN_POWER_BILLION+1) > 0 then
        nSrcWorldID = nCheckWorldID
        break
    end
end
for _, nDestWorldID in ipairs(tWorldID) do
    if GetGlobalData(nDestWorldID, PLAYDATA_GLOBAL_ID, PLAYDATA_OTHER, PLAYDATA_ID_WONDERLAND, WONDERLAND_GLOBAL_LINGDAN_POWER_BILLION+1) == 0 and nSrcWorldID > 0 then
        for j = 1, table_count(gWonderlandLingDanIniteward) do
            SetGlobalData(nDestWorldID, PLAYDATA_GLOBAL_ID, PLAYDATA_OTHER, PLAYDATA_ID_WONDERLAND, WONDERLAND_GLOBAL_LINGDAN_POWER_BILLION+j,
                GetGlobalData(nSrcWorldID, PLAYDATA_GLOBAL_ID, PLAYDATA_OTHER, PLAYDATA_ID_WONDERLAND, WONDERLAND_GLOBAL_LINGDAN_POWER_BILLION+j))
            SetGlobalData(nDestWorldID, PLAYDATA_GLOBAL_ID, PLAYDATA_OTHER, PLAYDATA_ID_WONDERLAND, WONDERLAND_GLOBAL_LINGDAN_POWER_REMAIN+j,
                GetGlobalData(nSrcWorldID, PLAYDATA_GLOBAL_ID, PLAYDATA_OTHER, PLAYDATA_ID_WONDERLAND, WONDERLAND_GLOBAL_LINGDAN_POWER_REMAIN+j))
        end
    end
end
```

## 场景验证

| 场景 | JOIN_TIME in DB | nJoinTime | bNeedInit | 行为 |
|------|-----------------|-----------|-----------|------|
| 首次开赛季 | 0 | > 0 | true | `InitOutRank` 计算 **✓** |
| 重启同赛季、同世界 | 旧赛季时间 = nJoinTime | 旧赛季时间 | false | 跳过计算，复制循环发现都有阈值 → 无事发生 **✓** |
| 重启同赛季、新世界加入 | 旧世界: 有; 新世界: 0 | 旧赛季时间 | false (旧世界匹配) | 跳过计算，复制循环把旧世界阈值复制到新世界 **✓** |
| 新赛季 | 旧赛季时间 | 当前新时间 | true | `InitOutRank` 重新计算 **✓** |

## 涉及文件

- [WonderlandService.lua](d:\LW20170101\Bin\Social\Data\Lua\Wonderland\WonderlandService.lua) — `Wonderland_DistrictOpen()` 第 342-343 行替换

## 验证步骤

1. 语法检查确认无误
2. 首次开赛季 → 日志看到 `[Wonderland_InitOutRank]`
3. 重启 Social → 日志**没有** `[Wonderland_InitOutRank]`
4. 赛季中新世界加入分组 → 验证新世界 Zone 端可正确读取阈值数据（`GetGlobalData` 非 0）
5. 新赛季 → 日志看到 `[Wonderland_InitOutRank]`，使用新战力数据