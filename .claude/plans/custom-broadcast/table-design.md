# CustomBroadcast表设计说明

## 概述

定制广播系统采用三张表的设计：

1. **CustomBroadcast.csv** - 广播类型基础配置表
2. **CustomBroadcastAttrGroup.csv** - 属性组等级区间配置表（支持等差值计算）
3. **CustomBroadcastSuit.csv** - 套装收集属性配置表

## 表结构详解

### 1. CustomBroadcast.csv - 广播类型配置表

#### 表结构

| 字段名 | 中文名 | 类型 | 主键 | 说明 | 示例 |
|--------|--------|------|------|------|------|
| dwGroupID | 广播组ID | int | 第1主键 | 广播分组，需加#$标记 | 1=基础广播组 |
| dwTypeID | 广播类型ID | int | 第2主键 | 具体广播类型，只需(key)标记 | 1=登录广播 |
| szTypeName | 广播类型名称 | string | - | 显示名称 | "登录广播" |
| dwAttrGroupID | 属性组ID | int | - | 关联属性组表 | 101 |
| nCostItemID | 消耗道具ID | int | - | 升级消耗的道具ID | 10001 |
| nCostItemNum | 消耗道具数量 | int | - | 升级消耗的道具数量 | 10 |
| nAddCustomTimes | 增加自定义次数 | int | - | 每次升级增加的自定义次数 | 1 |
| nContentLength | 自定义内容长度 | int | - | 自定义广播内容的最大长度 | 256 |
| szDefaultFormat | 默认广播文字格式 | string | - | 广播格式模板（支持变量替换） | "【%name%(Lv.%level)】登录游戏，欢迎归来！" |
| szDefaultContent | 默认广播文字内容 | string | - | 默认的广播内容 | "【%name%(Lv.%level)】登录游戏，欢迎归来！" |

#### 设计特点

- **复合主键**: `(dwGroupID, dwTypeID)` 唯一标识一个广播类型
- **主键标记规范**:
  - 第1个主键字段: `#$dwGroupID(key)` （需加#$前缀）
  - 第2个主键字段: `dwTypeID(key)` （只需(key)标记，不需要#）
- **属性组关联**: 通过 `dwAttrGroupID` 关联到属性组表，实现属性复用
- **变量替换**: `szDefaultFormat` 支持以下变量：
  - `%name%` - 玩家名称
  - `%level%` - 玩家等级
  - `%clan%` - 帮派名称
  - `%arg1%`, `%arg2%` ... - 动态参数

#### 示例数据

```
1,1,登录广播,101,10001,10,1,256,【%name%(Lv.%level)】登录游戏，欢迎归来！,【%name%(Lv.%level)】登录游戏，欢迎归来！
1,2,进图广播,102,10001,15,1,256,【%name%(Lv.%level)】进入了【%arg1%】,【%name%(Lv.%level)】进入了【地图】
```

### 2. CustomBroadcastAttrGroup.csv - 属性组等级区间配置表

#### 表结构

| 字段名 | 中文名 | 类型 | 主键 | 说明 | 示例 |
|--------|--------|------|------|------|------|
| dwAttrGroupID | 属性组ID | int | 第1主键 | 属性组标识，需加#$标记 | 101 |
| nLevelBegin | 等级开始 | int | 第2主键 | 区间起始等级，只需(key)标记 | 1 |
| nLevelEnd | 等级结束 | int | - | 区间结束等级 | 10 |
| PropValue1-6 | 属性1-6(类型;数值) | list;int | - | 起始等级的基础属性配置 | "22;10" |
| PropDelta1-6 | 属性1-6等差值 | list;int | - | 每级增加的属性值 | "22;10" |
| nPower | 战力值 | int | - | 起始等级的基础战力 | 125 |
| nPowerDelta | 战力等差值 | int | - | 每级增加的战力值 | 125 |

#### 设计特点

- **复合主键**: `(dwAttrGroupID, nLevelBegin)` 唯一标识一个等级区间配置
- **等级区间**: 使用 `nLevelBegin` 和 `nLevelEnd` 定义等级范围，减少配置行数
- **等差值计算**: 属性值和战力值支持等差值计算，自动算出每一级的实际数值
- **属性复用**: 多个广播类型可以共享同一个属性组ID
- **灵活配置**: 每个区间可以配置1-6种属性

#### 计算公式

```
某一级属性值 = 基础值 + (当前等级 - 等级开始) × 属性等差值
某一级战力值 = 基础战力 + (当前等级 - 等级开始) × 战力等差值

示例（属性组101，等级5）：
- 属性1 = 10 + (5-1) × 10 = 50
- 战力 = 125 + (5-1) × 125 = 625
```

#### 示例数据

```
101,1,10,22;10,49;5,26;50,27;10,,,,22;10,49;5,26;50,27;10,,,,125,125
102,1,10,22;15,49;8,26;75,27;15,,,,22;15,49;8,26;75,27;15,,,,187,187
```

