# 统计迁移学习论文选读

[English](README.md) · [BibTeX](references.bib) · [可下载的 PDF](papers/) · [模拟复现指南](SIMULATIONS.md)

目标样本很少时，其他研究里的哪些信息可以借来用？这份书单从高维回归出发，重点看选源、逐样本加权和图模型。

**想一起做模拟，建议从 [RIW-TL 的 R 示例](SIMULATIONS.md#riw-tl) 开始。** 同一批数据上，可以直接比较只用目标样本、按源选择和逐样本加权。

[高维线性回归](#高维线性回归) · [广义线性模型](#广义线性模型) · [图模型与协方差矩阵](#图模型与协方差矩阵) · [分类与自适应](#分类与自适应)

## 高维线性回归

一个源里只有部分样本有用，怎么办？Trans-Lasso 用不同的候选源集合分别拟合，再聚合估计量。RIW-TL 则根据残差给单个样本加权。

| 主题 | 论文 | 资源 |
| --- | --- | --- |
| **Trans-Lasso** | [Transfer Learning for High-Dimensional Linear Regression: Prediction, Estimation and Minimax Optimality](https://doi.org/10.1111/rssb.12479)<br>Sai Li, T. Tony Cai, Hongzhe Li · *JRSS B* 2022 | [PMC](https://pmc.ncbi.nlm.nih.gov/articles/PMC8863181/)<br>[R 示例](https://github.com/saili0103/TransLasso/blob/main/TransLasso-examples.R) |
| **RIW-TL** | [Residual Importance Weighted Transfer Learning for High-dimensional Linear Regression](https://doi.org/10.1080/01621459.2026.2623997)<br>Zhao, Zheng, Leng · *JASA* 2026 | [arXiv](https://arxiv.org/pdf/2311.07972v2)<br>[R 示例](https://github.com/RIW-TL/Transfer-learning/blob/master/example.R) |
| **稀疏差异** | [Predicting with Proxies: Transfer Learning in High Dimension](https://doi.org/10.1287/mnsc.2020.3729)<br>Bastani · *Management Science* 2021 | [PDF](https://hamsabastani.github.io/proxies.pdf) |
| **TransFusion** | [TransFusion: Covariate-Shift Robust Transfer Learning for High-Dimensional Regression](https://proceedings.mlr.press/v238/he24a.html)<br>He, Sun, Liu, Li · *AISTATS* 2024 | [PDF](https://proceedings.mlr.press/v238/he24a/he24a.pdf)<br>[R 模拟](https://github.com/ZLHe0/TransFusion/blob/main/run_transfusion_exp.R) |
| **UTrans** | [Unified Transfer Learning in High-Dimensional Linear Regression](https://proceedings.mlr.press/v238/shuo-liu24a.html)<br>Shuo Shuo Liu · *AISTATS* 2024 | [PDF](https://proceedings.mlr.press/v238/shuo-liu24a/shuo-liu24a.pdf) |
| **基于夹角的迁移** | [Robust angle-based transfer learning in high dimensions](https://doi.org/10.1093/jrsssb/qkae111)<br>Gu, Han, Duan · *JRSS B* 2025 | [arXiv](https://arxiv.org/pdf/2210.12759v4) |
| **TransMission** | [High-dimensional Parameter Transfer With Fused-Regularizer](https://jmlr.org/papers/v27/25-0437.html)<br>He, Sun, Liu, Li · *JMLR* 2026 | [PDF](papers/He-2026-TransMission.pdf)<br>[R 模拟](https://github.com/ZLHe0/TransMission/tree/main/simulation) |

## 广义线性模型

响应是二分类或计数时，怎样选择源数据？可以对照读 Trans-GLM 的整源筛选和 IWTL-DR 的逐样本加权。关心单个系数的推断，再看 TransHDGLM。

| 主题 | 论文 | 资源 |
| --- | --- | --- |
| **Trans-GLM** | [Transfer Learning Under High-Dimensional Generalized Linear Models](https://doi.org/10.1080/01621459.2022.2071278)<br>Tian, Feng · *JASA* 2023 | [PDF](https://yangfengstat.github.io/assets/pdf/tian2023transfer.pdf)<br>[R 教程](https://github.com/cran/glmtrans/blob/master/vignettes/glmtrans-demo.Rmd) |
| **IWTL-DR** | [Transfer learning for high dimensional data with discrete responses](https://doi.org/10.1016/j.csda.2025.108292)<br>Zejing Zheng, Shengbing Zheng, Junlong Zhao · *CSDA* 2026 | [期刊页面](https://www.sciencedirect.com/science/article/pii/S0167947325001689) |
| **TransHDGLM** | [Estimation and Inference for High-Dimensional Generalized Linear Models with Knowledge Transfer](https://doi.org/10.1080/01621459.2023.2184373)<br>Sai Li, Linjun Zhang, T. Tony Cai, Hongzhe Li · *JASA* 2024 | [PDF](https://par.nsf.gov/servlets/purl/10427872) |

## 图模型与协方差矩阵

Trans-CLIME 和 Trans-Glasso 都估计精度矩阵，可以对照它们如何刻画源与目标的差异。第三篇直接估计协方差矩阵，利用的是远离对角线的元素逐渐衰减这一结构。

| 主题 | 论文 | 资源 |
| --- | --- | --- |
| **Trans-CLIME** | [Transfer Learning in Large-Scale Gaussian Graphical Models with False Discovery Rate Control](https://doi.org/10.1080/01621459.2022.2044333)<br>Sai Li, T. Tony Cai, Hongzhe Li · *JASA* 2023 | [PDF](https://tony-cai.com/assets/pdf/papers/Transfer-Learning-GGM.pdf)<br>[R 示例](https://github.com/saili0103/TransCLIME/blob/master/Example-Trans-CLIME.R) |
| **Trans-Glasso** | [Trans-Glasso: A Transfer Learning Approach to Precision Matrix Estimation](https://doi.org/10.1080/01621459.2025.2602856)<br>Zhao, Ma, Kolar · *JASA* 2026 | [PDF](papers/Zhao-2026-Trans-Glasso.pdf)<br>[Python 模拟](https://github.com/boxinz17/transglasso-experiments/tree/main/simulation) |
| **可带化协方差矩阵** | [Transfer Learning for Covariance Matrix Estimation: Optimality and Adaptivity](https://doi.org/10.1080/01621459.2026.2725280)<br>Cai, Kim, Li, Xiang · *JASA* 2026 | [PDF](https://tony-cai.com/assets/pdf/papers/Transfer-Learning-Covariance.pdf)<br>[复现材料](https://doi.org/10.6084/m9.figshare.33369070.v1) |

## 分类与自适应

源域和目标域的分类边界不同，还能迁移吗？前三篇讨论分类。最后一篇换到参数估计，考察不知道各源偏差时，相比已知偏差的理想方法要付出多大代价。

| 主题 | 论文 | 资源 |
| --- | --- | --- |
| **后验漂移** | [Transfer learning for nonparametric classification: Minimax rate and adaptive classifier](https://doi.org/10.1214/20-aos1949)<br>Cai, Wei · *Annals of Statistics* 2021 | [PDF](https://tony-cai.com/assets/pdf/papers/Transfer-Learning.pdf) |
| **自适应分类** | [Adaptive transfer learning](https://doi.org/10.1214/21-aos2102)<br>Reeve, Cannings, Samworth · *Annals of Statistics* 2021 | [arXiv](https://arxiv.org/pdf/2106.04455) |
| **不可靠的源** | [Robust transfer learning with unreliable source data](https://doi.org/10.1214/25-aos2534)<br>Fan, Gao, Klusowski · *Annals of Statistics* 2025 | [PDF](papers/Fan-2025-Unreliable-Sources.pdf) |
| **自适应代价** | [The Statistical Cost of Adaptation in Multi-Source Transfer Learning](https://arxiv.org/abs/2605.09471)<br>Chakraborty, Maity · *arXiv 预印本* 2026 | [PDF](papers/Chakraborty-2026-Cost-of-Adaptation.pdf)<br>[Python 模拟](https://github.com/smaityumich/MTL-intrinsic_cost/blob/79d7d91f3b55dd9e305f59c8108403f0553eed93/simulations_clustering.py) |

---

点论文标题可查看期刊、会议或预印本页面。所附全文与期刊最终版本可能有差异。[仓库内 4 份 PDF 的版本与授权](papers/README.md)。
