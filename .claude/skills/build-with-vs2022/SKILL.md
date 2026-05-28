---
name: build-with-vs2022
description: 使用 Visual Studio 2022 编译 C++ 项目
version: 1.0.0
author: Claude Code
tags:
  - cpp
  - build
  - vs2022
  - compile
---

# 使用 Visual Studio 2022 编译项目

**触发规则：当修改了任何 C++ 代码（.h/.cpp/.vcxproj）后，必须自动执行此技能编译对应模块。如果编译报错，必须立即修复错误并重新编译，直到编译通过为止。**

在对 C++ 代码进行修改后，使用 Visual Studio 2022 编译项目。

## VS2022 路径

```
安装目录：H:\Program Files (x86)\vs2022
devenv.com：H:\Program Files (x86)\vs2022\Common7\IDE\devenv.com
MSBuild：H:\Program Files (x86)\vs2022\MSBuild\Current\Bin\MSBuild.exe
```

## 输入参数

- `target`: 编译目标，可选值：
  - `server` - 编译 Server/ 模块（默认）
  - `cluster` - 编译 Cluster/ 模块
  - `social` - 编译 Social/ 模块
  - `manager` - 编译 Manager/ 模块
  - `base` - 编译 Base/ 基础库
  - `all` - 编译所有模块
  - `<具体项目名>` - 编译单个项目（如 BuffServer、SkillServer）
- `config`: 编译配置，`Release`（默认）或 `Debug`

## 解决方案对应关系

| target | 解决方案路径 |
|--------|-------------|
| server | `Server\Server.sln` |
| cluster | `Cluster\Cluster.sln` |
| social | `Social\Social.sln` |
| manager | `Manager\Manager.sln` |
| base | `Base\Base.sln` |

## 编译前：关闭服务器

**编译前直接关闭所有服务器进程，不做检测（检测命令在 bash 环境中容易超时或阻塞）。编译成功后重新启动。**

**重要：在 bash 环境（Claude Code 的 Bash 工具）中，`/f /im` 等参数会被 bash 解释为路径，导致 `taskkill`、`start` 等 Windows 命令失败。因此所有 Windows 特有命令必须通过 `powershell -NoProfile -Command "..."` 包装执行，不能直接在 bash 中调用。同样，不要通过 `Start-Process cmd.exe` 间接调用 bat 文件，因为多层嵌套（bash → PowerShell → cmd.exe → bat）会导致参数传递和工作目录不稳定。**

### 步骤 1：关闭服务器

直接在 PowerShell 中执行 `taskkill` 关闭所有服务器进程（未运行的进程会报"找不到"错误，可忽略）：

```bash
powershell -NoProfile -Command "taskkill /f /im CenterServer.exe; taskkill /f /im GatewayServer.exe; taskkill /f /im LoginServer.exe; taskkill /f /im BridgeServer.exe; taskkill /f /im DBHttpServer.exe; taskkill /f /im ZoneServer.exe; taskkill /f /im VanDataServer.exe; taskkill /f /im SocialServer.exe; taskkill /f /im VerifyService.exe; taskkill /f /im ManagerServer.exe; taskkill /f /im MainManagerServer.exe; taskkill /f /im RootManagerServer.exe; Write-Output 'TASKKILL_DONE'"
```

### 步骤 2：等待进程退出

关闭后等待 5 秒确保进程退出和文件锁释放：

```bash
powershell -NoProfile -Command "Start-Sleep -Seconds 5; Write-Output 'WAIT_DONE'"
```

- **如果编译时报文件被占用错误（如 `LNK1104: cannot open file xxx.dll`），说明进程未完全退出，需要再等待或手动检查**

## 执行步骤

### 编译整个解决方案

```cmd
"H:\Program Files (x86)\vs2022\Common7\IDE\devenv.com" "d:\LW20170101\Server\Server.sln" /Build Release /out "d:\LW20170101\Bat\buildlog\Server_vs2022.log"
```

### 编译单个项目（推荐，已验证可用）

