---
name: C++ 源文件与项目文件必须使用 UTF-8 BOM 编码
description: 新建 .h/.cpp/.vcxproj/.sln 等 C++ 文件编码必须为 UTF-8 with BOM
type: feedback
---

生成或新建任何 C++ 源文件（.h / .cpp / .hpp / .cc）以及 C++ 项目相关文件（.vcxproj / .vcxproj.filters / .vcxproj.user / .sln / .props）时，文件编码必须为 **UTF-8 with BOM**（文件头包含 0xEF 0xBB 0xBF）。

**Why:** 本项目使用 Visual Studio 2015 (v14) 工具链，项目配置为 `<CharacterSet>Unicode</CharacterSet>`，源码与项目文件均含中文（注释/字符串/项目名/筛选器名）。若不带 BOM，MSVC 会按系统 ANSI（GBK）解析源码导致乱码和 C4819；MSBuild/VS 解析 vcxproj/sln 时也会因缺 BOM 出现中文路径或筛选器名乱码。

**How to apply:**
- 使用 Write 工具创建上述任一类型新文件时，content 开头必须以 BOM 字符 `﻿` 起始。
- 修改已有文件前先检查其编码，若已是 UTF-8 BOM 则保持不变；若是其他编码，不要擅自转换（避免破坏已存在的中文内容）。
- 仅适用于 C++ 源文件与 C++ 项目文件；Lua、CSV、XML（非 vcxproj）等遵循各自既有约定。
