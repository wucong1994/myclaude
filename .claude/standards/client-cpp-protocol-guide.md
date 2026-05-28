# 客户端 C++ 二进制协议对接规范

## 适用场景

为新的游戏功能添加客户端与服务端之间的 C++ 二进制消息通信时，严格遵循此规范。

---

## 一、C→S 发包（客户端发往服务端）

**正确方式：使用 `IGame.Network:Send` 发送二进制协议消息。**

```lua
function GubaoClient:RequestActivate(wGubaoID)
    local sendData = { wGubaoID = wGubaoID }
    IGame.Network:Send(sendData, MSG_MODULEID_GUBAO, MSG_GUBAO_ACTIVATE, MSG_ENDPOINT_ZONE)
end
```

参数说明：
- `sendData` — Lua table，字段名必须与 `CommonMsg/` 中对应的 C++ 消息结构体成员一致
- 第二个参数 — `MSG_MODULEID_XXX`（模块 ID，在 `AllProtocol.lua` 中定义）
- 第三个参数 — `MSG_XXX_CZ`（消息动作 ID）
- 第四个参数 — `MSG_ENDPOINT_ZONE`（目标端点，通常为此值）

**常见错误：** 使用 `GameHelp.PostServerRequest(StrsCat(...))` 是请求服务端执行 Lua 函数，不是走 C++ 二进制协议。只在特定 Lua 热更新场景下使用，新功能的 C→S 消息一律用 `IGame.Network:Send`。

**参考已有实现：** `AstrolabeClient.lua`、`AppearancePart.lua` 等。

---

## 二、S→C 收消息（服务端发往客户端）

服务端下发消息到客户端，需要同时完成以下 4 件事，缺一不可：

### 1. 协议结构体定义（CommonMsg/*.h）

在 `CommonMsg/` 下定义 C++ 结构体（如 `GubaoDef.h` 中的 `SMsgGubaoUpdate_ZC`）。这是所有协议的源头。

### 2. 运行协议工具生成产物

协议工具扫描 `CommonMsg/*.h` 等头文件，自动生成：
- `Bin/LWClient/protocol/AllProtocol.txt` — 协议常量/结构定义（文本版）
- `Bin/LWClient/LuaScript/Lua/Protocol/AllProtocol.lua` — Lua 版常量
- `Bin/LWClient/LuaScript/Lua/Protocol/MetaDefine.lua` — 元信息
- `Bin/LWClient/LuaScript/Lua/Protocol/ToLuaTable.lua` — ToLua 表
- `Bin/LWClient/protocol/editorprotocol.bin` — 编辑器协议

**禁止手动编辑这些文件。** 修改 `CommonMsg/*.h` 后运行协议工具自动同步。

### 3. ProtocolModuleActionMap 路由映射

在 `Bin/LWClient/LuaScript/Lua/Protocol/ProtocolModuleActionMap.lua` 中注册模块 → 消息 ID → 结构名的映射：

```lua
ProtocolModuleActionMapList[MSG_MODULEID_GUBAO] =
{
    [MSG_GUBAO_UPDATE_ZC]        = "SMsgGubaoUpdate_ZC",
    [MSG_GUBAO_SUIT_ACTIVATE_ZC] = "SMsgGubaoSuitActivate_ZC",
    [MSG_GUBAO_ONEKEY_RESULT_ZC] = "SMsgGubaoOneKeyActivate_ZC",
}
```

用途：协议反序列化时根据 `moduleID + actionID` 查找对应的结构名来解析二进制数据为 Lua table。

### 4. Client 层注册消息处理器

在 Client 模块的 `Initalize()` 中注册 S→C 消息回调：

```lua
function GubaoClient:Initalize()
    self.m_msgHandler =
    {
        [MSG_GUBAO_UPDATE_ZC]        = function(moduleID, msgID, msgBody) self:OnUpdateResult(msgBody) end,
        [MSG_GUBAO_SUIT_ACTIVATE_ZC] = function(moduleID, msgID, msgBody) self:OnSuitActivate(msgBody) end,
        [MSG_GUBAO_ONEKEY_RESULT_ZC] = function(moduleID, msgID, msgBody) self:OnOneKeyResult(msgBody) end,
    }

    for id, handle in pairs(self.m_msgHandler) do
        IGame.Network:RegHandler(MSG_MODULEID_GUBAO, id, handle)
    end
end
```

