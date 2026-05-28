# 测试机器人（WisClient）本地运行指南

## 一、系统总览

测试机器人系统由 `WisClient.exe` 承载，是一个独立的测试客户端程序，可以模拟大量玩家同时登录服务器执行各种操作。它集成了 **灰盒测试框架（GrayBoxTest）**，通过 Lua 脚本驱动机器人执行登录、移动、战斗、副本、系统功能等全部游戏操作。

### 核心组件

| 组件 | 路径 | 说明 |
|------|------|------|
| `WisClient.exe` | `Bin\WisClient\WisClient.exe` | 主程序（1.07 MB） |
| `RobotMgr.dll` | `Bin\WisClient\RobotMgr.dll` | 机器人管理器（610 KB），负责机器人的创建/登录/登出 |
| `RobotBrain.dll` | `Bin\WisClient\RobotBrain.dll` | 机器人 AI 大脑（23 KB），提供自动战斗等 AI 行为 |
| `_GrayBoxTestClient.dll` | `Bin\WisClient\_GrayBoxTestClient.dll` | 灰盒测试框架客户端（235 KB） |
| `LuaWisClient.dll` | `Bin\WisClient\LuaWisClient.dll` | Lua 脚本引擎（603 KB） |
| `Pathfinding.dll` | `Bin\WisClient\Pathfinding.dll` | 3D 寻路（60 KB），基于 DetourNavMesh |
| `Base.dll` | `Bin\WisClient\Base.dll` | 基础库 |
| `DetourNavMesh.dll` | `Bin\WisClient\DetourNavMesh.dll` | 导航网格库 |

### 架构关系

```
WisClient.exe（主进程）
    ├── LuaWisClient.dll（Lua 脚本引擎）
    │     └── 加载 Data\Lua\LuaMain.lua → GrayBoxTestLoader.lua
    │           └── 注册所有 Lua 测试用例（200+ 个）
    ├── _GrayBoxTestClient.dll（灰盒测试框架）
    │     └── 管理测试套件/夹具/用例的注册和执行
    ├── RobotMgr.dll（机器人管理器）
    │     └── IRobotMgr 接口：创建/管理/销毁机器人
    │           └── IRobot 接口：单个机器人的所有操作
    ├── RobotBrain.dll（AI 大脑）
    │     └── IRobotBrain 接口：自动 AI 行为（如 3V3 战斗）
    └── Pathfinding.dll（寻路）
          └── 基于 DetourNavMesh 的 3D 寻路
```

---

## 二、前置条件

### 2.1 服务器集群必须先启动

机器人是一个**模拟客户端**，它需要连接到正在运行的游戏服务器。在运行机器人之前，必须确保以下服务器已启动并就绪：

```
启动顺序（由批处理脚本自动处理）：

1. RootManagerServer    → 最高级别管理
2. MainManagerServer    → 集群管理
3. ManagerServer        → 命令执行
4. BridgeServer         → 服务器间通信
5. GatewayServer        → 客户端入口（机器人连接此处）
6. LoginServer          → 登录认证
7. CenterServer         → 中央协调
8. DBHttpServer         → 数据库 HTTP 服务
9. VanDataServer        → 数据存储
10. SocialServer        → 社交服务
11. ZoneServer          → 场景服务器（主游戏世界）
```

**启动命令（一键启动推荐）：**

```cmd
cd d:\LW20170101\Bat
[启动]公共区及普通区_一键启动.bat
```

> **注意：** 服务器进程以最小化窗口启动（`/min` 标志）。请在任务管理器中确认所有服务器进程正在运行。ZoneServer 启动加载地图需要较长时间（脚本中预留了 2 分钟等待），请耐心等待。

### 2.2 确认已编译的二进制文件

