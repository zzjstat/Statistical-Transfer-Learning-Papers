# Statistical Transfer Learning

[中文](README.zh-CN.md) · [BibTeX](references.bib) · [PDF collection](papers/) · [Simulation guide](SIMULATIONS.md)

When the target sample is small, which information can we borrow from other studies? This reading list focuses on high-dimensional regression, source selection, observation weighting and graphical models.

**For a first simulation**, try the [RIW-TL example in R](SIMULATIONS.md#riw-tl). It compares three ways of using the same data, from fitting the target alone to selecting sources and weighting observations.

[Linear regression](#linear-regression) · [Generalized linear models](#generalized-linear-models) · [Graphs and covariance matrices](#graphs-and-covariance-matrices) · [Classification and adaptation](#classification-and-adaptation)

## Linear regression

Which sources should we use? Compare Trans-Lasso, which aggregates fits from candidate sets of sources, with RIW-TL, which weights individual observations using residuals.

| Focus | Paper | Resources |
| --- | --- | --- |
| **Trans-Lasso** | [Transfer Learning for High-Dimensional Linear Regression: Prediction, Estimation and Minimax Optimality](https://doi.org/10.1111/rssb.12479)<br>Sai Li, T. Tony Cai, Hongzhe Li · *JRSS B* 2022 | [PMC](https://pmc.ncbi.nlm.nih.gov/articles/PMC8863181/)<br>[R example](https://github.com/saili0103/TransLasso/blob/main/TransLasso-examples.R) |
| **RIW-TL** | [Residual Importance Weighted Transfer Learning for High-dimensional Linear Regression](https://doi.org/10.1080/01621459.2026.2623997)<br>Zhao, Zheng, Leng · *JASA* 2026 | [arXiv](https://arxiv.org/pdf/2311.07972v2)<br>[R example](https://github.com/RIW-TL/Transfer-learning/blob/master/example.R) |
| **Sparse differences** | [Predicting with Proxies: Transfer Learning in High Dimension](https://doi.org/10.1287/mnsc.2020.3729)<br>Bastani · *Management Science* 2021 | [PDF](https://hamsabastani.github.io/proxies.pdf) |
| **TransFusion** | [TransFusion: Covariate-Shift Robust Transfer Learning for High-Dimensional Regression](https://proceedings.mlr.press/v238/he24a.html)<br>He, Sun, Liu, Li · *AISTATS* 2024 | [PDF](https://proceedings.mlr.press/v238/he24a/he24a.pdf)<br>[R simulations](https://github.com/ZLHe0/TransFusion/blob/main/run_transfusion_exp.R) |
| **UTrans** | [Unified Transfer Learning in High-Dimensional Linear Regression](https://proceedings.mlr.press/v238/shuo-liu24a.html)<br>Shuo Shuo Liu · *AISTATS* 2024 | [PDF](https://proceedings.mlr.press/v238/shuo-liu24a/shuo-liu24a.pdf) |
| **Angle-based transfer** | [Robust angle-based transfer learning in high dimensions](https://doi.org/10.1093/jrsssb/qkae111)<br>Gu, Han, Duan · *JRSS B* 2025 | [arXiv](https://arxiv.org/pdf/2210.12759v4) |
| **TransMission** | [High-dimensional Parameter Transfer With Fused-Regularizer](https://jmlr.org/papers/v27/25-0437.html)<br>He, Sun, Liu, Li · *JMLR* 2026 | [PDF](papers/He-2026-TransMission.pdf)<br>[R simulations](https://github.com/ZLHe0/TransMission/tree/main/simulation) |

## Generalized linear models

For binary or count outcomes, how should we select source data? Read Trans-GLM and IWTL-DR together, then turn to TransHDGLM for inference on a single coefficient.

| Focus | Paper | Resources |
| --- | --- | --- |
| **Trans-GLM** | [Transfer Learning Under High-Dimensional Generalized Linear Models](https://doi.org/10.1080/01621459.2022.2071278)<br>Tian, Feng · *JASA* 2023 | [PDF](https://yangfengstat.github.io/assets/pdf/tian2023transfer.pdf)<br>[R tutorial](https://github.com/cran/glmtrans/blob/master/vignettes/glmtrans-demo.Rmd) |
| **IWTL-DR** | [Transfer learning for high dimensional data with discrete responses](https://doi.org/10.1016/j.csda.2025.108292)<br>Zejing Zheng, Shengbing Zheng, Junlong Zhao · *CSDA* 2026 | [Publisher](https://www.sciencedirect.com/science/article/pii/S0167947325001689) |
| **TransHDGLM** | [Estimation and Inference for High-Dimensional Generalized Linear Models with Knowledge Transfer](https://doi.org/10.1080/01621459.2023.2184373)<br>Sai Li, Linjun Zhang, T. Tony Cai, Hongzhe Li · *JASA* 2024 | [PDF](https://par.nsf.gov/servlets/purl/10427872) |

## Graphs and covariance matrices

Trans-CLIME and Trans-Glasso both estimate a precision matrix. Compare how they describe differences between studies. The third paper estimates a covariance matrix whose entries decay away from the diagonal.

| Focus | Paper | Resources |
| --- | --- | --- |
| **Trans-CLIME** | [Transfer Learning in Large-Scale Gaussian Graphical Models with False Discovery Rate Control](https://doi.org/10.1080/01621459.2022.2044333)<br>Sai Li, T. Tony Cai, Hongzhe Li · *JASA* 2023 | [PDF](https://tony-cai.com/assets/pdf/papers/Transfer-Learning-GGM.pdf)<br>[R example](https://github.com/saili0103/TransCLIME/blob/master/Example-Trans-CLIME.R) |
| **Trans-Glasso** | [Trans-Glasso: A Transfer Learning Approach to Precision Matrix Estimation](https://doi.org/10.1080/01621459.2025.2602856)<br>Zhao, Ma, Kolar · *JASA* 2026 | [PDF](papers/Zhao-2026-Trans-Glasso.pdf)<br>[Python simulations](https://github.com/boxinz17/transglasso-experiments/tree/main/simulation) |
| **Bandable covariance** | [Transfer Learning for Covariance Matrix Estimation: Optimality and Adaptivity](https://doi.org/10.1080/01621459.2026.2725280)<br>Cai, Kim, Li, Xiang · *JASA* 2026 | [PDF](https://tony-cai.com/assets/pdf/papers/Transfer-Learning-Covariance.pdf)<br>[Materials](https://doi.org/10.6084/m9.figshare.33369070.v1) |

## Classification and adaptation

When can a source help if its decision boundary differs from the target’s? The first three papers study classification. The last asks how much it costs to learn which sources are biased in a parametric model.

| Focus | Paper | Resources |
| --- | --- | --- |
| **Posterior drift** | [Transfer learning for nonparametric classification: Minimax rate and adaptive classifier](https://doi.org/10.1214/20-aos1949)<br>Cai, Wei · *Annals of Statistics* 2021 | [PDF](https://tony-cai.com/assets/pdf/papers/Transfer-Learning.pdf) |
| **Adaptive classification** | [Adaptive transfer learning](https://doi.org/10.1214/21-aos2102)<br>Reeve, Cannings, Samworth · *Annals of Statistics* 2021 | [arXiv](https://arxiv.org/pdf/2106.04455) |
| **Unreliable sources** | [Robust transfer learning with unreliable source data](https://doi.org/10.1214/25-aos2534)<br>Fan, Gao, Klusowski · *Annals of Statistics* 2025 | [PDF](papers/Fan-2025-Unreliable-Sources.pdf) |
| **Cost of adaptation** | [The Statistical Cost of Adaptation in Multi-Source Transfer Learning](https://arxiv.org/abs/2605.09471)<br>Chakraborty, Maity · *arXiv preprint* 2026 | [PDF](papers/Chakraborty-2026-Cost-of-Adaptation.pdf)<br>[Python simulations](https://github.com/smaityumich/MTL-intrinsic_cost/blob/79d7d91f3b55dd9e305f59c8108403f0553eed93/simulations_clustering.py) |

---

Titles link to the publication or preprint. Linked manuscripts may differ from the journal version. [Credits and licenses for the four PDFs](papers/README.md).
