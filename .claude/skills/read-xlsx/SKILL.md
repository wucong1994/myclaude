---
name: read-xlsx
description: 读取 .xlsx Excel 文件内容，支持指定工作表、行列范围、输出格式（表格/CSV/JSON）
version: 1.0.0
author: Claude Code
tags:
  - xlsx
  - excel
  - config
  - data
  - read
---

# 读取 .xlsx Excel 文件

**触发规则：当用户要求读取、查看、分析任何 `.xlsx` 文件时，必须自动使用此技能。禁止使用 Read 工具直接读取 .xlsx 文件（二进制格式，Read 工具无法解析）。**

使用 Python + openpyxl 读取 .xlsx 文件内容，并以可读格式输出。

## 环境依赖

```
Python: 3.14.2（已安装）
openpyxl: 3.1.5（已安装）
路径: C:\Users\wucong\AppData\Local\Programs\Python\Python314\python.exe
```

## 输入参数

- `file_path`（必填）: .xlsx 文件的完整路径
- `sheet`（可选）: 工作表名称，默认读取活动工作表。传 `__all__` 列出所有工作表名
- `rows`（可选）: 行范围，如 `1-50`、`1-10`，默认读取全部行（最多 200 行预览）
- `cols`（可选）: 列范围，如 `A-F`、`A-Z`，默认读取全部列
- `format`（可选）: 输出格式，`table`（默认，Markdown 表格）、`csv`、`json`

## 执行步骤

### 步骤 1：列出工作表信息（首次读取时推荐）

先了解文件的基本结构，获取所有工作表名称和行列数：

```bash
python -c "
import openpyxl
wb = openpyxl.load_workbook(r'<file_path>', read_only=True, data_only=True)
for name in wb.sheetnames:
    ws = wb[name]
    print(f'Sheet: {name}  Rows: {ws.max_row}  Cols: {ws.max_column}')
wb.close()
"
```

### 步骤 2：读取并输出内容

根据所需的输出格式选择对应的 Python 脚本。

#### 2a. Markdown 表格格式（默认，推荐用于预览）

```bash
python -c "
import openpyxl, sys

file_path = r'<file_path>'
sheet_name = <sheet_name_or_None>  # None 表示活动工作表，或 'SheetName'
max_rows = <max_rows>  # 默认 200
start_row = <start_row>  # 默认 1
col_start = <col_start>  # 默认 None（全部列），或如 1 表示 A 列
col_end = <col_end>  # 默认 None（全部列），或如 6 表示 F 列

wb = openpyxl.load_workbook(file_path, read_only=True, data_only=True)
ws = wb[sheet_name] if sheet_name else wb.active
rows = []
for i, row in enumerate(ws.iter_rows(min_row=start_row, max_row=start_row + max_rows - 1, min_col=col_start, max_col=col_end, values_only=True), start=start_row):
    cells = [str(c) if c is not None else '' for c in row]
    rows.append(cells)

if rows:
    # 计算列宽
    widths = [max(len(r[j]) for r in rows) for j in range(len(rows[0]))]
    widths = [max(w, 3) for w in widths]
    # 输出 Markdown 表格
    header = rows[0]
    print('| ' + ' | '.join(h.ljust(w) for h, w in zip(header, widths)) + ' |')
    print('| ' + ' | '.join('-' * w for w in widths) + ' |')
    for row in rows[1:]:
        print('| ' + ' | '.join(c.ljust(w) for c, w in zip(row, widths)) + ' |')
    print(f'\n共 {len(rows)} 行（含标题行），工作表总行数: {ws.max_row}')
else:
    print('工作表为空')
wb.close()
"
```

#### 2b. CSV 格式（适合后续数据处理）

```bash
python -c "
import openpyxl, csv, sys, io

file_path = r'<file_path>'
sheet_name = <sheet_name_or_None>
max_rows = <max_rows>

wb = openpyxl.load_workbook(file_path, read_only=True, data_only=True)
ws = wb[sheet_name] if sheet_name else wb.active
output = io.StringIO()
writer = csv.writer(output)
for i, row in enumerate(ws.iter_rows(values_only=True)):
    if i >= max_rows:
        break
    writer.writerow([str(c) if c is not None else '' for c in row])
print(output.getvalue())
wb.close()
"
```

#### 2c. JSON 格式（第一行为列名，后续行为数据）

