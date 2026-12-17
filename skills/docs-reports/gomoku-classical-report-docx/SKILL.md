---
name: gomoku-classical-report-docx
description: "Maintain E:/Gomoku report/classical docx: clean prose, three-line tables, padded flowcharts, no pseudocode line numbers, render/TOC loop."
---

# Gomoku classical report (report/classical)

Source of truth is `report/classical/build_report.py` (python-docx); the .docx is generated, never hand-edited.

## Course / template
- Cover course line: `《算法设计与分析》课程大作业报告`; name/ID/class/advisor left blank for the user.
- Headings: `一、五子棋问题描述` / `二、五子棋的数学模型` / `三、问题实例` / `四、算法设计思想` / `五、伪代码` / `六、程序代码及运行结果` / `七、总结`. 22 pages total (cover + TOC + 19 body + references).
- Do NOT add meta report-description (`报告的组织/全文结构`) or proof-style extra sections (`正确性与终止性`): the user rejects both as filler.
- 参考文献 uses `page_break_before` on the heading (no separate page-break paragraph, which could add a blank page).

## Tables (三线表)
- `table()` calls `three_line(t)`: tblBorders top/bottom 12 eighths (1.5 pt), left/right/insideH/insideV none; header cells get tcBorders bottom 6 eighths (0.75 pt). No shading, no vertical rules, no Table Grid style.

## Content facts (verified 2026-11)
- Figures 1–8: window encoding, nine-cell threat model, instance-D board, instance-C VCF position (应用界面), overall pipeline, root decision flowchart, Alpha-Beta pruning sketch, scaling chart.
- Tables 1–10: symbols, shapes, threat ranks, D coordinates, tactical instances, environment, results, scaling, baseline, limitations. Table 6.4 column is `棋子数`.
- Equations 2-1..2-9; 2.2 is the required maxG₁/maxG₂/F model; 2.4 links E=T_p−T_¬p to F.
- Data matches `results.json`: D = 1374.44 ms / 5802 nodes / depth 8 / G9; C VCF = 3 nodes; scaling 418→5802, ratios 1.81/2.72/1.89/1.49; baseline 8W-2L (80%), 46.2 s, opponent depth 6/width 10; runtime Python 3.12.10.
- 1.2 time limit states only “每手预算 2.0 s；到达时限后返回当前最佳着法” — do NOT reintroduce the 95% hard-cutoff claim.
- Instance C line I8→J8→I5 is valid; the UI screenshot is the position after white J4, before black's 11th move.

## Tone policy (clean, natural — user requirement)
- State facts and decisions directly. Ban `实测`, `试验`, `开发`, `调试`, `默认`, `需要说明`, `甚至`, `波动`, `同一实验另一次`, `不能把…当成`, `若继续`, `未采用`.
- Ban report-about-report filler and generic method-proof prose.
- User asks for natural prose, not mechanical connectives. Avoid `正是…的比较`, `把表…放在一起看`, `因此不采用`, `窗口被逼死`, `瓶颈是`, `故意不含`, `需要强调的是`. Use plain transitions; enumerate only when the content is a genuine list.
- No run-to-run variance stories; state the result and the evaluation rule once.
- Prefer design wording over implementation wording: `常见的方案`, `结构简单`, `学习型引擎`, `输入`, `语言/运行`.
- After any prose pass, rebuild and re-check TOC page numbers — wording changes shift pagination.

## Pseudocode
- `算法 1` has NO line numbers. Indentation expresses nesting.
- No duplicate header inside the block: the styled title `算法 1 根节点决策` is followed directly by `输入：…`.

## Flowcharts (fig_search.png)
- Figure geometry: figsize 5.75×6.3 in, inserted at 14.6 cm → ~1:1 print scale, 10–10.5 pt readable.
- Diamonds w=3.4, h=1.9 (≈1.8:1). Never use flat 3.8×1.0 diamonds — user rejects them.
- Merge “棋盘已满？”/“空盘？” into one diamond with 满/空 elbow branches to keep the diagram short enough for one page.
- Action boxes: 10 pt, linespacing 1.2, heights 0.70 (single) / 1.55 (two lines) / 1.60 (iterative box). Verify padding by scanning the PNG: text-to-border ≥15 px at 200 dpi (≈0.2 cm).
- Labels `是`/`否` sit in the gaps; keep ≥0.4 data units around the iterative box.

## Code blocks
- `code()` wraps per-line paragraphs in `<w:sdt>` (F5F5F5, Consolas 10.5, left=420 + leftChars=200); `add_code_glossary(OUT)` injects glossary. Do not restyle/rewrite.

## Legacy bans
- No `传统算法` / `传统引擎` / `第一代引擎` / `MyGo` / `人工智能` in any part. Use `本文引擎`, `知识驱动`, `基线引擎`, `（应用界面）`.
- No file/module names, line counts, commands, internal component names, line references.
- AlphaZero: two routes; same rules; training/arena opponent; limitation `未与学习型引擎对局`.

## Build / verify
```
.venv/Scripts/python.exe report/classical/figures.py
REPORT_OUT="E:/Gomoku/report/classical/大数据24-2-2404050219-跨越星轨的客.docx" .venv/Scripts/python.exe report/classical/build_report.py
```
1. XML audit: banned words 0; 9 OMML, 10 tables with tblBorders, 8 images; two code SDTs + glossary.
2. LibreOffice → `E:/tmp/pdfout`, expect 22 pages (`-env:UserInstallation=file:///E:/tmp/lo_profile`, Windows outdir paths).
3. Regenerate `toc_pages.json` from PDF (Heading 1/2 from index 2, exclude `目  录`), rebuild/re-render until diff empty.
4. Eyeball TOC, flowchart legibility/padding, three-line tables, figures; keep figure/table/equation numbering and in-text `图 N` references in sync.
5. Measure PNG padding with PIL if in doubt: threshold dark pixels, find box border rows/columns, compare text extents.

## Windows lock
WPS may hold the docx; never kill office; build to temp name if needed.