### 3. CustomBroadcastSuit.csv - 套装收集属性配置表

#### 表结构

| 字段名 | 中文名 | 类型 | 主键 | 说明 | 示例 |
|--------|--------|------|------|------|------|
| dwGroupID | 广播组ID | int | 第1主键 | 广播分组，需加#$标记 | 1 |
| nCollectCount | 收集数量 | int | 第2主键 | 激活的广播数量 | 10 |
| PropValue1-4 | 属性1-4(类型;数值) | list;int | - | 属性配置 | "22;50" |

#### 设计特点

- **复合主键**: `(dwGroupID, nCollectCount)` 唯一标识一个套装属性配置
- **收集属性**: 当玩家激活一定数量的广播时，获得额外属性加成
- **套装效果**: 类似装备套装，激活数量越多，属性加成越多

#### 示例数据

```
1,10,22;50,49;30,26;20,27;10
1,20,22;100,49;60,26;40,27;20
```

## 数据关联关系

### 关联示例

```
CustomBroadcast表:
dwGroupID=1, dwTypeID=1, dwAttrGroupID=101  -> 登录广播

CustomBroadcastAttrGroup表:
dwAttrGroupID=101, nLevelBegin=1, nLevelEnd=10  -> 等级1-10的属性配置

CustomBroadcastSuit表:
dwGroupID=1, nCollectCount=10  -> 收集10个广播时的套装属性
```

### 属性计算流程

```
1. 获取广播类型的属性组ID (CustomBroadcast.dwAttrGroupID)
2. 根据属性组ID和当前等级，查找对应的等级区间配置
3. 使用等差值公式计算出该等级的实际属性值和战力值
4. 累加套装收集属性加成 (CustomBroadcastSuit)
```

## 代码实现说明

### 配置结构体

```cpp
// 广播子类型配置
struct SCustomBroadcastSubTypeScheme
{
    DWORD dwGroupID;              // 组ID
    DWORD dwTypeID;               // 子类型ID
    char szTypeName[64];          // 子类型名称
    DWORD dwAttrGroupID;          // 属性组ID
    DWORD dwLevelUpCostID;        // 升级消耗道具ID
    DWORD dwLevelUpCostCount;     // 升级消耗道具数量
    DWORD dwAddCustomTimes;       // 增加自定义次数
    DWORD dwContentLength;        // 自定义内容长度
    char szDefaultFormat[256];    // 默认广播文字格式
    char szDefaultContent[256];   // 默认广播文字内容
};

// 属性组等级区间配置
struct SCustomBroadcastAttrLevelScheme
{
    DWORD dwAttrGroupID;          // 属性组ID
    DWORD dwLevelBegin;           // 等级开始
    DWORD dwLevelEnd;             // 等级结束
    SCustomBroadcastAttrValue arrBaseAttrs[6];   // 基础属性值
    SCustomBroadcastAttrValue arrDeltaAttrs[6];  // 属性等差值
    DWORD dwBasePower;            // 基础战力值
    DWORD dwDeltaPower;           // 战力等差值
    
    // 获取指定等级的属性值
    bool GetAttrValue(DWORD dwLevel, DWORD dwAttrIndex, DWORD& dwOutType, DWORD& dwOutValue) const;
    
    // 获取指定等级的战力值
    bool GetPower(DWORD dwLevel, DWORD& dwOutPower) const;
};
```

### 接口方法

```cpp
// 获取子类型配置
const SCustomBroadcastSubTypeScheme* GetSubTypeScheme(DWORD dwGroupID, DWORD dwTypeID) const;

// 获取属性组等级配置(通过等级查找对应的区间配置)
const SCustomBroadcastAttrLevelScheme* GetAttrLevelScheme(DWORD dwAttrGroupID, DWORD dwLevel) const;

// 获取指定等级的属性值
bool GetAttrValue(DWORD dwAttrGroupID, DWORD dwLevel, DWORD dwAttrIndex, DWORD& dwOutType, DWORD& dwOutValue) const;

// 获取指定等级的战力值
bool GetPower(DWORD dwAttrGroupID, DWORD dwLevel, DWORD& dwOutPower) const;

// 获取套件配置
const SCustomBroadcastSuitScheme* GetSuitScheme(DWORD dwGroupID, DWORD dwCollectCount) const;
```

## 注意事项

1. **CSV表格式**: 字段内容不能包含英文逗号，否则会导致列解析错误
2. **等差值配置**: 当等级区间较大时，注意等差值不要过大，避免数值溢出
3. **属性类型**: 使用项目统一的属性类型定义（如22=攻击力，49=生命值等）
4. **主键唯一性**: 确保复合主键的组合在表中是唯一的
5. **等级区间连续性**: 同一属性组的等级区间应该连续且不重叠