确保 `Bin\WisClient\` 目录下存在所有必要的 DLL 和 EXE。如果需要重新编译：

```cmd
cd d:\LW20170101\WisClient
:: 用 VS2015 或 VS2022 打开 WisClient.sln 编译
devenv WisClient.sln /build Release
```

编译后产生的文件应在 `Bin\WisClient\` 目录下。

---

## 三、配置文件详解

### 3.1 `Bin\WisClient\config.ini` — 主开关

```ini
[App]
MemAllocType=1        ; 内存分配类型
GrayBoxTest=1         ; 1=启用灰盒测试框架, 0=禁用
```

> **重要：** `GrayBoxTest=1` 是启用测试机器人功能的总开关。如果设为 0，机器人测试框架不会加载。

### 3.2 `Bin\WisClient\WisClient.ini` — 服务器连接配置

```ini
[日志说明]
; hardid=服务器id，同一网络不可重复
; arename=游戏服务器名称（网络环境一致）
; centerip=连接游戏服务器的服务ip
; centerport=连接游戏服务器的服务端口
; vanip=数据服务器前端ip
; vanport=数据服务器前端端口

[wisclient1]
hardid=1                    ; WisClient 实例 ID（网络内唯一）
arename=龙武手游游戏机器人    ; 服务器区名
centerip=127.0.0.1          ; CenterServer IP（本地开发用 127.0.0.1）
centerport=8001             ; CenterServer 端口
vanip=127.0.0.1             ; VanDataServer IP
vanport=8961                ; VanDataServer 端口
ticksaveinterval=30         ; 定时存盘间隔（秒）
closeplacard=1              ; 停服公告时间（秒）
tracelevel=30               ; 日志跟踪级别（数字越大日志越详细）
autostart=1                 ; 0=手动启动, 1=自动启动服务, 2=自动权限验证
show_trace=1                ; 是否显示 trace 窗口
transferlistenport=9625     ; 传输监听端口
loadmapmode=3               ; 地图加载模式

[rbtcmd]
rbt_index_a=1               ; 机器人起始编号
rbt_index_z=1               ; 机器人结束编号（用于命令行批量操作）
```

**本地开发通常不需要修改此文件**，默认的 `127.0.0.1` 配置即可连接本地服务器。

### 3.3 网关 IP 配置（Lua 侧）— 关键！

机器人实际连接的是 **GatewayServer**，网关地址在 Lua 账号配置文件中定义。

**文件路径：** `Bin\WisClient\Data\Lua\GrayBoxTest\Robot\Robot\RobotAccounts.lua`

```lua
GatewayIPs =
{
    {"172.16.127.70", 9100},    -- 网关 IP 和端口
    {"172.16.127.70", 9101},
    {"172.16.127.70", 9102},
    {"172.16.127.70", 9103},
    {"172.16.127.70", 9104},
}
```

**本地开发必须修改为：**

```lua
GatewayIPs =
{
    {"127.0.0.1", 9000},    -- 本地网关，端口根据你的 Gateway.ini 配置
}
```

> **端口说明：** 默认 GatewayServer 监听端口在 Gateway.ini 中配置。常见端口为 `9000`、`9100`、`8961` 等。请检查你本地 Gateway 的实际配置。

---

## 四、机器人账号配置

### 4.1 账号文件选择

系统提供了多套预定义的机器人账号配置，根据不同使用场景选择：

| 文件 | 说明 | 适用场景 |
|------|------|----------|
| `RobotAccounts.lua` | **默认账号**（当前加载的） | 通用测试 |
| `RobotAccounts(公共内网).lua` | 内网环境账号 | 公司内网 |
| `RobotAccounts_私服.lua` | 私服账号 | 本地私服测试 |
| `RobotAccounts_PZ.lua` | 品质部账号 | QA 品质测试 |
| `RobotAccounts_公会1/2.lua` | 公会专用账号 | 帮会功能测试 |
| `RobotAccounts_视频.lua` | 视频录制账号 | 演示/宣传 |

**切换账号配置方法：**

编辑 `Bin\WisClient\Data\Lua\GrayBoxTest\Robot\GrayBoxTestLoaderRobot.lua`，第 22 行：

```lua
-- 当前加载的是默认账号
require(MY_DIR.."Robot\\RobotAccounts.lua")

