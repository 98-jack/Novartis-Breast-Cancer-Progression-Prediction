# 提交日志

[项目首页](../README.md) · [Kaggle 提交历史](https://www.kaggle.com/competitions/novartis-breastcancer/submissions)

## V1 · 2027-01-01（北京时间）· 四模型固定权重基线

**Succeeded · Public Score 0.70**。首次提交，尚无前一版可比较。私榜未公布。

- [V1 代码](../kaggle/Novartis_V1.ipynb) · [实际提交的 Version 1](https://www.kaggle.com/code/jack1998li/novartis-v1?scriptVersionId=391092759)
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

1. 在 Kaggle 挂载官方数据，使用 CPU，关闭互联网。实际提交时将原笔记本各代码单元按顺序合并，Markdown 转为 Python 注释。GitHub 保留分单元的执行代码。说明文字集中在 Markdown 文档中。
2. 通过 Save & Run All 保存 Version 1。根据当前测试集生成 `submission.csv` 并校验行数、编号和预测值。
3. 选择该版本和输出文件提交。平台在隐藏集重新运行，提交页显示成功，公开榜为 **0.70**。

原笔记本报告登记研究 6 次五折平均 OOF C-index 为 **0.65747**，本次未独立复算。一次公开榜成绩无法判断各模型的独立贡献。

### 后续对照建议

先保持训练数据、特征和折划分不变，比较当前权重与四模型等权融合，记录各次验证的配对差异。该对照尚未提交。

---

## V2 · 2027-01-01（北京时间）· Day 99 分研究来源融合

[Notebook](../kaggle/Novartis_V2.ipynb) · [Kaggle Version 2](https://www.kaggle.com/code/jack1998li/novartis-v1?scriptVersionId=391106362)

**Succeeded · Public Score 0.71**。相比 V1 的 0.70 提高 **0.01**，私榜尚未公布。

### 相比 V1 的调整

V1 已按研究来源分别排序。V2 进一步为登记研究与临床试验使用不同的融合公式。两版均使用登记研究标签训练，最终输出各来源内的风险百分位。

| 环节 | V1 | V2 |
| --- | --- | --- |
| 核排序 | 二次核成对排序 | 加入森林相似度选出的 50 名近邻的结局信号（`forest50`），训练样本通过内层分折排除自身结局 |
| 登记组 | 核排序 50%、临床分类 35%、临床与测量分类 10%、生存模型 5% | 核排序 55%、临床多时间点分类 20%、近期治疗特征模型组合 25% |
| 临床试验组 | 与登记组共用固定权重 | 先按 60%、25%、15% 合并核排序、临床分类和近期治疗模型，再根据 Day 99 集成结果校正 |
| 时间信息 | 多时间点分类与多尺度生存模型 | 增加既往治疗时效和测量窗口。试验组引入 Day 99 七模型集成及限制平均生存时间（RMST）预测 |
| 导出校验 | 检查编号、行数及预测值 | 写出 CSV 后回读，逐项核对患者顺序和预测值 |

试验组以基础分数 $s$ 和 Day 99 分数 $d$ 计算 $s + 0.25 \times \mathrm{clip}(d-s,-0.60,0.60)$。校正幅度最多为 ±0.15 个正态分位分数单位，随后才换算为组内百分位。

### 验证范围与复现

附件未提供可核验的 V2 整体 OOF 分数。训练集缺少临床试验组标签，无法独立验证这一分支。多项改动同时上线，公开榜变化无法归因于某一项。后续可固定分折，依次比较加入近邻特征和调整融合权重的效果。

Kaggle 使用 CPU、关闭网络，挂载官方数据并导出 `submission.csv`。GitHub 保留分单元结构，统一了 V2 标识和相关函数名。提交快照的模型公式与权重未改动。两版的改编来源见 [NOTICE.md](../NOTICE.md)，许可原文见 [LICENSE](../LICENSE)。

---

## V3 · 2027-01-01（北京时间）· 临床随访动态

[Notebook](../kaggle/Novartis_V3.ipynb) · [Kaggle Version 3](https://www.kaggle.com/code/jack1998li/novartis-v1?scriptVersionId=391453686) · **Public Score 0.70**，与 V1 持平，较 V2 下降 0.01。

V3 去掉 V2 的 Day 99 多层融合和试验组单独校正。两组均按近邻核排序 57%、临床多时间点分类 38%、随访动态岭惩罚 Cox 5% 融合，再分别计算组内风险百分位。新增分支按实际随访间隔计算生命体征、ECOG、心电和问卷指标的变化速度与加速度幅度，反映随访指标波动，不能直接解释为肿瘤大小变化。

本次同时调整了特征和融合公式，无法单独判断动态特征的贡献。附件未报告 V3 整体 OOF 分数。近邻方法参考 [Women Alike](https://www.kaggle.com/code/aikhmelnytskyy/who-progresses-first-women-alike-five-views?scriptVersionId=390118280)，基础模型来源见 [NOTICE.md](../NOTICE.md)。
