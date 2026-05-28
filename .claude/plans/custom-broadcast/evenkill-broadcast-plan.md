# 为 EvenKill_ActorPKDeadBroad 和帮会广播添加自定义广播处理

## 背景

`EvenKill_DealWithBroadcast` 中的四种广播已集成自定义广播，通过 `MSG_CHAT_CUSTOMBROADCAST_NOTIFY` 消息发送。但 `EvenKill_ActorPKDeadBroad`（PK死亡提示）和 `EvenKill_ClanMemberWorldGroupBrocast`（帮会跨区广播）尚未支持。

**核心问题**：
1. `EvenKill_ActorPKDeadBroad` 当前仅向击杀者和被杀者两人发送 → 需要**单播接口**
2. `EvenKill_ClanMemberWorldGroupBrocast` 当前按 districtID 分组广播 → 需要**分组广播接口**

现有的 `worldBroadcastCustomNotify` 只有世界广播（`broadcastDistrictWorld`），没有单播和分组广播版本。

## 修改文件

### C++ 层（新增两个接口）

| 文件 | 改动 |
|------|------|
| [IChatServer.h:162](Server/ChatServer/Include/IChatServer.h#L162) | 新增 `sendCustomNotifyToActor` 和 `districtBroadcastCustomNotify` 接口声明 |
| [ChatServer.h:111](Server/ChatServer/Src/ChatServer.h#L111) | 新增两个方法声明 |
| [ChatServer.cpp:2086](Server/ChatServer/Src/ChatServer.cpp#L2086) | 新增两个方法实现 |
| [GameEngineAPI.h:4658](Server/LuaServer/Src/GameEngineAPI.h#L4658) | 新增两个全局函数声明 |
| [GameEngineAPI.cpp:16431](Server/LuaServer/Src/GameEngineAPI.cpp#L16431) | 新增两个全局函数实现 |
| lua_ServerAPI.cpp | 手动添加 tolua 绑定 |

### 社交服（帮会分组广播转发）

| 文件 | 改动 |
|------|------|
| [DChatMessage.h:813](CommonMsg/DChatMessage.h#L813) | 新增 `ChatMsg_BroadcastCustomNotify_District` 消息枚举 |
| [ChatService.h:413](Social/ChatService/Src/ChatService.h#L413) | 新增 `broadcastCustomNotifyByDistrict` 方法声明 |
| [ChatService.cpp:1961](Social/ChatService/Src/ChatService.cpp#L1961) | 新增 `ChatMsg_BroadcastCustomNotify_District` case 处理 |
| [ChatService.cpp:6083](Social/ChatService/Src/ChatService.cpp#L6083) | 新增 `broadcastCustomNotifyByDistrict` 方法实现 |

### Lua 层

| 文件 | 改动 |
|------|------|
| [CustomBroadcastServer.lua:355](Bin/Server/Data/Lua/CustomBroadcast/CustomBroadcastServer.lua#L355) | 新增两个 Lua 封装函数 |
| [EvenKill.lua:409-437](Bin/Server/Data/Lua/EvenKill/EvenKill.lua#L409-L437) | `EvenKill_ActorPKDeadBroad` 加入自定义广播 |
| [EvenKill.lua:638-677](Bin/Server/Data/Lua/EvenKill/EvenKill.lua#L638-L677) | `EvenKill_ClanMemberWorldGroupBrocast` 加入自定义广播 |

---

## 改动1：C++ 单播接口 — sendCustomNotifyToActor

参照 `sendSystemTips`（[ChatServer.cpp:787](Server/ChatServer/Src/ChatServer.cpp#L787)）模式：通过 DBID 找到玩家，构造 `MSG_CHAT_CUSTOMBROADCAST_NOTIFY` 消息，用 `SyncUpdate` 单播。

### IChatServer.h — `worldBroadcastCustomNotify` 之后、`// tolua_end` 之前

```cpp
	/** 向指定玩家发送自定义广播通知消息
	@param target        目标玩家DBID
	@param dwSenderDBID  发送者DBID
	@param dwGroupID     广播组ID
	@param dwTypeID      触发类型ID
	@param byTipsType    消息类型
	@param dwPos         消息位置
	@param text          消息文本
	*/
	virtual void sendCustomNotifyToActor(dbid target, DWORD dwSenderDBID, DWORD dwGroupID, DWORD dwTypeID, BYTE byTipsType, DWORD dwPos, const tchar* text) = 0;
```

### ChatServer.h — `worldBroadcastCustomNotify` 声明之后

```cpp
	virtual void sendCustomNotifyToActor(dbid target, DWORD dwSenderDBID, DWORD dwGroupID, DWORD dwTypeID, BYTE byTipsType, DWORD dwPos, const tchar* text);
```

### ChatServer.cpp — `worldBroadcastCustomNotify` 函数之后

```cpp
void ChatServer::sendCustomNotifyToActor(dbid target, DWORD dwSenderDBID, DWORD dwGroupID, DWORD dwTypeID, BYTE byTipsType, DWORD dwPos, const tchar* text)
{
	if (text == NULL || text[0] == _T('\0')) return;

	ICreature* crt = GetCreature(DBID2Entity(target));
	if (!crt) return;

	SMsgChatCustomBroadcastNotify msg;
	msg.dwSenderDBID = dwSenderDBID;
	msg.dwGroupID = dwGroupID;
	msg.dwTypeID = dwTypeID;
	msg.byTipsType = byTipsType;
	msg.dwPos = dwPos;
	msg.nCount = (int)(_tcslen(text) * sizeof(tchar));

	obuf1024 ob;
	FillData(ob, MSG_MODULEID_CHAT, MSG_CHAT_CUSTOMBROADCAST_NOTIFY, 0, 0);
	ob << msg;
	ob.push_back(text, msg.nCount);

	SyncUpdate(ob, crt);
}
```

### GameEngineAPI.h — `worldBroadcastCustomNotify` 声明之后

```cpp
/** 向指定玩家发送自定义广播通知 */
void sendCustomNotifyToActor(dbid target, DWORD dwSenderDBID, DWORD dwGroupID, DWORD dwTypeID, BYTE byTipsType, DWORD dwPos, const tchar* text);
```

### GameEngineAPI.cpp — `worldBroadcastCustomNotify` 函数之后

```cpp
void sendCustomNotifyToActor(dbid target, DWORD dwSenderDBID, DWORD dwGroupID, DWORD dwTypeID, BYTE byTipsType, DWORD dwPos, const tchar* text)
{
	IChatServer* pChatServer = gZoneServiceProvider->GetChatServer();
	if (pChatServer == NULL) return;
	pChatServer->sendCustomNotifyToActor(target, dwSenderDBID, dwGroupID, dwTypeID, byTipsType, dwPos, text);
}
```

---

## 改动2：C++ 分组广播接口 — districtBroadcastCustomNotify

参照 `worldGruopBroadcastSystemTipsById`（[ChatServer.cpp:1003](Server/ChatServer/Src/ChatServer.cpp#L1003)）模式：委托社交服用 districtID 分组广播。

### IChatServer.h — `sendCustomNotifyToActor` 之后

```cpp
	/** 按分组广播自定义广播通知消息（同组公共区和普通区）
	@param districtID    分组ID
	@param dwSenderDBID  发送者DBID
	@param dwGroupID     广播组ID
	@param dwTypeID      触发类型ID
	@param byTipsType    消息类型
	@param dwPos         消息位置
	@param text          消息文本
	*/
	virtual void districtBroadcastCustomNotify(DWORD districtID, DWORD dwSenderDBID, DWORD dwGroupID, DWORD dwTypeID, BYTE byTipsType, DWORD dwPos, const tchar* text) = 0;
```

### ChatServer.h — 对应位置

```cpp
	virtual void districtBroadcastCustomNotify(DWORD districtID, DWORD dwSenderDBID, DWORD dwGroupID, DWORD dwTypeID, BYTE byTipsType, DWORD dwPos, const tchar* text);
```

### ChatServer.cpp

参照 `worldGruopBroadcastSystemTipsById`，先在本地广播，再委托社交服转发给同组其他世界：

```cpp
void ChatServer::districtBroadcastCustomNotify(DWORD districtID, DWORD dwSenderDBID, DWORD dwGroupID, DWORD dwTypeID, BYTE byTipsType, DWORD dwPos, const tchar* text)
{
	if (text == NULL || text[0] == _T('\0')) return;

	// 本地广播（同 worldBroadcastCustomNotify dwWorldID==0 的逻辑）
	{
		IGatewayConnectorManager* mgr = gZoneServiceProvider->GetGatewayConnectorManager();
		if (!mgr) return;

		SMsgChatCustomBroadcastNotify msg;
		msg.dwSenderDBID = dwSenderDBID;
		msg.dwGroupID = dwGroupID;
		msg.dwTypeID = dwTypeID;
		msg.byTipsType = byTipsType;
		msg.dwPos = dwPos;
		msg.nCount = (int)(_tcslen(text) * sizeof(tchar));

		obuf1024 ob;
		FillData(ob, MSG_MODULEID_CHAT, MSG_CHAT_CUSTOMBROADCAST_NOTIFY, 0, 0);
		ob << msg;
		ob.push_back(text, msg.nCount);

		IZoneManager* pZoneManager = gZoneServiceProvider->GetZoneManager();
		if (!pZoneManager) return;
		IEntityWorld* pEntityWorld = pZoneManager->GetEntityWorld();
		if (!pEntityWorld) return;

		LONGLONG uidArray[4096];
		int nCount = 4096;
		DWORD clientIDArray[2048];
		int nClientCount = 0;
		pEntityWorld->GetAllPerson(0, uidArray, nCount);

		for (int i = 0; i < nCount && i < 4096; i++)
		{
			IPerson* pPerson = (IPerson*)pEntityWorld->Get(uidArray[i], tEntity_Class_Person);
			if (pPerson == NULL) continue;
			ITerminalConnectTunnel* pTunnel = pPerson->GetTerminalConnectTunnel();
			if (pTunnel == NULL || pTunnel->IsDisconnect()) continue;
			clientIDArray[nClientCount] = pTunnel->GetClientID();
			nClientCount++;
			if (nClientCount >= 2048) break;
		}

		if (nClientCount > 0)
		{
			mgr->Broadcast(clientIDArray, nClientCount, ob.data(), ob.size());
		}
	}

	// 委托社交服转发给同组其他世界
	{
		obuf1024 obSocial;
		fillChatData_Zone2Chat(obSocial, ChatMsg_BroadcastCustomNotify_District);
		obSocial << districtID << dwSenderDBID << dwGroupID << dwTypeID << byTipsType << dwPos << text;
		sendDataToChatServer(obSocial.data(), obSocial.size());
	}
}
```

### GameEngineAPI.h / GameEngineAPI.cpp — 同模式新增全局函数

```cpp
// .h
void districtBroadcastCustomNotify(DWORD districtID, DWORD dwSenderDBID, DWORD dwGroupID, DWORD dwTypeID, BYTE byTipsType, DWORD dwPos, const tchar* text);

// .cpp
void districtBroadcastCustomNotify(DWORD districtID, DWORD dwSenderDBID, DWORD dwGroupID, DWORD dwTypeID, BYTE byTipsType, DWORD dwPos, const tchar* text)
{
	IChatServer* pChatServer = gZoneServiceProvider->GetChatServer();
	if (pChatServer == NULL) return;
	pChatServer->districtBroadcastCustomNotify(districtID, dwSenderDBID, dwGroupID, dwTypeID, byTipsType, dwPos, text);
}
```

---

## 改动3：社交服 ChatService 处理分组广播

### DChatMessage.h — `ChatMsg_BroadcastCustomNotify_Data` 之后新增枚举

```cpp
	// 跨服自定义广播通知 按分组（场景服 → 社交服 → 客户端）
	ChatMsg_BroadcastCustomNotify_District,
```

### ChatService.h — `broadcastCustomNotifyToClients` 之后新增

```cpp
	// 按分组广播自定义广播通知
	void broadcastCustomNotifyByDistrict(DWORD districtID, DWORD dwSenderDBID, DWORD dwGroupID, DWORD dwTypeID, BYTE byTipsType, DWORD dwPos, const tchar* text);
```

### ChatService.cpp — 消息处理 switch 中新增 case

在 `ChatMsg_BroadcastCustomNotify_Data` 的 case 之后新增：

```cpp
	case ChatMsg_BroadcastCustomNotify_District:
	{
		if (len > sizeof(DWORD) + sizeof(DWORD) + sizeof(DWORD) + sizeof(DWORD) + sizeof(BYTE) + sizeof(DWORD))
		{
			DWORD districtID = 0;
			DWORD dwSenderDBID = 0;
			DWORD dwGroupID = 0;
			DWORD dwTypeID = 0;
			BYTE byTipsType = 0;
			DWORD dwPos = 0;
			const tchar* text = NULL;

			ibuffer ibuf(data, len);
			ibuf >> districtID >> dwSenderDBID >> dwGroupID >> dwTypeID >> byTipsType >> dwPos >> text;
			if (!ibuf) return;

			broadcastCustomNotifyByDistrict(districtID, dwSenderDBID, dwGroupID, dwTypeID, byTipsType, dwPos, text);
		}
	}break;
```

注意：在两个 switch（场景服→社交服 和 社交服→社交服）中都要添加。第二个 switch 中的处理逻辑不同：只做本地广播，不再转发，避免死循环。

### ChatService.cpp — 第二个 switch（社交服→社交服转发）中的 case

```cpp
	case ChatMsg_BroadcastCustomNotify_District:
	{
		if (len > sizeof(DWORD) + sizeof(DWORD) + sizeof(DWORD) + sizeof(DWORD) + sizeof(BYTE) + sizeof(DWORD))
		{
			DWORD districtID = 0;
			DWORD dwSenderDBID = 0;
			DWORD dwGroupID = 0;
			DWORD dwTypeID = 0;
			BYTE byTipsType = 0;
			DWORD dwPos = 0;
			const tchar* text = NULL;

			ibuffer ibuf(data, len);
			ibuf >> districtID >> dwSenderDBID >> dwGroupID >> dwTypeID >> byTipsType >> dwPos >> text;
			if (!ibuf) return;

			// 只做本地广播，不再转发
			SMsgChatCustomBroadcastNotify msg;
			msg.dwSenderDBID = dwSenderDBID;
			msg.dwGroupID = dwGroupID;
			msg.dwTypeID = dwTypeID;
			msg.byTipsType = byTipsType;
			msg.dwPos = dwPos;
			msg.nCount = (int)(_tcslen(text) * sizeof(tchar));

			obuf2048 buff;
			fillChatData(buff, MSG_ENDPOINT_CLIENT, MSG_CHAT_CUSTOMBROADCAST_NOTIFY);
			buff << msg;
			buff.push_back(text, msg.nCount);
			broadcastDistrictByDisId(districtID, buff.data(), buff.size());
		}
	}break;
```

### ChatService.cpp — 新增方法实现

参照 `worldGruopBroadcastSystemTipsById`（[ChatService.cpp:6356](Social/ChatService/Src/ChatService.cpp#L6356)）模式：

```cpp
void ChatService::broadcastCustomNotifyByDistrict(DWORD districtID, DWORD dwSenderDBID, DWORD dwGroupID, DWORD dwTypeID, BYTE byTipsType, DWORD dwPos, const tchar* text)
{
	if (text == NULL || text[0] == _T('\0')) return;

	// 本世界先广播
	obuf2048 buff;
	{
		SMsgChatCustomBroadcastNotify msg;
		msg.dwSenderDBID = dwSenderDBID;
		msg.dwGroupID = dwGroupID;
		msg.dwTypeID = dwTypeID;
		msg.byTipsType = byTipsType;
		msg.dwPos = dwPos;
		msg.nCount = (int)(_tcslen(text) * sizeof(tchar));

		fillChatData(buff, MSG_ENDPOINT_CLIENT, MSG_CHAT_CUSTOMBROADCAST_NOTIFY);
		buff << msg;
		buff.push_back(text, msg.nCount);
		broadcastDistrictByDisId(districtID, buff.data(), buff.size());
	}

	// 通知同组的其他世界
	{
		buff.reset();
		fillChatData(buff, MSG_ENDPOINT_SOCIAL, ChatMsg_BroadcastCustomNotify_District);
		buff << districtID << dwSenderDBID << dwGroupID << dwTypeID << byTipsType << dwPos << text;
	}
	if (!isPublicGameWorld())
	{
		CFacadeAPI::SendToPublicSocial(buff.data(), buff.size());
	}
	CFacadeAPI::SendToNormalSocialGroup(districtID, buff.data(), buff.size(), false, true);
}
```

---

## 改动4：tolua 绑定

`lua_ServerAPI.cpp` 是由 tolua 工具从 `GameEngineAPI.h` 自动生成的。本次采用手动添加方式：

参照 `tolua_Server_worldBroadcastCustomNotify00` 的绑定代码，复制并修改为两个新函数：
- `tolua_Server_sendCustomNotifyToActor00` — 参数：target(dbid), dwSenderDBID, dwGroupID, dwTypeID, byTipsType, dwPos, text
- `tolua_Server_districtBroadcastCustomNotify00` — 参数：districtID, dwSenderDBID, dwGroupID, dwTypeID, byTipsType, dwPos, text

并在注册函数中添加：
```cpp
tolua_function(tolua_S,_T("sendCustomNotifyToActor"),tolua_Server_sendCustomNotifyToActor00);
tolua_function(tolua_S,_T("districtBroadcastCustomNotify"),tolua_Server_districtBroadcastCustomNotify00);
```

---

## 改动5：Lua 封装函数

在 [CustomBroadcastServer.lua:355](Bin/Server/Data/Lua/CustomBroadcast/CustomBroadcastServer.lua#L355) `SendCustomBroadcastNotify` 函数之后新增：

```lua
-- 向指定玩家发送定制广播通知（单播接口）
function SendCustomBroadcastNotifyToActor(nActor, dwGroupID, dwTypeID, dwSenderDBID, szText)
	local dwPos = InfoPos_ScreenTopAD + InfoPos_ChatWindow + InfoPos_MainChat
	local nTargetDBID = Serial2DBID(nActor)
	sendCustomNotifyToActor(nTargetDBID, dwSenderDBID, dwGroupID, dwTypeID, TipType_SystemTips, dwPos, szText)
end

-- 按分组广播定制广播通知（districtID分组接口）
function SendCustomBroadcastNotifyByDistrict(nDistrictID, dwGroupID, dwTypeID, dwSenderDBID, szText)
	local dwPos = InfoPos_ScreenTopAD + InfoPos_ChatWindow + InfoPos_MainChat
	districtBroadcastCustomNotify(nDistrictID, dwSenderDBID, dwGroupID, dwTypeID, TipType_SystemTips, dwPos, szText)
end
```

---

## 改动6：EvenKill_ActorPKDeadBroad（第409-437行）

有自定义广播时，通过 `SendCustomBroadcastNotifyToActor` 分别单播给击杀者和被杀者，范围不变。

```lua
function EvenKill_ActorPKDeadBroad(nMudActor, nDieActor)
	if nMudActor == nDieActor then
		return
	end

	local nDieClanID = GetActorClanID(nDieActor)

	-- ===== 定制广播集成点：PK死亡通用提示 =====
	local szCustomContent = LuaCustomBroadcastGetContent(nMudActor, CB_TRIGGER_KILL_PLAYER)
	if szCustomContent then
		-- 有定制广播，通过 MSG_CHAT_CUSTOMBROADCAST_NOTIFY 单播给双方
		-- 参数顺序：%1=击杀者名称, %2=被击杀者名称
		local szFormatted = EvenKill_FormatKillBroadcastContent(szCustomContent, {
			GetPersonPasterName(nMudActor),
			GetPersonPasterName(nDieActor),
		})
		local nMudDBID = Serial2DBID(nMudActor)
		local dwGroupID = LuaCustomBroadcastGetMorphGroupID(nMudActor, CB_TRIGGER_KILL_PLAYER)
		SendCustomBroadcastNotifyToActor(nMudActor, dwGroupID, CB_TRIGGER_KILL_PLAYER, nMudDBID, szFormatted)
		SendCustomBroadcastNotifyToActor(nDieActor, dwGroupID, CB_TRIGGER_KILL_PLAYER, nMudDBID, szFormatted)
	else
		-- 无定制广播，使用原系统广播
		local szMudMsg = ""
		local szDieMsg = ""
		if nDieClanID ~= 0 then
			szMudMsg = StrsCat(gEvenKillCfg.tActorPKDeadTipsList.szClanWinTips, AttachClanNameColor(GetClanName(nDieClanID)), GetPersonPasterName(nDieActor))
		else
			szMudMsg = StrsCat(gEvenKillCfg.tActorPKDeadTipsList.szNoClanWinTips, GetPersonPasterName(nDieActor))
		end

		local nClanID = GetActorClanID(nMudActor)
		if nClanID ~= 0 then
			szDieMsg = StrsCat(gEvenKillCfg.tActorPKDeadTipsList.szClanFailTips, AttachClanNameColor(GetClanName(nClanID)), GetPersonPasterName(nMudActor))
		else
			szDieMsg = StrsCat(gEvenKillCfg.tActorPKDeadTipsList.szNoClanFailTips, GetPersonPasterName(nMudActor))
		end

		NotifyClientMessage(TipType_Operate, nMudActor, szMudMsg, InfoPos_ActorUnder+InfoPos_ChatWindow)
		NotifyClientMessage(TipType_Operate, nDieActor, szDieMsg, InfoPos_ActorUnder+InfoPos_ChatWindow)
	end

	-- 帮会成员跨区广播（独立处理）
	if nDieClanID ~= 0 then
		EvenKill_ClanMemberWorldGroupBrocast(nMudActor, nDieActor, nDieClanID)
	end
end
```

---

## 改动7：EvenKill_ClanMemberWorldGroupBrocast（第638-677行）

有自定义广播时，通过 `SendCustomBroadcastNotifyByDistrict` 按 districtID 分组广播，范围与原有 `BroadcastWorldGruopSystemTipsById` 一致。

```lua
function EvenKill_ClanMemberWorldGroupBrocast(nMudActor, nDieActor, nDieClanID)

	local nMapID = GetActorMapIdByDbid(Serial2DBID(nDieActor))
	if not nMapID or nMapID <= 0 then
		return
	end
	if not gEvenKillCfg.WorldBrocastMapList[nMapID] then
		return
	end
	local mapInfo = getSchemeCenter():GetMapSchemeInfo(nMapID)
	if not mapInfo then
		return
	end

	local nIdentify = GetClanIdentify(nDieActor)
	local szIdentify = ""
	if nIdentify == emClanIdentity_Shaikh then
		szIdentify = _GT("帮主")
	elseif nIdentify == emClanIdentity_Underboss then
		szIdentify = _GT("副帮主")
	else
		return
	end
	local dwWorldID = GetActorFromGameWorldID(nMudActor)
	if not dwWorldID or dwWorldID <= 0 then
		return
	end

	local nFormWorld = GetActorFromGameWorldID(nDieActor)
	if not nFormWorld or nFormWorld <= 0 then
		return
	end
	local nDisID = LuaGetDistrictID(nFormWorld)

	-- ===== 定制广播集成点：帮会成员跨区广播 =====
	local szCustomContent = LuaCustomBroadcastGetContent(nMudActor, CB_TRIGGER_KILL_PLAYER)
	if szCustomContent then
		-- 有定制广播，按 districtID 分组广播
		-- 参数顺序：%1=击杀者名称, %2=被击杀者名称, %3=帮会名称, %4=职位名称
		local szFormatted = EvenKill_FormatKillBroadcastContent(szCustomContent, {
			GetPersonPasterName(nMudActor),
			GetPersonPasterName(nDieActor),
			GetClanName(nDieClanID),
			szIdentify,
		})
		local nMudDBID = Serial2DBID(nMudActor)
		local dwGroupID = LuaCustomBroadcastGetMorphGroupID(nMudActor, CB_TRIGGER_KILL_PLAYER)
		SendCustomBroadcastNotifyByDistrict(nDisID, dwGroupID, CB_TRIGGER_KILL_PLAYER, nMudDBID, szFormatted)
	else
		-- 无定制广播，使用原系统广播
		local pos = InfoPos_ScreenTopAD + InfoPos_ChatWindow + InfoPos_MainChat
		local szContent = StrsCat(gEvenKillCfg.szClanShaikhDieTips, GetWorldIndex(dwWorldID),GetPersonPasterName(nMudActor), mapInfo.szName,
									  GetWorldIndex(nFormWorld), GetClanName(nDieClanID), szIdentify,GetPersonPasterName(nDieActor))
		BroadcastWorldGruopSystemTipsById(nDisID, TipType_SystemTips, 0, ChatChannel_System, pos, szContent)
	end
end
```

---

## 消息流转图

### 单播（PK死亡提示）
```
Lua: SendCustomBroadcastNotifyToActor(nActor, ...)
  → C++: sendCustomNotifyToActor(target DBID, ...)
    → ChatServer: GetCreature(DBID2Entity(target)) + SyncUpdate(ob, crt)
      → 客户端收到 MSG_CHAT_CUSTOMBROADCAST_NOTIFY
```

### 分组广播（帮会跨区广播）
```
Lua: SendCustomBroadcastNotifyByDistrict(nDisID, ...)
  → C++: districtBroadcastCustomNotify(districtID, ...)
    → ChatServer 本地广播: 遍历所有在线玩家 → Gateway Broadcast
    → ChatServer 发送到社交服: ChatMsg_BroadcastCustomNotify_District
      → ChatService: broadcastCustomNotifyByDistrict(districtID, ...)
        → 本社交服: broadcastDistrictByDisId → 客户端
        → 转发公共社交服: SendToPublicSocial
        → 转发同组社交服: SendToNormalSocialGroup
          → 其他社交服收到后: broadcastDistrictByDisId → 客户端
```

---

## 验证

1. **编译**：先 `_buildbase.bat Release`，再 `_buildserver.bat Release` 和 `_buildsocial.bat Release`，确认无编译错误
2. **无自定义广播**：PK死亡时双方收到原有提示；帮主被杀时帮会成员按分组收到原有广播
3. **有自定义广播 — PK死亡**：仅击杀者和被杀者收到 `MSG_CHAT_CUSTOMBROADCAST_NOTIFY`（含完整组ID和触发类型），其他玩家不收到
4. **有自定义广播 — 帮会广播**：帮主/副帮主被杀时，同 districtID 分组的玩家收到 `MSG_CHAT_CUSTOMBROADCAST_NOTIFY`，其他分组不收到
