---
name: wsl-pyflink-lab-report
description: WSL 下 PyFlink 实验与中文 DOCX 报告：环境激活、输出核验、模板报告构建、终端截图脚本、三线表与渲染检查。
---

# WSL PyFlink 实验 + 中文 DOCX 报告

适用：WSL 中运行 PyFlink 流处理/批处理实验，配套 `lab.py`、校验脚本与课程下发 `.doc` 模板，交付中文实验报告与截图。

## 1. WSL 环境

- 先 `wsl -l -v` 确认实际发行版名称（可能是 `Ubuntu-24.04` 而非 `Ubuntu`）。
- 虚拟环境、Python、JDK 与 `apache-flink` 版本由实验环境提供，激活前先检查。
- 脚本若在 Windows 侧编辑，可能带 CRLF：`sed -i 's/\r$//' scripts/*.sh`，否则报 `syntax error: unexpected end of file`。
- **不要内联 `wsl ... bash -lc '多语句'`**（变量赋值不持久、`$VAR` 提前展开）。改为把 LF 脚本写到 Windows 目录，再 `WSL_UTF8=1 wsl -d <distro> -- bash <path>/run.sh`。

## 2. 运行与取证

```bash
export JAVA_HOME=/usr/lib/jvm/java-17-openjdk-amd64
export PATH="$JAVA_HOME/bin:$PATH"
source <venv>/bin/activate
python scripts/check_ready.py
python -u smoke_test.py
python -u lab.py
python verify_outputs.py
python -u lab.py --variant
python verify_outputs.py --variant
```

- 日志用 `2>&1 | tee`，保留 `TOTAL`、结果文件路径、核验通过、退出码。
- 额外证据脚本：分阶段收集算子输入输出形状；用不同分组键做反面对照；用另一聚合口径交叉验证。
- 结果 CSV 常带 UTF-8 BOM，读取用 `encoding='utf-8-sig'`。

## 3. 报告构建

- 模板先转 docx：`soffice --headless --convert-to docx --outdir tmp_conv <模板>.doc`。
- 模板正文多为直接格式；删掉封面之后（保留封面与分节符）的旧段落再重建正文。
- 封面表格列宽过窄会使 14 pt 的“课程名称：”换行撑成两页：加宽标签列、设 `cantSplit` 与 `tblInd`，`autofit=False`。
- 正文：12 pt 宋体/Times、1.5 倍行距、首行缩进 24 pt；一级标题黑体 16 pt；代码块 Consolas 9.5 pt + 浅灰底 + 左细线。
- 三线表：表格级 top/bottom `single 12`，其余 none；表头行底部 `single 6`；`cantSplit`；表题在上、图题在下，10.5 pt 加粗居中。
- 整表同页：除末行外单元格段落 `keep_with_next=True`；9 行以上宽表改 `keep_together=False` 并重复表头，避免整页空白。
- 7 列宽表用紧凑模式（9.5 pt、行高 0.5、精确行距 `Pt(11.5)`），否则行高接近 1 cm 造成跨页。
- 跨页空洞：图/表 `keep_with_next` 后被整体推到下一页；优先缩图宽、压行高，或去掉前段 `keep`。
- 横向五列流程图缩到 15 cm 后字只有 4 pt；改竖向 5 行，17 cm 宽下 8 pt 可读。
- 分节：正文页脚先 `footer.is_linked_to_previous = False` 再加 PAGE 域，并设 `pgNumType start=1`，否则封面出现页码。
- 终端截图：PIL + 系统中文字体，深色底、窗口标题栏、命令绿色、关键结果高亮；图内不重复图题。
- 插图前过滤日志，去掉命令行与校验/退出码噪声，只保留结果行。

## 4. 语言：严禁调试性叙述

避免：“先运行最小作业确认……”；“实际输出如下/实测/核验通过/exit=0”；“为确认……做对照实验/检查/排查/验证”；“运行证据/摘录/调试”。

改为陈述：“实验环境为……，版本信息如图1所示。”；“基准模式输出如图3，结果合计 X。”；“预测值与程序结果的对照如表4。”；“原始数据手算、末值与 CSV 三者一致。”

生成后静态扫描（`核验|验证|确认|调试|实测|检查|排查|先运行|实际输出|输出核对|exit=`）应为 0。

## 5. 用户自行截图的脚本

- 交付逐屏暂停的 bash 脚本，不替用户截屏。
- 脚本 `cd` 到实验目录、导出环境、复制辅助脚本。
- `section(){ clear; printf '\n\n==== %s ====\n\n' "$1"; }`，`pause(){ read -r -p "截图完成后按回车继续..." _; }`。
- 每屏标题对应报告图号；结果命令过滤噪声（如 `grep -E '^(TOTAL|结果文件)'`）。
- 用 `printf '\n\n...' | bash 截图.sh` 烟测，确认各屏标题与 TOTAL 出现。

## 6. 生成后检查

```bash
soffice --headless --convert-to pdf --outdir report/pdf 报告.docx
```

PyMuPDF 110 dpi 逐页导出检查：封面单页、无空白半页、表格不孤儿、图题与图同在、页码只在正文。

静态检查：`inline_shapes` 数量等于封面元素+正文图数；无 `填写：`/`TODO`/`NotImplemented`/调试词；图/表编号连续且正文引用；手算值、TOTAL、CSV、校验输出四处一致，断言写进构建脚本。

## 7. 交付

提交目录放代码、结果 CSV、报告 docx（可加 PDF）与截图脚本；封面姓名/学号无明确来源时不臆造，注明可改。
