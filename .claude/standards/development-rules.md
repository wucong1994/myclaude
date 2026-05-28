# LONGWU 项目开发规范

## 核心原则

**绝对禁止想象或臆测任何代码元素！必须先通过搜索和阅读现有代码来确认！**

## 编写新代码前的强制检查清单

### 1. 类型和数据结构检查

在使用任何类型、结构体或类之前：

```bash
# 检查步骤：
1. 使用 Grep 搜索该类型在项目中的实际定义
2. 阅读至少 3-5 个该类型的实际使用示例
3. 确认命名空间、包含文件、构造方式
```

**常见错误示例：**
- ❌ 想象出 `rkt::CBufferWriteStream`
- ✅ 应该搜索后发现实际使用 `obuf1024`

**正确做法：**
```cpp
// 第一步：搜索缓冲区类的使用
Grep: "obuf|buffer.*write"
// 第二步：查看实际使用示例
Read: ChatServer.cpp line 207
// 第三步：使用相同的模式
obuf1024 ob;
FillData(ob, ...);
ob << msg;
ob.push_back(...);
```

### 2. 函数和方法检查

在调用任何函数或方法之前：

```bash
# 检查步骤：
1. 使用 Grep 搜索该函数在项目中的定义和调用
2. 确认函数签名、参数类型、返回值
3. 阅读至少 2-3 个实际调用示例
4. 确认该函数在当前作用域是否可访问
```

**常见错误示例：**
- ❌ 想象出 `broadcastToWorld()` 函数
- ❌ 想象出 `BroadcastAll()` 方法
- ✅ 应该搜索发现实际使用 `Broadcast(clientIDArray, nClientCount, ...)`

**正确做法：**
```cpp
// 第一步：搜索广播相关函数
Grep: "->Broadcast\("
// 第二步：查看实际调用方式
Read: ChatServer.cpp line 513
// 第三步：使用相同的签名
mgr->Broadcast(clientIDArray, nClientCount, ob.data(), ob.size());
```

### 3. 常量和宏定义检查

在使用任何常量、枚举或宏之前：

```bash
# 检查步骤：
1. 使用 Grep 搜索该常量的定义位置
2. 确认常量的实际名称（不要猜测）
3. 查看其他代码如何使用该常量
```

**常见错误示例：**
- ❌ 使用 `ModuleChat`（不存在）
- ✅ 应该搜索后发现实际使用 `ModuleNone`

**正确做法：**
```cpp
// 第一步：搜索日志宏的使用
Grep: "WarningLn\(|ErrorLn\(|InfoLn\("
// 第二步：查看实际使用的模块ID
// 发现：WarningLn(ModuleNone, ...)
// 第三步：使用相同的模块ID
WarningLn(ModuleNone, _NGT("消息"));
```

### 4. 消息结构检查

在使用任何消息结构体或消息ID时：

```bash
# 检查步骤：
1. 在 CommonMsg/ 目录下搜索消息定义
2. 确认消息ID的宏定义（MSG_*）
3. 确认消息结构体的字段和类型
4. 查看现有代码如何构造和发送该消息
```

**正确做法：**
```cpp
// 第一步：搜索消息结构体
Grep: "SMsgChatCustomBroadcastNotify"
// 第二步：阅读结构体定义
Read: CommonMsg/DChatMessage.h line 482
// 第三步：搜索消息ID
Grep: "MSG_CHAT_CUSTOMBROADCAST_NOTIFY"
// 第四步：按照定义使用
SMsgChatCustomBroadcastNotify msg;
msg.dwSenderDBID = ...;
msg.nCount = (int)(_tcslen(text) * sizeof(tchar));  // 注意：是字节数
```

## 项目常用模式和约定

### 1. 缓冲区使用模式

```cpp
// 标准模式（在 Server/ 模块中）
obuf1024 ob;
FillData(ob, MSG_MODULEID_XXX, MSG_XXX_ACTION, 0, 0);

// 方式1：使用 << 操作符（推荐用于固定大小数据）
ob << msg;

// 方式2：使用 push_back（推荐用于变长数据）
ob.push_back(text, length);

// 跨服消息头填充
obuf1024 ob;
fillChatData_Zone2Chat(ob, ChatMsg_XXX);
ob << data1 << data2 << text;
sendDataToChatServer(ob.data(), ob.size());
```

### 2. 日志输出模式

```cpp
// 项目使用 ModuleNone 作为默认日志模块
ErrorLn(ModuleNone, _NGT("错误信息"));
WarningLn(ModuleNone, _NGT("警告信息"));
InfoLn(ModuleNone, _NGT("信息"));
TraceLn(ModuleNone, _NGT("跟踪信息"));

// _NGT() 宏用于标记需要本地化的文本
```

