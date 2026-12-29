# Simulation guide · 模拟复现指南

[Reading list](README.md) · [中文书单](README.zh-CN.md) · [BibTeX](references.bib)

## RIW-TL

**What changes when only some observations from a source are useful?** The [authors’ R example](https://github.com/RIW-TL/Transfer-learning/blob/cee9d7b4a5ca32abfbe466e2902806a232f86ba0/example.R) fits a target-only Lasso, Trans-Lasso and three RIW-TL variants on the same simulated sample.

**同一个源里，只有部分观测有用，逐样本加权能带来多少收益？** 这个例子在同一批数据上拟合五种估计量。目标样本量为 150，维数为 200，另有 5 个源，每个源有 1,200 个样本。

Download the three original files below into one directory. Open R there with the packages `ncvreg`, `mvtnorm`, `glmnet`, `ks` and `bayesdistreg` installed.

将以下文件放在同一目录，在该目录打开 R。自适应版本的函数在第二个文件里，文件名有空格，第三个文件名以小写字母开头。

[functions.R](https://github.com/RIW-TL/Transfer-learning/blob/cee9d7b4a5ca32abfbe466e2902806a232f86ba0/functions.R) · [Adaptive rule.R](https://github.com/RIW-TL/Transfer-learning/blob/cee9d7b4a5ca32abfbe466e2902806a232f86ba0/Adaptive%20rule.R) · [example.R](https://github.com/RIW-TL/Transfer-learning/blob/cee9d7b4a5ca32abfbe466e2902806a232f86ba0/example.R)

```r
source("functions.R")
source("Adaptive rule.R")
set.seed(2026)
source("example.R")
fits <- cbind(Lasso = beta.lasso, TransLasso = beta.prop, RIW = beta_RIW_TL,
              RIW_U = beta_RIW_TL_U, RIW_adaptive = beta_RIW_TL_ada)
print(colSums((fits - beta0)^2))
```

One run with seed 2026 · 单次运行结果（随机种子 2026）

| Lasso | Trans-Lasso | RIW-TL | RIW-TL-U | Adaptive RIW-TL |
| ---: | ---: | ---: | ---: | ---: |
| 0.17301 | 0.21668 | 0.03127 | 0.05925 | 0.06030 |

R 4.4.2 · ncvreg 3.14.3 · mvtnorm 1.3.2 · glmnet 4.1.8 · ks 1.14.3 · bayesdistreg 0.1.0

Each number is the squared Euclidean error for one fitted coefficient vector. A single run checks the setup. For a comparison, repeat with independent seeds and report paired differences in error with their Monte Carlo standard errors.

输出的每个数是一次模拟中回归系数的平方误差。单次运行只用于检查程序。要比较方法，可以在每次重复中用相同数据拟合所有方法，记录两种方法的平方误差之差，最后报告这些差值的均值和蒙特卡洛标准误。

## A first comparison · 一个可以合作的小实验

Keep the target sample size and the number of sources fixed. In the example, `exact = F` and `size.A0 = 4`. Vary `d` over 0, 4, 8 and 16. It counts the extra nonzero coefficients in each of the first four sources. Plot the average squared error of each method against `d`.

固定目标样本量和源的个数。保持示例的 `exact = F` 和 `size.A0 = 4`，把前四个源中各自新增的非零系数个数 `d` 依次设为 0、4、8 和 16。横轴画 `d`，纵轴画平均平方误差。这个设计是对示例的扩展。

## More examples · 其他入口

| Method | Authors’ materials | First step · 从哪开始 |
| --- | --- | --- |
| Trans-Lasso | [R example](https://github.com/saili0103/TransLasso/blob/main/TransLasso-examples.R) · [Functions](https://github.com/saili0103/TransLasso/blob/main/TransLasso-functions.R) | Keep the two scripts together. 两个脚本放在同一工作目录。 |
| Trans-GLM | [R package](https://cran.r-project.org/package=glmtrans) · [Tutorial](https://github.com/cran/glmtrans/blob/master/vignettes/glmtrans-demo.Rmd) | Compare known and unknown transferable sets. 对照已知和未知可迁移源集合的情形。 |
| TransFusion | [R script](https://github.com/ZLHe0/TransFusion/blob/e0f3ad68ef5ab0ef9f9c7e0c09b59ba3c5ed7c8d/run_transfusion_exp.R#L23-L37) · [Figure 1](https://proceedings.mlr.press/v238/he24a/he24a.pdf#page=8) | Check sparsity and the [loss function](https://github.com/ZLHe0/TransFusion/blob/e0f3ad68ef5ab0ef9f9c7e0c09b59ba3c5ed7c8d/src/utils.R#L266-L269). 先核对稀疏度，并区分范数和范数的平方。 |
| TransMission | [R simulations](https://github.com/ZLHe0/TransMission/tree/main/simulation) | Start with `ctrans_simulation.R`. 先看高斯和逻辑回归共用的模拟脚本。 |
| Trans-CLIME | [Journal supplement](https://doi.org/10.6084/m9.figshare.19294349.v2) · [R example](https://github.com/saili0103/TransCLIME/blob/master/Example-Trans-CLIME.R) | Check the path to `CLIME-opt.R`. 先改示例开头加载函数的路径。 |
| Trans-Glasso | [Simulation directory](https://github.com/boxinz17/transglasso-experiments/tree/main/simulation) · [Experiment 1](https://github.com/boxinz17/transglasso-experiments/blob/main/simulation/run_simulation_transglasso_exp1.py) | Compare Glasso and Trans-Glasso as the target sample size changes. 先看目标样本量变化时两种方法的表现。 |

These links point to the authors’ work. The examples and suggested comparisons here do not establish that the published figures have been reproduced.

以上代码归原作者所有。论文中的图表仍需按原文设计逐项复现。
