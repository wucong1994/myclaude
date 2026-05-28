---
name: analyze-code
description: 项目代码分析与导航工具
version: 1.0.0
author: Claude Code
tags:
  - analysis
  - navigation
  - search
  - documentation
---

# 项目代码分析与导航

快速分析项目代码，查找特定功能实现、接口定义或系统架构。

## 使用场景

### 1. 查找功能实现
**示例**：
- "BUFF系统是如何实现的？"
- "技能释放的流程是什么？"
- "帮会系统的数据如何存储？"

### 2. 查找接口定义
**示例**：
- "IEntityPart接口有哪些方法？"
- "IMessageHandler如何使用？"
- "数据库回调接口如何实现？"

### 3. 理解系统架构
**示例**：
- "服务器启动流程是怎样的？"
- "消息是如何从客户端到达服务器的？"
- "配置热更新是如何工作的？"

### 4. 查找示例代码
**示例**：
- "如何实现一个新的实体部件？"
- "如何添加一个客户端消息处理？"
- "如何使用对象池？"

## 分析能力

### C++ 代码
- 搜索类定义和实现
- 查找函数调用关系
- 分析继承层次
- 理解消息处理流程
- 追踪数据流转

### Lua 脚本
- 查找 Lua 函数定义
- 分析事件订阅关系
- 理解请求处理流程
- 查找配置使用

### 配置文件
- CSV 配置表结构
- INI 配置文件
- XML 配置

### 项目文件
- vcxproj 项目配置
- sln 解决方案结构
- 批处理构建脚本

## 输出格式

根据查询类型，输出包括：

### 代码位置
- 文件路径和行号
- 完整的代码片段
- 相关依赖文件

### 调用关系
- 函数调用链
- 类继承关系
- 消息流转路径

### 架构说明
- 系统架构图（文本）
- 模块交互关系
- 数据流向

### 示例代码
- 参考实现
- 最佳实践
- 常见陷阱

## 分析策略

1. **精确匹配**：先查找精确的类名、函数名
2. **模糊搜索**：使用关键词搜索相关代码
3. **上下文分析**：分析调用者和被调用者
4. **模式识别**：识别常见的设计模式
5. **文档关联**：关联项目文档说明

## 使用示例

**查询**："BUFF系统如何添加一个BUFF？"

**输出**：
```
BUFF添加流程:

1. 客户端发送消息
   位置: Client → GatewayServer → ZoneServer

2. 消息分发
   文件: Server/ZoneServer/Src/MessageDispatch.cpp
   处理器: BuffServer::onMessage()

3. 服务器处理
   文件: Server/BuffServer/Src/BuffServer.cpp:150
   函数: CBuffServer::OnAddBuff(IPerson* pPerson, PCBUF data, size_t len)

4. 部件操作
   文件: Server/BuffServer/Src/BuffPart.cpp:200
   函数: CBuffPart::Add(DWORD dwBuffID, DWORD dwLevel, ...)

5. 关键代码:
   [显示完整代码片段]

6. 相关配置:
   配置表: Bin/Server/Data/Scp/Buff.csv
   配置管理: Server/BuffServer/Src/BuffScheme.cpp
```

## 技术支持

- 支持跨文件分析
- 支持大型代码库（150+ 模块）
- 支持中英文混合代码
- 支持 C++ 和 Lua 混合分析
