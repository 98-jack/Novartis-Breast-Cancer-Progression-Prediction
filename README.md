# Novartis · Breast Cancer Progression Prediction

[竞赛主页](https://www.kaggle.com/competitions/novartis-breastcancer) · [提交记录](https://www.kaggle.com/competitions/novartis-breastcancer/submissions) · [实验日志](reports/submissions.md)

使用治疗前 99 天内可获得的临床和测量信息，预测乳腺癌患者的疾病进展风险。风险分数越高，表示模型预测的进展风险越高。

## 提交历史

| 版本 | 日期（北京时间） | 方案 | 本地 OOF C-index | Public Score | 状态 |
| --- | --- | --- | ---: | ---: | --- |
| [V1](kaggle/Novartis_V1.ipynb) | 2027-01-01 | 四模型固定权重融合 | 0.65747 | **0.70** | [成功](https://www.kaggle.com/code/jack1998li/novartis-v1?scriptVersionId=391092759) |

本地结果取自 V1 笔记本，仅覆盖登记研究，采用 6 次五折验证。公开榜使用隐藏测试数据，两项分数不能直接相减来估计模型提升。私榜成绩尚未公布。

## 复现与记录

1. 在 Kaggle 打开对应版本的 Notebook，挂载一份[官方数据](https://www.kaggle.com/competitions/novartis-breastcancer/data)，选择 CPU 并关闭网络。
2. 运行 Save & Run All，确认生成 `/kaggle/working/submission.csv`。开发集只有 6 行，提交时平台会在隐藏数据上重新执行。
3. 后续提交在 `kaggle/` 下保留独立版本，在实验日志追加变更、验证结果、Kaggle 版本链接和评分，再更新上表。仓库不存储患者数据。

## 来源

参考 [Zikuan Qi 的项目](https://github.com/zikuanqi/Novartis-Breast-Cancer-Progression-Prediction/tree/6d94f2cadeb3c302759b5a2e7fe7aacd8ce56f2f) 的目录组织和建模实现。V1 笔记本末尾保留各上游来源、修改说明及 MIT 和 Apache 2.0 许可文本。
