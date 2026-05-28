---
name: skep-api
description: 编写涉及背包/道具数量查询、物品使用、装备操作时使用——列出 SkepClient 和 PacketPart 的正确接口签名，避免调错方法
---

# 背包系统 API 参考

## 获取物品数量

**优先使用 GameHelp 封装接口，不要直接调 PacketPart。**

### 仅背包（最常用）

```lua
GameHelp:GetHeroPacketGoodsNum(goodsID)   -- 仅背包总量（含绑定+非绑定）
```

### 背包 + 仓库合计

```lua
GameHelp:GetHeroGoodsNum(goodsID)         -- 背包 + 仓库总量
```

### 批量检查是否足够（多种材料同时校验）

```lua
-- tItemList = { [goodsID] = needNum, ... }
-- 返回 true，或 false + 第一个不足的 goodsID
local bOk, nLackID = GameHelp:IsEnoughGoodList(tItemList)
```

### 需要区分绑定/有效期时（直接调 PacketPart）

```lua
local packetPart = IGame.EntityClient:GetHeroEntityPart(ENTITYPART_PERSON_PACKET)
if packetPart then
    packetPart:GetGoodsNoBindNum(goodsID)  -- 仅非绑定数量
    packetPart:GetVaildGoodNum(goodsID)    -- 未过期数量（有到期时间的道具用这个）
end
```

## 物品名称

```lua
GameHelp.GetGoodsName(goodsID)            -- 物品名称（纯文本）
GameHelp.GetGoodsColorName(goodsID)       -- 物品名称（带品质颜色标签）
```