-- 如需切换为私服账号，改为：
-- require(MY_DIR.."Robot\\RobotAccounts_私服.lua")
```

### 4.2 账号数据格式

每个机器人对应 `GBT_USERS` 表中的一条记录：

```lua
GBT_USERS =
{
    --  账号名,      密码, 大陆, 角色名,    性别, 职业,  头像ID
    -- 职业：0=真武, 1=灵心, 2=天羽, 3=玄宗, 4=长歌
    [1] = {"lwm_0001", "g", 1, "lwycB1",  0,  0, 1},   -- 真武男
    [2] = {"lwm_0002", "g", 1, "lwycB2",  1,  1, 2},   -- 灵心女
    [3] = {"lwm_0003", "g", 1, "lwycB3",  1,  2, 3},   -- 天羽女
    [4] = {"lwm_0004", "g", 1, "lwycB4",  0,  3, 4},   -- 玄宗男
    [5] = {"lwm_0005", "g", 1, "lwycB5",  0,  4, 5},   -- 长歌男
    ...
}
```

**默认预置了 10000 个机器人账号**（`lwm_0001` ~ `lwm_10000`），密码统一为 `"g"`。

### 4.3 自定义账号（可选）

如果你的本地服务器数据库中没有这些预置账号，机器人登录时会自动走创建角色流程。创建信息由 `GBT_USER_CREAT_INFO` 定义：

```lua
GBT_USER_CREAT_INFO = {
    { nSex = 0, nProfession = PERSON_VOCATION_ZHENWU,   dwFaceID = 1},  -- 真武男
    { nSex = 1, nProfession = PERSON_VOCATION_LINGXIN,  dwFaceID = 2},  -- 灵心女
    { nSex = 1, nProfession = PERSON_VOCATION_TIANYU,   dwFaceID = 3},  -- 天羽女
    { nSex = 0, nProfession = PERSON_VOCATION_XUANZONG, dwFaceID = 4},  -- 玄宗男
    { nSex = 0, nProfession = PERSON_VOCATION_CHANGGE,  dwFaceID = 5},  -- 长歌男
}
```

机器人按编号循环分配职业（1号真武、2号灵心、3号天羽、4号玄宗、5号长歌、6号又真武...）。

---

## 五、启动机器人

### 5.1 启动 WisClient

```cmd
cd d:\LW20170101\Bin\WisClient
WisClient.exe
```

启动后 WisClient 会：
1. 读取 `config.ini`（确认 `GrayBoxTest=1`）
2. 读取 `WisClient.ini`（连接 CenterServer）
3. 加载 `LuaWisClient.dll`（启动 Lua 引擎）
4. 执行 `Data\Lua\LuaMain.lua` → 加载 `GrayBoxTestLoader.lua`
5. 注册所有测试用例（200+ 个 Lua 测试函数）
6. 显示灰盒测试 UI 界面

### 5.2 灰盒测试 UI 界面

启动后会出现一个包含测试用例树形列表的窗口界面。用例结构如下：

```
龙武手游灰盒测试
├── 基础用例
│   └── 机器人
│       ├── 上线/下线
│       │   ├── GBT_LoginRobots         ← 机器人上线
│       │   ├── GBT_LogoutRobots        ← 机器人下线(极速)
│       │   ├── GBT_LogoutRobots_Delay  ← 机器人下线(慢速)
│       │   └── GBT_LoginRobotsFast     ← 快速登录
│       ├── 机器人角色操作
│       │   ├── GBT_RobotClearAllActor  ← 删除所有角色
│       │   └── GBT_LoginRobotsSelectActor ← 创建角色
│       ├── 机器人基本操作
│       │   ├── GBT_RobotFuncCallChangAn ← 一键召集主城
│       │   ├── GBT_RobotFuncSetLevel    ← 一键设置等级
│       │   ├── GBT_RobotFuncCreatTeam   ← 一键组队
│       │   └── ...（更多基本操作）
│       └── 刷新接口 / 日志开关 / 版本区分
├── 机器人用例
│   ├── 性能测试模块
│   │   ├── 副本内存测试
│   │   └── 系统模块性能测试
│   ├── 开区环境模拟
│   ├── 副本模块
│   ├── 服务器稳定性测试
│   ├── 找人切磋用例
│   └── 陪人过副本用例
├── 副本测试（通天塔/四门星/侠客行/华山论剑...）
├── 活动测试（帮会大盗/高昌/领地战/粮草...）
├── 系统测试（拍卖/宠物/坐骑/红包/锻造/装备...）
├── 任务测试（主线任务/师门任务...）
└── PK 测试（机器人PK/传送PK...）
```

---

## 六、基本操作流程

### 6.1 首次运行 — 登录机器人

**步骤 1：在 UI 中找到并点击执行 `GBT_LoginRobots`（上线/下线 → 机器人上线）**

这会按 300ms 间隔逐个登录机器人。每个机器人依次执行：
1. 从 `GBT_USERS` 表读取账号/密码
2. 随机选择一个 `GatewayIPs` 中的网关地址
3. 调用 `RobotMgr:LoginRobot()` 连接网关
4. 自动进行登录认证 → 选择/创建角色 → 进入游戏

**默认行为：**
- 起始索引：`G_GBT_ACTOR_START_INDEX`（默认 0，由 `[rbtcmd]` 配置或 Lua 设置）
- 登录数量：`G_GBT_ACTORSUM`（默认 0，由 `[rbtcmd]` 配置或 Lua 设置）
- 如果这两个值为 0，则使用 `RobotFunc.lua` 中的本地变量 `GBT_ACTOR_START_INDEX=101`、`GBT_ACTORSUM=100`

> **首次测试建议**：少量登录几个机器人即可，确认连接正常后再增加数量。

**快速登录（一次批量 10 个）：**

点击执行 `GBT_LoginRobotsFast`，每 1000ms 批量登录 10 个机器人。

### 6.2 控制机器人行为

机器人登录成功后，可以在 UI 中选择各种操作用例：

| 操作 | 用例函数 | 说明 |
|------|----------|------|
| 一键召集主城 | `GBT_RobotFuncCallChangAn` | 所有机器人传送到长安 |
| 一键随机地图 | `GBT_RobotCallToRandomMap` | 机器人随机分散到不同地图 |
| 一键设置等级 | `GBT_RobotFuncSetLevel` | 设置机器人角色等级 |
| 一键组队 | `GBT_RobotFuncCreatTeam` | 机器人自动组队 |
| 一键离开队伍 | `GBT_RobotFuncLeaveTeam` | 所有机器人离队 |
| 一键离开帮会 | `GBT_RobotFuncLeaveClan` | 所有机器人退帮 |
| 加入指定帮会 | `GBT_ClanCarJoinTheClan` | 加入指定帮会 |
| 一键穿戴装备 | `GBT_RobotDressEquipt` | 自动穿装备 |
| 一键清理包裹 | `GBT_ClearPacket` | 清空背包 |
| 一键原地复活 | `GBT_RELIVE` | 死亡的机器人原地复活 |
| 传回普通区 | `GBT_RobotTranstoCommon` | 传送回普通区 |
| 传入公共区 | `GBT_RobotTranstoPublic` | 传送到公共区 |

### 6.3 登出机器人

| 方式 | 用例函数 | 说明 |
|------|----------|------|
| 极速下线 | `GBT_LogoutRobots` | 所有机器人立即断开，`RobotMgr:LogoutRobots(-1)` |
| 慢速下线 | `GBT_LogoutRobots_Delay` | 每 300ms 登出一个，减轻服务器压力 |
| 自动查找下线 | `GBT_LogoutRobots_Auto` | 自动搜索在线的机器人并登出 |

### 6.4 机器人命令（RBTCMD）

通过 `RBTCMD_List.lua` 定义的命令可以批量对机器人下达指令：

| 命令 | 说明 | 默认参数 |
|------|------|----------|
| 修改等级 | 调用 `RequestSetTheLv_GBT` | `100` |
| 地图传送 | 调用 `RequestSupperStone_TranslationEx` | `2,302,35,92`（地图ID,x,y,z） |
| 创建大脑 | 启用 AI 自动行为 | 无 |
| 关闭大脑 | 停止 AI 自动行为 | 无 |

这些命令通过 `RBTCMD_Do(index_A, index_Z, cmdIndex, para)` 函数批量对编号范围内的机器人执行。

---

## 七、常见测试场景

### 7.1 压力测试 — 大批量机器人上线

```
UI 操作路径：机器人用例 → 性能测试模块 → 系统模块性能测试 → 大批量机器人随机执行系统操作

