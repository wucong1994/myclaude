---
name: new-client-module
description: 新建业务模块（Client）时使用——输出完整代码模板，包含初始化、协议注册、数据管理、事件通知；并询问是否需要 Part 部件。
---

# Client 业务模块模板

**文件位置：** `Lua/Client/<功能目录>/MyClient.lua`

**注册（ModuleList.lua）：**
```lua
IGame["MyClient"] = "Client/<目录>/MyClient"
```

**访问：** `IGame.MyClient`（首次访问自动 require + `Initalize()`）

## 代码模板

```lua
-- ============================================================
-- <功能描述> 业务模块
-- ============================================================

local MSG_MODULEID  = 0   -- TODO: 填入协议模块ID
local MODULE_ACTION = 0   -- TODO: 填入协议 Action ID

-- 事件ID（与 UI 层通信，定义在 EventDef.lua）
local EVENT_MY_DATA_UPDATE = 0  -- TODO: 填入事件ID

MyClient = {}

function MyClient:Initalize()
    self:Subscribe()
end

function MyClient:Destroy()
    self:UnSubscribe()
end

-- 事件订阅（集中管理，与 UnSubscribe 成对）
function MyClient:Subscribe()
    -- 网络协议
    -- IGame.Network:RegHandler(MSG_MODULEID, MODULE_ACTION,
    --     handler(self, self.OnMyDataRsp), _NGT("OnMyDataRsp"))

    -- 事件监听（如物品变化等）
    -- rktEventEngine.SubscribeExecute(EVENT_SKEP_ADD_GOODS, SOURCE_TYPE_SKEP, 0, self.OnGoodsChange, self)
end

function MyClient:UnSubscribe()
    -- IGame.Network:UnRegHandler(MSG_MODULEID, MODULE_ACTION,
    --     handler(self, self.OnMyDataRsp))
    -- rktEventEngine.UnSubscribeExecute(EVENT_SKEP_ADD_GOODS, SOURCE_TYPE_SKEP, 0, self.OnGoodsChange, self)
end

    -- 反订阅事件
    -- rktEventEngine:UnSubscribeExecute(EventID.XXX, handler(self, self.OnXxxEvent))
end

-- 切换大区时清理动态数据（保留模块实例）
function MyClient:SwitchAreaCleanData()
    self.m_tData = nil
end

-- 退出登录时清理动态数据
function MyClient:ExitCleanData()
    self.m_tData = nil
end

-- ── 网络协议 ──────────────────────────────────────────────

-- === 方式A: Network:Send（二进制协议，需要 ModuleID/ActionID） ===
-- function MyClient:RequestMyAction(param)
--     local msg = { nParam = param }
--     IGame.Network:Send(msg, MSG_MODULEID, MODULE_ACTION, MSG_ENDPOINT_GAME)
-- end

-- === 方式B: 字符串协议（服务端 Lua 函数调用） ===
-- 发送函数名必须以 "Request" 开头，否则会被 GameHelp 拦截报错
--
-- 场景服请求：GameHelp.PostServerRequest → MSG_ENDPOINT_ZONE
-- function MyClient:RequestMyAction(param1, param2)
--     GameHelp.PostServerRequest(StrsCat("RequestMyAction(%1, %2)", param1, param2))
-- end
--
-- 社会服请求：GameHelp.PostSocialRequest → MSG_ENDPOINT_SOCIAL
-- function MyClient:RequestMySocialAction(param1)
--     GameHelp.PostSocialRequest(StrsCat("RequestMySocialAction(%1)", param1))
-- end
--
-- 含字符串参数时用 string.format 确保引号正确：
-- function MyClient:RequestSetContent(nID, szText)
--     GameHelp.PostServerRequest(string.format("RequestSetContent(%d, \"%s\")", nID, szText))
-- end

-- 接收响应（Network 方式注册 Handler 回调，字符串协议方式用全局函数转调）

-- === Network 方式响应 ===
-- function MyClient:OnMyDataRsp(body)
--     self.m_tData = body
--     rktEventEngine.FireEvent(EVENT_MY_DATA_UPDATE, SOURCE_TYPE_SYSTEM, 0)
-- end

-- === 字符串协议方式响应（两步） ===
-- 1. Client 中定义处理函数：
-- function MyClient:OnMyActionResult(param1, param2)
--     -- 更新 Part 数据
--     rktEventEngine.FireEvent(EVENT_MY_DATA_UPDATE, SOURCE_TYPE_SYSTEM, 0)
-- end
--
-- 2. 全局函数转调（ZC_/SC_ 前缀，只做转调不写逻辑）：
--    场景服回调 → ZoneClientRunScriptFunc.lua（ZC_ 前缀）
--    社会服回调 → SocialClientRunScriptFunc.lua（SC_ 前缀）
-- function ZC_MyActionResult(param1, param2)
--     IGame.MyClient:OnMyActionResult(param1, param2)
-- end

-- ── 对外接口（getter/setter）──────────────────────────────

-- 禁止外部直接读写 m_tData，统一通过接口访问
function MyClient:GetData()
    return self.m_tData
end

-- ── 私有方法 ──────────────────────────────────────────────

return MyClient
```

