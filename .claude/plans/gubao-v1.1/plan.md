# 古宝系统 v1.1 改版实施计划（v2 修正版）

## Context

基于《G古宝v1.1.xlsx》需求，优化古宝系统界面布局、套装展示逻辑及交互体验。本次计划修正了两个关键方向：

1. **套装激活持久化**：策划要求预留 30 套套装。定义 `CSuitData` 结构体（类似 `CGubaoData`），追加数组到 `SGubaoMsgDB.tGubaoTable` 后面，统一在同一个 DB blob 中管理，扩展 `MAX_GUBAO_DATALEN`
2. **套装浮窗重构目标**：GubaoSuitItemWidget（即 GubaoSuitPreviewWindow 的子项），GubaoSuitDetailWindow 保持原样

---

## 一、数据定义层（C++ 头文件）

### 1.1 GubaoDef.h：新增 CSuitData + 更新 SGubaoMsgDB

**常量**：`#define MAX_GUBAO_SUIT_NUM 30`

**结构体定义**（tolua_begin/tolua_end 段内，供 Lua 绑定使用）：
```cpp
struct CSuitData
{
    WORD  wSuitID;         // 套装 ID
    BYTE  bySuitLevel;     // 激活等级 (0=未激活)

    CSuitData()
    {
        memset(this, 0, sizeof(*this));
    }
};
```

**更新 SGubaoMsgDB**，在 `tGubaoTable` 后追加 `tSuitData` 数组：
```cpp
// ---- DB 存储结构（总大小 = 1 + 49 + 60*6 + 30*3 = 500 ----
struct SGubaoMsgDB
{
    BYTE       byGubaoCount;                    // 已激活古宝数量
    BYTE       byExtendData[49];                // 预留扩展
    CGubaoData tGubaoTable[MAX_GUBAO_NUM];      // 只写入已激活的古宝
    CSuitData  tSuitData[MAX_GUBAO_SUIT_NUM];   // 套装激活等级（v1.1 新增）

    SGubaoMsgDB()
    {
        memset(this, 0, sizeof(*this));
    }
};
```
更新注释中的计算公式。

### 1.2 GubaoDef.h：新增 C→S 消息

在 `EGubaoActionID` 枚举中新增：
```cpp
MSG_GUBAO_SUIT_ACTIVATE_C   = 15,
```

新增消息结构体：
```cpp
struct SMsgGubaoSuitActivate_CZ
{
    WORD wSuitID;
    SMsgGubaoSuitActivate_CZ() { memset(this, 0, sizeof(*this)); }
};
```

### 1.3 DGlobalMacro.h：更新 MAX_GUBAO_DATALEN

```cpp
// 古宝系统数据长度（1 + 49 + 60*6 + 30*3 = 500）
#define MAX_GUBAO_DATALEN                500
```

协议导出文件同步更新：
- `Bin/LWClient/protocol/AllProtocol.txt` (第 3033 行)
- `Bin/LWClient/LuaScript/Lua/Protocol/AllProtocol.lua` (第 3032 行)

**自动生效**（宏引用，无需修改）：
- `Common/IGameDatabaseDef.h` — 4 处 `byGubaoData[MAX_GUBAO_DATALEN]`
- `Common/DEntityBuild.h` — 1 处 `byGubaoData[MAX_GUBAO_DATALEN]`

---

## 二、C++ 服务端数据持久化

### 2.1 ParseGubaoPartInfo：读兼容新旧格式

`GubaoPart.cpp` 第 89-124 行。当前只读 `tGubaoTable`，新逻辑：

旧格式（410 字节，不含 `tSuitData`）：
- 只读古宝数据，`m_mapSuitActiveLv` 保持为空（所有套装未激活）

新格式（500 字节）：
- 同时读 `tGubaoTable` 和 `tSuitData`
- `SetGubaoPro` 跳过 `RecalcAllSuits`，直接应用持久化的等级

