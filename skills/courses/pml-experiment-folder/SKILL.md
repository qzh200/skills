---
name: pml-experiment-folder
description: 为机器学习课程实验新建标准实验目录（src/tests/output/report 布局、中文实验报告 md 与 python-docx 生成 docx、与 sklearn/mlxtend 等库逐条交叉验证）。
---

## 适用场景

需要在课程实验仓库中新增一个独立实验目录，遵循已有实验的固定布局，交付可运行代码、测试、图表与中文实验报告 DOCX。

## 目录布局

```
实验N-<算法名>/
├─ README.md              # 目录结构表 + 运行方式 + 主要产出 + 算法要点
├─ requirements.txt       # 与实际 import 一致
├─ run.py                 # 依赖检查 + sys.path 注入 + 调用 src.main
├─ data/                  # 数据集副本（原始资料只读）
├─ src/
│  ├─ config.py           # 路径 / 超参 / 扫描范围集中于此
│  ├─ data_loader.py      # 读取 + 清洗 + 统计概况
│  ├─ <algorithm>.py      # 算法本体：零文件读写、零绘图
│  ├─ rules.py / evaluate.py  # 规则生成或指标与参数扫描
│  ├─ visualize.py        # matplotlib 绘图（中文字体）
│  └─ main.py             # 流程编排 + results.json 落盘
├─ tests/
│  ├─ test_<x>.py                  # unittest，可直接 python 运行
│  └─ validate_against_<lib>.py    # 与 sklearn/mlxtend 等标准实现对拍
├─ output/                # 图片 + CSV
└─ report/
   ├─ <实验N报告>.md
   ├─ <实验N报告>.docx    # 由 build_report.py 生成
   ├─ build_report.py
   ├─ results.json
   └─ run_log.txt
```

## 约定

- 路径一律用 `Path(__file__).resolve().parent.parent` 推导绝对路径，保证任意 cwd 可运行。
- `run.py` 先做依赖检查，缺包时打印所用解释器与安装提示；解释器以项目虚拟环境为准。
- 算法模块零 I/O、零绘图，可单独实例化与测试。
- matplotlib 中文字体依次尝试 Microsoft YaHei / SimHei / Noto Sans SC / SimSun，并设 `axes.unicode_minus = False`。
- 报告 md 结构：实验目的 / 实验内容 / 实验操作步骤 / 实验结果及分析 / 实验总结；中文与英文数字之间不加空格，并列计数用顿号。
- DOCX 由 `report/build_report.py` 用 python-docx 生成：宋体正文、黑体标题、首行缩进 2 字符、1.5 倍行距、代码段灰底等宽 9 pt、图居中带题注、表格 Table Grid。
- 报告中每个数字都要与 `results.json` 或运行输出一致；代码改动后先重跑再更新文字。

## 核验步骤

1. `python tests/test_<x>.py` 全绿。
2. `python tests/validate_against_<lib>.py` 与标准库实现逐条对拍，不一致时打印明细并以非零码退出。
3. `python run.py` 跑通，生成 `output/` 与 `report/results.json`。
4. 打开至少一张图确认中文渲染与坐标轴正确。
5. 清理 `__pycache__` 与临时下载文件。

## 常见坑

- 课件给的数据集接口可能已下线：改用其他公开真实数据源时，在 README 与报告中写明偏离原因；下载的数据随工程附带以支持离线运行。
- 不要修改只读的原始实验资料目录，只操作新实验目录。
- 提交若被要求，用选择性暂存按主题提交，避免扫入缓存与输出临时文件。