## Client 与 Part 职责分工

### 有 Part 的模块

| 职责 | 归属 | 说明 |
|------|------|------|
| 持有运行时数据 | **Part** | 服务端同步的动态数据存在 Part 中 |
| 数据更新方法 | **Part** | 提供 `UpdateXxx`/`SetXxx` 方法，Client 不直接操作 Part 字段 |
| 数据变化事件 | **Part** | 数据更新后由 Part 内部 `FireEvent`，Client 不发数据变化事件 |
| 协议回调 | **Client** | 收到协议 → 调 Part 方法（不直接改字段、不 FireEvent） |
| 批量更新 | **Part** | 提供批量方法（如 `BatchSetXxx`），内部多次修改后统一 `FireEvent` 一次 |

### 无 Part 的模块

| 职责 | 归属 | 说明 |
|------|------|------|
| 持有运行时数据 | **Client** | 数据存在 Client 的成员变量中（`m_tXxxData`） |
| 数据更新+事件 | **Client** | 协议回调中更新自身数据后 `FireEvent` |

### 通用规则

| 职责 | 归属 |
|------|------|
| 配置查询（CSV/Lua） | **Client** |
| 发包请求（`Request` 前缀） | **Client** |
| 红点缓存 | **Client** |
| 对外 getter | **Client**（禁止外部直接访问 Part 或内部数据） |
| `ExitCleanData` / `SwitchAreaCleanData` | **Client** |

**禁止**：
- Client 直接操作 Part 成员变量（如 `tSub.dwLevel = nLevel`）
- 有 Part 时 Client 发数据变化事件（由 Part 负责）
- 外部（UI 等）直接访问 Part，统一通过 Client getter

## 数据命名约定

| 类型 | 命名 | 示例 |
|------|------|------|
| 配置缓存 | `m_tXxxCfg` | `m_tLevelCfg` |
| 服务器同步数据 | `m_tXxxData` / `m_tXxxList` | `m_tThemeData` |
| bool 状态 | `m_bXxx` | `m_bIsOpen` |
| number 状态 | `m_nXxx` | `m_nCurLevel` |

## 关键规则

