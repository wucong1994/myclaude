# 古宝系统 MAX_GUBAO_NUM 扩展：45 → 60

## Context

策划需要将古宝数量从 45 扩展到 60，同时古宝背包格子从 50 扩展到 70。当前 `MAX_GUBAO_NUM` 为 45，定义了 DB 存储数组 `tGubaoTable[45]` 的大小及相关常量；`MAX_GUBAO_PACKET_SIZE` 为 50 定义了古宝背包容量。扩展后需同步更新所有相关常量和协议文件。同时需要在配置加载时增加防错检查，当策划配置数超预留值时输出错误日志。

## 修改清单

### 1. CommonMsg\GubaoDef.h
- `MAX_GUBAO_NUM` 45 → 60
- 更新注释（"配合 PACK_TYPE_GUBAO 背包 50 槽" → "70 槽"）

### 2. CommonMsg\DGlobalMacro.h
- `MAX_GUBAO_DATALEN` 320 → 410
  - 旧：1(byGubaoCount) + 49(byExtendData) + 45\*6 = 320
  - 新：1(byGubaoCount) + 49(byExtendData) + 60\*6 = 410
- 更新注释中的计算说明

### 3. CommonMsg\DGlobalMisc.h
- `MAX_GUBAO_PACKET_SIZE` 50 → 70

### 4. Server\GubaoServer\Src\GubaoScheme.cpp — 防错检查
- `ReadBaseScheme()` 加载完 CSV 后，添加检查：
  - 如果 `m_mapBaseCfg.size() > MAX_GUBAO_NUM`，输出 ErrorLn 错误日志
  - 提示策划配置数已超过预留上限，需要通知程序扩展
- 格式参考项目中已有的 ErrorLn 输出风格

### 5. Bin\LWClient\protocol\AllProtocol.txt — 协议工具源输入
- `MAX_GUBAO_NUM` 45 → 60
- `MAX_GUBAO_DATALEN` 320 → 410
- `MAX_GUBAO_PACKET_SIZE` 50 → 70

### 6. Bin\LWClient\LuaScript\Lua\Protocol\AllProtocol.lua — 协议导出产物
- `MAX_GUBAO_NUM` 45 → 60
- `MAX_GUBAO_DATALEN` 320 → 410
- `MAX_GUBAO_PACKET_SIZE` 50 → 70

### 自动生效（无需修改的文件）
| 文件 | 原因 |
|------|------|
| `Server\GubaoServer\Src\GubaoPart.cpp` | 3处 MAX_GUBAO_NUM 引用（Parse/Export/OneKeyActivate）自动生效 |
| `Common\IGameDatabaseDef.h` | 4处 `byGubaoData[MAX_GUBAO_DATALEN]` 是宏引用，自动生效 |
| `Common\DEntityBuild.h` | 1处 `byGubaoData[MAX_GUBAO_DATALEN]` 是宏引用，自动生效 |
| `Server\EntityServer\Src\PersonPacketSkepPart.cpp` | `PACK_SIZE[]` 数组中 `MAX_GUBAO_PACKET_SIZE` 是宏引用，自动生效 |
| `Server\LuaServer\Src\lua_ServerAPI.cpp` | tolua++ 绑定常量 `MAX_GUBAO_PACKET_SIZE` 是宏引用，重编自动更新 |
| `Bin\LWClient\LuaScript\Lua\Client\EntityClient\EntityPart\PacketPart.lua` | 客户端 `return MAX_GUBAO_PACKET_SIZE` 是 Lua 常量引用，自动生效 |

## 验证方法

1. **编译验证**：使用 `build-with-vs2022` 技能编译 GubaoServer、EntityServer 及相关项目，确认无编译错误
2. **sizeof 校验**：编译后确认 `sizeof(SGubaoMsgDB) == MAX_GUBAO_DATALEN(410)`
3. **防错验证**：在 GubaoBase.csv 中添加 > 60 条古宝配置，加载时应有 ErrorLn 错误输出
4. **协议文件**：确认 AllProtocol.txt 和 AllProtocol.lua 中三个常量值已更新