步骤：
1. 点击 "GBT_AUTO_LoginRobot"（登录机器人）
2. 点击 "GBT_AUTO_SetLevel"（设置等级）
3. 点击 "GBT_RobotCallToRandomMap"（随机分散地图）
4. 点击 "GBT_SYSAUTO_RandomDoRun"（启动自动操作定时器）
```

### 7.2 副本测试

```
UI 操作路径：机器人用例 → 副本模块 → [选择副本]

例如四门星副本：
1. 登录机器人
2. 设置等级
3. 组队
4. 进入副本
5. 自动执行副本逻辑
```

### 7.3 开区模拟

```
UI 操作路径：机器人用例 → 开区环境模拟 → 大批量机器人挡人登陆执行主线

模拟新服务器开服场景：
1. 启动定时器（GBT_FIRSTDAY_STARCHECK）
2. 挡人登陆（GBT_FIRSTDAY_LOGIN）— 机器人批量创建新角色并执行主线
```

### 7.4 稳定性测试

```
UI 操作路径：机器人用例 → 服务器稳定性测试

长时间运行机器人，测试服务器内存泄漏和稳定性。
```

### 7.5 功能系统测试

选择 `RobotSystemTest` 下的对应测试用例，支持的系统包括：
- 拍卖系统、宠物系统、坐骑系统、红包系统
- 锻造系统、装备系统、外观系统、符纹系统
- 帮会系统、婚姻系统、好友系统、师徒系统
- 商城系统、排行榜、技能学习、经脉系统
- 卡牌系统、名将系统、魂装系统、法宝系统
- 成就系统、头衔系统、生活技能 ... 等 100+ 个测试

---

## 八、本地开发快速启动清单

按以下顺序操作，确保机器人能在本地跑起来：

### 第 1 步：确认二进制文件完整

```cmd
dir d:\LW20170101\Bin\WisClient\WisClient.exe
dir d:\LW20170101\Bin\WisClient\RobotMgr.dll
dir d:\LW20170101\Bin\WisClient\RobotBrain.dll
dir d:\LW20170101\Bin\WisClient\_GrayBoxTestClient.dll
dir d:\LW20170101\Bin\WisClient\LuaWisClient.dll
dir d:\LW20170101\Bin\WisClient\Pathfinding.dll
dir d:\LW20170101\Bin\WisClient\Base.dll
dir d:\LW20170101\Bin\WisClient\DetourNavMesh.dll
```

如果缺少文件，需要编译 `WisClient\WisClient.sln`。

### 第 2 步：确认 config.ini 开启灰盒测试

检查 `Bin\WisClient\config.ini`：
```ini
[App]
GrayBoxTest=1
```

### 第 3 步：修改网关 IP 为本地地址

编辑 `Bin\WisClient\Data\Lua\GrayBoxTest\Robot\Robot\RobotAccounts.lua`：

```lua
GatewayIPs =
{
    {"127.0.0.1", 9000},    -- 改为你本地 GatewayServer 的 IP 和端口
}
```

> **如何确认端口**：查看你的 GatewayServer 配置文件（`Bin\Cluster\Gateway.ini` 或 `BinPublic\Cluster\Gateway.ini`）中的监听端口。

### 第 4 步：启动服务器集群

```cmd
cd d:\LW20170101\Bat
[启动]公共区及普通区_一键启动.bat
```

等待所有服务器启动完成（ZoneServer 加载地图需要较长时间）。可以在任务管理器中确认以下进程正在运行：
- `RootManagerServer.exe`
- `MainManagerServer.exe`
- `ManagerServer.exe`
- `BridgeServer.exe`
- `GatewayServer.exe`
- `LoginServer.exe`
- `CenterServer.exe`
- `DBHttpServer.exe`
- `VanDataServer.exe`
- `SocialServer.exe`
- `ZoneServer.exe`

### 第 5 步：启动 WisClient

```cmd
cd d:\LW20170101\Bin\WisClient
WisClient.exe
```

### 第 6 步：通过 UI 操作机器人

1. 展开树形列表：**基础用例 → 机器人 → 上线/下线**
2. 点击执行 **`GBT_LoginRobots`**（机器人上线）
3. 观察日志窗口，确认机器人登录成功
4. 之后选择需要的测试用例执行

---

## 九、日志和调试

### 9.1 日志文件位置

| 日志目录 | 说明 |
|----------|------|
| `Bin\WisClient\GameLog\` | 游戏运行日志 |
| `Bin\WisClient\GBTLog\` | 灰盒测试专用日志 |

### 9.2 日志级别控制

**通过 WisClient.ini：**
```ini
tracelevel=30    ; trace 级别，数字越大日志越详细
show_trace=1     ; 是否显示 trace 窗口
```

**通过 Lua 用例控制：**
- `GBT_OpenPrintLog` — 打开日志打印（`LOGPRINTSWITCH=1`）
- `GBT_ClosePrintLog` — 关闭日志打印（`LOGPRINTSWITCH=0`）

### 9.3 内存泄漏检测

`mdl.ini` 和 `mdl.dll` 提供内存泄漏检测功能：
```ini
ReportTo = file                    ; 报告输出到文件
ReportFile =                       ; 默认 memory_leak_report.txt
MaxTraceFrames = 24                ; 最大调用栈帧数
AggregateDuplicates = 1            ; 合并重复泄漏
```

---

## 十、Lua API 参考

### 10.1 RobotMgr（机器人管理器）

通过 `GetRobotMgr()` 获取全局实例，赋给 `RobotMgr` 变量。

```lua
RobotMgr = GetRobotMgr()

