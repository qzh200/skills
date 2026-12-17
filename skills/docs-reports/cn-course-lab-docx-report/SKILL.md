---
name: cn-course-lab-docx-report
description: 基于课程下发的 .doc 模板生成中文实验报告 DOCX：模板清理、三线表、编号图、截图脚本、证据日志与 PDF 渲染校验。
---

# 中文课程实验报告 DOCX（模板派生 + 截图脚本 + 渲染校验）

适用：学校/课程下发 `<学号-姓名>-<实验名>.doc` 模板，需交付中文实验报告，含三线表、编号图、终端截图，以及源码与结果文件。若公式必须为可编辑 OMML，配合 `chinese-docx-report-omml` 使用。

## 目录约定（每个实验独立一份）

```
<实验N>/
  官方模板.doc
  <学号>-<姓名>-<实验N>.docx   产物
  配套文件/                    下发材料（只读）
  提交材料/                    交付：填好的代码 + 结果
  evidence/logs/01_*.log       逐条命令与真实输出
  evidence/results/            结果副本
  screenshots/                 实拍截图（同名覆盖）
  report/figures/ pages/ pdf/
  tools/figures.py build_report.py
  截图脚本.sh
```

## 1. 模板处理

```bash
soffice --headless --convert-to docx --outdir tmp_conv "<模板>.doc"
```

- 用 python-docx 打开转换后的 docx 作模板：填封面表格（姓名/专业/班级/学号）与日期 run；删除封面之后（保留封面表与 `sectPr`）的旧正文段落，再重建内容。
- 常见模板缺陷逐项修：
  - 页眉含空段落，把页眉线压到正文区，导致页顶表格/图相撞 → 删空段。
  - `first_page_header` 与后续页眉文字不一致 → 统一文本并删空段。
  - 封面不编号：首节 footer 清空 run；正文节 `footer.is_linked_to_previous = False`，同时断开 `first_page_footer`，插入 PAGE 域并设 `pgNumType w:start="1"`。
  - 列宽之和须 ≤ 可用正文宽度（A4 左右各 2 cm 时为 17.0 cm），否则溢出。

## 2. 排版常量

- 正文 12 pt 宋体 + Times New Roman，首行缩进 2 字符，行距 1.5。
- 一级标题 16 pt 黑体加粗，`space_before 14 pt`，`keep_with_next`。
- 三线表：表格 top/bottom `single sz=12`、其余 none，表头底边 `single sz=6`；表题在表上方居中加粗 10.5 pt 并 `keep_with_next`。
- 图题在图下方居中加粗 10.5 pt；图片段居中、`space_before≥12 pt`、`keep_with_next`。
- 代码/终端块 Consolas 9.5 pt、灰底 `F3F3F3`、左侧 `pBdr`、`keepLines`。
- 行高 0.45–0.55 cm、行 `cantSplit`、首行 `tblHeader`；除末行外单元格段落 `keep_with_next`。

## 3. 内容结构

- 按模板小节填空，不删模板问题点：实验目的、实验内容、操作步骤、结果分析、实验总结。
- 正文只写事实与结论（“输出为…”“差额为…”）；命令与输出交给截图，禁止“先运行/确认/调试”类叙述。
- 关键数字用 `assert` 写进 `build_report.py`（总额、分项、公开/未展示口径、日志关键串），保证与结果文件一致。
- 图编号按正文出现顺序，同步命名为 `figN_xxx.png`；若模板限制分析段字数，先计数再定稿，深入讨论放实验总结。

## 4. 截图脚本

`截图脚本.sh`（WSL 下运行，Windows 侧渲染报告）：
- `banner()` 清屏并打印步骤号/文件名/截图目录；`pause()` 等回车。
- 每屏只呈现该步命令与真实输出；需重建结果的步骤先删除本轮输出目录并在 banner 说明。
- 截图目录只打印 Windows 路径，不在 WSL 里 `mkdir` 中文 NTFS 目录（可能乱码）。
- 本地网页用 `explorer.exe "$(wslpath -w <file>)"` 打开即可。
- 结尾提示在 Windows 侧运行 `figures.py` 与 `build_report.py`。

`tools/figures.py`：`screenshots/<同名>.png` 存在则采用，否则由 `evidence/logs` 渲染终端风格图（PIL，等宽+中文字体，深色底）；流程图与小样本敏感性图用 matplotlib。

## 5. 校验（每次必做）

```bash
python tools/build_report.py
soffice --headless --convert-to pdf --outdir report/pdf <产物>.docx
```

PyMuPDF 逐页 `get_pixmap(dpi=110)` 存 `report/pages/`，逐页核对：
- 页眉/页脚/页码；封面无页码。
- 表题在表上、图题在图下，编号连续且与正文引用一致。
- 页顶表格不与页眉线相撞，无 >5 cm 的无故页底空白。
- 全文 grep 清除“填写：/TODO/占位/待补/调试/先运行/激活/最小作业”等残留。
- 表格数 = 正文表数 + 封面表；图片数 = 正文图数 + 封面图。
