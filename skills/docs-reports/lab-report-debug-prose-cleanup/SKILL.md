---
name: lab-report-debug-prose-cleanup
description: "Remove lecture-slide/debugging prose from Chinese 实验报告 (md + docx builder), render formulas/tables properly (LaTeX→OMML/MathML→linear Unicode), verify claimed numbers, and rebuild docx when locked by WPS/Word"
---

中文课程实验报告（md + docx 生成器）去「调试性语言」并把公式/表格做真的标准流程。触发词：改一下实验报告、不要讲义/调试性语言、用数学表达式和表格、报告读起来像实验报告。

## 判据：什么算调试性语言（用户口径，较宽）

逐项检索并删除/改写：

| 类别 | 例子 | 改法 |
|---|---|---|
| 讲义/示例失败史 | “讲义使用 seaborn 的 `load_dataset('supermarket')`……该数据集已不再分发，改用……”；`slide N` | 直接写“实验采用 X 数据集（来源、规模、格式）”，不解释曾试过什么 |
| 模块名/文件名 | `config`、`data_loader`、`src/apriori.py`、`run.py`、`tests/xxx.py`、`output/a.png` | “程序按功能分为六部分”“单元测试检验关键逻辑”，不提文件名 |
| 运行命令/目录树 | `..\.venv\Scripts\python.exe run.py`、`src/… tests/…` 清单 | 整段删除 |
| 运行耗时/毫秒级自夸 | 表中“耗时/s”列、“整套扫描仅需约 0.01 秒”、“共耗时 11.83 秒” | 删列；改写成方法动因（“避免对每个候选重复扫描”）或删句 |
| 调试接口/残留 | “程序中保留了学习率扫描接口”、“结果落盘/JSON” | “在更大数据上应重新扫描学习率”“输出预测结果与图表” |
| 对拍/用例计数 | “对拍”、“单元测试 10 项全部通过”、测试文件路径 | “与成熟库结果逐条比对”“单元测试覆盖…各项检查全部通过”（不暴露用例数） |
| 内部类型名 | `frozenset`、`int.bit_count()`、`MinMaxScaler`、`MLPRegressor`、`L-BFGS` | 中文说法（交易集合、按位与后的 1 的个数、按训练集统计极值、现成库的多层感知机） |
| 图片占位 | `〔插入图片：output/x.png〕` | **仅当**不是 docx 生成器解析图片的锚点时才改成 `〔图 n〕`；若是锚点则保留 |

保留：核心算法代码块（含算法说明注释）、指标定义段里的符号（RMSE/MAPE/R²）、作为正确性证据的验证内容本身。

## 公式：真实数学排版，不要纯文本行

- md 里用 `$…$`（行内）与独占一行的 `$$`（行间）。**闭合 `$$` 必须单独成行**，不能挂在最后一行公式尾部（解析器会吃掉后续标题）。
- docx 两条路线：
  1. **真 OMML**（Word 原生公式，可编辑）：`latex2mathml.converter.convert(tex)` 得 MathML，再用 Office 自带 `MML2OMML.XSL` 走 `lxml.etree.XSLT` 转 `m:oMath`，塞进 `w:p`。需要 `pip install latex2mathml` 且有 Office XSL；Windows 上常找不到 XSL，先查 `C:\Program Files\Microsoft Office\root\Office16\MML2OMML.XSL`。
  2. **线性 Unicode**（无依赖，稳）：遍历 MathML→Unicode 文本。本项目已验证的实现（两工程共用）：
     - `mi/mn/mtext/mo` 取 `node.text`；`mspace` → 空格。
     - `msub` → 下标字符映射（`₀-₉₊₋₍₎ₐₑᵢₙᵣₛₜₓ`），无映射的单字符退化为 `_k`，多字符 `_(ij)`。
     - `msup` → `⁰¹²³⁴⁵⁶⁷⁸⁹⁺⁻⁻⁼⁽⁾ⁿᵀ`；`[-−]\d+` 特判成 `10⁻⁴`；其余退化为 `^t`。
     - `msubsup`：**只有** `kids[0] in ("∑","∏","∫","⋃","⋂")` 才输出 `∑(i=1..n)`；否则 `base+下标+上标`（否则 `w^{(1)}_{ij}` 会被误写成 `w(ij..(1))`）。
     - `mfrac` → `num/den`，分子分母长度>1 且无括号时加括号；`msqrt` → `√(…)`；`munder/munderover` 优先 `_is_limit()`（`len>1 and not isdigit`）。
     - `mn` 上的 `mathvariant` 不要当空格（`\mathbf{1}` 会变成 `<mn mathvariant="bold">1</mn>`）。
  - 踩过的坑：`\mathbb{1}` 转出来变成裸 `1`，指示函数会读错 → 改 md 写 `\mathbf{1}`；`\boldsymbol{b}` 转成 `b` 可接受。