```cpp
int nOldSize = offsetof(SGubaoMsgDB, tSuitData);
if (nLen < nOldSize)
{
    ErrorLn(0, ...);
    return false;
}

// 读取古宝数据（不变）
const SGubaoMsgDB* pDB = reinterpret_cast<const SGubaoMsgDB*>(pszData);
...

// 读取套装数据（新格式才有）
m_mapSuitActiveLv.clear();
if (nLen >= (int)sizeof(SGubaoMsgDB))
{
    for (int i = 0; i < MAX_GUBAO_SUIT_NUM; ++i)
    {
        if (pDB->tSuitData[i].wSuitID > 0)
            m_mapSuitActiveLv[pDB->tSuitData[i].wSuitID] = pDB->tSuitData[i].bySuitLevel;
    }
}
```

### 2.2 ExportDBContext：写入套装数据

第 171-205 行。写 `tGubaoTable` 后追加写 `tSuitData`：

```cpp
// 写入套装激活等级
memset(pDB->tSuitData, 0, sizeof(pDB->tSuitData));
int nSuitIdx = 0;
for (auto& kv : m_mapSuitActiveLv)
{
    if (nSuitIdx >= MAX_GUBAO_SUIT_NUM) break;
    if (kv.second > 0)
    {
        pDB->tSuitData[nSuitIdx].wSuitID = kv.first;
        pDB->tSuitData[nSuitIdx].bySuitLevel = kv.second;
        ++nSuitIdx;
    }
}
```

### 2.3 SetGubaoPro：取消自动计算，改为直接从 m_mapSuitActiveLv 应用

第 720 行。删除 `RecalcAllSuits()` 调用。套装等级只来自 DB 持久化数据，不自动计算：

```cpp
// 应用套装属性（直接从 DB 恢复的 m_mapSuitActiveLv，不自动计算）
for (auto& kv : m_mapSuitActiveLv)
{
    if (kv.second > 0) ApplySuitProps(kv.first, kv.second, true);
}
// 注意：RecalcAllSuits 已删除，套装等级完全由手动激活决定
```

### 2.4 新增 OnMsgSuitActivate 处理

**GubaoPart.h**（第 80 行后）：
```cpp
int OnMsgSuitActivate(PCBUF pszMsg, int nLen);
```

**GubaoPart.cpp OnMessage**（第 310 行后）：
```cpp
case MSG_GUBAO_SUIT_ACTIVATE_C: return OnMsgSuitActivate(pszMsg, nLen);
```

**实现**：
```cpp
int CGubaoPart::OnMsgSuitActivate(PCBUF pszMsg, int nLen)
{
    if (!CFacadeAPI::IsOpen(VersionFundID_Gubao)) return 0;
    if (pszMsg == nullptr || nLen < (int)sizeof(SMsgGubaoSuitActivate_CZ)) return 0;
    auto* pMsg = reinterpret_cast<const SMsgGubaoSuitActivate_CZ*>(pszMsg);
    WORD wSuitID = pMsg->wSuitID;

    BYTE byCurLevel = m_mapSuitActiveLv[wSuitID];  // 0 = 未激活
    BYTE byMaxLevel = CGubaoScheme::getInstance().GetSuitMaxLevel(wSuitID);
    if (byCurLevel >= byMaxLevel) return 0;

    BYTE byNextLevel = byCurLevel + 1;
    const SGubaoSuitCfg* pCfg = CGubaoScheme::getInstance().GetGubaoSuitCfg(wSuitID, byNextLevel);
    if (pCfg == nullptr) return 0;

    // 检查所有成员星级是否满足要求
    for (BYTE i = 0; i < pCfg->byMemberCount; ++i)
    {
        WORD wMember = pCfg->wMemberIDs[i];
        auto it = m_mapGubao.find(wMember);
        if (it == m_mapGubao.end() || it->second.byStarLevel < pCfg->byRequiredStarLevel)
            return 0;
    }

    ApplySuitProps(wSuitID, byNextLevel, true);
    m_mapSuitActiveLv[wSuitID] = byNextLevel;
    SendSuitActivateMsg(wSuitID, byNextLevel);
    MarkPowerDirty();
    return 0;
}
```

### 2.5 CheckSuitsByGubao / RecalcAllSuits：删除自动调用

`GubaoPart.cpp` 中 `CheckSuitsByGubao` 目前被 `ActivateGubao`/`GubaoStarUp`/`GubaoEnchant` 调用，`RecalcAllSuits` 被 `SetGubaoPro`/`OnChangeZone` 调用。

