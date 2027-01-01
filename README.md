# Novartis · Breast Cancer Progression Prediction · 诺华乳腺癌进展预测

[Competition · 竞赛主页](https://www.kaggle.com/competitions/novartis-breastcancer) · [提交记录](https://www.kaggle.com/competitions/novartis-breastcancer/submissions) · [Experiment log · 实验日志](reports/submissions.md)

This Kaggle project estimates breast cancer progression risk using clinical records and measurements from the first 99 days of treatment. Higher scores indicate higher predicted risk.

使用治疗开始后前 99 天内可获得的临床和测量信息，预测乳腺癌患者的疾病进展风险。风险分数越高，表示模型预测的进展风险越高。

> For competition research only. 仅供竞赛研究，不用于临床决策。

## Submissions · 提交历史

[V1 notebook](kaggle/Novartis_V1.ipynb) combines a pairwise ranker (50%) with three CatBoost models (35%, 10%, 5%). Its public score was **0.70**. The reported local C-index covers the registry cohort only.

[V2 notebook](kaggle/Novartis_V2.ipynb) adds a cross-fitted neighbor feature and separate blending rules for registry and trial patients. 

[V3 notebook](kaggle/Novartis_V3.ipynb) combines a kernel ranker (57%), a clinical classifier (38%) and a ridge Cox model of follow-up dynamics (5%) using the same weights across cohorts. [V1–V3 · 版本对比](reports/submissions.md)

| 版本 | 日期（北京时间） | 方案 | 本地 OOF C-index | Public Score | 状态 |
| --- | --- | --- | ---: | ---: | --- |
| [V1](kaggle/Novartis_V1.ipynb) | 2027-01-01 | 四模型固定权重融合 | 0.65747 | **0.70** | [成功](https://www.kaggle.com/code/jack1998li/novartis-v1?scriptVersionId=391092759) |
| [V2](kaggle/Novartis_V2.ipynb) | 2027-01-01 | Day 99 分研究来源融合 | 0.65799 | **0.71** | [成功](https://www.kaggle.com/code/jack1998li/novartis-v1?scriptVersionId=391106362) |
| [V3](kaggle/Novartis_V3.ipynb) | 2027-01-01 | 临床随访动态与单层融合 | 未报告 | **0.70** | [成功](https://www.kaggle.com/code/jack1998li/novartis-v1?scriptVersionId=391453686) |

V3 采用统一权重，加入随访变化幅度的岭惩罚 Cox 分支，按研究来源分别排名。公开榜为 **0.70**，较 V2 低 **0.01**。

V2 公开榜得分为 **0.71**，较 V1 的 0.70 提高 **0.01**。登记组和临床试验组分别采用不同权重，试验组另加有界校正。训练集未提供临床试验组标签。

本地结果取自 V1 笔记本，仅覆盖登记研究，采用 6 次五折验证。公开榜使用隐藏测试数据，两项分数不能直接相减来估计模型提升。私榜成绩尚未公布。

## Repository guide · 仓库说明

| 文件 | 内容 |
| --- | --- |
| [实验日志](reports/submissions.md) | V1–V3 的特征、训练、融合公式和验证范围 |
| [融合参数](artifacts/final_weights.json) | 各版顶层权重及 V2 试验组校正参数 |
| [实验结果](artifacts/experiment_results.json) | 提交链接、状态、本地验证和公开榜成绩。未报告的数值记为 `null` |
| [依赖](requirements.txt) | 三版直接导入的第三方 Python 包 |

The notebooks are self-contained. The JSON files document the experiments and are not required at runtime.

三版 Notebook 可独立运行，JSON 用于查阅记录。权重文件记录融合系数，不包含训练后的模型参数。仓库未提供逐折成绩、训练后特征清单或患者数据。

## Reproduction · 复现与记录

For local Python environments, run `python -m pip install -r requirements.txt` before opening a notebook. The dependency list is unpinned because the exact competition environment was not exported.

Attach the official competition data once, disable internet access and run all cells on CPU. Select `submission.csv` from the saved version for Kaggle’s hidden test run.

1. 在 Kaggle 打开对应版本的 Notebook，挂载一份[官方数据](https://www.kaggle.com/competitions/novartis-breastcancer/data)，选择 CPU 并关闭网络。
2. 运行 Save & Run All，确认生成 `/kaggle/working/submission.csv`。开发集只有 6 行，提交时平台会在隐藏数据上重新执行。
3. 后续提交在 `kaggle/` 下保留独立版本，在实验日志追加变更、验证结果、Kaggle 版本链接和评分，再更新上表。仓库不存储患者数据。

## Attribution · 来源

See [NOTICE.md](NOTICE.md) for upstream authors and modifications and [LICENSE](LICENSE) for the MIT and Apache 2.0 license texts.

上游署名和改编说明已集中到 [NOTICE.md](NOTICE.md)。各组件沿用其适用许可。
