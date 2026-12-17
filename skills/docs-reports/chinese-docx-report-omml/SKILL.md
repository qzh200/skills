---
name: chinese-docx-report-omml
description: "Build or verify a Chinese Word (docx) report with python-docx: native OMML equations, print-sized matplotlib figures, MyGo UI board screenshots, cached TOC field, and LibreOffice PDF layout check."
---

Generate edit-friendly Chinese academic reports (大作业/实验报告) as .docx.

## Setup
- Use the repo venv Python. Check for `python-docx`; install with pip if missing.
- CJK figures: `matplotlib.rcParams["font.sans-serif"] = ["Microsoft YaHei", "SimHei"]`, `axes.unicode_minus = False`.
- Do NOT rely on pandoc (often absent). python-docx gives full control.
- LibreOffice is installed at `C:/Program Files/LibreOffice/program/soffice.exe`; use it for full-document rendering (`--headless --convert-to pdf --outdir <dir> <docx>`). Aspose.Words evaluation truncates around 10 pages and ignores Chinese kinsoku — only use it for short probes.

## Pagination / typography
- A4: `Cm(21.0) x Cm(29.7)`, margins `Cm(2.54)` top/bottom, `Cm(3.18)` left/right → text width **14.64 cm**.
- Normal: 宋体 (eastAsia) + Times New Roman, 12 pt, line spacing 1.5, first-line indent `Pt(24)`.
- H1 16 pt 黑体, H2 14 pt, H3 12 pt, black, bold=False, keep_with_next.
- Set `style.element.rPr.rFonts.set(qn("w:eastAsia"), "宋体")`; setting `font.name` alone leaves CJK to fallback.
- Cover ends with `add_page_break()`; if the next front-matter section (abstract/TOC) also starts with a page break, you get a **blank page**. Removing 摘要 means deleting both its heading call and its TOC entry, and checking for the doubled break (content page numbers shift by −1).

## Tables
- `style="Table Grid"`, `autofit=False`, and set **both** `table.columns[i].width` and each `cell.width` (tblGrid alone vs tcW alone can disagree).
- Sum column widths to ≤14.6 cm; verify programmatically (a 16.2 cm table still "built" fine and overflowed only in the render).
- Header row: `w:tblHeader` for repeats; `w:cantSplit` per row; set `keep_with_next=True` on every cell paragraph except the last row so small tables stay on one page.
- Table caption above, figure caption below, both 10.5 pt 宋体 bold centered; caption `keep_with_next=True` before a table, picture paragraph `keep_with_next=True` before its caption.

## Native equations (OMML)
- Inline math in a `w:p`, centered by tab stops: center tab at 7.32 cm, right tab at 14.64 cm; add `\t`, `m:oMath`, then `\t（2-1）`.
- Build runs: `<m:r><m:t xml:space="preserve">..</m:t></m:r>`; upright with `<m:rPr><m:sty m:val="p"/></m:rPr>`.
- **Stacked limits**: `m:nary` + `limLoc=undOvr` still renders side-limits in inline math. Instead compose `m:limLow` / `m:limUpp` around the operator run (∑, max, ⊕); this stacks limits correctly and looks like display math.
- Insert with `parse_xml(f'<m:oMath xmlns:m="...math">...')`. Word opens these as editable formulas.
- Prose complexity `O(b^d)`: use runs with `run.font.superscript = True`; leaving `^d`/`^{d/2}` literal looks like unfinished LaTeX.

## TOC that looks complete without pressing F9
- Field spanning paragraphs: begin + instrText (`TOC \o "1-2" \h \z \u`) + separate in the first entry paragraph, entries as plain text + right tab with `WD_TAB_LEADER.DOTS`, `fldChar end` run in the last entry paragraph.
- Add `<w:updateFields w:val="true"/>` to `settings.xml` so Word refreshes on open.
- Page numbers: render once with LibreOffice, match normalized heading text per page, write `toc_pages.json`, rebuild. Keep TOC on its own page and ≤~37 entries at 10 pt/1.0 spacing or it spills and shifts every page number.
- Any content change that adds/removes pages invalidates `toc_pages.json`: rebuild with it renamed, re-render, re-extract, rebuild again. Verify final page count and first/last TOC entries.

