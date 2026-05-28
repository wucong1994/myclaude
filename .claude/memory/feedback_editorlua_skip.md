---
name: EditorLua 目录不主动修改
description: EditorLua/ 是编辑器专用脚本，正常需求开发不应关注或修改，除非用户特意要求
type: feedback
originSessionId: 2589b7e9-4e40-452a-80b5-1396c8a67277
---
EditorLua/ 目录下的脚本是编辑器专用代码，不属于正常游戏客户端运行时逻辑。

**Why:** 用户明确指出 EditorLua 是编辑器用的脚本，正常需求不用关注。之前误将运行时函数写入 EditorLua/helpfunc.lua 被纠正。

**How to apply:** 
- 开发新功能或修复 Bug 时，不要读取、搜索或修改 EditorLua/ 目录下的文件
- 同名文件注意区分：`EditorLua/helpfunc.lua`（编辑器）vs `Lua/Common/helpfunc.lua`（运行时），运行时代码应写入后者
- 仅当用户明确要求修改编辑器相关内容时才操作 EditorLua/