对应地，在 `Destroy()` 中反注册：

```lua
function GubaoClient:Destroy()
    for id, handle in pairs(self.m_msgHandler) do
        IGame.Network:UnRegHandler(MSG_MODULEID_GUBAO, id, handle)
    end
end
```

**回调函数签名：** `function(moduleID, msgID, msgBody)`，其中 `msgBody` 是已解析为 Lua table 的结构体数据。

---

## 三、post_field.protocolpost 变长字段标记

`Bin/LWClient/protocol/post_field.protocolpost` 用于标记包含变长数组的消息结构，告知协议解析器如何正确反序列化。

### 需要添加的情况

消息结构中包含**动态长度数组**（即数组长度由运行时变量决定）时需要添加条目：

```
// 构建消息：CGubaoData tGubaoTable[byGubaoCount] — byGubaoCount 是运行时变量
SMsgBuildGubaoPart_ZC : tolua ;
```

判断标准：查看 C++ 结构体定义，如果有任何 `[xxx]` 形式的数组且 xxx 是**变量**而非固定数字，就需要条目。

### 不需要添加的情况

- 固定长度数组（如 `SPropContext tProp[6]`，6 是编译期常量）
- 简单标量字段（如单个 WORD/BYTE/int）
- 数组长度是编译期宏常量

### 常见模式参考

| 模式 | 含义 |
|------|------|
| `SMsgBuildXxxPart_ZC : tolua ;` | 构建消息（登录/切图时下发），变长部件数据 |
| `XSMsgXxxBuildClient_SC : tolua,toarray ;` | 批量构建，支持数组 |
| `SMsgXxxList_SC.data[nCount];` | 数组字段直接标注 `field[count]` |

---

## 四、Part 层数据接收适配

Part 层的 `ImportBuildContext` 用于登录/切图时的二进制 reader 解析。但通过 `IGame.Network:RegHandler` 注册的回调直接收到的是 **Lua table**（已反序列化）。

如果同一个 Part 方法需要同时支持两种调用路径（binary reader + Network table），需要做类型判断：

```lua
function GubaoPart:OnMsgUpdate(reader)
    local data
    if type(reader) == "table" then
        -- Network 回调：直接传入已解析的 Lua table
        data = reader
    elseif reader then
        -- ImportBuildContext 路径：binary reader
        data = reader:ReadStruct("CGubaoData")
    end
    if data and data.wGubaoID and data.wGubaoID > 0 then
        self.m_tGubaoMap[data.wGubaoID] = data
        rktEventEngine.FireEvent(EVENT_GUBAO_SINGLE_UPDATE, SOURCE_TYPE_SYSTEM, data.wGubaoID)
    end
end
```

---

## 五、完整核对清单

新增功能模块时，按此清单逐项检查：

| # | 检查项 | 文件 |
|---|--------|------|
| 1 | CommonMsg 中定义了 C++ 结构体（消息 ID + 结构体） | `CommonMsg/XxxDef.h` |
| 2 | 协议工具已运行，产物已同步 | `AllProtocol.txt/lua` 等 5 个文件 |
| 3 | 路由映射已添加 | `ProtocolModuleActionMap.lua` |
| 4 | 变长消息已标记（如需要） | `post_field.protocolpost` |
| 5 | C→S 使用 `IGame.Network:Send`（**不是** `GameHelp.PostServerRequest`） | Client 模块 |
| 6 | S→C 使用 `IGame.Network:RegHandler` 注册 | Client.Initalize() |
| 7 | S→C 使用 `IGame.Network:UnRegHandler` 反注册 | Client.Destroy() |
| 8 | 回调签名正确：`function(moduleID, msgID, msgBody)` | Client 回调函数 |
| 9 | Part 层兼容 binary reader + Lua table 双路径（如需要） | Part 模块 |
