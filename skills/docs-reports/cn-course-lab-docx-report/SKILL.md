---
name: cn-course-lab-docx-report
description: "Build a Chinese course lab DOCX report from the official .doc template: three-line tables, numbered figures, screenshot script, evidence logs, PDF render check."
---

# 中文课程实验报告 DOCX（模板派生 + 截图脚本 + 渲染校验）

适用：课程下发 `学号-姓名-xxx实验N.doc` 模板，要求中文实验报告，含三线表、编号图、终端截图，交付 docx + 源码 + 结果文件。不适用于需要 OMML 公式推导的报告（改用 cn-docx-report-omml）。

## 目录约定（每个实验一份）

```
实验0N/
  学号-姓名-xxx实验N.doc       官方模板
  2404050219-...实验N.docx     产物
  配套文件/                    下发材料（不改动）
  提交材料/                    交付：填好的 lab.py + 公开结果
  evidence/logs/01_env.log ... 逐条命令+真实输出
  evidence/results/            内部/公开结果副本
  screenshots/                 用户实拍截图（同名覆盖）
  report/figures/  pages/  pdf/
  tools/figures.py  build_report.py
  tmp_conv/                    模板 .doc 转出的 .docx
  截图脚本.sh  截图说明.md
```

## 1. 模板处理

```bash
soffice --headless --convert-to docx --outdir tmp_conv "tmp_conv/学号-姓名-...实验N.doc"
```
用 python-docx 打开该 docx 作模板：
- 填封面表格（姓名/专业/班级/学号），改日期段落的 run 文本；
- 删除 `doc.paragraphs[22:]` 之后全部段落，保留封面表与 sectPr；
- 重新添加标题、正文、表、图。

模板常见缺陷（每次都要修）：
- 页眉含 2 个空段落，把页眉底边压到正文区，导致页顶表格/图与页眉线相撞。删空段后页眉回到 header distance。
- 第一节 first_page_header 与后续页眉文字不一致：把 first_page_header 的 run 文本改成与正文页眉相同，并删其空段。
- 页码：`sections[0].footer` 清空 run（封面不编号）；`sections[-1].footer.is_linked_to_previous=False`，并同样断开 `first_page_footer`，两处都插 PAGE 域，`pgNumType w:start="1"` 使正文从 1 起。
- 表格列宽之和必须 ≤ 17.0 cm（A4、左右各 2 cm），否则溢出页面。

## 2. 排版常量（与既往实验报告一致）

- 正文 12 pt（小四），宋体 + Times New Roman，首行缩进 2 字符，行距 1.5。
- 一级标题 16 pt 黑体加粗，`space_before 14 pt`，`keep_with_next`。
- 三线表：`tblBorders` 仅 top/bottom `single sz=12`，其余 `none`；表头单元格加 bottom `single sz=6`；表题在表上方居中加粗 10.5 pt，`keep_with_next`。
- 图题在图下方居中加粗 10.5 pt；图片段落居中、`space_before≥12 pt`、`keep_with_next`。
- 代码/终端块：Consolas 9.5 pt，灰底 `F3F3F3`，左侧 `pBdr`，`keepLines`。
- 表格行高 0.45–0.55 cm、`cantSplit`、首行 `tblHeader`。

## 3. 内容结构

按模板给的小节填空，不删模板问题点：实验目的/内容/操作步骤（第一部分：环境、输入与预测 + 两处关键改动；第二部分：结果、对照核验、运行证据与提交内容）/结果分析/实验总结。

硬性数字必须来自跑通的结果文件，用 `assert` 写进 `build_report.py`（总额、分地区、公开/未展示、日志关键串）。分析段若模板限“三句合计 ≤150 字”，先算字数再定稿，另设“实验总结”承载深入讨论。

图编号按出现顺序，不要按文件名；文件命名同步为 `figN_xxx.png`（N = 图号），否则截图脚本与报告易错位。

## 4. 截图脚本

`截图脚本.sh` 在 WSL 跑：
- `banner()` 清屏 + 步骤号/保存文件名/截图目录；`pause()` 读回车；
- 每步只显示该步命令与真实输出；
- 需要“重跑产生输出”的步骤，先 `rm -rf results/<本轮目录>` 再运行，并在 banner 里说明本步会重建结果目录；
- 截图目录只打印 Windows 路径（NTFS 中文名在 WSL 可能乱码，不要 `mkdir /mnt/e/...`）；
- 浏览器页：`explorer.exe "$(wslpath -w .../report.html)"`；
- 结尾提示在 Windows 侧运行 `python tools\figures.py` 与 `python tools\build_report.py`。

`tools/figures.py`：若 `screenshots/<同名>.png` 存在则采用，否则用 `evidence/logs` 渲染终端风格图（PIL，Consolas+微软雅黑，深色 #1e1e1e）。流程图与小样本敏感性图用 matplotlib 生成。

## 5. 校验（每次必做，只做一轮）

```bash
python tools/build_report.py
soffice --headless --convert-to pdf --outdir report/pdf 2404050219-...docx
```
然后 pymupdf 逐页 `get_pixmap(dpi=110)` 存 `report/pages/`，逐页看图并核对：
- 页眉/页脚/页码；封面无页码；
- 表题在表上、图题在图下，编号连续；
- 页顶表格不与页眉线相撞，无 >5 cm 的页底空白；
- 全文 `grep` 掉“填写：/TODO/占位/待补/调试/先运行/激活/最小作业”等字样；
- 表格数与图片数 = 正文表数 + 封面表、正文图数 + 封面图。

正文只写事实与结论（“输出为…”“差额为…”），命令与输出交给图；严禁“先运行/确认/调试”类叙述。