-- 获取指定编号的机器人
local robot = RobotMgr:GetRobot(index)   -- index: 1 ~ 10000

-- 登录机器人（完整版，含创建角色信息）
RobotMgr:LoginRobot(ver, index, ip, port, user, pwd, actor)
-- ver:       登录协议版本（LoginVersonNew）
-- index:     机器人编号
-- ip/port:   网关 IP 和端口
-- user/pwd:  账号/密码
-- actor:     角色名

-- 登出机器人
RobotMgr:LogoutRobots(index)   -- index=-1 表示登出所有
RobotMgr:LogoutRobots(5)       -- 登出编号为 5 的机器人

-- 机器人集合
RobotMgr:CallTogether(index, zoneID, x, y, z, mapID)
```

### 10.2 IRobot（单个机器人）

```lua
local r = RobotMgr:GetRobot(1)

-- 基本信息
r:GetIndex()              -- 获取编号
r:GetState()              -- 获取状态（3=已进入游戏）
r:GetLevel()              -- 获取等级
r:GetPdbid()              -- 获取角色 DBID
r:GetMapID()              -- 获取当前地图 ID
r:GetZoneID()             -- 获取当前场景 ID
r:GetUID()                -- 获取 UID
r:Getpos()                -- 获取位置（返回 Vector3）
r:IsMoving()              -- 是否在移动
r:IsDie()                 -- 是否死亡
r:GetUserName()           -- 获取账号名
r:GetTeamID()             -- 获取队伍 ID
r:GetMemberCount()        -- 获取队伍人数