## Code/pseudocode blocks
- One paragraph per block, Consolas + 宋体 eastAsia at 8.2–9 pt, paragraph shading `w:shd fill=F4F4F4` inserted before `w:spacing/w:ind/w:jc/w:rPr`, `keep_together=True`.
- Long blocks can leave big page gaps; accept or split.
- Pseudocode label paragraph must be `keep_with_next=True` or it strands at page bottom (seen with 算法 3).

## Figures: size for the printed width, not the screen
- matplotlib fonts are absolute points; inserting a 7.8 in-wide figure at 14.6 cm scales everything by ~0.74, turning 7 pt labels into 5.2 pt. Size after render, not on screen.
- Fix by either raising font sizes ~1.3–1.5× or shrinking `figsize` toward 5.75 in, then re-render and check for box/text overflow. A 3×3 pipeline redraw was needed after a naive font bump.
- Do not put a title inside a figure when the docx already adds a `图 N` caption (duplicate).
- Numbers to compare go in a table; a small trend chart is fine but remove per-point labels that collide with axes.
- Missing glyphs: YaHei lacks superscripts ⁰/⁸ → write `3^8`, not `3⁸`.
- Compute derived labels in the figure script from source data (e.g. window codes from the cell pattern) instead of hardcoding; hardcoded codes silently disagreed with redrawn patterns.
- Verify every figure in the final PDF at 100 dpi; text overlap is obvious there and invisible when only viewing the PNG at 200 dpi.

## Board screenshots from the app itself (looks far better than matplotlib)
For the MyGo repo, use the native UI's headless tester instead of drawing boards:
- Write a temporary Go test in `ui/` (package ui) using `newTestApp(t)`, `app.st.modeIndex = 2` (玩家对战), `app.newGame()`, then legal alternating `app.pick(row,col)` calls, `tester := mygoui.NewTester(app.View(), 1180, 800)`, `tester.Advance(300ms)`, `tester.Frame()`, `png.Encode(tester.Image())`.
- `app.st.game.MoveCount` assert catches rejected moves. Move counts must obey alternation (black = white or white+1 after black's turn).
- Recommendation marker: set `app.board.HoverRow/HoverCol` to a free point; it renders a red-ringed preview stone. Say in the caption that the ring is a preview, not a played stone.
- Full-window screenshot at 14.6 cm keeps the app chrome; UI text is small but the board is clear. Cropping to board+side list is the fallback if labels must be readable.
- Delete the temporary test afterwards unless the user wants a permanent asset generator.

## Windows file locking
- WPS/Word can hold the docx open; `python-docx` save fails with `PermissionError` and `mv` with "another program is using this file". Never kill the office suite.
- Build with an env-overridable output: `OUT = Path(os.environ.get("REPORT_OUT", default))`, write to `…-终稿.docx`, continue TOC/verification there, then rename to the canonical name once the lock is gone.
- A stale `~$*.docx` lock file alone does not prove a lock; test with a rename.

## Verification (mandatory)
1. Reopen with python-docx; assert table count/widths, image extents ≤14.6 cm, `<m:oMath>` count.
2. Convert with LibreOffice to PDF, render pages via PyMuPDF at 100 dpi, and eyeball: table splits, figure/caption separation, equation glyphs, TOC page, screenshot cropping.
3. Check the first page of each major section and the references page; a near-empty trailing page means references should start on their own page or spacing should be tightened.
4. Rebuild after any figure/text change; numbers in prose must come from a JSON produced by the same run.

## Gotchas seen
- `keep_with_next` inside table cells is how you stop 1-row table spill.
- A 26-page report with 8 figures/12 tables is fine; don't pad with an abstract if the user says no.
- Commit via eval `commit` namespace if asked; never `git add`/`git commit`.
