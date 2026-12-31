# 提交日志

[项目首页](../README.md) · [Kaggle 提交历史](https://www.kaggle.com/competitions/novartis-breastcancer/submissions)

## V1 · 2027-01-01（北京时间）· 四模型固定权重基线

**Succeeded · Public Score 0.70**。首次提交，尚无前一版可比较。私榜未公布。

- [原始 Notebook](../kaggle/Novartis_V1.ipynb) · [实际提交的 Version 1](https://www.kaggle.com/code/jack1998li/novartis-v1?scriptVersionId=391092759)
- Kaggle 描述为 `Novartis V1 | First test | Four-model fixed-weight ensemble`。
- 目标为验证从特征构建到隐藏集预测的完整流程，建立后续迭代的对照。

### 训练与融合

使用全部 1,146 名登记研究患者训练，输入特征截至第 99 天。按研究来源分别处理模型输出，进行秩变换和固定权重融合。最终在各来源内计算百分位秩，并按示例提交的患者编号对齐。

| 模型 | 权重 |
| --- | ---: |
| 二次核成对排序 | 50% |
| 多时间点 CatBoost，临床特征 | 35% |
| 多时间点 CatBoost，临床与测量特征 | 10% |
| 多尺度 CatBoost 生存模型 | 5% |

### 运行与验证

1. 在 Kaggle 挂载官方数据，使用 CPU，关闭互联网。实际提交时将原笔记本各代码单元按顺序合并，Markdown 转为 Python 注释。仓库保留分单元形式及许可文本。
2. 通过 Save & Run All 保存 Version 1。根据当前测试集生成 `submission.csv` 并校验行数、编号和预测值。
3. 选择该版本和输出文件提交。平台在隐藏集重新运行，提交页显示成功，公开榜为 **0.70**。

原笔记本报告登记研究 6 次五折平均 OOF C-index 为 **0.65747**，本次未独立复算。一次公开榜成绩无法判断各模型的独立贡献。

### 后续对照建议

先保持训练数据、特征和折划分不变，比较当前权重与四模型等权融合，记录各次验证的配对差异。该对照尚未提交。

---

后续每版请追加日期、版本链接、相对上一版的变更、验证范围和结果、运行状态、公开榜得分及下一步判断。