-- 移动
r:Moveto(zoneID, x, y, z, mapID)  -- 跨场景移动
r:RobotMoveto(x, y, z)             -- 同场景移动（寻路）

-- 向服务器发送 Lua 请求
r:PostZoneRequest("RequestSetTheLv_GBT(100)")    -- 向场景服发 Lua 请求
r:PostSocialRequest("...")                        -- 向社交服发 Lua 请求

-- 战斗
r:UseSkill(targetUID, skillID, skillSubID)

-- 组队
r:CreatTeam(teamTargetID)     -- 创建队伍
r:LeaveTeam()                  -- 离开队伍
r:InvitedJoin(pdbid)          -- 邀请入队
r:RequestJoin(pdbid)          -- 申请入队

-- AI 大脑
r:CreatBrain()    -- 启动 AI 自动行为
r:CloseBrain()    -- 停止 AI

-- 聊天
r:sendChatMessage(channel, text, targetDBID, targetName)

-- 宠物
r:GetPetCount()
r:GetFirstPetUID()

-- 包裹
r:GetCurSize()       -- 当前包裹占用
r:GetMaxSize()       -- 最大包裹容量
r:GetEmptyCount()    -- 空格子数
```

### 10.3 灰盒测试框架函数

```lua
-- 注册用例
GBT_LUA_REG_SUITE("套件名")
GBT_LUA_REG_SUB_SUITE("父套件", "子套件")
GBT_LUA_REG_FIXTURE("父套件", "夹具名", "模块名")
GBT_LUA_TEST("夹具名", "函数名", "作者", "描述")

