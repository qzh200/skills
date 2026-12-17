---
name: wsl-pyflink-lab-report
description: "Use for 大数据处理技术实验 PyFlink WSL labs and Chinese DOCX reports with terminal figures and three-line tables; covers Ubuntu-24.04 activation, verify_outputs, template filling, render checks, anti-debug prose, and user-run screenshot scripts."
---

# WSL PyFlink 实验 + 中文 DOCX 报告

适用：`E:/大数据处理技术实验/实验0N`，配套 `lab.py`、`validate/verify_outputs.py`、模板 `.doc`。

## 1. WSL 环境

- 实际发行版是 `Ubuntu-24.04`，不是 `Ubuntu`。`wsl -l -v` 确认。
- 课程环境：`~/course-flink/.venv`，Python 3.12.3，JDK 17，`apache-flink==2.3.0`。
- `scripts/activate.sh` 可能带 CRLF，先 `sed -i 's/\r$//' scripts/*.sh`，否则 `syntax error: unexpected end of file`。
- **内联 `wsl ... bash -lc '...'` 会出现变量赋值不持久、`$VAR` 被提前展开的怪象**。不要内联多语句：写一个 LF 脚本到 Windows 目录，再 `WSL_UTF8=1 wsl -d Ubuntu-24.04 -- bash /mnt/e/.../run.sh`。脚本内正常使用变量即可。

## 2. 运行与取证

```bash
cd ~/course-flink/lab01
export JAVA_HOME=/usr/lib/jvm/java-17-openjdk-amd64
export PATH="$JAVA_HOME/bin:$PATH"
source /home/qzh/course-flink/.venv/bin/activate
python scripts/check_ready.py
python -u smoke_test.py
python -u lab.py            # 基准
python verify_outputs.py
python -u lab.py --variant
python verify_outputs.py --variant
```

- 日志用 `2>&1 | tee`，保留 `TOTAL`、`结果文件`、`输出核对通过`、`exit=`。
- 额外证据脚本：分阶段 `execute_and_collect()` 取 filter/map/key_by/reduce 的真实形状；`key_by(order_id)` 做反面对照；可再算 `sum(quantity)` 对照笔数口径。
- 结果 CSV 有 UTF-8 BOM，读取用 `encoding='utf-8-sig'`。

## 3. 报告构建

- 工具解释器用 `E:/Gomoku/.venv/Scripts/python.exe`（已装 python-docx、matplotlib、pymupdf）。
- 模板先 LibreOffice 转 docx：`soffice --headless --convert-to docx --outdir tmp_conv 模板.doc`。
- 模板正文全部是 `Normal` 样式 + 直接格式；删掉“实验项目名称”之后的段落重建正文，保留封面与分节符。
- 封面表格列宽只有 2.82/9.08 cm，14pt 的“课程名称：”会换行把封面撑到两页。改成 3.7/9.6 cm、`cantSplit`、`tblInd≈1049`，并设置 `autofit=False`。
- 正文：小四宋体/Times、1.5 倍行距、首行缩进 24pt；一级标题黑体 16pt；代码块 Consolas 9.5pt + 浅灰底 + 左细线。
- **三线表**：表格级 `top/bottom single 12`，其余边框 none；表头行底部 `single 6`；`cantSplit`；表题在上、图题在下，10.5pt 加粗居中。
- 表格整表保持同页：给除末行外所有单元格段落设 `keep_with_next=True`。9 行以上的宽表改用 `keep_together=False`，让 Word 分页并重复表头；否则会产生整页空白。
- 7 列宽表用 `size=9.5`、`row_height=0.5`、精确行距 `Pt(11.5)` 的 compact 模式，否则实际行高接近 1cm，表格会莫名跨页。
- 跨页空洞常见原因：图/表加 `keep_with_next` 后被整体推到下一页。优先缩小图片宽度、压缩行高/字号，或删掉前一段的 `keep`。
- 图 2 这类流程图不要横向五列，缩到 15cm 宽后字只有 4pt；改竖向 5 行，17cm 宽下 8pt 可读。
- 两张 `section`：正文页脚要先 `section.footer.is_linked_to_previous = False`，再加 PAGE 域，否则封面也会出现页码；正文节 `pgNumType start=1`。
- 终端截图：PIL + `C:/Windows/Fonts/msyh.ttc`，深色底、窗口标题栏、`$` 行绿色、`TOTAL` 黄色、核验通过绿色；不要在图内重复 docx 图题。
- 正文图片宽度 ≤15.2cm；图 5 这类终端图 12–13cm 即可。
- 终稿插图前先过滤日志：去掉 `$` 命令行、`verify_outputs`、`输出核对通过`、`exit=`，只留 `TOTAL` / `结果文件`，避免报告里出现调试过程。

## 4. 报告语言：严禁调试性叙述

用户明确要求报告不能像调试记录。避免：

- “激活虚拟环境并核对版本后，先运行最小作业确认……”
- “实际输出如下 / 实测 / 核验通过 / 输出核对通过 / exit=0”
- “为确认……做一次对照实验 / 检查 / 排查 / 验证”
- “运行证据 / 摘录 / 调试”

改为陈述式：

- “实验环境为……，版本信息如图1所示。”
- “基准模式输出如图3所示，结果文件合计 7490 分。”
- “预测值与程序结果的对照如表4。”
- “以 order_id 为分组键时，结果如图5。”
- “原始数据手算、TOTAL 末值与 CSV 文件三者一致。”

生成后静态扫描全文（`核验|验证|确认|调试|实测|检查|排查|先运行|实际输出|输出核对|exit=`），必须为 0。

## 5. 用户自行截图的脚本

用户要求“给我截图脚本，我自己截图”时，交付一个会逐屏暂停的 bash 脚本，不要替用户截屏：

- 放在 `提交材料/截图/截图.sh`；同目录 `run_logs/` 放 `stage_shapes.py`、`keyby_counterexample.py`。
- 脚本先 `cd ~/course-flink/lab01`，导出 `JAVA_HOME`，`source .venv/bin/activate`，复制辅助脚本。
- 函数 `section(){ clear; printf '\n\n==================== %s ====================\n\n' "$1"; }`，`pause(){ read -r -p "截图完成后按回车继续..." _; }`。
- 每屏标题对应报告图号：图1 环境、图3 基准、图4 变式、图5 分组；附 CSV / 阶段形状。
- 结果命令过滤噪声：`python -u lab.py 2>/dev/null | grep -E '^(TOTAL|结果文件)'`。
- 用 `printf '\n\n...' | bash 截图.sh` 做非交互烟雾测试，检查四屏标题和 TOTAL 都出现。
- 交付时在回复中给出运行命令：
  `bash "/mnt/e/大数据处理技术实验/实验01/提交材料/截图/截图.sh"`

## 6. 生成后检查

```bash
soffice --headless --convert-to pdf --outdir report/pdf 报告.docx
```

用 PyMuPDF 每页 `get_pixmap(dpi=110)` 导出 PNG，逐页看：封面单页、无空白半页、表格不孤儿、图题不与图分离、页码只出现在正文。

静态检查：
- `Document(...).inline_shapes` = 封面 logo + 图数
- 全文无 `填写：`、`TODO`、`NotImplemented`，无上述调试词
- 图/表编号连续且正文都引用
- 手算值、`TOTAL` 末值、CSV、`verify_outputs` 四处一致；断言写进 build 脚本

## 7. 交付

`提交材料/` 放 `lab.py`、两份结果 CSV、报告 docx（可加 PDF）、`截图/`。
封面姓名/学号若无明确来源，不要臆造；本机既有报告文件名只能作为线索，最终在回复中说明可改。