使用 PowerShell 调用 devenv.com 指定项目（**经验证的可靠方式**）：
```powershell
powershell -Command "& 'H:\Program Files (x86)\vs2022\Common7\IDE\devenv.com' 'd:\LW20170101\Server\Server.sln' /Build Release /Project <项目名>Server /out 'd:\LW20170101\Bat\buildlog\<项目名>_vs2022.log'; Write-Output \"EXIT: $LASTEXITCODE\""
```

注意：直接在 bash 中调用 cmd.exe 或 MSBuild 存在参数解析问题，**必须使用 PowerShell** 调用。

### 检查编译结果

- 输出中包含 `成功` 和 `失败` 计数
- 如有错误，读取日志文件查找 `error` 行
- 编译耗时约 4-5 分钟（devenv 需加载整个解决方案），使用 `run_in_background` 参数后台执行

## 自动触发行为

1. **修改 C++ 代码后自动编译**：每当修改了 `.h`、`.cpp` 或 `.vcxproj` 文件，立即编译被修改的模块
2. **智能定位模块**：根据修改文件的路径判断所属模块（如修改 `Server/BuffServer/Src/xxx.cpp` → 编译 BuffServer）
3. **编译前直接关闭服务器**：编译前直接 taskkill 关闭所有服务器进程，不做检测
4. **编译失败自动修复**：如果编译报错，分析错误信息，修复代码，重新编译，循环直到通过
5. **编译成功后自动重启**：编译成功后自动重启服务器并验证启动状态
6. **优先编译单个项目**：只编译被修改的模块，不编译整个解决方案

## 预生成事件（PreBuildEvent）

**关键规则：devenv.com 编译单个项目时不会自动执行 PreBuildEvent，必须在编译前手动运行。**

以下 3 个项目配置了 tolua++ 预生成事件，用于从 `.pkg` 文件自动生成 Lua-C++ 绑定代码。**修改了这些项目引用的头文件（如 `GameEntityAPI.h`、`PlayDataDef.h` 等被 `Server.pkg` 的 `$cfile` 引入的头文件）后，必须先运行预生成事件重新生成绑定代码，再编译。**

### 1. Server\LuaServer（带智能比较）

```
工作目录：d:\LW20170101\Server\LuaServer\package\
入口文件：Server.pkg
生成文件：lua_ServerAPI.cpp → 复制到 ..\Src\lua_ServerAPI.cpp
工具：tolua++_rd.exe + compare.exe
```

运行方式：
```powershell
powershell -Command "Set-Location 'd:\LW20170101\Server\LuaServer\package'; & .\tolua++_rd.exe -o lua_ServerAPI.cpp Server.pkg 2>&1; if (Test-Path lua_ServerAPI.cpp) { Copy-Item lua_ServerAPI.cpp '..\Src\lua_ServerAPI.cpp' -Force; Remove-Item lua_ServerAPI.cpp; Write-Output 'GENERATED OK' } else { Write-Output 'GENERATE FAILED' }"
```

### 2. Cluster\LoginServer

```
工作目录：d:\LW20170101\Cluster\LoginServer\package\
入口文件：Server.pkg
生成文件：lua_LoginAPI.cpp → 复制到 ..\Src\lua_LoginAPI.cpp
工具：tolua++_rd.exe
```

运行方式：
```powershell
powershell -Command "Set-Location 'd:\LW20170101\Cluster\LoginServer\package'; & .\tolua++_rd.exe -o lua_LoginAPI.cpp Server.pkg 2>&1; if (Test-Path lua_LoginAPI.cpp) { Copy-Item lua_LoginAPI.cpp '..\Src\lua_LoginAPI.cpp' -Force; Remove-Item lua_LoginAPI.cpp; Write-Output 'GENERATED OK' } else { Write-Output 'GENERATE FAILED' }"
```

### 3. Social\LuaService

```
工作目录：d:\LW20170101\Social\LuaService\package\
入口文件：Server.pkg
生成文件：lua_SocialAPI.cpp → 复制到 ..\Src\lua_SocialAPI.cpp
工具：tolua++_rd.exe
```

运行方式：
```powershell
powershell -Command "Set-Location 'd:\LW20170101\Social\LuaService\package'; & .\tolua++_rd.exe -o lua_SocialAPI.cpp Server.pkg 2>&1; if (Test-Path lua_SocialAPI.cpp) { Copy-Item lua_SocialAPI.cpp '..\Src\lua_SocialAPI.cpp' -Force; Remove-Item lua_SocialAPI.cpp; Write-Output 'GENERATED OK' } else { Write-Output 'GENERATE FAILED' }"
```