-- 控制流
GBT_LUA_DELAY(毫秒)       -- 延时执行
GBT_LUA_REPEAT(毫秒)      -- 重复执行（循环定时器）
GBT_LUA_SLEEP(毫秒)       -- 协程挂起
GBT_LUA_WAIT(毫秒)        -- 等待
GBT_LUA_ASSERT(条件, 描述) -- 断言

-- 执行指定用例
GBT_LUA_RUN_TEST_CASE("龙武手游灰盒测试", "机器人", "上线/下线", "GBT_LoginRobots")
```

---

## 十一、常见问题排查

### Q1：WisClient 启动后立即关闭

**可能原因：**
- 缺少 DLL 文件 → 检查 `Bin\WisClient\` 下所有 DLL 是否齐全
- `config.ini` 配置错误 → 确认文件格式正确
- CenterServer 未启动 → 先启动服务器集群

### Q2：机器人登录失败 / 连接超时

**检查项：**
1. GatewayServer 是否已启动 → 检查任务管理器
2. `RobotAccounts.lua` 中的 `GatewayIPs` 是否指向正确的本地 IP 和端口
3. LoginServer 是否已启动 → 机器人需要经过登录认证
4. 防火墙是否阻止了本地连接

### Q3：机器人登录后进不了游戏（卡在角色选择）

**可能原因：**
- ZoneServer 尚未加载完毕 → 等待更长时间
- VanDataServer 未启动 → 数据库服务不可用
- 角色数据异常 → 尝试执行 `GBT_RobotClearAllActor` 删除角色后重新创建

### Q4：如何调整同时登录的机器人数量

**方法 1：通过 `WisClient.ini` 的 `[rbtcmd]` 节：**
```ini
[rbtcmd]
rbt_index_a=1      ; 起始编号
rbt_index_z=10     ; 结束编号（登录 10 个机器人）
```

**方法 2：通过 Lua 代码设置：**
```lua
-- 在 RobotFunc.lua 中修改
local GBT_ACTORSUM = 10               -- 登录数量
local GBT_ACTOR_START_INDEX = 1        -- 起始编号
```

**方法 3：通过 C++ 回调设置：**
```lua
-- SetRbtIndexs 由 C++ 调用
function SetRbtIndexs(startIndex, count)
    G_GBT_ACTOR_START_INDEX = startIndex
    G_GBT_ACTORSUM = count
