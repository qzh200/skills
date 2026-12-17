---
name: cn-docx-report-omml
description: 从测量数据生成中文 DOCX 报告：python-docx 构建、可编辑 OMML 公式、matplotlib 图表、数字只从结果文件插值，并用 Aspose/PyMuPDF 或 LibreOffice 渲染校验版式。
---

# 中文 DOCX 报告（测量驱动 + OMML + 版式校验）

适用：生成或迭代中文大作业/实验报告 `.docx`，要求公式可编辑、图表带编号、正文每个数字都能追溯到测量运行。排版细则见 `chinese-docx-report-omml`，模板派生流程见 `cn-course-lab-docx-report`。

## 构建流水线

目录约定（<report-dir>）：

| 文件 | 职责 |
| --- | --- |
| `measure.py` | 在真实实现上跑测量/基准 → `results.json` |
| `figures.py` | matplotlib → `figures/*.png`（中文字体，200 dpi） |
| `build_report.py` | python-docx 读取 `results.json`、嵌图、生成 `.docx` |
| `results.json` | 正文/表格所有数字的唯一来源 |

- 重建顺序：`measure.py` → `figures.py` → `build_report.py`；正文禁止手敲数字，一律从 `results.json` 插值，防止文本与表格漂移。
- 交付物是生成器的产物，`.docx` 不手改；修改内容改生成器后重建。

## 页面/图表常量

- A4（21×29.7 cm），上下 2.54 cm、左右 3.18 cm → 正文宽度 **14.64 cm**。
- 正文宋体 + Times New Roman 12 pt，1.5 倍行距，首行缩进 `Pt(24)`；H1/H2 黑体 16/14 pt，黑色不加粗，`keep_with_next`。
- 图表题宋体 10.5 pt 居中加粗；表题在上、图题在下。
- 表格列宽之和 ≤14.6 cm；同时设 `table.columns[i].width` 与 `cell.width`，`autofit=False`。
- 图片 ≤14.6 cm；`cantSplit` + 行内段落 `keep_with_next` 保持表格同页；首行 `w:tblHeader`。
- 代码块 Consolas + 宋体 8.2–9 pt、`F4F4F4` 底纹、`keep_together=True`。

## OMML 公式

插入普通段落（不用 `m:oMathPara`）以获得右侧公式编号：中心制表位 7.32 cm、右制表位 14.64 cm，依次写入 `\t`、`m:oMath`、`\t（章-序）`。

```python
p = doc.add_paragraph()
p.paragraph_format.tab_stops.add_tab_stop(Cm(7.32), WD_TAB_ALIGNMENT.CENTER)
p.paragraph_format.tab_stops.add_tab_stop(Cm(14.64), WD_TAB_ALIGNMENT.RIGHT)
p.add_run("\t")
p._p.append(parse_xml(f'<m:oMath xmlns:m="{M_NS}">{body}</m:oMath>'))
p.add_run("\t（2-3）")
```

- 可用结构：`m:sSub`、`m:sSup`，正体 run 加 `<m:rPr><m:sty m:val="p"/></m:rPr>`。
- 求和/最值等带上下限算子不要用 `m:nary`（行内限号会排在右侧），手动 `m:limLow` / `m:limUpp` 堆叠：
  `core = mt(op)`，有下限套 `limLow`，有上限套 `limUpp`，再接取值表达式。
- 正文复杂度用上标 run（`run.font.superscript = True`），不留 `^d` 字面量。

## 版式验证

优先 LibreOffice：`soffice --headless --convert-to pdf`，PyMuPDF 100 dpi 导出逐页检查。无 LibreOffice 时可用 Aspose.Words + PyMuPDF：

```python
import aspose.words as aw, pymupdf
aw.Document(src).save("/tmp/report.pdf")
for i, page in enumerate(pymupdf.open("/tmp/report.pdf")):
    page.get_pixmap(dpi=100).save(f"/tmp/preview/p{i+1:02d}.png")
```

- Aspose 评估模式约 10 页后截断并加水印；检查后半部分时构造只调用尾段构建函数的探针文档另存再转。
- Aspose 不遵守中文避头尾是渲染器差异，非 Word 缺陷。

## 图表注意

- 图中不要内置标题（与 `图 N` 图题重复）；流程图箭头方向与叙述一致。
- 字体缺少上标字形时用 `3^8` 而非 `3⁸`。
- 需要比较的精确数值放表格，趋势图去掉与坐标轴碰撞的逐点标签。
- 按打印尺寸设置字号（插入后缩放比例换算），并在 PDF 100 dpi 下检查文字重叠。

## 报告内容清单（大作业）

封面（课程/题目/姓名/学号/班级/日期）→ 摘要+关键词（如模板要求）→ 目录域 → 一、问题描述（规则/输入输出/约束/难点）→ 二、数学模型（状态、行动、目标函数、复杂度，公式编号）→ 三、问题实例（数据表+示意图+期望输出）→ 四、算法设计（总体图、模块、取舍）→ 五、伪代码（≤4 段）→ 六、代码与结果（模块表、节选、环境、逐例结果、规模扫描、基准、分析）→ 七、总结（结论、局限与改进）→ 参考文献。

正文至少一次按编号交叉引用每个图/表/公式。