### 何时需要运行预生成事件

- 修改了 `GameEntityAPI.h`、`GameEngineAPI.h`、`ServerGlobalAPI.h` 中的 Lua 导出函数声明
- 修改了 `Common/` 或 `CommonMsg/` 下被 `Server.pkg` 的 `$cfile` 引用的头文件（如 `PlayDataDef.h`、各种 `*Def.h`）中的枚举、常量、结构体定义
- 新增或删除了 tolua_export 标记的类型

**绝对禁止手动修改 `lua_ServerAPI.cpp` / `lua_LoginAPI.cpp` / `lua_SocialAPI.cpp`**，这些文件由 tolua++ 自动生成，手动修改会在下次预生成时被覆盖。

## 后期生成事件（PostBuildEvent）

以下项目配置了 PostBuildEvent 用于将编译产物复制到其他集群目录（跨集群共享 DLL）。devenv.com 编译会自动执行这些事件，一般无需手动处理，但如果用 MSBuild 编译单个 vcxproj 时需要注意产物是否正确分发。

| 项目 | 复制目标目录 |
|------|-------------|
| BridgeConnector | `Bin\Server\` + `Bin\Social\` |
| CenterServerConnector | `Bin\Server\` + `Bin\Social\` |
| DBEngine | `Bin\Manager\` + `Bin\Server\` + `Bin\Social\` |
| GatewayConnector | `Bin\Server\` + `Bin\Social\` |
| VoiceConnector | `Bin\Server\` + `Bin\Social\` |
| WebServerConnector | `Bin\Server\` + `Bin\Social\` |
| WorldServerConnector | `Bin\Server\` + `Bin\Social\` |
| ManagerConnector | `Bin\Server\` + `Bin\Social\` + `Bin\Cluster\` |
| ShareServer | `Bin\Social\` + `Bin\Cluster\`（含 PDB） |
| VanDataServer / VanConnector | `Bin\Social\` |
| DetourNavMesh | `Bin\WisClient\`（含 PDB） |

## 编译后：重启服务器

**编译成功（0 个失败）后，自动重启服务器。编译失败则不重启，避免运行错误的代码。**

### 重启步骤

**禁止通过 `Start-Process cmd.exe` 调用 `StartAll.bat`**（bat 中使用相对路径和 `start /min`，通过多层嵌套调用时工作目录和窗口创建行为不可靠）。直接在 PowerShell 中按顺序启动各服务器进程（已验证可靠）：

```bash
powershell -NoProfile -Command "Set-Location 'd:\LW20170101\Bin'; Start-Process -FilePath './Manager/ManagerServer.exe' -WorkingDirectory 'd:\LW20170101\Bin\Manager' -WindowStyle Minimized; Start-Sleep -Seconds 3; Start-Process -FilePath './Manager/RootManagerServer.exe' -WorkingDirectory 'd:\LW20170101\Bin\Manager' -WindowStyle Minimized; Start-Sleep -Seconds 5; Start-Process -FilePath './Manager/MainManagerServer.exe' -WorkingDirectory 'd:\LW20170101\Bin\Manager' -WindowStyle Minimized; Start-Sleep -Seconds 3; Start-Process -FilePath './Cluster/BridgeServer.exe' -WorkingDirectory 'd:\LW20170101\Bin\Cluster' -WindowStyle Minimized; Start-Process -FilePath './Cluster/GatewayServer.exe' -ArgumentList 'start -id 1' -WorkingDirectory 'd:\LW20170101\Bin\Cluster' -WindowStyle Minimized; Start-Process -FilePath './Cluster/LoginServer.exe' -ArgumentList 'start' -WorkingDirectory 'd:\LW20170101\Bin\Cluster' -WindowStyle Minimized; Start-Process -FilePath './Cluster/CenterServer.exe' -ArgumentList 'start' -WorkingDirectory 'd:\LW20170101\Bin\Cluster' -WindowStyle Minimized; Start-Process -FilePath './Cluster/DBHttpServer.exe' -ArgumentList 'start' -WorkingDirectory 'd:\LW20170101\Bin\Cluster' -WindowStyle Minimized; Start-Process -FilePath './Social/VanDataServer.exe' -ArgumentList 'vanserver39' -WorkingDirectory 'd:\LW20170101\Bin\Social'; Start-Sleep -Seconds 1; Start-Process -FilePath './Social/SocialServer.exe' -ArgumentList 'start :dev' -WorkingDirectory 'd:\LW20170101\Bin\Social' -WindowStyle Minimized; Start-Sleep -Seconds 1; Start-Process -FilePath './Server/VanDataServer.exe' -ArgumentList 'vanserver1 autounlock' -WorkingDirectory 'd:\LW20170101\Bin\Server'; Start-Sleep -Seconds 5; Start-Process -FilePath './Server/ZoneServer.exe' -ArgumentList 'zoneserver1 start1 dev longload' -WorkingDirectory 'd:\LW20170101\Bin\Server'; Write-Output 'SERVER_RESTART_INITIATED'"
```

**启动顺序说明**（与 `StartAll.bat` 一致）：
1. Manager 集群（ManagerServer → RootManagerServer → MainManagerServer），每个之间等待数秒
2. 核心基础设施（BridgeServer）
3. 客户端集群（GatewayServer、LoginServer、CenterServer、DBHttpServer）
4. 社交区（VanDataServer 社交 → SocialServer）
5. 游戏区（VanDataServer 游戏 → ZoneServer）

### 重启决策逻辑

| 编译结果 | 操作 |
|---------|------|
| 成功 | **重新启动服务器** |
| 失败 | **不重启，提示用户编译失败需修复** |

## 完整执行流程总结

```
1. 关闭服务器 → PowerShell taskkill 逐个关闭 → 等待5秒
2. 预生成事件（如需要）
3. 执行编译（PowerShell 调用 devenv.com）
4. 检查编译结果
   ├─ 成功 → PowerShell Start-Process 逐个启动
   └─ 失败 → 分析错误 → 修复 → 回到步骤 3（服务器已关闭无需重复关闭）
