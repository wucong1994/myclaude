---
name: code-review
description: 每次修改或新增代码后必须自审——检查函数是否真实存在、接口调用是否正确、字段名是否与协议/CSV一致，禁止编造函数
---

# 代码自审检查清单

每次写完代码后，逐项检查以下内容，**不通过不提交**。

## 1. 函数/接口真实性

- 调用的每个函数必须在项目中**真实存在**，禁止凭记忆编造
- 不确定时用 Grep 搜索 `function Xxx:YourFunc` 或 `function Xxx.YourFunc` 确认
- 特别注意：
  - `GameHelp` 的函数（如 `GetGoodsColorName` vs `GetGoodsName`，哪个带颜色？）
  - `UIFunction` 的函数（如 `SetImageSprite` vs `LoadSprite`）
  - `IGame.XxxClient` 的接口（是否拼错模块名或函数名）

## 2. 字段名一致性

- CSV 字段名必须与第2行声明**完全一致**（大小写敏感）
- 协议字段名必须与 Part/结构体中的定义**完全一致**
- Lua 配置表字段名必须与 `Lua_CeHua/` 中的定义一致
- 不确定时读对应文件确认

## 3. 参数匹配

- 函数参数个数、顺序、类型必须与定义一致
- `GameHelp:GetPropDesc(propID, propValue, descID, bScheme, bGlobalPercentProp)` — 5个参数，顺序不能错
- `StrsCat(fmt, arg1, arg2, ...)` — 第一个参数是格式串
- `UIFunction.ShowRedDotImg(parentTransform, bShow)` — 第一个是 Transform 不是 GameObject
- `UIFunction.SetImageSprite(image, path, callback, refObj)` — 第一个是 Image 组件

## 4. 变量定义

- 使用的局部变量必须在之前有赋值，不能引用未定义变量
- 特别注意循环/条件分支中提前使用的变量（如 `nLevel` 必须在使用前赋值）

## 5. 生命周期正确性

- UIControl/UISubPanel 的 `Attach` 只调一次
- `Destroy()` 内部包含 `DestroyGameObject` + `OnDestroy`，不要拆开调
- `Show()`/`Hide()` 无特殊逻辑不重写
- **未重写 `Show`/`Hide` 时，使用 `self:Show()`/`self:Hide()` 而非 `UIWindow.Show(self, true)`/`UIWindow.Hide(self)`**，保持简洁一致
- **重写父类函数必须调用基类并透传参数**：`UIControl.Attach(self, obj)`、`UIControl.OnDestroy(self)`、`UIWindow.OnAttach(self, obj)`、`UIWindow.OnDestroy(self)`、`UIWindow.Show(self, true)` 等。注意 `OnAttach(obj)` 必须接收并透传 `obj` 参数，否则基类无法绑定 transform 和 Controls
- 场景已有节点直接 Attach，不克隆；克隆的节点用 `rkt.GResources.InstantiateGameObject`
- 非克隆节点 OnDestroy 时只置 nil，不调 `Destroy()`
- **Attach 中缓存的 C# 组件引用（GetComponent 结果等）必须在 OnDestroy 中同步置 nil**，缓存与清理作为一个原子操作完成，防止持有已销毁的 C# 对象

## 6. 复合条件语义审查

- 每个 `if` 中包含 `and`/`or` 组合的复合条件，必须能拆解为独立的业务触发原因
- 每个条件分支必须能用**一句业务语言**解释其含义（如"滚动完成→结束"），不能解释的说明语义混乱
- 禁止把**不相关的独立触发原因**嵌套进同一个 `and` 表达式凑覆盖率
- 正确做法：先列出所有独立的触发原因，分别写条件变量，最后用 `or` 组合
- 审查方式：对每个复合 `if`，遮住代码只看注释，问"这个分支因为什么原因进入？"——如果答案包含"并且"以外的"或者"，说明有多个独立原因，必须拆分
- **反面案例**：`nRemain <= 0 and (bScrollDone or bHasQueue)` — 把"滚动完成"和"时间到期打断"两个独立原因混在同一个 `and` 下，导致遗漏"滚动完成但时间未到"的场景

## 7. Lua end 匹配

- 多层嵌套（3层以上）的 `if`/`for`/`while`/`function` 必须从最内层开始逐个标注每个 `end` 对应的开头语句
- 超过 30 行或嵌套 3 层的函数，完成后做一次 end-matching 走读
- 确认 `end` 数量与 `if`/`for`/`while`/`function`（不含单行 `if-then-end`）数量一一匹配

## 8. 本地化规范

- UI 中文字符串必须用 `_GT()` 包裹
- CSV string 字段**不要**包 `_GT()`（转表时已处理）
- 拼接优先用 `StrsCat`，需格式化才用 `SPrintf`

## 9. UGUI 组件可用事件

- 绑定 UI 事件前必须确认该组件支持该事件类型，不得凭猜测绑定不存在的事件
- **Button**: `onClick`
- **Toggle**: `onValueChanged(bool isOn)` — 无 `onClick`，重复点击已选中项需设置 `ToggleGroup.allowSwitchOff = true` 才会触发 `isOn=false`
- **Slider**: `onValueChanged(float value)`
- **InputField**: `onValueChanged(string text)`, `onEndEdit(string text)`
- **Dropdown**: `onValueChanged(int index)`
- **ScrollRect**: `onValueChanged(Vector2 position)`
- **Scrollbar**: `onValueChanged(float value)`
- **禁止对 Toggle 绑定 onClick**、对 Button 绑定 onValueChanged 等不存在的事件组合
- 需要在 Toggle 上监听点击（而非值变化）时，用 `EventTrigger` 或 `IPointerClickHandler`，或利用 `allowSwitchOff` 配合 `onValueChanged`

## 10. nil 防空语义检查

- 每个 `data and X` 防空判断，必须确认 nil 在该业务中的含义：异常？未初始化？合法空状态？
- **服务端数据（Part 字段、协议返回、CSV 查询结果）为 nil 通常是合法业务状态**（未开启、未激活、未配置），不得机械地用 `data and X` 跳过
- 审查方式：对每个防空判断问"nil 时业务期望的行为是什么？"——如果 nil 应参与判断而非跳过，说明防空写法错误
- **反面案例**：`subtypeData and (dwLevel == 0)` — subtypeData 为 nil 表示未激活，恰好是要找的目标，但被 `and` 短路跳过了

## 11. 禁止事项

- **禁止编造函数**：不确定就搜，搜不到就问
- **禁止硬编码 CSV 数据值**作为查询参数
- **禁止 `UnityEngine.Object.Instantiate/Destroy`**，统一用 `rkt.GResources` 接口
- **禁止 `self.gameObject:SetActive()`** 替代 `Show()/Hide()`
- **禁止修改 AllProtocol.lua / ProtocolModuleActionMap.lua**（自动生成）