```bash
python -c "
import openpyxl, json

file_path = r'<file_path>'
sheet_name = <sheet_name_or_None>
max_rows = <max_rows>

wb = openpyxl.load_workbook(file_path, read_only=True, data_only=True)
ws = wb[sheet_name] if sheet_name else wb.active
rows = list(ws.iter_rows(values_only=True))
if len(rows) < 2:
    print('[]')
else:
    headers = [str(h) if h else f'col_{i}' for i, h in enumerate(rows[0])]
    data = []
    for row in rows[1:max_rows]:
        obj = {}
        for j, val in enumerate(row):
            if j < len(headers):
                obj[headers[j]] = val
        data.append(obj)
    print(json.dumps(data, ensure_ascii=False, indent=2, default=str))
wb.close()
"
```

### 步骤 3：大文件处理策略

当文件超过 200 行时：
1. 先用步骤 1 查看基本信息
2. 用 `rows` 参数分段读取（如 `1-50`、`51-100`）
3. 如需统计信息，使用以下汇总脚本：

```bash
python -c "
import openpyxl

file_path = r'<file_path>'
sheet_name = <sheet_name_or_None>

wb = openpyxl.load_workbook(file_path, read_only=True, data_only=True)
ws = wb[sheet_name] if sheet_name else wb.active
print(f'工作表: {ws.title}')
print(f'总行数: {ws.max_row}')
print(f'总列数: {ws.max_column}')
# 读取表头
header = next(ws.iter_rows(min_row=1, max_row=1, values_only=True))
print(f'列名: {[str(h) for h in header if h]}')
# 统计非空行数
non_empty = sum(1 for row in ws.iter_rows(min_row=2, values_only=True) if any(c is not None for c in row))
print(f'数据行数（非空）: {non_empty}')
wb.close()
"
```

## 实际使用示例

### 示例 1：快速预览文件

```bash
python -c "
import openpyxl
wb = openpyxl.load_workbook(r'd:\LW20170101\Tools\config.xlsx', read_only=True, data_only=True)
for name in wb.sheetnames:
    ws = wb[name]
    print(f'Sheet: {name}  Rows: {ws.max_row}  Cols: {ws.max_column}')
wb.close()
"
```

### 示例 2：读取前 20 行为 Markdown 表格

```bash
python -c "
import openpyxl
wb = openpyxl.load_workbook(r'd:\LW20170101\Tools\config.xlsx', read_only=True, data_only=True)
ws = wb.active
rows = []
for i, row in enumerate(ws.iter_rows(max_row=20, values_only=True), 1):
    rows.append([str(c) if c is not None else '' for c in row])
if rows:
    widths = [max(len(r[j]) for r in rows) for j in range(len(rows[0]))]
    widths = [max(w, 3) for w in widths]
    print('| ' + ' | '.join(rows[0][j].ljust(widths[j]) for j in range(len(widths))) + ' |')
    print('| ' + ' | '.join('-' * w for w in widths) + ' |')
    for row in rows[1:]:
        print('| ' + ' | '.join(row[j].ljust(widths[j]) if j < len(row) else ''.ljust(widths[j]) for j in range(len(widths))) + ' |')
wb.close()
"
```

### 示例 3：读取指定工作表并输出为 JSON

```bash
python -c "
import openpyxl, json
wb = openpyxl.load_workbook(r'd:\LW20170101\Tools\config.xlsx', read_only=True, data_only=True)
ws = wb['Sheet1']
rows = list(ws.iter_rows(values_only=True))
headers = [str(h) if h else f'col_{i}' for i, h in enumerate(rows[0])]
data = [dict(zip(headers, [v for v in row])) for row in rows[1:]]
print(json.dumps(data, ensure_ascii=False, indent=2, default=str))
wb.close()
"
```

## 注意事项

1. **必须使用 `read_only=True`**：避免大文件占用过多内存
2. **必须使用 `data_only=True`**：读取公式的计算结果而非公式本身
3. **中文编码**：openpyxl 原生支持 UTF-8，中文内容无需特殊处理
4. **合并单元格**：`read_only` 模式下合并单元格只有左上角有值，其余为 None
5. **日期处理**：openpyxl 会自动将 Excel 日期转为 Python datetime 对象，输出时用 `str()` 转换
6. **大文件限制**：超过 200 行时默认只显示前 200 行，需用 `rows` 参数分段读取
7. **禁止使用 Read 工具**：.xlsx 是二进制 XML 格式，Read 工具无法正确解析，必须通过 Python 读取