### 3. 广播消息模式

```cpp
// 本地广播给指定客户端列表
IGatewayConnectorManager* mgr = gZoneServiceProvider->GetGatewayConnectorManager();
if (!mgr) return;

DWORD clientIDArray[2048];
int nClientCount = 0;
// ... 填充 clientIDArray 和 nClientCount ...

mgr->Broadcast(clientIDArray, nClientCount, ob.data(), ob.size());
```

### 4. 获取所有玩家模式

```cpp
// 获取所有在线玩家
IZoneManager* pZoneManager = gZoneServiceProvider->GetZoneManager();
if (!pZoneManager) return;

IEntityWorld* pEntityWorld = pZoneManager->GetEntityWorld();
if (!pEntityWorld) return;

LONGLONG uidArray[4096];
int nCount = 4096;
pEntityWorld->GetAllPerson(0, uidArray, nCount);  // 0 表示所有地图

// 遍历并收集 ClientID
for (int i = 0; i < nCount && i < 4096; i++)
{
    IPerson* pPerson = (IPerson*)pEntityWorld->Get(uidArray[i], tEntity_Class_Person);
    if (pPerson == NULL) continue;

    ITerminalConnectTunnel* pTunnel = pPerson->GetTerminalConnectTunnel();
    if (pTunnel == NULL || pTunnel->IsDisconnect()) continue;

    clientIDArray[nClientCount++] = pTunnel->GetClientID();
}
```

### 5. 跨服消息模式

```cpp
// 方式1：发送到社交服务器（通过 sendDataToChatServer）
obuf1024 ob;
fillChatData_Zone2Chat(ob, ChatMsg_XXX);
ob << dwWorldID << param1 << param2 << text;
sendDataToChatServer(ob.data(), ob.size());

// 方式2：使用 CFacadeAPI（用于特定场景）
CFacadeAPI::SendToNormalSocial(dwWorldID, ob.data(), ob.size(), false, false);
CFacadeAPI::SendToPublicSocial(ob.data(), ob.size());
```

### 6. 消息长度计算模式

```cpp
// 字符串长度（字符数）
msg.nCount = (int)_tcslen(text);

// 字节数（传输时使用）
msg.nCount = (int)(_tcslen(text) * sizeof(tchar));

// push_back 时使用字节数
ob.push_back(text, msg.nCount * sizeof(tchar));
```

## 开发工作流

### 实现新功能的标准流程

1. **需求分析**
   - 明确功能需求
   - 识别需要使用的模块和服务

2. **搜索类似功能**（最重要！）
   ```bash
   # 搜索相似的函数实现
   Grep: "关键字" in 相关目录
   # 阅读至少 2-3 个相似实现
   Read: 找到的文件
   ```

3. **确认所有依赖**
   - 检查所有类型定义
   - 检查所有函数签名
   - 检查所有常量和宏
   - **绝不臆测任何元素**

4. **参考现有模式编写代码**
   - 复制相似代码的结构
   - 使用完全相同的 API 调用方式
   - 使用完全相同的错误处理模式

5. **自我审查**
   - 检查是否使用了任何"想象"的函数或类型
   - 对比参考代码，确认模式一致
   - 验证所有函数调用的参数类型和顺序

## 常见陷阱和注意事项

### 1. 命名空间

```cpp
// stdafx.h 中已经声明：using namespace rkt;
// 所以不需要 rkt:: 前缀
✅ obuf1024 ob;
❌ rkt::obuf1024 ob;

✅ CBufferWriteStream stream;  // 如果存在的话
❌ rkt::CBufferWriteStream stream;
```

### 2. 字符串处理

```cpp
// 项目使用 tchar 和相关宏
tchar* text;                    // 字符类型
_tcslen(text);                  // 字符串长度
_T('\0') 或 _NGT("text");      // 字符/字符串字面量
sstrcpyn(dest, src, count);     // 安全字符串复制
```

### 3. 数组边界检查

```cpp
// 项目中的标准防越界模式
LONGLONG uidArray[4096];
for (int i = 0; i < nCount && i < 4096; i++)  // 双重检查
{
    // ...
    if (nClientCount >= 2048) break;  // 另一个数组的边界检查
}
```

### 4. 结构体内存布局

```cpp
// 网络消息结构必须使用 pack(1)
#pragma pack(push, 1)
struct SMsgXXX
{
    DWORD field1;
    int nCount;
    tchar szText[0];  // 变长数组
};
#pragma pack(pop)
```

## 项目特定的 API 索引

### 全局服务提供者