```

### bash 环境下 Windows 命令的核心原则

1. **所有 Windows 命令必须通过 `powershell -NoProfile -Command "..."` 执行**，不能直接在 bash 中调用（`/f /im` 等参数会被 bash 当路径解析）
2. **禁止通过 `Start-Process cmd.exe` 间接调用 bat 文件**（多层嵌套导致参数传递和工作目录不可靠）
3. **字符串引号**：PowerShell -Command 的外层用双引号，内部字符串用单引号，避免 bash 对 `$` 的解释
4. **PowerShell Start-Process** 启动独立进程时，必须显式指定 `-WorkingDirectory` 确保工作目录正确

## 注意事项

1. **项目原使用 VS2015 (v140) 工具集**，VS2022 需安装 v140 兼容工具集，或接受自动升级
2. **字符集**：所有项目必须使用 Unicode
3. **整个 Server.sln 含 150+ 项目**，修改单个模块时优先使用 MSBuild 编译对应 vcxproj
4. **日志文件**：输出到 `Bat\buildlog\` 目录
5. **编译 LuaServer/LoginServer/LuaService 前必须先运行预生成事件**，否则新增/删除的 Lua 导出函数、枚举、常量不会生效，导致编译报错或运行时找不到函数
6. **绝不手动编辑 tolua++ 生成的文件**（`lua_ServerAPI.cpp` 等），所有绑定变更通过修改对应 `.h` 头文件 + 运行 tolua++ 实现
7. **服务器进程占用文件**：如果服务器在运行，编译产物（DLL/EXE）可能被进程锁定导致写入失败（`LNK1104` 错误），这就是编译前必须关闭服务器的原因
8. **启动/关闭服务器**：不要调用 `StartAll.bat` / `CloseAll.bat`（通过 bash → PowerShell → cmd.exe 多层嵌套不可靠），直接在 PowerShell 中执行 `taskkill`（关闭）和 `Start-Process`（启动）。如果 `StartAll.bat` 的启动顺序或参数有变更，需同步更新本文件的重启步骤
