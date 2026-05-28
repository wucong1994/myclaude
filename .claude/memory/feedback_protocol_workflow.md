---
name: 协议文件编辑规则与客户端对接流程
description: AllProtocol.txt 是源输入需手动追加；AllProtocol.lua 等生成产物禁止手动编辑；客户端 C++ 协议对接有 4 件必做的事
type: feedback
---

**协议文件分层关系：**
- `CommonMsg/*.h`（如 GubaoDef.h）— C++ 结构体源头
- `Bin/LWClient/protocol/AllProtocol.txt` — 协议工具的**源输入**，包含从 .h 扫描出的常量/消息 ID/结构定义，**新增功能时需要手动在此追加协议定义**
- `Bin/LWClient/LuaScript/Lua/Protocol/AllProtocol.lua` / `MetaDefine.lua` / `ToLuaTable.lua` — 协议工具从 AllProtocol.txt **自动生成**，禁止手动编辑
- `Bin/LWClient/protocol/editorprotocol.bin` — 同上，自动生成
- `Bin/LWClient/protocol/post_field.protocolpost` — 变长字段解析标记，**新增变长消息时需要手动添加**

**客户端 Lua 协议对接必做 4 件事：**
1. 在 AllProtocol.txt 定义消息 ID 和结构体（或直接改 CommonMsg/*.h 后跑工具）
2. `ProtocolModuleActionMap.lua` 注册 moduleID → actionID → structName 路由映射
3. `post_field.protocolpost` 为变长消息添加 `: tolua` 标记（判断标准：数组长度是运行时变量而非编译期常量）
4. Client.Initalize() 中用 `IGame.Network:RegHandler` 注册 S→C 回调，Destroy() 中用 `UnRegHandler` 反注册

**C→S 发包方式：** 必须用 `IGame.Network:Send(sendData, moduleID, actionID, endpoint)`，禁止用 `GameHelp.PostServerRequest`（那是请求执行 Lua 函数，不是二进制协议）。

详细流程参见 `.claude/standards/client-cpp-protocol-guide.md`。
