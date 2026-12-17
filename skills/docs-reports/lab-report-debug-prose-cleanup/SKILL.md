---
name: lab-report-debug-prose-cleanup
description: 清理中文实验报告的调试/讲义式叙述，把公式与表格做成真实排版（LaTeX→OMML 或线性 Unicode），核对数值断言，并在文件被占用时安全重建 docx。
---

# 实验报告去调试性语言 + 公式表格真排版

触发：要求“改一下实验报告”“不要讲义/调试性语言”“用数学表达式和表格”“读起来像实验报告”。适用于 md + docx 生成器项目。

## 判据：哪些算调试性语言

逐项检索并删除/改写：

| 类别 | 典型写法 | 改法 |
| --- | --- | --- |
| 讲义/示例失败史 | “讲义使用某库的示例数据集……已不再分发，改用…”；`slide N` | 直接写“实验采用 X 数据集（来源、规模、格式）” |
| 模块名/文件名 | `config`、`src/xxx.py`、`run.py`、`tests/xxx.py`、`output/a.png` | “程序按功能分为若干部分”“单元测试覆盖关键逻辑”，不提文件名 |
| 运行命令/目录树 | `python run.py`、`src/… tests/…` 清单 | 整段删除 |
| 运行耗时/毫秒级自夸 | 表中“耗时/s”列、“仅需约 0.01 秒”、“共耗时…” | 删列；改为方法动因（“避免重复扫描”）或删句 |
| 调试接口/残留 | “保留学习率扫描接口”“结果落盘/JSON” | “在更大数据上应重新扫描”“输出预测结果与图表” |
| 对拍/用例计数 | “对拍”、“单测 10 项全部通过”、测试文件路径 | “与成熟库结果逐条比对”“各项检查全部通过” |
| 内部 API 名 | `frozenset`、`bit_count`、`MinMaxScaler`、`MLPRegressor`、`L-BFGS` | 中文表述（集合、按位计数、按训练集统计极值、多层感知机） |
| 图片占位 | `〔插入图片：output/x.png〕` | 仅当不是生成器图片锚点时改 `〔图 n〕`，是锚点则保留 |

保留：核心算法代码块（含说明注释）、指标定义中的符号（RMSE/MAPE/R²）、作为正确性证据的验证内容本身。

## 公式：真实数学排版

- md 用 `$…$` 行内与独占行的 `$$`；闭合 `$$` 必须单独成行，挂在公式尾部会吞掉后续标题。
- docx 路线：
  1. **OMML**：`latex2mathml.converter.convert(tex)` 得 MathML，用 Office 自带 `MML2OMML.XSL` 走 `lxml.etree.XSLT` 转 `m:oMath` 塞入 `w:p`（需 `latex2mathml` 与 XSL，Windows 在 `%ProgramFiles%\Microsoft Office\root\Office16\` 查找）。
  2. **线性 Unicode**（无依赖）：遍历 MathML 转文本：
     - `mi/mn/mtext/mo` 取 `node.text`，`mspace` → 空格。
     - `msub` → 下标字符映射，无映射单字符退化为 `_k`，多字符 `_(ij)`。
     - `msup` → 上标 Unicode；负指数特判为 `10⁻⁴`；其余退化为 `^t`。
     - `msubsup`：仅基数属于 `∑ ∏ ∫ ⋃ ⋂` 时输出 `∑(i=1..n)`，其余为 `base+下标+上标`，避免张量指标错位。
     - `mfrac` → `num/den`（多字符无括号时补括号）；`msqrt` → `√(…)`；`munder/munderover` 按限号启发式处理。
     - `mn` 上的 `mathvariant` 不要当空格。
  - 坑：`\mathbb{1}` 常退化成裸 `1`，改 md 写 `\mathbf{1}`。
- 公式字体 `Cambria Math`；行间公式居中、单倍行距、段落间距 3 pt。

## 表格：真实 Word 表格

- “表 N　标题”单独成段（居中 10.5 pt），紧接 `Table Grid` 表。
- md 中写标准 markdown 表；生成器按 `line.startswith("|") and line.endswith("|")` 缓冲，遇非表行 flush，跳过第 2 行分隔行。
- 手写 builder 直接 `caption(...)` + `table(header, rows, widths=...)`，同步更新常量表行。
- 合并信息拆列（如“1项.. 2项..”拆成多列）。

## 流程

1. 读 md 与生成器（md 渲染型 `build_docx.py` 或手写型 `build_report.py`）。
2. 检索：`grep -n "讲义\|slide\|对拍\|耗时\|tests/\|src/\|output/\|落盘\|\.venv" <md> <builder>`。
3. 改 md；md 渲染型只改 md 后重建，手写型两处都要改（用 replace + `assert old` 计数唯一）。
4. 核对全部数值断言：读结果 CSV/JSON 复算（比值按四舍五入，不能 6.99 写成“约 6 倍”）。
5. 新增表数据必须来自落盘文件，不手工抄写。
6. 重建后校验：python-docx 统计段/表/列/图数；扫残留 `\` LaTeX（排除代码块）；逐条打印公式段人工核对。
7. 清理 `__pycache__` 与临时 `_rebuild.docx`。

## docx 被 WPS/Word 占用

1. 查持有进程（`Get-Process` 匹配 WINWORD/wps/soffice）与 `~$*.docx` 锁文件。
2. 不要杀用户进程：改构建输出为临时名（如 `report/_rebuild.docx`），复制为“修订版”交付，待用户关闭后覆盖正式名。
3. 解锁后删除锁文件痕迹、覆盖正式名、重跑端到端构建并抽检段/表/图片数与禁用词 0 命中。
