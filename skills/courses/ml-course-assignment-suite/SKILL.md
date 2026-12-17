---
name: ml-course-assignment-suite
description: "Build a complete Chinese ML course assignment package (dataset, reproducible code, DOCX report with OMML/figures/tables, PPTX with notes, per-slide speech, verification) from a requirements/template DOCX; includes strict-template report mode."
x-omp-provenance:
  generator: manage_skill
  created: 2026-12-03T06:45:46.005Z
  updated: 2026-12-03T07:17:21.653Z
  sessions:
    - 01a23a78-073a-73f8-a89f-1c52bb29d36d
  projects:
    - E:\learn
---

## When to use

User asks for a 大作业/课程设计 package: 报告 + PPT + 演讲稿 + 代码, especially 实用机器学习/数据分析. Requirements come as a DOCX template; dataset is usually UCI/sklearn.

## Deliverable layout

```
project/
  data/                 raw dataset (keep csv, drop zips)
  src/config.py         paths, feature lists, seed
  src/data.py           load / feature engineering / preprocessor / split
  src/train.py          tuning, OOF threshold, metrics, results.json, joblib
  src/figures.py        EDA + results figures from results.json
  src/build_report.py   DOCX (strict template by default)
  src/build_pptx.py     PPTX + speaker notes
  src/build_speech.py   speech DOCX + MD
  tests/test_data.py
  output/results.json   single source of truth for every number
  figures/ report/ pptx/ speech/
  README.md requirements.txt
```

## Pipeline

1. Read requirement + template DOCX with `read`; extract scoring items verbatim.
2. Pick a real dataset with a natural binary target. Check leakage first (e.g. bank marketing `duration`).
3. Write `data.py`: drop post-outcome columns, sentinel handling (`pdays=999`), log1p long tails, rare-category merge, `ColumnTransformer`, stratified split.
4. `train.py`: two model families (linear + tree ensemble), 3-fold PR-AUC grid, 5-fold CV, threshold from training OOF predictions only, metrics: accuracy/precision/recall/F1/ROC-AUC/PR-AUC/Brier/logloss/KS/top-20% lift & capture; save predictions npz.
5. `figures.py`: target distribution, feature distributions, correlation, ROC/PR, confusion, threshold scan, importance, learning curve, terminal screenshot. Use Microsoft YaHei; no in-figure title if the DOCX caption already names it.
6. Build report from `results.json` only; never hand-type numbers.
7. Build PPT 16:9, ~18 slides, notes on every slide, per-slide speech with timing table.
8. Verify, then clean previews.

## Report specifics

- A4, 2.54/3.18 cm margins, 宋体/Times 12 pt, 1.5 line spacing, first-line indent 24 pt.
- Three-line tables only; set header row `height=Cm(0.85)`, `AT_LEAST`, `cantSplit`, `tblHeader`.
- Put threshold in its own column; long labels in narrow columns wrap badly. Use 8 columns: 方案/τ/accuracy/precision/recall/F1/ROC-AUC/PR-AUC.
- OMML: use `m:sSub`/`m:sSup`/`m:f`, manual `m:limLow`/`m:limUpp` for ∑ limits; no `m:nary` inline.
- Terminal screenshot: >=11 pt monospace in a 8.8×6.4 in figure, else unreadable when scaled to 14 cm.
- Keep the last code block <=7 lines and no trailing spacer, or it spills a blank page.

## Strict-template mode (user says 严格按模板)

When the user rejects "补丁" sections, ship only:

1. Cover: `《实用机器学习》课程报告` + 班级/学号/姓名 on separate centered lines.
2. `I 题目` + actual project title.
3. `II 报告`.
4. `1、机器学习技术概述` with exactly `（1）`–`（5）`.
5. `2、针对你所构建的数据分析项目解决方案……` using the template's full heading, with exactly `（1）`–`（3）`:
   - (1) 算法1/算法2: input, output, model formulas, steps, results + terminal screenshot discussion.
   - (2) 算法1/算法2: `1）优点 2）缺点 3）改进方法`.
   - (3) `1）训练误差 2）测试误差 3）泛化误差`, with CV table and learning curve.

Never include 摘要/关键词/目录/页眉/总结/参考文献/附录 in strict mode. No TOC field. Page numbers in footer only, body starts at 1. Target ~5.8k Chinese chars, 5 figures (ROC/PR, confusion, terminal, importance, learning), 5 tables (preprocessing, results, improvement, CV, business), 6 equations. Build with a thin builder importing shared layout/OMML helpers from a separate full builder; verify by listing Heading paragraphs and asserting the forbidden section names count is zero.

## PPT pitfalls

- Render with Aspose.Slides and inspect every slide; watermark is preview-only.
- Long formulas in a bounded card overflow into adjacent bullets: shrink font or widen card.
- Table height: `header + rows*row_h`; place following cards below it, not at a guessed y.
- Do not split confusion matrix and threshold curves onto one crowded slide; use two slides.
- Check shapes with `left+width <= slide_width`, but also visually check text collisions.

## Speech

18 slides, ~11 min: 30–45 s each; include cumulative timing table, transitions, 8 Q&A with data-backed answers.

## Verification checklist

- `python -m unittest discover -s tests -v` green.
- Rebuild all artifacts from `results.json`; no missing `weighted_variant` keys.
- Aspose.Words truncates around 10 pages: build tail/mid probe DOCX by deleting body elements before/after a heading, then render.
- Aspose.Words and Aspose.Slides conflict on `aspose.pyreflection`; reinstall `aspose-words` for DOCX, `aspose-slides` for PPTX, not both at once.
- Keep TOC as a field with `w:updateFields=true` in full mode; strict mode has no TOC. Never save an Aspose-updated DOCX (it inserts an evaluation notice).
- Full mode: 9 images, 8 tables, 6 OMML equations. Strict mode: 5 images, 5 tables, 6 equations; CN chars >= 2500 (target ~5.8k).
- Remove `output/preview`, `_contact.png`, zips, `__pycache__` before handoff.
