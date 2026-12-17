---
name: ml-course-assignment-suite
description: 按课程要求 DOCX 模板构建完整中文机器学习大作业包：数据集、可复现代码、含 OMML 公式/图表/三线表的 DOCX 报告、带备注的 PPTX 与逐页演讲稿，并做渲染核验。
---

## 适用场景

用户要求交付完整课程大作业/课程设计包：报告 + PPT + 演讲稿 + 代码，通常面向机器学习/数据分析类课程。需求以 DOCX 模板给出，数据集多来自 UCI/sklearn 等公开源。

## 产出目录

```
project/
  data/                 原始数据（保留 csv，删掉压缩包）
  src/config.py         路径、特征列表、随机种子
  src/data.py           加载 / 特征工程 / 预处理 / 划分
  src/train.py          调参、OOF 阈值、指标、results.json、模型文件
  src/figures.py        由 results.json 生成 EDA 与结果图
  src/build_report.py   DOCX（默认严格模板模式）
  src/build_pptx.py     PPTX + 讲者备注
  src/build_speech.py   演讲稿 DOCX + MD
  tests/test_data.py
  output/results.json   所有数字的唯一来源
  figures/ report/ pptx/ speech/
  README.md requirements.txt
```

## 流程

1. 用 `read` 读取需求与模板 DOCX，逐条摘出评分项。
2. 选有自然二分类标签的真实数据集，先排查泄漏列（如营销数据中的通话时长）。
3. `data.py`：剔除结果后置列、处理哨兵值（如 `999` 表示缺失）、对长尾做 log1p、合并稀有类别、`ColumnTransformer`、分层划分。
4. `train.py`：至少两类模型（线性 + 树集成），网格搜索用 3 折、最终评估用 5 折；阈值只在训练集 OOF 预测上确定；指标含 accuracy/precision/recall/F1/ROC-AUC/PR-AUC/Brier/logloss/KS/top-20% lift 与 capture；保存预测 npz。
5. `figures.py`：目标分布、特征分布、相关性、ROC/PR、混淆矩阵、阈值扫描、特征重要性、学习曲线、终端截图。中文字体显式指定；图内不再重复标题，由 DOCX 题注承担。
6. 报告只从 `results.json` 读取数字，禁止手填。
7. PPT 16:9，约 15–20 页，每页有备注；演讲稿含逐页时长表。
8. 核验后清理预览图与临时文件。

## 报告排版要点

- A4，页边距约 2.54/3.18 cm；宋体/Times 12 pt，1.5 倍行距，首行缩进 24 pt。
- 只用三线表；表头行设置最小高度、`cantSplit`、`tblHeader` 以便跨页重复。
- 阈值单独成列；窄列里的长标签会严重换行。列数过多时拆分或缩短表头。
- OMML 公式用 `m:sSub`/`m:sSup`/`m:f`；求和上下限手动用 `m:limLow`/`m:limUpp`，避免行内 `m:nary` 错位。
- 终端截图字号足够大（图幅约 9×6 in 时至少 11 pt 等宽字体），缩放到正文宽度后仍可读。
- 最后一个代码块控制在 7 行内且不加多余空段，避免溢出空白页。

## 严格模板模式（用户要求严格按模板）

只保留模板规定的章节，不额外增加摘要/关键词/目录/页眉/总结/参考文献/附录，也不插 TOC 域。结构按模板编号逐条对应（绪论小节、项目方案小节、优缺点与改进、训练/测试/泛化误差等），每节内容完整但不过度扩写。正文从第 1 页起编号，页码仅放页脚。构建时用精简 builder 复用完整版 builder 的排版与 OMML 辅助函数，然后用脚本断言各 Heading 标题存在、禁止章节数为零。

## PPT 常见坑

- 用 Aspose.Slides 渲染后逐页检查；预览水印仅用于检查。
- 卡片内长公式会溢出到相邻条目：缩小字号或加宽卡片。
- 表格高度按表头 + 行数 × 行高估算，后续卡片放在表格下方计算位置，不要估计 y。
- 混淆矩阵与阈值曲线不要挤在同一页，拆成两页。
- 检查 `left + width <= slide_width`，同时目视检查文字碰撞。

## 演讲稿

约 15–20 页，10–12 分钟；每页 30–45 秒，带累计时间表与过渡语，附若干有数据支撑的答辩问答。

## 核验清单

- `python -m unittest discover -s tests -v` 全绿。
- 所有产出由 `results.json` 重建，不缺失字段。
- 评测库渲染页数受限时，可删除正文前/后元素构造头部/尾部探针 DOCX 分别渲染检查。
- 同时装 DOCX 与 PPTX 评测库可能因共享反射模块冲突：用前只保留当前任务所需的那个。
- 完整模式保留可更新的 TOC 域；严格模式无 TOC。不要保存被评测库更新过的 DOCX（会写入评测声明）。
- 交付前删除 `output/preview`、拼图预览、压缩包、`__pycache__`。
