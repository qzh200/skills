---
name: chinese-docx-report-omml
description: 用 python-docx 生成/校验中文 Word 报告（大作业/实验报告）：原生 OMML 公式、打印尺寸 matplotlib 图、缓存目录域与 LibreOffice PDF 版式检查。
---

# 中文 DOCX 报告（python-docx + OMML + 渲染校验）

适用：需要可编辑公式、规范三线表、编号图表、静态目录的中文报告 `.docx`。不依赖 pandoc；python-docx 直接构建并保留可编辑性。

## 环境准备

- 用仓库虚拟环境 Python；缺 `python-docx` 时 pip 安装。
- 中文图：`matplotlib.rcParams["font.sans-serif"] = ["Microsoft YaHei", "SimHei"]`，`axes.unicode_minus = False`。
- 整文档版式检查用 LibreOffice headless（`soffice --headless --convert-to pdf --outdir <dir> <docx>`）。Aspose.Words 评估版约 10 页后截断且不处理中文避头尾，只适合短探针。

## 页面与字体

- A4 `Cm(21.0) × Cm(29.7)`，上下 `Cm(2.54)`、左右 `Cm(3.18)` → 正文宽度 **14.64 cm**。
- Normal：宋体（eastAsia）+ Times New Roman，12 pt，1.5 倍行距，首行缩进 `Pt(24)`。
- 标题：H1 16 pt 黑体、H2 14 pt、H3 12 pt，黑色、`bold=False`、`keep_with_next`。
- 中文必须设 `style.element.rPr.rFonts.set(qn("w:eastAsia"), "宋体")`，只设 `font.name` 会回退字体。
- 封面末尾 `add_page_break()`；若下一节（摘要/目录）又自带分页，会多出空白页。删摘要需同时删标题、目录条目与重复分页，正文页码相应 −1。

## 表格与图表

- 三线表：`tblBorders` 仅 top/bottom `single sz=12`（1.5 pt），其余 none；表头单元格底边 `single sz=6`；无底纹、无竖线，不用 Table Grid。
- `autofit=False`，同时设 `table.columns[i].width` 与每个 `cell.width`；列宽之和 ≤14.6 cm（只在渲染时会暴露溢出）。
- 行 `cantSplit`、首行 `w:tblHeader`；除末行外单元格段落 `keep_with_next=True`，小表不跨页。
- 表题在表上方、图题在图下方，10.5 pt 宋体加粗居中；表题与图片段落各自 `keep_with_next`。
- 图片宽度 ≤14.6 cm；matplotlib 字号按插入后比例缩放换算，避免标签缩到 5 pt 不可读；图内不要再写标题（与 `图 N` 图题重复）。

## 原生公式（OMML）

- 行内公式段落用制表位居中+右对齐：中心 7.32 cm、右 14.64 cm，顺序为 `\t` + `m:oMath` + `\t（2-1）`。
- run：`<m:r><m:t xml:space="preserve">…</m:t></m:r>`；正体用 `<m:rPr><m:sty m:val="p"/></m:rPr>`。
- 上下限不要用 `m:nary`（行内模式下 `limLoc=undOvr` 仍排在右侧）；改用 `m:limLow` / `m:limUpp` 包住算子 run，可正确堆叠。
- 通过 `parse_xml(f'<m:oMath xmlns:m="…math">…')` 插入；Word 打开为可编辑公式。
- 正文复杂度如 `O(b^d)` 用 `run.font.superscript = True`，不留字面 `^d` / `^{d/2}`。

## 静态目录域（打开即完整）

- 跨段域：begin + instrText（`TOC \o "1-2" \h \z \u`）+ 首条目段 separate，条目为纯文本 + 右对齐点前导 Tab，末条目段放 end。
- `settings.xml` 加 `<w:updateFields w:val="true"/>`，Word 打开时刷新。
- 页码：先 LibreOffice 渲染一次，按归一化标题文本匹配页码写入 `toc_pages.json` 再重建。目录独占一页，条目过多（约 >37 条 10 pt 单倍行距）会溢出并导致全篇页码漂移。
- 增删页后旧 `toc_pages.json` 失效：临时改名重建 → 渲染 → 重新抽取 → 再重建，核对总页数与目录首末条目。

## 代码/伪代码块

- 每块一个段落或逐行段落：Consolas + 宋体 eastAsia 8.2–9 pt，段底纹 `w:shd fill=F4F4F4`（插在 `w:spacing/w:ind/w:jc/w:rPr` 之前），`keep_together=True`。
- 伪代码标签段设 `keep_with_next=True`，否则会孤立在页底。

## 文件占用

- WPS/Word 占用时保存抛 `PermissionError` 或 `mv` 报占用；不要杀办公进程。
- 构建输出支持环境变量 `OUT = Path(os.environ.get("REPORT_OUT", default))`，写到临时名继续校验，解锁后覆盖正式名。只有 `~$*.docx` 不代表一定被占用，以 rename 测试为准。

## 必做校验

1. 重开 docx，断言表数量/列宽、图片宽度 ≤14.6 cm、`m:oMath` 数量。
2. LibreOffice 转 PDF，PyMuPDF 100 dpi 逐页检查：表格跨页、图表分离、公式字形、目录页、截图裁切。
3. 抽查各主章节首页与参考文献页；近空尾页说明需分页或收紧间距。
4. 改动任何图或文字后重建；正文数字全部来自同一次运行产出的 JSON/CSV。
