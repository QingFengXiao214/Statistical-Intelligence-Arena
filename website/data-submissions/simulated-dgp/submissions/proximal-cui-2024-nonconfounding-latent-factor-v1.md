# Proximal adjustment when the latent factor does not drive treatment

## Research question

- **Primary domain.** proximal
- **Keywords.** Negative controls; Conditional exchangeability; Gaussian proxies
- **Question and intended use.** Proximal Causal Inference. $`E[Y(1)-Y(0)]`$ over the synthetic population, comparing A set to 1 versus 0. This is a StatArena evaluation candidate.
- **Behavior under test.** Measure the variance cost of using proxy bridges when measured covariates already suffice for exchangeability. The latent factor still drives the outcome and both proxies.

## Study design and data source

- **Motivation and references.** Cui, Y., Pu, H., Shi, X., Miao, W., and Tchetgen Tchetgen, E. J. (2024). Semiparametric proximal causal inference. JASA, 119(546), 1348–1359. Appendix I.1, pp. 52–53, Tables 4 and 5. Section 5.1 gives the shared outcome equation. Author manuscript v4, Appendix I.1. Keep the I.1 parameters. Factor the conditional covariance with independent normal residuals. Use NumPy and report a scalar population ATE. This is the scenario where the source sets the treatment loading of the latent factor to zero. [Published article](https://doi.org/10.1080/01621459.2023.2191817) and [version read](https://arxiv.org/pdf/2011.08411v4).
- **Population and sampling.** Synthetic individuals with two continuous baseline covariates. Proposed table sizes are 1,000, 2,000. Individuals and replicate tables are independent.
**Related mechanism.** The catalog's Cui main simulation has an active latent-treatment dependence. Appendix I.1 removes that dependence and makes adjustment using measured covariates sufficient.

## DAG and identification

- **Variables and causal structure.** X represents baseline covariates. X_latent represents latent factor. A represents treatment. Z represents treatment-side proxy. W represents outcome-side proxy. Y represents outcome. The equations specify timing and independence.
- **DAG edges.** `X -> A, X -> X_latent, X -> Z, X -> W, X -> Y, X_latent -> Z, X_latent -> W, X_latent -> Y, A -> Z, A -> Y, W -> Y`
- **Assumptions.** Conditional on X, treatment has no latent parent. W has no A parent, and Z has no direct outcome effect. The source outcome bridge is linear in A, W and X. The additional latent variation affects precision.

## Variables and data-generating process

- **Variables and observed input.** The unit is one individual. Methods receive `X1`, `X2`, `A`, `Z`, `W`, `Y`. The latent states, disturbances and reference calculations stay in the review materials.
- **Draw order and scenarios.** Draw the covariates and independent normal errors, assign treatment using X, construct the proxies and then the outcome. The registered settings are appendix i1. For each sample size and scenario, the replicate index maps deterministically to a seed recorded in the review materials via NumPy SeedSequence, with an independent stream for every attempted table.

### Structural equations

- **Structural parents.** `X -> A, X -> X_latent, X -> Z, X -> W, X -> Y, X_latent -> Z, X_latent -> W, X_latent -> Y, A -> Z, A -> Y, W -> Y`

```math
\begin{aligned}
X_1,X_2&\overset{\mathrm{iid}}{\sim}\mathcal N(0.25,0.25^2),\qquad S=X_1+X_2,\\
\epsilon_U,\epsilon_Z,\epsilon_W,\epsilon_Y&\overset{\mathrm{iid}}{\sim}\mathcal N(0,1),\\
U&=0.25+0.25S+\epsilon_U,\qquad A\mid S\sim\mathrm{Bernoulli}\{(1+\exp(0.125S))^{-1}\},\\
Z&=0.25+0.25A+0.25S+0.5\epsilon_U+\sqrt{0.75}\epsilon_Z,\\
W&=0.25+0.25S+0.5\epsilon_U+\sqrt{0.75}\epsilon_W,\quad m_W=0.25+0.25S+0.5(U-0.25-0.25S),\\
Y&=2+2A+0.25S+2m_W+2W+0.25\epsilon_Y.
\end{aligned}
```

| Symbol | Meaning | Definition or setting |
| --- | --- | --- |
| $`X_1,X_2,S,U`$ | Covariates, covariate sum and latent factor | The X columns are observed. U is the graph node X_latent and is withheld. |
| $`\epsilon_U,\epsilon_Z,\epsilon_W,\epsilon_Y`$ | Standard-normal innovations | Independent of X and the random draw used for A. |
| $`A,Z,W,Y,m_W`$ | Treatment, two proxies, outcome and latent conditional mean of W | The displayed coefficients are those of Appendix I.1. The conditional mean is internal. |

## Data-generating process and estimand

- **Estimand.** ATE. $`E[Y(1)-Y(0)]`$ over the synthetic population, comparing A set to 1 versus 0.
- **Truth check.** With both proxies generated under each arm, W is held fixed and Z does not enter Y. The paired contrast is the coefficient of A in the outcome equation.

## Benchmark comparison

- **Output and comparator.** Compare the measured-covariate doubly robust estimator with the source proximal outcome-regression and doubly robust estimators. Methods return a point estimate and may return a nominal 95% interval for this scalar target.
- **Scoring and replication.** Attempt 1,000 independent tables per scenario and table size, pairing every table across methods. Within each setting, report bias and RMSE over valid point estimates. Report interval coverage over all attempted tables, with a missing or invalid interval counted as noncoverage, and mean interval length over valid intervals. Report point and interval failure counts separately, including nonfinite values and inverted interval bounds. If pooled, weight the scenario and size cells equally and report the cell results. The comparison is proposed.

## Materials and access

- **Public materials.** [Published article](https://doi.org/10.1080/01621459.2023.2191817) and [version read](https://arxiv.org/pdf/2011.08411v4). The proposal cites the sources and describes the synthetic mechanism. The review materials include a separately written Python generator.
- **Reproduction and protected materials.** The matching review archive is `proximal-cui-2024-nonconfounding-latent-factor-v1.zip`. It contains the eight collection files, exact configurations, a replicate seed rule, source notes, a reference calculation and local check records. From the supplied student toolkit, run `python collect.py check path/to/extracted-mechanism --run --n 128` with Python 3.12 and numpy==2.3.5. Use the seed and scenario records in the review archive. Evaluation run settings and the smoke-check sample are available to the maintainer through private review.