end
```

### Q5：如何判断机器人是否在线

机器人状态值：
- `GetState() == 3` — 已进入游戏（在线）
- 其他值表示连接中、角色选择中、或已断开

### Q6：如何重新编译 WisClient

```cmd
cd d:\LW20170101\WisClient
:: 使用 VS2015 或 VS2022 编译
devenv WisClient.sln /build Release
```

或打开 `WisClient.sln` 在 Visual Studio 中手动编译。

---

## 十二、文件结构参考

```
Bin\WisClient\
├── WisClient.exe              ← 主程序
├── WisClient.ini              ← 服务器连接配置
├── config.ini                 ← GrayBoxTest 开关
├── mdl.ini                    ← 内存泄漏检测配置
├── RobotMgr.dll               ← 机器人管理器
├── RobotBrain.dll             ← AI 大脑
├── _GrayBoxTestClient.dll     ← 灰盒测试框架
├── LuaWisClient.dll           ← Lua 引擎
├── Pathfinding.dll            ← 寻路
├── Base.dll                   ← 基础库
├── DetourNavMesh.dll          ← 导航网格
├── GameLog\                   ← 游戏日志输出
├── GBTLog\                    ← 灰盒测试日志
└── Data\Lua\
    ├── LuaMain.lua            ← Lua 入口
    ├── common\                ← 公共工具（class/Vector3/utf8）
    ├── RobotBrain\            ← AI 行为脚本（3V3Brain.lua）
    ├── RobotClient\           ← 机器人客户端模块
    └── GrayBoxTest\           ← 灰盒测试 Lua 脚本
        ├── GrayBoxTestLoader.lua          ← 加载入口
        ├── GrayBoxTestRegistryFunc.lua    ← 注册函数定义
        ├── GBTHelper.lua                  ← 全局辅助函数
        ├── LWMGlobalDef.lua               ← 全局定义（RobotMgr初始化）
        ├── Robot\
        │   ├── GrayBoxTestLoaderRobot.lua ← 机器人用例加载入口
        │   ├── RBTHelper.lua              ← 机器人全局接口
        │   ├── TestFactory.lua            ← 用例工厂（自动化模板）
        │   ├── Robot\
        │   │   ├── RobotAccounts.lua      ← ★ 机器人账号配置（需修改网关IP）
        │   │   ├── RobotAccounts_私服.lua  ← 私服账号配置
        │   │   ├── RobotAccounts_PZ.lua   ← 品质部账号
        │   │   ├── RobotFunc.lua          ← 机器人基本功能（登录/登出/操作）
        │   │   ├── RobotHelperFunc.lua    ← 移动辅助函数
        │   │   └── RobotUI\
        │   │       └── RBTCMD_List.lua    ← 机器人命令列表
        │   ├── RobotAutoRun\              ← 自动运行测试
        │   ├── RobotEctypeTest\           ← 副本测试（~15 文件）
        │   ├── RobotHuoDongTest\          ← 活动测试（~25 文件）
        │   ├── RobotSystemTest\           ← 系统测试（~140 文件）
        │   ├── RobotTaskTest\             ← 任务测试
        │   ├── RobotPKTest\               ← PK 测试
        │   └── RobotHelpTest\             ← 辅助测试
        ├── BaseCase\                      ← 基础用例
        ├── Player\                        ← 玩家测试
        └── Exercise\                      ← 练习用例
```