- 字体用 `Cambria Math`，行间公式段落居中、`line_spacing=SINGLE`、`space_before/after=3pt`。

## 表格：真 Word 表格，不要 ```text 伪表

- “表 N　标题”单独成段（居中、10.5pt），紧接通用的 `Table Grid` 表。
- md 用标准 markdown 表；`build_docx.py` 里按 `line.startswith("|") and line.endswith("|")` 缓冲，遇到非表行 flush，跳过第 2 行分隔行。
- 手写 builder（`build_report.py`）直接 `r.caption("表 1　…")` + `r.table(header, rows, widths=…)`；同步改 `SWEEP_ROWS` 之类常量行。
- 合并信息进列：原来挤在一格里的“1项120、2项605、3项264、4项12”要拆成 4 列。

## 流程

1. 读 md 全文 + docx 生成器（`report/build_*.py`）。
2. 检索：`grep -n "seaborn\|supermarket\|slide\|讲义\|对拍\|耗时\|tests/\|src/\|output/\|\.venv\|落盘" <md> <builder>`。
3. 改 md；`build_docx.py`（从 md 渲染）只改 md 再重建；手写 builder（`build_report.py` 逐段 `r.p()`）**两处都要改**，用 replace + `assert s.count(old)==1` 批量跑，改完立即 `grep` 常量表行是否同步。
4. 顺手核对报告中所有数值断言：读结果 JSON / 原始数据复算（例：`43462/6217=6.99` 不能写成“约 6 倍”；`21804/1379=15.81` 不是 14.8）。
5. 新增表的数据必须来自落盘文件（CSV/JSON/xlsx），不要手抄正文。
6. 重建后校验：`python-docx` 抽段数/表数与列数/图片数、扫原始 LaTeX 残留（`'\\' in p.text` 且排除代码块）、逐条打印公式段落人工过一遍。
7. 删 `report/__pycache__`、临时 `_rebuild.docx`。

## docx 被 WPS/Word 占用（PermissionError Errno 13 / os error 32）

1. `powershell -NoProfile -Command "Get-Process | ? {$_.ProcessName -match 'WINWORD|wps|soffice'} | Select Id,ProcessName,MainWindowTitle"` 找持有者；有 `~$…docx` 锁文件即已打开。
2. **不要杀用户进程**。改为 `b.OUT = Path('report/_rebuild.docx'); b.build()`，再 `cp` 成 `…修订版.docx`，告知用户关掉后可覆盖。
3. 用户说“我退了 WPS”后：确认锁文件消失，`mv -f 修订版 正式名`，跑一次 `run.py` 端到端，再抽检 docx（段数/表列/图片数）+ 关键字 0 命中。

## 已知工程

- `实验2-Apriori关联规则`：`report/build_report.py` 手写 builder + `实验二报告.md`，两处同步。表 1 现有 10 列（1/2/3/4-项集、总数、规则数、平均置信度/提升度、最大提升度）；表 2 为 Top6 规则、表 3 为度量分布，数据源 `output/association_rules.csv`。度量定义用 3 个行间公式。
- `实验4-BP神经网络`：`report/build_docx.py` 从 md 渲染，图片锚点 `〔插入图片：output/x.png〕` 必须保留；已支持 `$$`/`$…$` 与 markdown 表。表 1 原始数据、表 2 取值范围、表 3 训练参数、表 4 预测。已修事实错误：客运量 7.0 倍、货运量 15.8 倍。
- 验证脚本一律用仓库根 `.venv/Scripts/python.exe`。
