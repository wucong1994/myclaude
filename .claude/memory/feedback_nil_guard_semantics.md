---
name: nil 防空不能代替业务语义分析
description: 写 nil 防空判断前必须先确认 nil 在业务中是否为合法状态，不得机械套用 data and X 模式跳过 nil
type: feedback
originSessionId: 87f99946-edef-4c25-98d4-178e4d5cff25
---
写条件判断时，禁止机械套用 `data and X` 防空模式。必须先列出变量的**完整取值空间**并标注每个值的业务含义，再决定如何处理。

**Why:** 在 RefreshOverviewTypeBtns 中查找未激活类型时，写了 `subtypeData and (dwLevel == 0)`。当 subtypeData 为 nil（Part 中无数据 = 完全未激活）时，条件短路为 false，导致未激活类型被跳过——恰好跳过了要找的目标。nil 在这个业务场景中是"未激活"的合法状态，不是需要防御的异常。

**How to apply:** 每次写 nil 防空判断前，先回答：
1. 这个值为 nil 时，业务含义是什么？（异常/未初始化/合法空状态）
2. nil 应该被跳过、还是作为有效分支处理？
3. 列出完整取值空间：nil / 默认值 / 正常值，逐个标注期望行为

对服务端下发的 Part 数据尤其注意：字段不存在（nil）通常表示"未开启/未激活"，属于正常业务状态。
