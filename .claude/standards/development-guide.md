# 开发指南

## 目录

- [开发环境搭建](#开发环境搭建)
- [项目构建](#项目构建)
- [代码规范](#代码规范)
- [新增功能模块](#新增功能模块)
- [调试技巧](#调试技巧)
- [常见问题](#常见问题)

## 开发环境搭建

### 必需工具

1. **Visual Studio 2015 (v14)**
   - 安装Visual Studio 2015 Update 3
   - 确保安装C++开发工具

2. **SVN客户端**
   - TortoiseSVN 或其他SVN客户端
   - 用于代码版本控制

3. **开发环境配置**
   ```cmd
   # 设置环境变量
   set LONGWU_ROOT=d:\LW20170101
   set PATH=%LONGWU_ROOT%\Bin\Server;%PATH%
   ```

### 推荐工具

- **Visual Assist**: C++代码提示和重构
- **Beyond Compare**: 代码对比工具
- **Process Explorer**: 进程监控工具
- **LuaEdit**: Lua脚本编辑器

## 项目构建

### 快速构建

**构建全部模块**:
```cmd
cd d:\LW20170101\Bat
_buildall.bat Debug    # Debug版本
_buildall.bat Release  # Release版本
```

**构建场景服务器**:
```cmd
cd d:\LW20170101\Bat
_buildserver.bat Debug
_buildserver.bat Release
```

**构建集群通信模块**:
```cmd
cd d:\LW20170101\Bat
_buildcluster.bat Debug
_buildcluster.bat Release
```

**构建社交服务器**:
```cmd
cd d:\LW20170101\Bat
_buildsocial.bat Debug
_buildsocial.bat Release
```

**构建管理器模块**:
```cmd
cd d:\LW20170101\Bat
_buildmanager.bat Debug
_buildmanager.bat Release
```

### Visual Studio构建

**命令行构建**:
```cmd
cd d:\LW20170101\Server
devenv Server.sln /build Debug
devenv Server.sln /build Release
devenv Server.sln /build Debug /project ZoneServer
```

**使用Visual Studio IDE**:
1. 打开 `d:\LW20170101\Server\Server.sln`
2. 选择构建配置 (Debug/Release)
3. 选择目标平台 (Win32/x64)
4. 按 `F7` 或点击 "生成 → 生成解决方案"

### 构建输出

- **库文件**: `d:\LW20170101\Lib\`
- **可执行文件**: `d:\LW20170101\Bin\` 和 `d:\LW20170101\BinPublic\`
- **构建日志**: `d:\LW20170101\Bat\buildlog\`

## 代码规范

### 命名规范

**类名**: 大驼峰命名法 (PascalCase)
```cpp
class ZoneServer;
class IEntityPart;
class SchemeBuff;
```

**函数名**: 大驼峰命名法
```cpp
void OnMessage(IBuffer* buffer);
int GetPlayerID() const;
void SetPosition(const Vector3& pos);
```

**变量名**: 小驼峰命名法 (camelCase)
```cpp
int playerID;
Vector3 position;
IEntity* pEntity;
```

**成员变量**: 前缀 `m_`
```cpp
class Player {
private:
    int m_playerID;
    Vector3 m_position;
};
```

**指针变量**: 前缀 `p`
```cpp
IEntity* pEntity;
IPlayer* pPlayer;
```

**常量**: 全大写，下划线分隔
```cpp
const int MAX_PLAYER_COUNT = 1000;
const float DEFAULT_MOVE_SPEED = 5.0f;
```

### 文件组织

**头文件 (.h)**:
```cpp
#ifndef _PLAYER_H_
#define _PLAYER_H_

// 头文件包含
#include "IEntity.h"
#include "IBagPart.h"

// 类声明
class Player : public IEntity {
public:
    // 公共接口
    void Initialize();
    void Release();

protected:
    // 保护接口
    void OnTick();

private:
    // 私有成员
    int m_playerID;
    IBagPart* m_pBagPart;
};

#endif // _PLAYER_H_
```

**源文件 (.cpp)**:
```cpp
#include "Player.h"
#include "LogSystem.h"

void Player::Initialize() {
    m_playerID = 0;
    m_pBagPart = new BagPart();
    LOG_INFO("Player initialized");
}

void Player::Release() {
    SAFE_DELETE(m_pBagPart);
    LOG_INFO("Player released");
}

void Player::OnTick() {
    // 更新逻辑
}
```

### 注释规范

**类注释**:
```cpp
/**
 * @brief 玩家类
 * @details 继承自IEntity，表示游戏中的玩家角色
 */
class Player : public IEntity {
    // ...
};
```

**函数注释**:
```cpp
/**
 * @brief 初始化玩家
 * @param playerID 玩家ID
 * @return true 初始化成功
 * @return false 初始化失败
 */
bool Initialize(int playerID);
```

**行注释**:
```cpp
// 创建玩家对象
IPlayer* pPlayer = EntityServer->CreatePlayer();

// 初始化背包
pPlayer->InitializeBag();
```

### 代码风格

- **缩进**: 4个空格
- **大括号**: K&R风格
  ```cpp
  if (condition) {
      // code
  } else {
      // code
  }
  ```
- **指针**: `类型* 变量名`
- **常引用**: 传递大对象使用 `const T&`
- **RAII**: 使用智能指针或析构函数自动管理资源

## 新增功能模块

需要添加新的功能模块时，请参考详细的模块添加指南：[新增功能模块指南](./add-new-module.md)

该指南包含以下内容：
- 创建服务器目录结构
- 实现服务器接口
- 定义消息处理器
- 扩展实体组件
- 在ZoneServiceProvider中注册
- 配置项目文件和构建

## 调试技巧

### 日志系统

**日志级别**:
```cpp
LOG_ERROR("错误信息: %s", errorStr);
LOG_WARN("警告信息: %s", warnStr);
LOG_INFO("普通信息: %s", infoStr);
LOG_DEBUG("调试信息: %s", debugStr);
```

**日志输出位置**:
- Debug版本: 输出到控制台和日志文件
- Release版本: 仅输出到日志文件

### 断点调试

1. 在Visual Studio中设置断点
2. 启动ZoneServer进行调试
3. 命令行启动:
   ```cmd
   Bin\Server\ZoneServer.exe zoneserver1 start1 dev
   ```

### 内存泄漏检测

使用Visual Studio的CRT内存检测:

```cpp
#ifdef _DEBUG
    #define _CRTDBG_MAP_ALLOC
    #include <crtdbg.h>
    #define new new(_NORMAL_BLOCK, __FILE__, __LINE__)
#endif

int main() {
#ifdef _DEBUG
    _CrtSetDbgFlag(_CRTDBG_ALLOC_MEM_DF | _CRTDBG_LEAK_CHECK_DF);
#endif
    // ...
}
```

### 性能分析

**使用Visual Studio性能分析器**:
1. 菜单: 分析 → 性能分析器
2. 选择性能分析工具
3. 运行并分析结果

**关键性能指标**:
- CPU使用率
- 内存使用量
- 帧率 (FPS)
- 网络延迟

## 常见问题

### 编译错误

**错误: 无法打开包含文件**
- 解决: 检查项目属性中的"包含目录"设置
- 确保 `Common/` 和 `CommonMsg/` 在包含路径中

**错误: 链接错误: 无法解析的外部符号**
- 解决: 检查库文件是否正确链接
- 确保 `Lib/` 目录在库路径中

**错误: 重复定义**
- 解决: 检查头文件保护宏
- 确保每个头文件有唯一的 `#ifndef` 保护

### 运行时错误

**错误: 服务器启动失败**
- 检查配置文件是否正确
- 检查端口是否被占用
- 查看日志文件获取详细错误信息

**错误: 消息处理异常**
- 检查消息ID是否正确注册
- 检查消息序列化/反序列化是否正确
- 使用断言验证参数有效性

**错误: 内存访问违例**
- 使用调试器定位崩溃位置
- 检查指针是否为空
- 检查数组越界访问

### 性能问题

**问题: CPU使用率高**
- 使用性能分析器定位热点函数
- 优化算法复杂度
- 减少不必要的计算

**问题: 内存占用高**
- 检查内存泄漏
- 优化对象池大小
- 及时释放不再使用的对象

**问题: 帧率低**
- 减少每帧更新频率
- 优化渲染逻辑
- 使用多线程处理耗时任务

## 最佳实践

1. **优先使用FacadeServer提供的API**
   - 避免重复造轮子
   - 提高开发效率
   - 保持代码一致性

2. **遵循接口隔离原则**
   - 模块间依赖接口而非实现
   - 便于单元测试和替换

3. **使用对象池管理实体**
   - 减少内存分配开销
   - 提高性能

4. **及时释放资源**
   - 遵循RAII原则
   - 避免内存泄漏

5. **编写单元测试**
   - 使用灰盒测试框架
   - 覆盖核心逻辑
   - 提高代码质量

6. **定期代码审查**
   - 遵循代码规范
   - 发现潜在问题
   - 知识共享
