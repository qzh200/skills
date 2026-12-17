---
name: cn-docx-report-omml
description: "Build a Chinese DOCX report with native OMML equations, matplotlib figures, and measured tables using python-docx; verify layout by rendering via Aspose.Words + PyMuPDF. Use for 大作业/实验报告 docx generation or iteration."
---

## When to use

Generating or revising a Chinese academic/assignment report as `.docx` where formulas must stay editable, figures/tables must be captioned, and every number must trace to a measurement run.

## Working example in this workstation

`E:/Gomoku/report/classical/`:

| File | Role |
| --- | --- |
| `measure.py` | runs the real engine on 4 positions + budget sweep + benchmark → `results.json` |
| `figures.py` | matplotlib → `figures/*.png` (Chinese font, 200 dpi) |
| `build_report.py` | python-docx builder; reads `results.json`, embeds figures, emits the docx |
| `results.json` | single source of truth for every number in prose/tables |

Rebuild: `.venv/Scripts/python.exe report/classical/measure.py` → `figures.py` → `build_report.py`.
Never hand-type numbers into prose; interpolate from `results.json` so text and tables cannot drift.

## Page/typography constants

- A4 (21×29.7 cm), margins top/bottom 2.54 cm, left/right 3.18 cm → text width **14.64 cm**.
- Normal: 宋体 + Times New Roman 12 pt, line spacing 1.5, first-line indent `Pt(24)` (2 chars).
- H1 黑体 16 pt, H2 黑体 14 pt, no bold, color black; `keep_with_next = True`.
- Captions 宋体 10.5 pt bold, centered; table caption above table, figure caption below figure.
- Table widths must sum ≤ 14.6 cm; also set `table.columns[i].width` (not only cell widths) and `autofit=False`. Figures ≤ 14.6 cm.
- Code block: Consolas + 宋体 EA 8.2–9 pt, run-level/paragraph shading `F4F4F4`, `keep_together=True`.
- Keep tables intact: `cantSplit` on each row + `keep_with_next=True` on every cell paragraph except the last row; header row `w:tblHeader`.
- TOC field (`TOC \o "1-2" \h \z \u`) renders empty until updated: add `<w:updateFields w:val="true"/>` to `settings.xml` so Word refreshes on open.

## Native equations (OMML)

Insert inline math into a normal paragraph, not `m:oMathPara`, when you need a right-aligned equation number:

```python
p = doc.add_paragraph()
p.paragraph_format.tab_stops.add_tab_stop(Cm(7.32), WD_TAB_ALIGNMENT.CENTER)
p.paragraph_format.tab_stops.add_tab_stop(Cm(14.64), WD_TAB_ALIGNMENT.RIGHT)
p.add_run("\t")
p._p.append(parse_xml(f'<m:oMath xmlns:m="{M_NS}">{body}</m:oMath>'))
p.add_run("\t（2-3）")
```

Builders that work: `m:sSub`, `m:sSup`, runs with `<m:rPr><m:sty m:val="p"/></m:rPr>` for upright text.

**Do not use `m:nary`** for ∑/max/⊕ with limits: inline math puts limits at the side even with `limLoc=undOvr`. Stack them manually:

```python
core = mt(op)                       # upright run
if lower: core = f"<m:limLow><m:e>{core}</m:e><m:lim>{lower}</m:lim></m:limLow>"
if upper: core = f"<m:limUpp><m:e>{core}</m:e><m:lim>{upper}</m:lim></m:limUpp>"
return core + value
```

Verified result: `max` with `a∈A(s)` underneath, `∑` with `k=0` below and `5` above.

For `O(b^d)` in prose, use a run with `run.font.superscript = True` instead of leaving `^d` / `^{d/2}` literal.

## Layout verification without Word

Word/LibreOffice are not installed here. Use Aspose (renders OMML) + PyMuPDF:

```bash
.venv/Scripts/python.exe -m pip install aspose-words pymupdf
```

```python
import aspose.words as aw, pymupdf
aw.Document(src).save("/tmp/report.pdf")
for i, page in enumerate(pymupdf.open("/tmp/report.pdf")):
    page.get_pixmap(dpi=100).save(f"/tmp/preview/p{i+1:02d}.png")
```

Aspose evaluation **truncates around 10 pages** ("created in the Evaluation Mode"). To inspect later chapters, build a probe docx that calls only the tail section functions on a fresh `Document` with the same page setup and styles, then convert that. This catches duplicated in-figure titles, table splits, and clipped chart labels.

Renderer caveats, not real Word bugs: Aspose ignores Chinese kinsoku (punctuation may appear at line start). Word applies it by default. Aspose also stamps watermarks.

## Figure gotchas

- Set `font.sans-serif = ["Microsoft YaHei", "SimHei"]`, `axes.unicode_minus = False`.
- Missing glyphs: YaHei lacks superscript ⁰/⁸ → write `3^8`, not `3⁸`.
- Do not put a title inside a board figure if the docx already adds a "图 N …" caption; remove one.
- Pipeline/flow diagrams: verify every arrow direction matches the narrative (snake layouts easily reverse logical order).
- Numbers to compare go in a table; a small trend chart is fine but remove per-point labels that collide with axes.

## Content checklist for a 大作业 report

封面（课程/题目/姓名/学号/班级/日期占位）→ 摘要+关键词 → 目录域 → 一、问题描述（规则、输入输出、约束、难点）→ 二、数学模型（状态、行动集、极小极大、评估、搜索变换、复杂度，公式编号）→ 三、问题实例（坐标表+棋盘图+期望输出）→ 四、算法设计（总体图、各模块、取舍）→ 五、伪代码（4 段以内）→ 六、代码与结果（模块表、节选、环境、逐实例结果、规模扫描、基准、分析）→ 七、总结（结论、局限/改进表）→ 参考文献。

Cross-reference every 图/表/公式 by number in prose at least once.
