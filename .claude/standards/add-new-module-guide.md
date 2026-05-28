# 新增功能模块指南

## 目录

- [步骤0: 定义模块标识](#步骤0-定义模块标识)
- [步骤1: 创建目录结构](#步骤1-创建目录结构)
- [步骤2: 实现服务器接口](#步骤2-实现服务器接口)
- [步骤3: 在ZoneServiceProvider中注册](#步骤3-在zoneserviceprovider中注册)
- [步骤4: 创建项目文件](#步骤4-创建项目文件)
- [步骤5: 更新解决方案](#步骤5-更新解决方案)
- [步骤6: 构建测试](#步骤6-构建测试)
- [常见问题](#常见问题)

## 步骤0: 定义模块标识

在创建新模块之前,需要先在公共消息定义文件中添加模块标识符。

### 0.1 添加 ModuleID 定义

在 `CommonMsg/DGlobalGameMsg.h` 文件中找到 `MSG_MODULEID_MAXID` 之前添加新的模块ID:

```cpp
// 在 MSG_MODULEID_MAXID 之前添加
MSG_MODULEID_MYFEATURE,					// MyFeature功能模块

MSG_MODULEID_MAXID						// 最大
```

**注意事项**:
- 新增模块ID必须添加在 `MSG_MODULEID_MAXID` 之前
- 保持命名规范: `MSG_MODULEID_XXX` (全大写,下划线分隔)
- 注释使用中文,简洁描述模块功能

### 0.2 添加 EntityPartID 定义

在 `CommonMsg/DEntityProp.h` 文件中找到 `ENTITYPART_PERSON_MAXID` 之前添加新的部件ID:

```cpp
// 在 ENTITYPART_PERSON_MAXID 之前添加
ENTITYPART_PERSON_MYFEATURE,			// MyFeature功能部件

ENTITYPART_PERSON_MAXID
```

**注意事项**:
- 新增部件ID必须添加在 `ENTITYPART_PERSON_MAXID` 之前
- 保持命名规范: `ENTITYPART_PERSON_XXX` (全大写,下划线分隔)
- ModuleID和PartID的命名保持一致

## 步骤1: 创建目录结构

新增服务器模块需要创建标准的三文件夹结构：

```
Server/MyFeatureServer/
├── Build/                    # 构建文件目录
│   ├── MyFeatureServer.vcxproj
│   └── MyFeatureServer.vcxproj.filters
├── Include/                   # 头文件目录
│   └── IMyFeatureServer.h
└── Src/                       # 源文件目录
    ├── stdafx.h               # 预编译头文件
    ├── stdafx.cpp             # 预编译源文件
    ├── MyFeatureServer.h
    ├── MyFeatureServer.cpp
    ├── MyFeaturePart.h
    └── MyFeaturePart.cpp
    ├── MyFeatureScheme.h
    └── MyFeatureScheme.cpp
```

## 步骤2: 实现服务器接口

参考现有的简单服务器实现（如 `FriendServer`、`MedicineServer` 等），功能服务器通常只需要实现以下基本内容：

### 2.1 预编译头文件 (Src/stdafx.h)

预编译头文件用于加快编译速度,统一包含常用的头文件:

```cpp
/************************************************************************************************
** 文件名:  Server/MyFeatureServer/Src/stdafx.h
** 版  权:  (C) 深圳冰川网络技术有限公司
** 创建人:  Your Name
** 日  期:  YYYY-MM-DD HH:MM
** 描  述:  MyFeature预编译头文件
***********************************************************************************************/
#pragma once

// Windows版本定义
#ifndef WINVER
#define WINVER 0x0501		// Windows XP或更高版本
#endif

#ifndef _WIN32_WINNT
#define _WIN32_WINNT 0x0501
#endif

#ifndef _WIN32_WINDOWS
#define _WIN32_WINDOWS 0x0410 // Windows 98或更高版本
#endif

#ifndef _WIN32_IE
#define _WIN32_IE 0x0600	// IE 6.0或更高版本
#endif

#define WIN32_LEAN_AND_MEAN	// 从Windows头中排除极少使用的资料

// Windows头文件
#include <windows.h>

// 标准库
#include <map>
#include <vector>
using namespace std;

// 项目公共库
#include "Base.h"
#include "Api.h"
#pragma comment(lib, MAKE_DLL_LIB_NAME(Base))
using namespace rkt;

// 公共头文件
#include "DGlobalGame.h"
#include "DGlobalEvent.h"
#include "DGlobalMessage.h"
#include "IZoneManager.h"
#include "IZoneServiceProvider.h"
#include "IGameDatabaseDef.h"
#include "IDBEngine.h"
#include "IEntityServer.h"
#include "IMyFeatureServer.h"
#include "TraceModuleId.h"
#include "AutoPtr.h"

// 释放内存宏
#ifndef SAFE_RELEASE
#define SAFE_RELEASE(p)			{ if((p) != NULL) { (p)->Release(); (p)=NULL; } }
#endif

#ifndef SAFE_DELETE
#define SAFE_DELETE(p)			{ if((p) != NULL) { delete (p);     (p)=NULL; } }
#endif

#ifndef SAFE_DELETEARRAY
#define SAFE_DELETEARRAY(p)		{ if((p) != NULL) { delete [](p);	(p) = NULL;} }
#endif

#ifndef SAFE_RESTORE
#define SAFE_RESTORE(p)			{ if((p) != NULL) { (p)->Restore(); (p)=NULL; } }
#endif
```

### 2.2 预编译源文件 (Src/stdafx.cpp)

预编译源文件用于生成预编译头:

```cpp
/************************************************************************************************
** 文件名:  Server/MyFeatureServer/Src/stdafx.cpp
** 版  权:  (C) 深圳冰川网络技术有限公司
** 创建人:  Your Name
** 日  期:  YYYY-MM-DD HH:MM
** 描  述:  MyFeature预编译源文件
***********************************************************************************************/

// stdafx.cpp : 只包括标准包含文件
// MyFeatureServer.pch 将作为预编译头
// stdafx.obj 将包含预编译类型信息

#include "stdafx.h"

// 在此处引用任何附加的头文件
```

### 2.3 结构体和宏定义文件 (CommonMsg/MyFeatureDef.h)

```cpp
/************************************************************************************************
** 文件名:  CommonMsg/MyFeatureDef.h
** 版  权:  (C) 深圳冰川网络技术有限公司
** 创建人:  Your Name
** 日  期:  YYYY-MM-DD HH:MM
** 描  述:  MyFeature系统数据定义
** 应  用:  定义MyFeature相关的常量、枚举、结构体
***********************************************************************************************/
#ifndef __MYFEATUREDEF_H__
#define __MYFEATUREDEF_H__

#include "Common.h"
#include "DGlobalMacro.h"
#pragma pack(push, 1)  // 结构体按1字节补齐

// tolua_begin
// tolua_end

/*------------MyFeature系统配置表键值定义----------------------*/


/*------------MyFeature系统数据库结构----------------------*/
// 数据库数据结构
struct SMyFeatureDBData
{
    SMyFeatureDBData()
    {
        memset(this, 0, sizeof(*this));
    }
};

#pragma pack(pop)

#endif // __MYFEATUREDEF_H__
```

### 2.2 公共接口文件 (Include/IMyFeatureServer.h)

```cpp
/************************************************************************************************
** 文件名:  Server/MyFeatureServer/Include/IMyFeatureServer.h
** 版  权:  (C) 深圳冰川网络技术有限公司
** 创建人:  Your Name
** 日  期:  YYYY-MM-DD HH:MM
** 描  述:  功能描述
***********************************************************************************************/
#ifndef _IMYFEATURESERVER_H_
#define _IMYFEATURESERVER_H_

#include "IEntityServer.h"

// 功能部件接口
struct IMyFeaturePart : public IEntityPart
{
    // 添加具体的功能接口方法
};

// 功能服务器接口
struct IMyFeatureServer
{
    // 释放功能系统
    virtual void Release() = 0;
    
    // 创建玩家功能部件
    virtual IMyFeaturePart* CreateMyFeaturePart() = 0;
};

#if defined (_lib) || defined (MYFEATURESERVER_STATIC_LIB)
#pragma comment (lib, MAKE_LIB_NAME (MyFeatureServer))
extern "C" IMyFeatureServer* CreateMyFeatureServer(void);
#else
typedef IMyFeatureServer* (RKT_CDECL *procMyFeatureServer) (void);
#define CreateMyFeatureServerProc DllApi<procMyFeatureServer>::load(MAKE_DLL_NAME(MyFeatureServer), "CreateMyFeatureServer")
#endif

#endif // _IMYFEATURESERVER_H_
```

### 2.3 服务器实现类文件 (Src/MyFeatureServer.h)

```cpp
/************************************************************************************************
** 文件名:  Server/MyFeatureServer/Src/MyFeatureServer.h
** 版  权:  (C) 深圳冰川网络技术有限公司
***********************************************************************************************/
#ifndef _MYFEATURESERVER_H_
#define _MYFEATURESERVER_H_

#include "IMyFeatureServer.h"

class CMyFeatureServer : public IMyFeatureServer, public IMessageHandler
{
public:
    CMyFeatureServer();

    void onMessage(IPerson*, ulong, SGameMsgHead*, PCBUF, size_t);

    bool                            Create();

    void                            Release();

    virtual IMyFeaturePart* CreateMyFeaturePart() override;

private:
    virtual ~CMyFeatureServer();
    CMyFeatureServer(const CMyFeatureServer&) = delete;
    CMyFeatureServer& operator = (const CMyFeatureServer&) = delete;   // 禁止复制
};
extern CMyFeatureServer* g_pMyFeatureServer;

#endif // _MYFEATURESERVER_H_
```

### 2.4 服务器实现源文件 (Src/MyFeatureServer.cpp)

```cpp

#include "stdafx.h"
#include "MyFeatureServer.h"
#include "MyFeaturePart.h"
#include "MyFeatureScheme.h"

CMyFeatureServer* g_pMyFeatureServer = NULL;

CMyFeatureServer::CMyFeatureServer()
{
}

CMyFeatureServer::~CMyFeatureServer()
{
}

bool CMyFeatureServer::Create()
{

    //注册模块
    IMessageDispatch* pMsgDispatch = gZoneServiceProvider->GetMessageDispatch();
    if(pMsgDispatch == NULL)
        return false;
    pMsgDispatch->registerMessageHandler(MSG_MODULEID_MYFEATURE, static_cast<IMessageHandler*>(this));
    return true;
}

void CMyFeatureServer::Release()
{
    // 注销消息处理器
    IMessageDispatch* pMsgDispatch = gZoneServiceProvider->GetMessageDispatch();
    if(pMsgDispatch != NULL){
        pMsgDispatch->UnregisterHandler(MSG_MODULEID_MYFEATURE);
    }
    
    // 删除全局指针
    g_pMyFeatureServer = NULL;
    delete this;
}

IMyFeaturePart* CMyFeatureServer::CreateMyFeaturePart()
{
    // 创建并返回部件
    return new CMyFeaturePart();
}

void CMyFeatureServer::onMessage(IPerson* pPerson, ulong actionId, SGameMsgHead* head, PCBUF pData, size_t len)
{
}

//#####################################################################
//  输出函数
//#####################################################################
API_EXPORT IMyFeatureServer* CreateMyFeatureServer(void)
{
    // 如果创建了，则直接返回
    if(g_pMyFeatureServer != nullptr)
    {
        return g_pMyFeatureServer;
    }

    // 实例化系统模块
	CMyFeatureServer* pMyFeatureServer = new CMyFeatureServer();
    if(pMyFeatureServer == nullptr || !pMyFeatureServer->Create())
    {
        SAFE_RELEASE(pMyFeatureServer);
        return NULL;
    }
	g_pMyFeatureServer = pMyFeatureServer;
    return g_pMyFeatureServer;
}
```

### 2.5 部件实现类文件 (Src/MyFeaturePart.h)

```cpp
/************************************************************************************************
** 文件名:  Server/MyFeatureServer/Src/MyFeaturePart.h
** 版  权:  (C) 深圳冰川网络技术有限公司
***********************************************************************************************/
#ifndef _MYFEATUREPART_H_
#define _MYFEATUREPART_H_

#include "IMyFeatureServer.h"

class CMyFeaturePart : public IMyFeaturePart
{
    // 数据库回调接口实现
	class CDBRetSink : public IDBRetSink
	{
	public:
		void OnReturn(int nCmdID, int nDBRetCode, tchar * pszDBRetDesc, int nQueueIndex, PCBUF pOutData, int nOutLen) override;
	};
	//数据库返回接口
	static CDBRetSink   m_dbRetSink;

public:
    CMyFeaturePart();

    //IEntityPart接口实现
    /** 创建，重新启用，也会调此接口
	@param   nLoginMode ：loginXlogout_Mode_Offline、loginXlogout_Mode_ShootZone、loginXlogout_Mode_StarTrek
	@param   
	@return  
	*/
	bool Create(ICreature* pMaster, PCBUF pszData, int nLen, int nLoginMode) override;

    /** 释放,会释放内存
	@param   
	@param   
	@return  
	*/
	void Release() override;

    /** 还原,不释放内存，只将状态还原到创建时状态
	@param   未来继续使用
	@param   
	@return  
	*/
	void Restore() override;

    /** 取得部件ID
	@param   
	@param   
	@return  
	*/
	DWORD GetPartID() override;

    	/** 取得主人
	@param   
	@param   
	@return  
	*/
	ICreature* GetMaster() override;

    // 上线/切地图
	bool BuildClientSelf(bool bSelf, PBUF pContext, const WORD nContextLen, WORD &nLen) override;

	/** 激活部件
	@param   
	@param   
	@return  
	*/
	bool Active(PCBUF pszContext, int nLen) override;

	/** 冻结部件
	@param   比如当生物转到坐下状态，就需冻结移动部件
	@param   
	@return  
	*/
	bool Freeze(PCBUF pszContext, int nLen) override;

	/** 导出数据库属性现场
	@param   pContext ：导出的数据
	@param   nLen：输入=pContext的最大长度,输出=实际数据大小
	@return  
	*/
	bool ExportDBContext(PBUF pszContext, int &nLen) override;

    // 下线存盘
	bool ExportMapContext(PBUF pszContext, int &nLen) override;

	/** 同进程切换场景之后会调此方法，让部件重置现场
	@param   bBefore ：如果是切换前，则true，切换后，则false
	@param   dwNewZoneID ：新场景ID
	@param   ptNewPos ： 新坐标@param   
	@return  
	*/
	void OnChangeZone(bool bBefore, DWORD dwNewZoneID, Vector3 ptNewPos) override;

	// 跨进程切换地图
	bool ExportRenewContext(PBUF pszContext, int &nLen) override;

	// 跨进程切换地图时，将补充数据现场导入
	bool ImportRenewContext(PCBUF pszContext, int nLen) override;

    /** 消息
	@param
	@param
	@return
	*/
	int OnMessage(DWORD dwMsgID, PCBUF pszMsg, int nLen) override;

private:
    ~CMyFeaturePart();                               // 禁止栈对象
	CMyFeaturePart(const CMyFeaturePart&) = delete;                // 禁止拷贝
	CMyFeaturePart& operator = (const CMyFeaturePart&) = delete;   // 禁止复制

private:
    void Clear();

    // 解析导入数据
	bool ParseMyFeaturePartInfo(PCBUF pszData, int nLen, bool bLogin);

private:
    IPerson* m_pMaster; // 主人  
};

#endif // _MYFEATUREPART_H_
```

### 2.6 部件实现源文件 (Src/MyFeaturePart.cpp)

```cpp
#include "stdafx.h"
#include "MyFeaturePart.h"
#include "MyFeatureScheme.h"

CMyFeaturePart::CMyFeaturePart()
{
    Clear();
}

CMyFeaturePart::~CMyFeaturePart()
{
    Clear();
}

void CMyFeaturePart::Clear()
{
	m_pMaster = nullptr;
}

bool CMyFeaturePart::ParseMyFeaturePartInfo(PCBUF pszData, int nLen, bool bLogin)
{
    // 解析数据库数据
    return true;
}

bool CMyFeaturePart::Create(ICreature* pMaster, PCBUF pszData, int Len, int nLoginMode)
{
    if (pMaster == nullptr || !pMaster->GetEntityClass()->IsPerson())
	{
		TraceLn(0, _NGT("【CMyFeaturePart::Create】英雄对象不存在或不是人"));
		return false;
	}

	if (pszData == nullptr)
	{
		TraceLn(0, _NGT("【CMyFeaturePart::Create】传入指针为空"));
		return false;
	}
    
    m_pMaster = static_cast<IPerson*>(pMaster);

    if (!ParseMyFeaturePartInfo(pszData, nLen, nLoginMode == loginXlogout_Mode_Offline))
	{
		ErrorLn(0, _NGT("【CMyFeaturePart::Create】解析数据出错"));
		return false;
	}

    return true;
}

void CMyFeaturePart::Release()
{
	Restore();
	delete this;
}

void CMyFeaturePart::Restore()
{
    Clear();
}

DWORD CMyFeaturePart::GetPartID()
{
	return ENTITYPART_PERSON_MYFEATURE;
}

ICreature* CMyFeaturePart::GetMaster()
{
	return m_pMaster;
}

bool CMyFeaturePart::BuildClientSelf(bool bSelf, PBUF pContext, const WORD nContextLen, WORD &Len)
{
    if(bSelf)
    {
        // 填充部件数据发送到客户端·
    else
    {
        Len = 0;
    }

	return true;
}

bool CMyFeaturePart::Active(PCBUF pszContext, int Len)
{
	return true;
}

bool CMyFeaturePart::Freeze(PCBUF pszContext, int Len)
{
	return true;
}

bool CMyFeaturePart::ExportDBContext(PBUF pszContext, int &Len)
{
	if (m_pMaster == nullptr)
	{
		Len = 0;
		return true;
	}

	if (pszContext == nullptr)
	{
		ErrorLn(0, _NGT("CMyFeaturePart::ExportDBContext 传入的指针为空"));
		return false;
	}

    return true;
}

bool CMyFeaturePart::ExportMapContext(PBUF pszContext, int &Len)
{
	return ExportDBContext(pszContext, Len);
}

void CMyFeaturePart::OnChangeZone(bool bBefore, DWORD dwNewZoneID, Vector3 ptNewPos)
{

}

bool CMyFeaturePart::ExportRenewContext(PBUF pszContext, int &Len)
{
    return ExportDBContext(pszContext, Len);
}

bool CMyFeaturePart::ImportRenewContext(PCBUF pszContext, int Len)
{
	if (!ParseMyFeaturePartInfo(pszContext, nLen, false))
	{
		ErrorLn(0, _NGT("【CMyFeaturePart::ExportDBContext】解析数据出错"));
		return false;
	}

    return true;
}

int CMyFeaturePart::OnMessage(DWORD dwMsgID, PCBUF pszMsg, int nLen)
{
	return 0;
}

```

### 2.7 配置实现头文件 (Src/MyFeatureScheme.h)

```cpp
/************************************************************************************************
** 文件名:  Server/MyFeatureServer/Src/MyFeatureScheme.h
** 版  权:  (C) 深圳冰川网络技术有限公司
** 创建人:  Your Name
** 日  期:  YYYY-MM-DD HH:MM
** 描  述:  MyFeature配置管理
***********************************************************************************************/
#ifndef _MYFEATURE_SCHEME_H_
#define _MYFEATURE_SCHEME_H_

#include "ISchemeCenter.h"
#include "MyFeatureDef.h"

// 配置文件名定义
const tchar MYFEATURE_CONFIG_FILE_NAME[] = _NGT("Scp\\MyFeature.csv");

class CMyFeatureScheme : public ISchemeUpdateSink, public Singleton<CMyFeatureScheme>
{
public:
    CMyFeatureScheme(void);
    virtual ~CMyFeatureScheme(void);

    // 释放配置数据
    void Close(void);

    // 载入配置
    bool LoadScheme();

private:
    // ISchemeUpdateSink接口实现
    // CSV配置载入时通知
    virtual bool OnSchemeLoad(ICSVReader* pCSVReader, const tchar* szFileName) override;

    // XML配置载入时通知
    virtual bool OnSchemeLoad(TiXmlDocument* pTiXmlDocument, const tchar* szFileName) override;

    // 配置动态更新时通知
    virtual bool OnSchemeUpdate(ICSVReader* pCSVReader, const tchar* szFileName) override;

    // 配置动态更新时通知
    virtual bool OnSchemeUpdate(TiXmlDocument* pTiXmlDocument, const tchar* szFileName) override;

private:
    // 读取配置
    bool OnReadMyFeatureScheme(ICSVReader* pCSVReader);

private:

};

#endif // _MYFEATURE_SCHEME_H_
```

### 2.8 配置实现源文件 (Src/MyFeatureScheme.cpp)

```cpp
/************************************************************************************************
** 文件名:  Server/MyFeatureServer/Src/MyFeatureScheme.cpp
** 版  权:  (C) 深圳冰川网络技术有限公司
** 创建人:  Your Name
** 日  期:  YYYY-MM-DD HH:MM
** 描  述:  MyFeature配置管理
***********************************************************************************************/
#include "stdafx.h"
#include "MyFeatureScheme.h"

CMyFeatureScheme::CMyFeatureScheme(void)
{
}

CMyFeatureScheme::~CMyFeatureScheme(void)
{
}

void CMyFeatureScheme::Close(void)
{
}

bool CMyFeatureScheme::LoadScheme()
{
    ISchemeEngine* pSchemeEngine = gZoneServiceProvider->GetSchemeEngine();
    if (pSchemeEngine == NULL)
    {
        ErrorLn(0, _NGT("获取SchemeEngine失败"));
        return false;
    }

    // 加载配置文件
    if (!pSchemeEngine->LoadScheme(MYFEATURE_CONFIG_FILE_NAME, (ISchemeUpdateSink *)this, true))
    {
        ErrorLn(0, _NGT("加载配置文件失败。文件名 = ") << MYFEATURE_CONFIG_FILE_NAME);
        return false;
    }

    return true;
}

bool CMyFeatureScheme::OnSchemeLoad(ICSVReader* pCSVReader, const tchar* szFileName)
{
    if (pCSVReader == NULL || szFileName == NULL)
    {
        return false;
    }

    // 根据文件名分发到对应的读取函数
    if (_tcsicmp(szFileName, MYFEATURE_CONFIG_FILE_NAME) == 0)
    {
        return OnReadMyFeatureScheme(pCSVReader);
    }

    return false;
}

bool CMyFeatureScheme::OnSchemeLoad(TiXmlDocument* pTiXmlDocument, const tchar* szFileName)
{
    // 如果需要支持XML配置，在这里实现
    return false;
}

bool CMyFeatureScheme::OnSchemeUpdate(ICSVReader* pCSVReader, const tchar* szFileName)
{
    return OnSchemeLoad(pCSVReader, szFileName);
}

bool CMyFeatureScheme::OnSchemeUpdate(TiXmlDocument* pTiXmlDocument, const tchar* szFileName)
{
    return OnSchemeLoad(pTiXmlDocument, szFileName);
}

bool CMyFeatureScheme::OnReadMyFeatureScheme(ICSVReader* pCSVReader)
{
    if (pCSVReader == NULL)
    {
        return false;
    }

    return true;
}

```


**关键说明**:
- 公共接口文件中包含部件接口 `IMyFeaturePart` 和服务器接口 `IMyFeatureServer`
- 服务器实现继承 `IMyFeatureServer` 和 `IMessageHandler`
- 部件实现继承 `IMyFeaturePart` 和 `IEntityPart`
- 使用全局指针 `g_pMyFeatureServer` 方便其他模块访问
- 相关数据库结构和配置结构放在 `MyFeatureDef.h` 文件中
- 参考现有服务器的实现模式，保持代码风格一致

**特别注意**: 所有 `.cpp` 源文件必须以 `#include "stdafx.h"` 开头，否则会导致编译错误

## 步骤3: 在ZoneServiceProvider中注册

需要在3个文件中进行修改：ZoneServiceProvider.h（接口声明）、IZoneServiceProvider.h（接口定义）和 ZoneServiceProvider.cpp（实现）。

### 3.1 修改 IZoneServiceProvider.h

在 `Server/ZoneServer/Include/IZoneServiceProvider.h` 中添加接口声明：

```cpp
// 在接口类中添加服务获取方法
class IZoneServiceProvider {
public:
    // 取得MyFeature服务器
    virtual IMyFeatureServer* GetMyFeatureServer(void) = NULL;
};
```

### 3.2 修改 ZoneServiceProvider.h

在 `Server/ZoneServer/Src/ZoneServiceProvider.h` 中进行以下修改：

**3.2.1 添加头文件包含**
```cpp
// 在文件顶部的include部分添加
#include "../MyFeatureServer/Include/IMyFeatureServer.h"
```

**3.2.2 声明成员变量**
```cpp
class CZoneServiceProvider : public IZoneServiceProvider, ...
{
private:
    // 在成员变量区域添加
    IMyFeatureServer*   m_pMyFeatureServer;

    // ... 其他成员变量
};
```

**3.2.3 声明获取方法**
```cpp
public:
    // 取得MyFeature服务器
    virtual IMyFeatureServer* GetMyFeatureServer(void) override;

    // ... 其他方法声明
};
```

### 3.3 修改 ZoneServiceProvider.cpp

在 `Server/ZoneServer/Src/ZoneServiceProvider.cpp` 中进行以下修改：

**3.3.1 构造函数初始化**
```cpp
CZoneServiceProvider::CZoneServiceProvider()
    : ...
    , m_pMyFeatureServer(nullptr)  // 添加成员变量初始化
{
    // 或者初始化列表中添加后，也可以在构造函数体中初始化
    m_pMyFeatureServer = nullptr;
}
```

**3.3.2 创建服务器实例**
```cpp
// 在 LaunchService() 或相关初始化函数中创建服务器
// 注意：新增模块添加在 "新增模块只能加在上面" 注释的上方

// MyFeature服务器
TraceLn(ModuleNone, _NGT(">>>>>>>>>>>>>>>>>>>>>>>>开始创建MyFeature服务器...>>>>>>>>>>>>>>>>>>>>>>>>>>>>>"));
m_pMyFeatureServer = CreateMyFeatureServerProc();
if (m_pMyFeatureServer == nullptr)
{
    ErrorLn(ModuleNone, _NGT("创建MyFeature服务器失败..."));
    return false;
}
TraceLn(ModuleNone, _NGT(">>>>>>>>>>>>>>>>>>>>>>>>>>创建MyFeature服务器成功...>>>>>>>>>>>>>>>>>>>>>>>>>>>"));
```

**3.3.3 释放服务器实例**
```cpp
// 在ReleaseService() 或相关释放函数中释放服务器
// 注意：新增模块添加在 "新增模块只能加在上面" 注释的上方

// MyFeature系统
SAFE_RELEASE(m_pMyFeatureServer);
CALCULATE_RELEASEMODULE(_NGT("MyFeature服务器"));
```

**3.3.4 实现获取方法**
```cpp
// 取得MyFeature服务器
IMyFeatureServer* CZoneServiceProvider::GetMyFeatureServer(void)
{
    return m_pMyFeatureServer;
}
```

### 关键注意事项

1. **新增模块位置约束**：在 `LaunchService()` 和 `ReleaseService()` 函数中，新增模块必须添加在 "新增模块只能加在上面" 注释的上方

2. **初始化顺序**：在构造函数中必须初始化成员变量为 `nullptr`

3. **错误处理**：创建服务器后必须检查返回值是否为空

4. **日志输出**：使用 `TraceLn` 和 `ErrorLn` 记录创建状态，便于调试

5. **宏定义**：确保 `CreateMyFeatureServerProc` 宏已在 `IMyFeatureServer.h` 中正确定义

### 使用示例

注册完成后，可以在其他模块中通过全局指针访问服务：

```cpp
// 获取MyFeature服务器
IMyFeatureServer* pFeatureServer = gZoneServiceProvider->GetMyFeatureServer();

// 创建部件
IMyFeaturePart* pFeaturePart = pFeatureServer->CreateMyFeaturePart();

// 访问其他服务功能
// ...
```

## 步骤4: 创建项目文件

### 4.1 创建 vcxproj 项目文件

在 `Server/MyFeatureServer/Build/` 目录下创建 `MyFeatureServer.vcxproj` 文件:

```xml
<?xml version="1.0" encoding="utf-8"?>
<Project DefaultTargets="Build" ToolsVersion="14.0" xmlns="http://schemas.microsoft.com/developer/msbuild/2003">
  <ItemGroup Label="ProjectConfigurations">
    <ProjectConfiguration Include="Release|Win32">
      <Configuration>Release</Configuration>
      <Platform>Win32</Platform>
    </ProjectConfiguration>
  </ItemGroup>

  <PropertyGroup Label="Globals">
    <ProjectGuid>{YOUR_GUID_HERE}</ProjectGuid>
    <Keyword>Win32Proj</Keyword>
    <RootNamespace>MyFeatureServer</RootNamespace>
  </PropertyGroup>

  <Import Project="$(VCTargetsPath)\Microsoft.Cpp.Default.props" />
  <PropertyGroup Condition="'$(Configuration)|$(Platform)'=='Release|Win32'" Label="Configuration">
    <ConfigurationType>DynamicLibrary</ConfigurationType>
    <PlatformToolset>v140</PlatformToolset>
    <CharacterSet>Unicode</CharacterSet>
    <WholeProgramOptimization>false</WholeProgramOptimization>
  </PropertyGroup>

  <Import Project="$(VCTargetsPath)\Microsoft.Cpp.props" />
  <ImportGroup Label="ExtensionSettings">
  </ImportGroup>

  <ItemGroup>
    <Filter Include="Common">
      <UniqueIdentifier>{42faa30e-12dc-4168-816d-b4998e06b826}</UniqueIdentifier>
    </Filter>
    <Filter Include="Interface">
      <UniqueIdentifier>{4f801624-f032-4918-9fb0-eff7c1fd4f47}</UniqueIdentifier>
    </Filter>
    <Filter Include="SchemeFile">
      <UniqueIdentifier>{3241e04d-4518-4543-a035-d70b67650bb0}</UniqueIdentifier>
    </Filter>
    <Filter Include="SourceFile">
      <UniqueIdentifier>{5a376f9d-3b52-49dd-8272-c7858e32241e}</UniqueIdentifier>
    </Filter>
  </ItemGroup>

  <PropertyGroup Label="UserMacros" />

  <PropertyGroup Condition="'$(Configuration)|$(Platform)'=='Release|Win32'">
    <OutDir>$(SolutionDir)..\Bin\Server\</OutDir>
    <IntDir>$(Configuration)\</IntDir>
  </PropertyGroup>

  <ItemDefinitionGroup Condition="'$(Configuration)|$(Platform)'=='Release|Win32'">
    <ClCompile>
      <PrecompiledHeader>Use</PrecompiledHeader>
      <WarningLevel>Level3</WarningLevel>
      <Optimization>MaxSpeed</Optimization>
      <FunctionLevelLinking>true</FunctionLevelLinking>
      <IntrinsicFunctions>true</IntrinsicFunctions>
      <AdditionalIncludeDirectories>../Include;../Src;../../../Common;../../Common;../../../CommonMsg;../../ZoneServer/Include;../../ZoneManager/Include;../../EntityServer/Include;../../FacadeServer/Include;../../ShareServer/Include;../../../Cluster/DBEngine/Include;../../../Base/Base/Include;../../../Base/SchemeEngine/Include;%(AdditionalIncludeDirectories)</AdditionalIncludeDirectories>
      <PreprocessorDefinitions>WIN32;NDEBUG;_WINDOWS;_USRDLL;MYFEATURESERVER_EXPORTS;%(PreprocessorDefinitions)</PreprocessorDefinitions>
      <RuntimeLibrary>MultiThreadedDLL</RuntimeLibrary>
      <ExceptionHandling>Async</ExceptionHandling>
      <RuntimeTypeInfo>true</RuntimeTypeInfo>
      <DebugInformationFormat>ProgramDatabase</DebugInformationFormat>
      <DisableSpecificWarnings>4996;%(DisableSpecificWarnings)</DisableSpecificWarnings>
    </ClCompile>
    <Link>
      <SubSystem>Windows</SubSystem>
      <GenerateDebugInformation>true</GenerateDebugInformation>
      <EnableCOMDATFolding>true</EnableCOMDATFolding>
      <OptimizeReferences>true</OptimizeReferences>
      <ImportLibrary>$(OutDir)..\Lib\$(TargetName).lib</ImportLibrary>
      <AdditionalLibraryDirectories>../../../Dependence/Lib;../../../Lib;%(AdditionalLibraryDirectories)</AdditionalLibraryDirectories>
      <TargetMachine>MachineX86</TargetMachine>
      <LargeAddressAware>true</LargeAddressAware>
    </Link>
  </ItemDefinitionGroup>

  <ItemGroup>
    <ClInclude Include="..\Src\stdafx.h">
      <Filter>Common</Filter>
    </ClInclude>
    <ClInclude Include="..\..\..\CommonMsg\MyFeatureDef.h">
      <Filter>Common</Filter>
    </ClInclude>
    <ClInclude Include="..\Include\IMyFeatureServer.h">
      <Filter>Interface</Filter>
    </ClInclude>
    <ClInclude Include="..\Src\MyFeatureServer.h">
      <Filter>SourceFile</Filter>
    </ClInclude>
    <ClInclude Include="..\Src\MyFeaturePart.h">
      <Filter>SourceFile</Filter>
    </ClInclude>
    <ClInclude Include="..\Src\MyFeatureScheme.h">
      <Filter>SchemeFile</Filter>
    </ClInclude>
  </ItemGroup>

  <ItemGroup>
    <ClCompile Include="..\Src\stdafx.cpp">
      <PrecompiledHeader Condition="'$(Configuration)|$(Platform)'=='Release|Win32'">Create</PrecompiledHeader>
      <Filter>Common</Filter>
    </ClCompile>
    <ClCompile Include="..\Src\MyFeatureServer.cpp">
      <Filter>SourceFile</Filter>
    </ClCompile>
    <ClCompile Include="..\Src\MyFeaturePart.cpp">
      <Filter>SourceFile</Filter>
    </ClCompile>
    <ClCompile Include="..\Src\MyFeatureScheme.cpp">
      <Filter>SchemeFile</Filter>
    </ClCompile>
  </ItemGroup>

  <Import Project="$(VCTargetsPath)\Microsoft.Cpp.targets" />
  <ImportGroup Label="ExtensionTargets">
  </ImportGroup>
</Project>
```

**注意**: 将 `{YOUR_GUID_HERE}` 替换为实际的GUID,可以通过以下方式生成:
- PowerShell: `[guid]::NewGuid().ToString().ToUpper()`
- Visual Studio: 工具 > 创建 GUID

### 4.2 创建 vcxproj.filters 筛选器文件

为了在Visual Studio中更好地组织文件结构,需要创建 `.vcxproj.filters` 文件。在 `Server/MyFeatureServer/Build/` 目录下创建 `MyFeatureServer.vcxproj.filters` 文件:

```xml
<?xml version="1.0" encoding="utf-8"?>
<Project ToolsVersion="4.0" xmlns="http://schemas.microsoft.com/developer/msbuild/2003">
  <ItemGroup>
    <Filter Include="Common">
      <UniqueIdentifier>{42faa30e-12dc-4168-816d-b4998e06b826}</UniqueIdentifier>
    </Filter>
    <Filter Include="Interface">
      <UniqueIdentifier>{4f801624-f032-4918-9fb0-eff7c1fd4f47}</UniqueIdentifier>
    </Filter>
    <Filter Include="SchemeFile">
      <UniqueIdentifier>{3241e04d-4518-4543-a035-d70b67650bb0}</UniqueIdentifier>
    </Filter>
    <Filter Include="SourceFile">
      <UniqueIdentifier>{5a376f9d-3b52-49dd-8272-c7858e32241e}</UniqueIdentifier>
    </Filter>
  </ItemGroup>
  <ItemGroup>
    <ClInclude Include="..\Src\stdafx.h">
      <Filter>Common</Filter>
    </ClInclude>
    <ClInclude Include="..\..\..\CommonMsg\MyFeatureDef.h">
      <Filter>Common</Filter>
    </ClInclude>
    <ClInclude Include="..\Include\IMyFeatureServer.h">
      <Filter>Interface</Filter>
    </ClInclude>
    <ClInclude Include="..\Src\MyFeatureScheme.h">
      <Filter>SchemeFile</Filter>
    </ClInclude>
    <ClInclude Include="..\Src\MyFeaturePart.h">
      <Filter>SourceFile</Filter>
    </ClInclude>
    <ClInclude Include="..\Src\MyFeatureServer.h">
      <Filter>SourceFile</Filter>
    </ClInclude>
  </ItemGroup>
  <ItemGroup>
    <ClCompile Include="..\Src\stdafx.cpp">
      <Filter>Common</Filter>
    </ClCompile>
    <ClCompile Include="..\Src\MyFeatureScheme.cpp">
      <Filter>SchemeFile</Filter>
    </ClCompile>
    <ClCompile Include="..\Src\MyFeaturePart.cpp">
      <Filter>SourceFile</Filter>
    </ClCompile>
    <ClCompile Include="..\Src\MyFeatureServer.cpp">
      <Filter>SourceFile</Filter>
    </ClCompile>
  </ItemGroup>
</Project>
```

**筛选器说明**:
- **Common**: 公共文件(stdafx.h, MyFeatureDef.h)
- **Interface**: 接口文件(IMyFeatureServer.h)
- **SchemeFile**: 配置文件(MyFeatureScheme.h/cpp)
- **SourceFile**: 源文件(MyFeatureServer.h/cpp, MyFeaturePart.h/cpp)

**注意**: 每个Filter的 `UniqueIdentifier` 可以保持不变,它们是用于Visual Studio内部标识的GUID。

### 4.3 更新vcxproj文件

在 `MyFeatureServer.vcxproj` 文件中添加筛选器文件的引用(在ImportGroup之前):

```xml
  <ItemGroup>
    <Filter Include="Common">
      <UniqueIdentifier>{42faa30e-12dc-4168-816d-b4998e06b826}</UniqueIdentifier>
    </Filter>
    <Filter Include="Interface">
      <UniqueIdentifier>{4f801624-f032-4918-9fb0-eff7c1fd4f47}</UniqueIdentifier>
    </Filter>
    <Filter Include="SchemeFile">
      <UniqueIdentifier>{3241e04d-4518-4543-a035-d70b67650bb0}</UniqueIdentifier>
    </Filter>
    <Filter Include="SourceFile">
      <UniqueIdentifier>{5a376f9d-3b52-49dd-8272-c7858e32241e}</UniqueIdentifier>
    </Filter>
  </ItemGroup>

  <ItemGroup>
    <ClInclude Include="..\Src\stdafx.h">
      <Filter>Common</Filter>
    </ClInclude>
    <ClInclude Include="..\..\..\CommonMsg\MyFeatureDef.h">
      <Filter>Common</Filter>
    </ClInclude>
    <ClInclude Include="..\Include\IMyFeatureServer.h">
      <Filter>Interface</Filter>
    </ClInclude>
    <ClInclude Include="..\Src\MyFeatureServer.h">
      <Filter>SourceFile</Filter>
    </ClInclude>
    <ClInclude Include="..\Src\MyFeaturePart.h">
      <Filter>SourceFile</Filter>
    </ClInclude>
    <ClInclude Include="..\Src\MyFeatureScheme.h">
      <Filter>SchemeFile</Filter>
    </ClInclude>
  </ItemGroup>

  <ItemGroup>
    <ClCompile Include="..\Src\stdafx.cpp">
      <Filter>Common</Filter>
    </ClCompile>
    <ClCompile Include="..\Src\MyFeatureServer.cpp">
      <Filter>SourceFile</Filter>
    </ClCompile>
    <ClCompile Include="..\Src\MyFeaturePart.cpp">
      <Filter>SourceFile</Filter>
    </ClCompile>
    <ClCompile Include="..\Src\MyFeatureScheme.cpp">
      <Filter>SchemeFile</Filter>
    </ClCompile>
  </ItemGroup>
```

### 4.4 参考

可以参考现有的项目文件,如 `ManualServer.vcxproj` 和 `ManualServer.vcxproj.filters` 的实现。

### 4.5 文件筛选效果

创建 `.vcxproj.filters` 文件后,Visual Studio中的文件将按以下方式组织:

```
MyFeatureServer
├── Common
│   ├── stdafx.h
│   └── stdafx.cpp
├── Interface
│   └── IMyFeatureServer.h
├── SchemeFile
│   ├── MyFeatureScheme.h
│   └── MyFeatureScheme.cpp
└── SourceFile
    ├── MyFeatureServer.h
    ├── MyFeatureServer.cpp
    ├── MyFeaturePart.h
    └── MyFeaturePart.cpp
```

这样的结构更加清晰,便于管理和查找文件。

## 步骤5: 更新解决方案

### 5.1 添加项目到解决方案

在 `Server/Server.sln` 文件中添加项目引用。找到合适的位置(如ManualServer之后)添加:

```text
Project("{8BC9CEB8-8B4A-11D0-8D11-00A0C91BC942}") = "MyFeatureServer", "MyFeatureServer\Build\MyFeatureServer.vcxproj", "{YOUR_GUID_HERE}"
EndProject
```

### 5.2 添加项目配置

在解决方案文件的全局配置部分添加项目配置(在ManualServer配置之后):

```text
{YOUR_GUID_HERE}.Debug|Win32.ActiveCfg = Release|Win32
{YOUR_GUID_HERE}.Debug|Win32.Build.0 = Release|Win32
{YOUR_GUID_HERE}.Debug|x64.ActiveCfg = Release|Win32
{YOUR_GUID_HERE}.Debug|x64.Build.0 = Release|Win32
{YOUR_GUID_HERE}.Release|Win32.ActiveCfg = Release|Win32
{YOUR_GUID_HERE}.Release|Win32.Build.0 = Release|Win32
{YOUR_GUID_HERE}.Release|x64.ActiveCfg = Release|Win32
{YOUR_GUID_HERE}.Release|x64.Build.0 = Release|Win32
{YOUR_GUID_HERE}.UniRelease|Win32.ActiveCfg = Release|Win32
{YOUR_GUID_HERE}.UniRelease|Win32.Build.0 = Release|Win32
{YOUR_GUID_HERE}.UniRelease|x64.ActiveCfg = Release|Win32
{YOUR_GUID_HERE}.UniRelease|x64.Build.0 = Release|Win32
```

## 步骤6: 构建测试

### 6.1 执行构建命令

```cmd
cd d:\LW20170101\Bat
_buildserver.bat Release
```

### 6.2 验证输出

构建成功后,检查以下文件是否正确生成:
- `Bin/Server/MyFeatureServer.dll` - 动态链接库
- `Lib/MyFeatureServer.lib` - 导入库

## 关键配置检查清单

### ⚠️ 必须检查的配置项

在新增服务器模块时，以下配置项**必须**正确设置，否则会导致严重的编译错误或运行时问题：

### 1. 字符集配置（Critical）

**必须**设置为 `Unicode`，与其他项目保持一致！

```xml
<!-- 在 .vcxproj 文件中 -->
<CharacterSet>Unicode</CharacterSet>
```

**错误示例**：
```xml
<CharacterSet>MultiByte</CharacterSet>  <!-- 错误！会导致结构体大小不匹配 -->
```

### 2. 文件编码问题（Critical）

**问题描述**：如果源文件中包含中文注释，而文件不是 UTF-8 BOM 格式，会导致编译报错（C4819/C4828 警告）。

**解决方案**（二选一）：

**方案一：使用 UTF-8 BOM 格式保存文件（推荐）**

所有源文件（`.cpp`、`.h`）必须保存为 **UTF-8 with BOM** 格式：
- Visual Studio: 文件 → 高级保存选项 → 编码选择 "Unicode (UTF-8 带签名) - 代码页 65001"
- Notepad++: 编码 → 转为 UTF-8-BOM
- VS Code: 右下角选择编码 → Reopen with Encoding → UTF-8 with BOM

**方案二：添加 /utf-8 编译选项**

在 `.vcxproj` 文件中添加编译选项：

```xml
<ClCompile>
  <AdditionalOptions>/utf-8 %(AdditionalOptions)</AdditionalOptions>
  <!-- 其他配置... -->
</ClCompile>
```

**推荐使用方案一**，因为：
- 不需要修改项目配置
- 文件编码明确，不会有歧义
- 在不同开发环境下都能正确识别

### 3. #pragma pack 对齐（Critical）

定义数据结构的头文件（`CommonMsg/xxxDef.h`）必须正确处理 pack 对齐：

```cpp
#include "Common.h"
#include "DGlobalMacro.h"
#pragma pack(push, 1)
// ... 数据结构定义 ...
#pragma pack(pop)
```

**禁止**：
- 使用 `#pragma pack()` 恢复（这会重置为默认值，而不是恢复之前的状态）
- 在 push 之前包含会修改 pack 值的头文件

### 4. Scheme 类规范

配置管理类（`xxxScheme.h`）必须：

1. **包含 Singleton.h 头文件**：
```cpp
#include "Singleton.h"  // 必须包含！
```

2. **继承 Singleton 模板**：
```cpp
class CMyFeatureScheme : public ISchemeUpdateSink, public Singleton<CMyFeatureScheme>
```

3. **使用正确的方法获取单例**：
```cpp
CMyFeatureScheme::getInstance().LoadScheme();  // 正确
CMyFeatureScheme::getInstancePtr()->Close();   // 正确（返回指针）
// CMyFeatureScheme::Instance()                 // 错误！没有此方法
```

### 5. 预编译头文件包含顺序

`stdafx.h` 的包含顺序很重要：

```cpp
// 1. 系统头文件
#include <windows.h>

// 2. 基础库
#include "Base.h"
#include "Api.h"

// 3. 公共定义（这些可能设置 pack）
#include "DGlobalGame.h"
#include "IGameDatabaseDef.h"

// 4. 实体服务器（包含 XXBufDef.h 等）
#include "IEntityServer.h"

// 5. 本模块接口（依赖前面的定义）
#include "IMyFeatureServer.h"
```

## 常见问题

### 1. 编译错误: 无法找到头文件

**现象**: 提示找不到 `IMyFeatureServer.h` 等头文件

**原因**: 头文件路径未正确配置

**解决方法**:
- 检查 `stdafx.h` 中是否正确包含了 `#include "IMyFeatureServer.h"`
- 确认头文件路径是否正确: `Server/MyFeatureServer/Include/`

### 2. 编译错误: C4819/C4828 编码警告

**现象**:
```
warning C4819: 该文件包含不能在当前代码页(936)中表示的字符。请将该文件保存为 Unicode 格式以防止数据丢失
warning C4828: 文件包含无效字符(0x??)。可能是因为文件编码不是 UTF-8
```

**原因**: 源文件包含中文注释，但文件编码不是 UTF-8 BOM 格式

**解决方法**（二选一）:
1. **推荐**：将文件保存为 UTF-8 with BOM 格式
   - Visual Studio: 文件 → 高级保存选项 → 选择 "Unicode (UTF-8 带签名)"
   - 或使用 Notepad++ 转换编码
2. 在项目配置中添加 `/utf-8` 编译选项

### 3. 链接错误: 无法解析外部符号

**现象**: 提示 `CreateMyFeatureServerProc` 无法解析

**原因**:
- `IMyFeatureServer.h` 中宏定义不正确
- 项目未正确设置为导出DLL

**解决方法**:
- 检查 `IMyFeatureServer.h` 中的宏定义是否正确
- 确认项目类型设置为"动态链接库"

### 4. 运行时错误: 创建服务器失败

**现象**: ZoneServer启动时提示"创建MyFeature服务器失败"

**原因**:
- 模块ID未正确定义
- DLL未正确加载

**解决方法**:
- 检查 `DGlobalGameMsg.h` 中是否添加了 `MSG_MODULEID_MYFEATURE`
- 检查 `DEntityProp.h` 中是否添加了 `ENTITYPART_PERSON_MYFEATURE`
- 确认 `ZoneServiceProvider.cpp` 中正确调用了 `CreateMyFeatureServerProc()`

### 5. 编译错误: struct size mismatch（静态断言失败）

**现象**:
```
error C2338: struct size mismatch
```

**原因**:
- `#pragma pack` 使用不正确
- 头文件包含顺序错误导致结构体对齐不一致
- 字符集配置不一致（Unicode vs MultiByte）

**解决方法**:
1. 检查 `CommonMsg/xxxDef.h` 中是否正确使用 `#pragma pack(push, 1)` / `#pragma pack(pop)`
2. 检查项目字符集配置是否为 `Unicode`
3. 检查 `stdafx.h` 包含顺序是否正确

### 6. 编译错误: 未声明的标识符

**现象**: 提示某些枚举值、宏定义或接口方法未声明

**原因**: 违反了"先定义后使用"原则

**解决方法**:
按照以下顺序操作：
1. 在对应的定义文件中添加定义（如 `Common/OssLogDef.h`、`CommonMsg/*Def.h`）
2. 在代码中使用该标识符
3. 重新编译

### 7. 命名规范

- **服务器类**: `CMyFeatureServer`
- **接口**: `IMyFeatureServer`
- **部件类**: `CMyFeaturePart`
- **配置类**: `CMyFeatureScheme`
- **全局指针**: `g_pMyFeatureServer`
- **宏**: `MSG_MODULEID_MYFEATURE`, `ENTITYPART_PERSON_MYFEATURE`

### 8. GUID生成

在Windows上可以通过以下方式生成GUID:

**PowerShell**:
```powershell
[guid]::NewGuid().ToString().ToUpper()
```

**在线工具**: 访问 https://www.guidgen.com/

**Visual Studio**: 工具 > 创建 GUID

### 9. 文件位置检查清单

新增模块后,确保以下文件都存在:
- [ ] `CommonMsg/MyFeatureDef.h`
- [ ] `Server/MyFeatureServer/Include/IMyFeatureServer.h`
- [ ] `Server/MyFeatureServer/Src/stdafx.h`
- [ ] `Server/MyFeatureServer/Src/stdafx.cpp`
- [ ] `Server/MyFeatureServer/Src/MyFeatureServer.h`
- [ ] `Server/MyFeatureServer/Src/MyFeatureServer.cpp`
- [ ] `Server/MyFeatureServer/Src/MyFeaturePart.h`
- [ ] `Server/MyFeatureServer/Src/MyFeaturePart.cpp`
- [ ] `Server/MyFeatureServer/Src/MyFeatureScheme.h`
- [ ] `Server/MyFeatureServer/Src/MyFeatureScheme.cpp`
- [ ] `Server/MyFeatureServer/Build/MyFeatureServer.vcxproj`
- [ ] `Server/MyFeatureServer/Build/MyFeatureServer.vcxproj.filters`

### 10. 文件编码检查（重要）

**所有源文件必须保存为 UTF-8 with BOM 格式！**

**检查方法**：
1. 用 Visual Studio 打开文件
2. 文件 → 高级保存选项
3. 确认编码为 "Unicode (UTF-8 带签名) - 代码页 65001"

**批量转换脚本**（PowerShell）：
```powershell
# 转换单个文件为 UTF-8 BOM
$content = Get-Content -Path "文件路径" -Encoding UTF8
[System.IO.File]::WriteAllText("文件路径", $content, [System.Text.UTF8Encoding]::new($true))

# 批量转换目录下所有 .cpp 和 .h 文件
$files = Get-ChildItem -Path "Server/MyFeatureServer" -Include *.cpp,*.h -Recurse
foreach ($file in $files) {
    $content = Get-Content -Path $file.FullName -Encoding UTF8
    [System.IO.File]::WriteAllText($file.FullName, $content, [System.Text.UTF8Encoding]::new($true))
    Write-Host "Converted: $($file.FullName)"
}
```

**为什么必须使用 UTF-8 BOM**：
1. 避免编译器将中文注释误解为 GBK 编码
2. 避免字符在编译时被错误转换
3. 确保在不同开发环境下显示一致

### 11. 代码提交前检查

- [ ] 所有文件已创建
- [ ] 所有源文件保存为 UTF-8 with BOM 格式
- [ ] ModuleID和PartID已添加
- [ ] ZoneServiceProvider已正确注册
- [ ] 项目文件已添加到解决方案
- [ ] 项目字符集配置为 Unicode
- [ ] #pragma pack 使用正确（push/pop 配对）
- [ ] Scheme 类包含 Singleton.h 并使用 getInstance()
- [ ] 代码编译通过
- [ ] 代码风格符合项目规范
- [ ] 注释完整清晰

## 参考项目

新增模块时，建议参考以下项目的配置和实现：

| 项目名 | 说明 |
|--------|------|
| `CustomBroadcastServer` | 完整的功能模块示例，配置规范 |
| `ManualServer` | 简单模块示例 |
| `PetServer` | 宠物系统，包含复杂逻辑 |
| `SkillServer` | 技能系统，包含配置热更新 |

**对比要点**：
- CharacterSet 是否为 Unicode
- #pragma pack 使用是否正确
- Singleton 使用是否正确
- 头文件包含顺序是否正确