- **禁止在模块文件中定义 local 变量作为模块数据**：所有模块数据（缓存、状态、常量）必须定义为类成员（`this.m_tXxx`、`this.OPEN_XXX`），禁止用文件级 `local` 变量。辅助函数也应定义为类方法（`function MyClient:EnsureXxx()`），不用 `local function`。原因：local 变量外部不可见、不可测试、不跟随类生命周期清理
- `Initalize` 中注册协议（Network 方式），`Destroy` 中**全部反注册**（防内存泄漏）；PostServerRequest 方式无需注册/反注册
- **发包函数命名**：使用 `PostServerRequest` 的函数以 `Request` 开头（如 `RequestUpgrade`），使用 `Network:Send` 的也以 `Request` 开头
- **回调命名**：Network 方式用 `OnXxxRsp`；字符串协议方式在 Client 中定义 `OnXxxResult` 处理函数，全局 `ZC_`/`SC_` 函数只做一行转调
- **ZC_/SC_ 全局函数位置**：场景服回调写在 `ZoneClientRunScriptFunc.lua`（`ZC_` 前缀），社会服回调写在 `SocialClientRunScriptFunc.lua`（`SC_` 前缀），**禁止**写在 Client 文件中
- 收到协议后更新数据，再 `FireEvent` 通知 UI，**禁止 UI 直接写模块数据**
- `ExitCleanData` 退出登录必清；`SwitchAreaCleanData` 切区必清
- 对外只暴露 getter/setter，禁止外部直接访问 `m_tXxxData`
- 跨服协议用 `MSG_ENDPOINT_SOCIAL`，本服用 `MSG_ENDPOINT_GAME`

---

## 必问：是否需要 Part 部件？

**生成 Client 代码后，必须向用户确认：**

> 该功能的数据是否需要挂在主角实体上（通过二进制流初始化）？

| 场景 | 结论 |
|------|------|
| 数据只属于"我自己"的全局状态（背包、活动、充值等） | 只需 Client，无需 Part |
| 数据在实体建立时由服务器推送二进制流初始化 | 需要**普通 Part** |

### 需要 Part 时的完整流程（3步）

#### 第一步：创建 Part 文件

**路径：** `Lua/Client/EntityClient/EntityPart/XxxPart.lua`

```lua
--===========================================================
-- @desc    <功能描述>部件（主角自身数据）
--===========================================================

XxxPart = CObject:new
{
    m_pMaster = nil,
    -- 数据成员（对应协议结构字段）
}

function XxxPart:Create(pMaster)
    if pMaster == nil then return false end
    self.m_pMaster = pMaster
    return true
end

function XxxPart:Release(master)
    -- 清空数据成员
end

function XxxPart:GetPartID()
    return ENTITYPART_PERSON_XXX  -- 定义在 AllProtocol.lua（自动生成）
end

function XxxPart:GetMaster()
    return self.m_pMaster
end

-- 导入初始化数据（对应服务端 SMsgBuildXxxPart_ZC 结构）
function XxxPart:ImportBuildContext(reader, len)
    -- TODO: 协议生成后替换为 To_SMsgBuildXxxPart_ZC(reader)
    -- 手动读取示例：
    -- self.m_nCount = reader:ReadUInt()
    -- self.m_szName = reader:ReadString()
    -- 数组读取示例：
    -- local nCount = reader:ReadUInt()
    -- for i = 1, nCount do
    --     local item = {}
    --     item.nID    = reader:ReadUInt()
    --     item.nLevel = reader:ReadUInt()
    --     self.m_tItems[item.nID] = item
    -- end
end

-- ── 对外查询接口 ──────────────────────────────────────────

-- 增量更新（协议变更时由 Client 调用）
function XxxPart:UpdateXxx(data)
    -- 更新对应字段
end

return XxxPart
```

#### 第二步：在 Client 中添加 Part 接口

在 `XxxClient.lua` 中追加：

```lua
-- ── Part 部件 ─────────────────────────────────────────────

function XxxClient:CreatePart()
    return require("Client.EntityClient.EntityPart.XxxPart"):new()
end

function XxxClient:GetHeroXxxPart()
    local pHero = GetHero and GetHero()
    if not pHero then return nil end
    return pHero:GetEntityPart(ENTITYPART_PERSON_XXX)
end
```

#### 第三步：注册到 EntityClient.lua

在 `Lua/Client/EntityClient/EntityClient.lua` 的 `BuildHero` 函数末尾（`return pHero` 之前）追加：

```lua
-- <功能描述>部件
local pXxxPart = IGame.XxxClient:CreatePart()
if not self:CreatePart(pHero, pXxxPart, nil) then
    uerror("通过默认数据构造Hero实体失败！-- 创建<功能描述>部件")
    return nil
end
```