删除 `RecalcAllSuits()` 函数体（或保留空壳不做事）。删除 `CheckSuitsByGubao()` 中修改 `m_mapSuitActiveLv` 的逻辑——套装等级不再随成员星级变化而自动更新。

在 `ActivateGubao`/`GubaoStarUp`/`GubaoEnchant` 中保留 `CheckSuitsByGubao` 的调用骨架（用于更新战力/效果等），但移除其中对 `m_mapSuitActiveLv` 的写入。**注意**：`CheckSuitsByGubao` 中还有 `ApplySuitProps` 和 `SendSuitActivateMsg`，这些只应在手动激活时触发，所以自动流程中需要剥离。

**建议**：将套装属性应用和消息发送从 `CheckSuitsByGubao` 中分离出来，`CheckSuitsByGubao` 降级为只做战力更新等非套装逻辑。套装相关改动全部由 `OnMsgSuitActivate` 处理。

---

## 三、客户端协议 + GubaoClient 新增

### 3.1 AllProtocol.lua（第 14783 行后）
```lua
MSG_GUBAO_SUIT_ACTIVATE_C = 15
```

### 3.2 ProtocolModuleActionMap.lua（第 1914 行后）
```lua
[MSG_GUBAO_SUIT_ACTIVATE_C]  = "SMsgGubaoSuitActivate_CZ",
```

### 3.3 GubaoClient.lua（第 678 行后）
```lua
function GubaoClient:RequestSuitActivate(wSuitID)
    if not wSuitID or wSuitID <= 0 then return end
    IGame.Network:Send({wSuitID = wSuitID}, MSG_MODULEID_GUBAO, MSG_GUBAO_SUIT_ACTIVATE_C, MSG_ENDPOINT_ZONE)
end
```

现有 `OnSuitActivate`（第 171-178 行）和 `GubaoPart:OnMsgSuitActivate` 已能正确处理 S→C 返回，不需要修改。

---

## 四、GubaoMainWindow：界面布局优化

**文件**：[GubaoMainWindow.lua](Bin/LWClient/LuaScript/Lua/GuiSystem/WindowList/Gubao/GubaoMainWindow.lua)
**文件**：[GubaoMain_Window.prefab](Bin/LWClient/ClientProject/Assets/AssetFolder/GUIAsset/Prefabs/Gubao/GubaoMain_Window.prefab)

### 4.1 隐藏底部属性/套装效果模块
搜索 prefab 中所有"属性显示"和"套装效果"的静态节点，将对应 `m_IsActive: 1` → `0`。如无法在 YAML 中直接定位，在 Lua `OnAttach` 末尾通过 `transform:Find` 隐藏。

### 4.2 位置调整
- SuitBtn 下移：在 prefab 中调整 `m_AnchoredPosition.y`
- 战力模块下移：找到 Power 节点调整位置

**Lua 改动**：极少，仅 prefab 无法完成的隐藏逻辑。

---

## 五、GubaoSuitItemWidget（套装预览列表项）完整重构

**文件**：[GubaoSuitItem_Cell.prefab](Bin/LWClient/ClientProject/Assets/AssetFolder/GUIAsset/Prefabs/Gubao/GubaoSuitItem_Cell.prefab)
**文件**：[GubaoSuitItemWidget.lua](Bin/LWClient/LuaScript/Lua/GuiSystem/WindowList/Gubao/GubaoSuitItemWidget.lua)

### 5.1 Prefab 修改

1. **隐藏静态标题**：将 "属性:"、"效果:" 静态 Text 的 `m_IsActive: 1` → `0`
2. **新增激活/升级按钮**：在 `m_DetailPanel` 中新增 `m_ActivateBtn`（Button）+ `m_ActivateBtnTxt`（Text），注册到 WindowController
3. **布局**：`m_DetailPanel` 下保持 VLG+CSF，所有子项间距由 spacing 控制，隐藏时自动压缩。属性区改为独立行容器 `m_AttrRoot`（挂 LayoutElement，动态撑高），效果区 `m_EffectTxt` 无标题

