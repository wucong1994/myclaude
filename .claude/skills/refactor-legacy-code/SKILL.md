---
name: refactor-legacy-code
description: 重构遗留代码使其符合项目规范
version: 1.0.0
author: Claude Code
tags:
  - refactor
  - legacy
  - quality
  - standards
---

# 重构遗留代码

将不符合规范的遗留代码重构为符合项目标准的代码。

## 输入参数

- `target_files`: 需要重构的文件列表
- `refactor_type`: 重构类型
  - `naming`: 命名规范
  - `memory`: 内存管理
  - `error_handling`: 错误处理
  - `architecture`: 架构优化
  - `performance`: 性能优化
  - `full`: 全面重构

## 重构检查项

### 1. 命名规范检查

**类名**：
- [ ] 接口类使用 `I` 前缀
- [ ] 实现类使用 `C` 前缀
- [ ] 结构体使用 `S` 前缀
- [ ] 使用大驼峰命名

**变量名**：
- [ ] 成员变量使用 `m_` 前缀
- [ ] 使用类型前缀（n/dw/sz/b/p等）
- [ ] 使用小驼峰命名

**函数名**：
- [ ] 使用大驼峰命名
- [ ] 动词开头

### 2. 内存管理检查

- [ ] 使用 SafeDelete/SafeRelease 宏
- [ ] 使用 AutoPtr 管理接口对象
- [ ] 对象池用于频繁创建/销毁的对象
- [ ] 移动语义用于大型数据结构
- [ ] 所有变量初始化

### 3. 错误处理检查

- [ ] 使用布尔返回值或错误码
- [ ] 关键操作记录日志
- [ ] 参数验证
- [ ] 返回值检查
- [ ] 使用断言检查不变量

### 4. 字符串处理检查

- [ ] 使用 tchar 而非 char/wchar_t
- [ ] 缓冲区大小检查
- [ ] 使用安全字符串函数
- [ ] UTF-8 兼容

### 5. 二进制序列化检查

- [ ] 网络结构使用 #pragma pack(1)
- [ ] pack(push) 和 pack(pop) 配对
- [ ] 正确的结构体对齐

### 6. 架构检查

- [ ] 通过接口访问服务
- [ ] 依赖 IZoneServiceProvider
- [ ] 实现完整的部件生命周期
- [ ] 消息处理器正确注册/注销
- [ ] 配置使用 Singleton

## 重构示例

### 示例 1: 命名规范重构

**重构前**：
```cpp
class buffserver {
    int buff_id;
    char* pName;

    void add_buff(int id);
};
```

**重构后**：
```cpp
class CBuffServer : public IBuffServer {
private:
    int m_nBuffID;
    tchar* m_pszName;

public:
    void AddBuff(DWORD dwBuffID);
};
```

### 示例 2: 内存管理重构

**重构前**：
```cpp
void Release() {
    if (m_pBuff) {
        delete m_pBuff;
        // 忘记置空
    }
    delete this;
}
```

**重构后**：
```cpp
void Release() {
    SafeRelease(m_pBuff);
    delete this;
}
```

### 示例 3: 错误处理重构

**重构前**：
```cpp
void AddBuff(DWORD dwBuffID) {
    CBuff* pBuff = new CBuff();
    pBuff->SetID(dwBuffID);
    m_listBuff.push_back(pBuff);
}
```

**重构后**：
```cpp
bool AddBuff(DWORD dwBuffID) {
    // 参数验证
    if (!IsValidBuffID(dwBuffID)) {
        ErrorLn(0, _NGT("无效的BuffID: %u"), dwBuffID);
        return false;
    }

    // 检查数量限制
    if (m_listBuff.size() >= MAX_BUFF_COUNT) {
        WarningLn(0, _NGT("BUFF数量已达上限"));
        return false;
    }

    // 创建BUFF
    CBuff* pBuff = new CBuff();
    if (pBuff == nullptr) {
        ErrorLn(0, _NGT("创建BUFF失败"));
        return false;
    }

    pBuff->SetID(dwBuffID);
    m_listBuff.push_back(pBuff);

    TraceLn(0, _NGT("添加BUFF成功: %u"), dwBuffID);
    return true;
}
```

### 示例 4: 架构重构

**重构前**：
```cpp
// 直接访问全局变量
extern CBuffServer* g_pBuffServer;

void UseSkill() {
    g_pBuffServer->AddBuff(buffID, level, uid, time);
}
```

**重构后**：
```cpp
// 通过服务提供者访问
void UseSkill() {
    IBuffServer* pBuffServer = gZoneServiceProvider->GetBuffServer();
    if (pBuffServer == nullptr) {
        ErrorLn(0, _NGT("获取BuffServer失败"));
        return;
    }

    pBuffServer->Add(buffID, level, uid, time);
}
```

## 重构流程

1. **备份原代码**：创建代码副本
2. **静态分析**：检查所有不符合规范的地方
3. **制定计划**：按优先级排序重构任务
4. **逐步重构**：每次重构一个方面
5. **验证测试**：每次重构后验证功能
6. **代码审查**：提交前进行审查

## 重构优先级

### 高优先级（影响稳定性）
1. 内存泄漏
2. 空指针解引用
3. 缓冲区溢出
4. 资源未释放

### 中优先级（影响可维护性）
1. 命名不规范
2. 错误处理缺失
3. 日志记录不足
4. 代码重复

### 低优先级（影响代码质量）
1. 注释不完整
2. 代码格式
3. 性能优化
4. 魔法数字

## 自动化选项

- [x] 自动检测命名问题
- [x] 自动检测内存管理问题
- [x] 自动检测错误处理缺失
- [x] 生成重构报告
- [x] 批量重命名
- [x] 自动添加日志

## 输出

- 重构代码文件
- 重构报告（变更清单）
- 测试验证报告
- 潜在风险提示
