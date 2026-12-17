---
name: gomoku-report-defense-qa
description: Build 答辩问答 prep from a Gomoku/course DOCX report by cross-checking its numbers against the actual source (E:/Gomoku report/classical etc.); use when asked what 老师会问 / 准备答辩 / 讲稿.
---

# 报告答辩问答准备（五子棋/课程报告）

## 触发
用户给出某份 docx（如 `report/classical/*.docx`）并问「老师会问什么」「怎么答辩」。不要只复述报告——必须回代码核数。

## 步骤
1. `read` 报告 docx 全文；同时 `ls` 同目录（`build_report.py`、`results.json`、`measure.py` 是数字来源）。
2. 定位对应引擎源码并读关键路径：`classical_worker/{config,patterns,position,threats,search,tt}.py`。抓这些事实：深度/宽度/预算/置换表容量/截止系数、必胜分与阈值、排序键元组、强制手顺序、候选半径、空盘特判。
3. `jq` 读 `results.json`，把表 7–9 的数字与原始记录对齐。
4. 输出结构（中文，可直接背）：
   - 「先背这组数字」表：值 + 出处（章节/符号）
   - 分组 Q&A：基础（算法本质/复杂度/空盘候选）→ 表示与评估 → 搜索与剪枝 → 实验数据 → 漏洞与标准答法 → 3 分钟自述 → 答不上来的兜底话术
   - 每个答案给代码符号或公式，不只给结论
5. 主动找**自相矛盾**并给解释，这是最高价值部分（见下表）。

## 已知陷阱（历次实践）
- 式 (2-2) 行动集要求邻域有子，空盘为空集；代码 `best_move` 特判 `(7,7)`。
- 表 8（单局面 0.2 s → 4.7 层）与表 9（整局平均 2.15 层）口径不同：整局含 `depth_reached=0` 的短路手。
- Word 上标丢失：Alpha-Beta 应写 $O(b^{d/2})$，不是 bd/2。
- 置换表必胜分必须 ply 修正（`to_table`/`from_table`）——经典考点。
- 预算超时：p95/最大可能 > 预算（0.2 s 下 0.204/0.219），检查粒度每 16 节点；如实承认。
- 胜率样本：10 局 8 胜单侧二项 p≈5.5%，只算方向性证据。
- VCF 不查反四、固定宽度可能裁掉唯一防守点、窗口重复计分 —— 直接引报告表 10 的局限表。

## 语气
学生要背下来，答案必须短、有数、有代码符号；漏洞部分给「老师会怎么问 → 你答」三列表格，不要辩解式长段。