### 5.2 Lua：重写 _RenderDetail（第 75-136 行）

完整逻辑：

```lua
function GubaoSuitItemWidget:_RenderDetail(levels, curLevel, maxLevel)
    -- 1. 状态文本（无"当前:"前缀）
    if curLevel <= 0 then
        self.Controls.m_StatusTxt.text = StrsCat("<color=%1>%2</color>",
            gGubaoClientCfg.szNumColorLack, _GT("未激活"))
    elseif curLevel >= maxLevel then
        self.Controls.m_StatusTxt.text = StrsCat("<color=%1>%2</color>",
            gGubaoClientCfg.szNumColorEnough, _GT("已满级"))
    else
        self.Controls.m_StatusTxt.text = StrsCat("<color=%1>%2</color>",
            gGubaoClientCfg.szNumColorEnough,
            SPrintf(_GT("全%1星套装效果"), curLevel, "%d"))
    end

    -- 2. 下级需求提示 + 激活/升级按钮
    if curLevel >= maxLevel then
        -- 满级：显示"已满级"印泥，隐藏按钮+下级需求
        self.Controls.m_NextLevelHintTxt.text = _GT("已满级")
        self.Controls.m_NextLevelHintTxt.gameObject:SetActive(true)
        self.Controls.m_ActivateBtn.gameObject:SetActive(false)
    else
        self.Controls.m_ActivateBtn.gameObject:SetActive(true)
        if curLevel <= 0 then
            self.Controls.m_ActivateBtnTxt.text = _GT("激活")
            local minCfg = _FindMinLevelCfg(levels)
            self.Controls.m_NextLevelHintTxt.text = StrsCat("<color=#E33838>%1</color>",
                SPrintf(_GT("下一级：全%1星"), minCfg and minCfg.nRequiredStarLevel or 1, "%d"))
        else
            self.Controls.m_ActivateBtnTxt.text = _GT("升级")
            local nextCfg = _FindNextLevelCfg(levels, curLevel)
            self.Controls.m_NextLevelHintTxt.text = StrsCat("<color=#E33838>%1</color>",
                nextCfg and SPrintf(_GT("下一级：全%1星"), nextCfg.nRequiredStarLevel or 1, "%d") or "")
        end
        self.Controls.m_NextLevelHintTxt.gameObject:SetActive(true)
    end

    -- 3. 属性区（无标题，逐行渲染，对象池）
    local curCfg = curLevel > 0 and levels[curLevel] or nil
    self:_RenderSuitAttrs(curCfg)

    -- 4. 效果描述（无标题，动态隐藏）
    local effectText = curCfg and curCfg.szDesc or ""
    self.Controls.m_EffectTxt.text = effectText
    self.Controls.m_EffectTxt.gameObject:SetActive(effectText ~= "")
end
```

**新增 _RenderSuitAttrs 函数**（属性行对象池，参考 GubaoSuitDetailWindow._RenderLevelAttr 模式）：
```lua
function GubaoSuitItemWidget:_RenderSuitAttrs(cfg)
    local attrRoot = self.Controls.m_AttrRoot  -- 新增 Controls 注册
    -- 清理旧子项，保留模板
    -- 遍历 szProp1/2/3，每条独立一行 Text
    -- 格式：<color=#A7B3C4>属性名</color> <color=#FFD700>值</color>
    -- 全未配置时隐藏 attrRoot
end
```

**激活按钮事件绑定**（Attach 中）：
```lua
self:AddListener(self.Controls.m_ActivateBtn, "onClick", self.OnClickActivate, self)
```

**新增 OnClickActivate 回调**：
```lua
function GubaoSuitItemWidget:OnClickActivate()
    if self.m_data and self.m_data.wSuitID then
        IGame.GubaoClient:RequestSuitActivate(self.m_data.wSuitID)
    end
end
```

**OnDestroy 新增清理**：`m_tAttrWidgets` 对象池

**GubaoSuitPreviewWindow**：在 OnDataUpdate 中监听 `EVENT_GUBAO_SUIT_UPDATE` 刷新列表（已有），套装激活后 S→C 返回 → 触发事件 → 列表刷新 → 按钮状态自然更新。

### 5.3 已满级印泥效果