```cpp
// 主要的服务提供者（在 ZoneServer 中）
gZoneServiceProvider->GetGatewayConnectorManager()
gZoneServiceProvider->GetZoneManager()
gZoneServiceProvider->GetEntityServer()
gZoneServiceProvider->GetMessageDispatch()
gZoneServiceProvider->GetBridgeConnector()
gZoneServiceProvider->GetSchemeEngine()
gZoneServiceProvider->GetEventEngine()
```

### 实体系统

```cpp
// 获取实体
ICreature* crt = GetCreature(uid);
IPerson* person = (IPerson*)pEntityWorld->Get(uid, tEntity_Class_Person);

// 实体属性
crt->GetNumProp(CREATURE_PROP_LEVEL)
crt->GetName()
crt->GetUID()
```

### 网络相关

```cpp
// 客户端连接
ITerminalConnectTunnel* pTunnel = pPerson->GetTerminalConnectTunnel();
pTunnel->GetClientID()
pTunnel->IsDisconnect()

// 消息填充
FillData(ob, moduleId, actionId, 0, 0)
fillChatData_Zone2Chat(ob, ChatMsg_XXX)
```

## 错误案例分析

### 案例：实现 worldBroadcastCustomNotify 函数

**错误版本（想象了多个不存在的元素）：**

```cpp
❌ WarningLn(ModuleChat, ...);              // ModuleChat 不存在
❌ rkt::CBufferWriteStream buff(...);       // 这个类不存在
❌ broadcastToWorld(...);                   // 这个函数不存在
❌ mgr->BroadcastAll(...);                  // 这个方法不存在
```

**正确版本（参考现有代码）：**

```cpp
✅ WarningLn(ModuleNone, ...);              // 搜索发现使用 ModuleNone
✅ obuf1024 ob;                             // 搜索发现使用 obuf1024
✅ mgr->Broadcast(clientIDArray, ...);      // 搜索发现正确的函数签名
✅ sendDataToChatServer(...);               // 参考其他跨服函数
```

## 配置表属性列解析规范

### 强制规则：属性列必须使用标准模式

当配置表 CSV 中包含属性列（`属性ID;属性值;属性类型` 三元组）时，**必须遵循以下规则**：

1. **使用 `parseIntArray<int>` 解析**三元组，禁止手动 `_tcschr` 查找分隔符
2. **使用 `ParserSchemePropID` 转换属性ID**，禁止直接使用配置中的原始属性ID
3. **`#include "FacadeServer.h"`**，调用 `CFacadeAPI::ConvertProperty()` 转换普通属性

**参考实现**：`PerfectSuitScheme.cpp`、`CustomBroadcastScheme.cpp`

**属性类型含义**：
- `type=0`：普通属性，必须调用 `CFacadeAPI::ConvertProperty()` 转换
- `type=1`：全局属性，直接使用配置ID

**详细代码模板**：参见 `.claude/skills/add-config-table/SKILL.md` 第 6 节

## 自查问题清单

在提交代码前，回答以下问题：

- [ ] 我使用的每个类型都通过 Grep 搜索确认过吗？
- [ ] 我调用的每个函数都在现有代码中找到过吗？
- [ ] 我使用的每个常量都验证过其确切名称吗？
- [ ] 我参考了至少 2 个相似的现有实现吗？
- [ ] 我的代码模式与参考代码完全一致吗？
- [ ] 我有没有"想当然"地认为某个函数或类型存在？
- [ ] 所有的结构体字段赋值都正确吗（特别是长度计算）？
- [ ] 配置表属性列是否使用 `parseIntArray` + `ParserSchemePropID` 标准模式解析？
- [ ] 配置属性ID是否经过 `CFacadeAPI::ConvertProperty()` 转换（type=0 普通属性）？
- [ ] 错误处理方式与项目其他代码一致吗？

## LuaServer Lua绑定自动生成规则

**禁止手动编辑 `lua_ServerAPI.cpp` 添加 Lua 绑定代码！**

LuaServer 项目的 `.vcxproj` 中配置了**预生成事件**（Pre-Build Event），编译时会自动运行 tolua++ 工具，根据 `GameEntityAPI.h` 中的函数声明自动生成 `lua_ServerAPI.cpp` 中的绑定代码。

**正确做法：**
1. 在 `GameEntityAPI.h` 中声明新的 Lua API 函数
2. 在 `GameEntityAPI.cpp` 中实现该函数
3. 编译 LuaServer 项目，绑定代码会自动生成

**错误做法：**
- ❌ 手动在 `lua_ServerAPI.cpp` 中编写 `tolua_Server_XXX00` 绑定函数
- ❌ 手动在 `lua_ServerAPI.cpp` 中添加 `tolua_function` 注册代码

## 记住

**"当不确定时，搜索！当确定时，也要搜索！"**

**"代码库是唯一的真相来源，不要相信你的想象！"**
