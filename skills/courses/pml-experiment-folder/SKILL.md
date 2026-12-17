---
name: pml-experiment-folder
description: "Build a new 实用机器学习 experiment folder in this repo (src/tests/output/report layout, Chinese report md + docx, cross-validation against sklearn/mlxtend)"
---

Creating an experiment folder for the 实用机器学习 course repo (`E:/机器学习实验`) that follows the established layout of 实验1-CART决策树 and 实验3-DBSCAN聚类.

## Layout to create

```
实验N-<算法名>/
├─ README.md            # 目录结构表 + 运行方式 + 主要产出表 + 算法要点
├─ requirements.txt    # 与实际 import 的包一致
├─ run.py               # 依赖检查 + sys.path 注入 + 调 src.main.main()
├─ data/                # 数据集副本（原始资料只读，不要改 实用机器学习-实验N+M/）
├─ src/
│  ├─ config.py         # 路径 / 超参 / 扫描范围，全部常量集中这里
│  ├─ data_loader.py    # 读取 + 清洗 + 概况统计
│  ├─ <algorithm>.py    # 算法本体：不含任何文件读写或绘图
│  ├─ rules.py / evaluate.py   # 规则生成或评估指标、参数扫描
│  ├─ visualize.py      # matplotlib 绘图（中文字体）
│  └─ main.py           # 流程编排 + results.json 落盘
├─ tests/
│  ├─ test_<x>.py              # unittest，可直接 python 运行
│  └─ validate_against_<lib>.py  # 与 sklearn / mlxtend 对拍
├─ output/              # 图片 + CSV 导出
└─ report/
   ├─ <实验N报告>.md
   ├─ 实用机器学习-实验N报告.docx   # 由 build_report.py 生成
   ├─ build_report.py
   ├─ results.json
   └─ run_log.txt
```

## Conventions

- Python 3.12，解释器用仓库根目录 `.venv/Scripts/python.exe`；本机默认 `python`（D 盘）没装科学计算包，run.py 必须先做依赖检查并打印正确用法。
- 路径一律用 `Path(__file__).resolve().parent.parent` 推导绝对路径，脚本可从任意 cwd 运行。
- 算法模块零 I/O、零绘图，可单独测试。
- matplotlib 中文字体：依次尝试 Microsoft YaHei / SimHei / Noto Sans SC / SimSun，并设 `axes.unicode_minus = False`。
- 报告 md 为纯文本、章节按「一、实验目的 / 二、实验内容 / 三、实验操作步骤 / 四、实验结果及分析 / 五、实验总结」，中文与英文数字之间不留空格，计数用顿号；docx 由 `report/build_report.py` 用 python-docx 生成（宋体正文、黑体标题、首行缩进 2 字符、1.5 倍行距、代码段灰底 Consolas 9pt、图居中带题注、表格 Table Grid）。实验一报告的 build_report.py 可直接作为模板复制。
- 报告中每个数字都要与 results.json / 运行输出一致，改动后重跑 run.py 再改文字。

## Verification

1. `python tests/test_<x>.py` 全绿。
2. `python tests/validate_against_<lib>.py` 与标准库逐条对拍，不一致时打印明细并以非零码退出。
3. `python run.py` 跑通，落盘 output/ 与 report/results.json。
4. 至少打开一张图确认中文渲染与坐标正确。
5. 清理 __pycache__ 与临时下载文件。

## Notes

- 用户要求不执行 git 提交；提交要用 eval 的 commit 命名空间，不能用 git add/commit。
- 数据集常常联网拉取（GitHub raw）；若讲义给的 seaborn 数据集已下线，改用讲义里另一个给出的真实数据源，并在 README 与报告中写明偏离原因；下载文件随工程附带以便离线运行。