满级时：隐藏激活按钮，`m_NextLevelHintTxt` 显示绿色"已滿级"文字。如需额外印泥图片（`m_MaxLevelMark`），参考 GubaoSuitDetailWindow 中 `m_MaxLevelMark` 的方式，在 prefab 中新增 GameObject 并控制其 active 状态。

---

## 六、GubaoDetailWindow：仅隐藏套装区信息

**文件**：[GubaoDetailWindow.lua](Bin/LWClient/LuaScript/Lua/GuiSystem/WindowList/Gubao/GubaoDetailWindow.lua)

### 改动

GubaoDetailWindow **不新增任何控件**。只做减法：

1. **Prefab**：中间面板 SuitSection 中，将"当前:"、"属性:"、"效果:" 静态文本 + `SuitStatusTxt`/`SuitAttrTxt`/`SuitEffectTxt` 的 `m_IsActive` 设为 `0`
2. **Lua** `RefreshSuitSection`（第 413 行）：移除设置 `SuitStatusTxt`/`SuitAttrTxt`/`SuitEffectTxt` 的代码，只保留成员图标行和放大镜按钮的渲染
3. **保留**：`m_SuitMemberGridRoot` + `m_SuitMemberCellTemplate` + `m_SuitDetailBtn` + `m_SuitLabelImg`

无需新增按钮、无需新增 Controls、无需右侧面板改动。

---

## 七、实施顺序

| 步骤 | 内容 | 备注 |
|------|------|------|
| 1 | GubaoDef.h：CSuitData + MAX_GUBAO_SUIT_NUM + 更新 SGubaoMsgDB + 新增 C→S 消息 | C++ |
| 2 | DGlobalMacro.h / AllProtocol.txt / AllProtocol.lua：更新 MAX_GUBAO_DATALEN 410→500 | C++ + 协议 |
| 3 | GubaoPart.cpp：ParseGubaoPartInfo 读 tSuitData + ExportDBContext 写 + SetGubaoPro 条件跳过 + OnMsgSuitActivate | C++ |
| 4 | GubaoPart.h：OnMsgSuitActivate 声明 | C++ |
| 5 | AllProtocol.lua + ProtocolModuleActionMap.lua 新增消息 | 客户端协议 |
| 6 | GubaoClient.lua 新增 RequestSuitActivate | 客户端 |
| 7 | GubaoMain_Window.prefab + Lua | 主界面布局 |
| 8 | GubaoSuitItem_Cell.prefab + GubaoSuitItemWidget.lua | 套装预览列表项重构 |
| 9 | GubaoDetail_Window.prefab：隐藏 SuitSection 文本节点 | 纯隐藏，不新增 |
| 10 | GubaoDetailWindow.lua：精简 RefreshSuitSection | 只保留成员图标+放大镜 |
| 11 | 编译验证 + Editor 模式测试 | 验证 |

---

## 八、验证方案

1. **编译验证**：build-with-vs2022 编译 GubaoServer 及相关项目，确认 `sizeof(SGubaoMsgDB) == 500`
2. **旧数据兼容**：用旧 410 字节存档登录 → `ParseGubaoPartInfo` 正确读取古宝数据 → `m_mapSuitActiveLv` 为空 → 所有套装显示"未激活"，需手动点击激活
3. **Editor 测试**：
   - 打开 GubaoSuitPreviewWindow → GubaoSuitItemWidget 显示状态文字、下级提示、激活/升级按钮、属性单行、效果描述
   - 点击激活/升级按钮 → 发出 `MSG_GUBAO_SUIT_ACTIVATE_C`
   - 模拟 S→C 返回 → EVENT_GUBAO_SUIT_UPDATE → 列表刷新
   - 满级时按钮隐藏、显示"已满级"
   - 打开 GubaoDetailWindow → 中间套装区只显示成员图标+放大镜，无文本信息
4. **新数据写入**：套装手动激活 → 保存下线 → `ExportDBContext` 写出 500 字节含套装数据 → 重新登录正确恢复
4. **Editor 测试**：通过 GubaoSuitPreviewWindow 看套装属性单行无标题；GubaoDetailWindow 右侧面板展示套装文字+按钮