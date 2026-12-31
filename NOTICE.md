# Attribution · 来源与修改记录

[LICENSE](LICENSE) 收录上游 MIT 和 Apache 2.0 许可原文。Zikuan Qi 的 MIT 声明适用于其授权的代码，Apache 2.0 组件沿用相应许可。赛事数据不在本仓库的授权范围内。两版 Notebook 已移除叙述性文字，保留来源与改编标识。[版本说明与成绩](reports/submissions.md)

## V1 · 引用与修改说明

V1 使用的 registry.py 组件 取自 Zikuan Qi 的 [Novartis 项目固定版本](https://github.com/zikuanqi/Novartis-Breast-Cancer-Progression-Prediction/tree/6d94f2cadeb3c302759b5a2e7fe7aacd8ce56f2f/src)，版权归原作者所有。许可原文见根目录 LICENSE。上游的[来源记录](https://github.com/zikuanqi/Novartis-Breast-Cancer-Progression-Prediction/blob/6d94f2cadeb3c302759b5a2e7fe7aacd8ce56f2f/references/ATTRIBUTION.md)说明了各部分的归属。

- Cao 特征、预处理、折划分和多尺度 CatBoost 源于 [caoyupeng 的 V1](https://www.kaggle.com/code/caoyupeng/novartis-bc-v1-probit-ensemble) 及其移植版本。
- 紧凑特征与时间点分类参考 [goodpjw2008 的双研究融合](https://www.kaggle.com/code/goodpjw2008/novartis-bc-two-study-survival-blend-lb-0-71)，相关工作包括 [prvsiyan](https://www.kaggle.com/code/prvsiyan/breasts-and-hope) 和 [kalidenaiarys](https://www.kaggle.com/code/kalidenaiarys/novartis-lb-0-71-clinical-cox-domain-ranks)。
- Codex 于 2027-01-01 从 cao_probit_v1、model_zoo、horizon_models、pjw_features 和 pjw_k1 选取本次所需的函数、常量和类，合并导入并重命名 PJW 的同名辅助代码。已去掉训练入口、全局警告屏蔽、缓存和无关模型。外层调度、每折特征筛选、等权对照、风险检查、日志以及离线入口由本项目单独实现。
- 本目录不含赛事数据、真实预测、账号信息或外部模型权重。


## V2 · Day 99 代码归属和改动

V2 的 Day 99 相关单元改编自 [goodpjw2008 公开版本 390287248](https://www.kaggle.com/code/goodpjw2008/novartis-bc-day-99-no-test-row-fits-lb-0-74?scriptVersionId=390287248)。该版本标注 Apache License 2.0。原作和上游作者保留相应权利。代码来源还包括以下作品。

- [Roman M 的 Day 99 v19](https://www.kaggle.com/code/helloromiro/day-99-ranking-breast-cancer-progression?scriptVersionId=389384867) 和 [kozykappa 的 The Deciding Vote](https://www.kaggle.com/code/kozykappa/breasts-hope-0-74-lb-the-deciding-vote) 提供模型组织与受限时间校正。
- [prvsiyan](https://www.kaggle.com/code/prvsiyan/rank-1-breasts-and-hope-ensemble) 与 [Siem Mebrahtu](https://www.kaggle.com/code/siemmebrahtu/novartis-public-blend-weights-solved-again) 提供多视角排序、公开系数与校正。
- [AlekseiProvorov](https://www.kaggle.com/code/leoprovorov/novartis-day-100-risk-set)、[caoyupeng / SpeedSci](https://www.kaggle.com/code/caoyupeng/novartis-bc-v13-peak-072)、[Kaliden Aiarys](https://www.kaggle.com/code/kalidenaiarys/novartis-clinical-cox-7-ranker-0-73-recipe)、[Hanif Noer Rofiq](https://www.kaggle.com/code/hanifnoerrofiq/novartis-clinical-cox-comparable-pairs)、Malyshev Danil 和 goodpjw2008 贡献临床特征、生存时间估计、比较对和区间风险等组件。
- 近邻特征的思路参考 [aikhmelnytskyy 的 Women Alike](https://www.kaggle.com/code/aikhmelnytskyy/who-progresses-first-women-alike-five-views?scriptVersionId=390118280)。本地独立实现相似度、分折计算和风险融合。V1 代码的来源及改动见随附说明。

Codex 的改动包括移除外部预训练模型、测试患者拟合、公榜求权器和联网依赖，缩减集成次数，重写二次核优化和成对梯度，复用临床时间模型，加入训练折内近邻、分来源融合、调整上限和提交校验。保留的部分固定系数由上游参考公榜选取。未使用 TabPFN 或 SurvivalPFN 的权重、安装包及模型代码。保留 Apache 2.0 和 MIT 许可原文。
