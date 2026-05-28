---
name: add-message-handler
description: 为服务器模块添加客户端消息处理
version: 1.0.0
author: Claude Code
tags:
  - message
  - handler
  - client
  - protocol
---

# 添加客户端消息处理

为现有服务器模块添加新的客户端消息处理功能。

## 输入参数

- `server_module`: 服务器模块名（如 BuffServer、ManualServer）
- `action_name`: 动作名称（如 ActivateCard、UpgradeEquip）
- `action_id`: 动作ID（如果不提供，会提示可用ID范围）
- `message_params`: 消息参数列表

## 执行步骤

### 1. 定义消息结构

在 `CommonMsg/<ServerModule>Msg.h` 中定义消息结构：

```cpp
#pragma pack(push, 1)

// 客户端请求
struct SMsg_<ActionName>_Req
{
    DWORD dwParam1;
    WORD wParam2;
    // ... 其他参数
};

// 服务器响应
struct SMsg_<ActionName>_Resp
{
    DWORD dwResult;        // 0=成功，其他=失败码
    DWORD dwData1;
    // ... 其他数据
};

#pragma pack(pop)

// 动作ID定义
enum <ServerModule>ActionID
{
    <SERVERNAME>_ACTION_<ACTIONNAME> = 100,
    // ... 其他动作
};
```

### 2. 在消息处理器中添加分发

修改 `Server/<ServerModule>/Src/<ServerModule>.cpp`：

```cpp
void C<ServerModule>::onMessage(IPerson* pPerson, ulong actionId,
                               SGameMsgHead* head, PCBUF data, size_t len)
{
    if (pPerson == nullptr) {
        return;
    }

    switch (actionId) {
        case <SERVERNAME>_ACTION_<ACTIONNAME>:
            On<ActionName>(pPerson, data, len);
            break;

        // ... 其他动作

        default:
            WarningLn(0, _NGT("未知的<ServerModule>消息: %lu"), actionId);
            break;
    }
}
```

### 3. 实现处理函数

在 `Server/<ServerModule>/Src/<ServerModule>.cpp` 中：

```cpp
void C<ServerModule>::On<ActionName>(IPerson* pPerson, PCBUF data, size_t len)
{
    // ===== 1. 参数解析 =====
    if (len < sizeof(SMsg_<ActionName>_Req)) {
        ErrorLn(0, _NGT("【<ServerModule>】消息长度不正确"));
        return;
    }

    const SMsg_<ActionName>_Req* pReq = (const SMsg_<ActionName>_Req*)data;

    // ===== 2. 参数验证 =====
    if (pReq->dwParam1 == 0) {
        Send<ActionName>Fail(pPerson, ERROR_INVALID_PARAM);
        return;
    }

    // ===== 3. 获取部件 =====
    I<ServerModule>Part* pPart = pPerson->QueryPart<I<ServerModule>Part>();
    if (pPart == nullptr) {
        ErrorLn(0, _NGT("【<ServerModule>】部件不存在"));
        Send<ActionName>Fail(pPerson, ERROR_PART_NOT_FOUND);
        return;
    }

    // ===== 4. 业务逻辑检查 =====
    if (!pPart->Can<ActionName>(pReq->dwParam1)) {
        Send<ActionName>Fail(pPerson, ERROR_CONDITION_NOT_MET);
        return;
    }

    // ===== 5. 执行操作 =====
    DWORD dwResult = pPart-><ActionName>(pReq->dwParam1, pReq->wParam2);
    if (dwResult != 0) {
        Send<ActionName>Fail(pPerson, dwResult);
        return;
    }

    // ===== 6. 记录日志 =====
    TraceLn(0, _NGT("【<ServerModule>】<ActionName>成功，玩家=%lld，参数=%u"),
           pPerson->GetUID(), pReq->dwParam1);

    // ===== 7. 返回成功响应 =====
    Send<ActionName>Success(pPerson, pReq->dwParam1);
}

void C<ServerModule>::Send<ActionName>Success(IPerson* pPerson, DWORD dwParam)
{
    SMsg_<ActionName>_Resp resp;
    memset(&resp, 0, sizeof(resp));

    resp.dwResult = 0;  // 成功
    resp.dwData1 = dwParam;

    // 发送消息到客户端
    pPerson->SendMessage(MSG_MODULEID_<SERVERNAME>,
                        <SERVERNAME>_ACTION_<ACTIONNAME>,
                        (PCBUF)&resp,
                        sizeof(resp));
}

void C<ServerModule>::Send<ActionName>Fail(IPerson* pPerson, DWORD dwErrorCode)
{
    SMsg_<ActionName>_Resp resp;
    memset(&resp, 0, sizeof(resp));

    resp.dwResult = dwErrorCode;

    pPerson->SendMessage(MSG_MODULEID_<SERVERNAME>,
                        <SERVERNAME>_ACTION_<ACTIONNAME>,
                        (PCBUF)&resp,
                        sizeof(resp));
}
```

### 4. 在头文件中声明

在 `Server/<ServerModule>/Src/<ServerModule>.h` 中：

```cpp
class C<ServerModule> : public I<ServerModule>, public IMessageHandler
{
public:
    void onMessage(IPerson* pPerson, ulong actionId,
                  SGameMsgHead* head, PCBUF data, size_t len) override;

private:
    void On<ActionName>(IPerson* pPerson, PCBUF data, size_t len);
    void Send<ActionName>Success(IPerson* pPerson, DWORD dwParam);
    void Send<ActionName>Fail(IPerson* pPerson, DWORD dwErrorCode);
};
```

### 5. 在部件中实现业务逻辑

在 `Server/<ServerModule>/Src/<ServerModule>Part.cpp` 中：

```cpp
bool C<ServerModule>Part::Can<ActionName>(DWORD dwParam)
{
    // 检查前置条件
    return true;
}

DWORD C<ServerModule>Part::<ActionName>(DWORD dwParam1, WORD wParam2)
{
    // 实现业务逻辑
    // 返回 0=成功，其他=错误码
    return 0;
}
```

## 消息处理标准流程

1. **参数解析**：检查消息长度，解析请求结构
2. **参数验证**：验证参数有效性
3. **获取部件**：从玩家实体获取对应部件
4. **业务检查**：检查前置条件（等级、物品、状态等）
5. **执行操作**：调用部件方法执行业务逻辑
6. **记录日志**：记录操作日志
7. **返回响应**：发送成功或失败响应给客户端

## 错误码定义

建议在 `CommonMsg/<ServerModule>Def.h` 中定义错误码：

```cpp
enum <ServerModule>ErrorCode
{
    ERROR_SUCCESS = 0,
    ERROR_INVALID_PARAM = 1,
    ERROR_PART_NOT_FOUND = 2,
    ERROR_CONDITION_NOT_MET = 3,
    ERROR_INSUFFICIENT_RESOURCE = 4,
    ERROR_MAX_COUNT_REACHED = 5,
    // ... 更多错误码
};
```

## 自动化选项

- [x] 生成消息结构定义
- [x] 生成消息处理函数
- [x] 生成响应发送函数
- [x] 添加到消息分发 switch
- [x] 标准的错误处理流程
- [x] 日志记录集成

## 输出

生成完整的消息处理代码，包括：
- 消息结构定义
- 请求处理函数
- 响应发送函数
- 错误码定义
- 标准日志记录
