# Three-category confounding with a rank-three proximal outcome bridge

## Research question

- **Primary domain.** proximal
- **Keywords.** Categorical confounding; Full-rank proxies; Discrete outcome bridge
- **Question and intended use.** Proximal Causal Inference. $`E[Y(1)-Y(0)]`$ on the risk-difference scale. This is a StatArena evaluation candidate.
- **Behavior under test.** Test whether estimators recover a risk difference when exact identification requires a rank-three conditional probability operator and the proxies have distinct causal roles.

## Study design and data source

- **Motivation and references.** Miao, W., Geng, Z., and Tchetgen Tchetgen, E. J. (2018). Identifying causal effects with proxy variables of an unmeasured confounder. Biometrika 105(4), 987–993. Model (f) in Figure 1, Table 1, and Section 2 equations (2)–(4), arXiv v4 PDF pp. 2–4. The source names treatment X, renamed A here. The journal article is Biometrika 105(4), pp. 987–993. arXiv:1609.08816v4, 2018-06-28, and the NIH author manuscript in PMC. This design instantiates the identification model. Its probability tables are new benchmark settings. Fix new three-category probability tables and a binary risk law consistent with model (f). These are declared benchmark choices and are not values reported by the paper. Use both Z-to-A and W-to-Y edges of model (f), and a three-state confounder with exposure effect modification. This differs from the binary Shi et al. model. [Published article](https://doi.org/10.1093/biomet/asy038) and [version read](https://arxiv.org/pdf/1609.08816v4) and [companion source](https://pmc.ncbi.nlm.nih.gov/articles/PMC7746017/).
- **Population and sampling.** Independent individuals with a latent severity class taking values 0, 1 or 2. Each individual's two observed proxy measurements take the same three labels. Proposed table sizes are 500, 2,000. Independent people and tables.


## DAG and identification

- **Variables and causal structure.** X_latent represents hidden severity class. Z represents treatment-side proxy. W represents outcome-side proxy. A represents exposure. Y represents binary outcome. The equations specify timing and independence.
- **DAG edges.** `X_latent -> Z, X_latent -> W, X_latent -> A, X_latent -> Y, Z -> A, W -> Y, A -> Y`
- **Assumptions.** Assume consistency and no interference. The conditional draws impose $`W\perp(Z,A)\mid X_{\mathrm{latent}}`$ and $`Z\perp Y\mid(A,X_{\mathrm{latent}})`$. All latent-class assignment probabilities are positive in both arms. For each arm let $`K_a[z,w]=P(W=w\mid A=a,Z=z)`$ and $`m_a[z]=E(Y\mid A=a,Z=z)`$. The private verification checks that $`K_a`$ has rank three, solves $`K_a h_a=m_a`$, and standardizes $`h_1(W)-h_0(W)`$ over the observed marginal $`W`$.

## Variables and data-generating process

- **Variables and observed input.** The unit is one individual row. Methods receive `Z`, `W`, `A`, `Y`. The latent states, disturbances and reference calculations stay in the review materials.
- **Draw order and scenarios.** Draw the latent state, two proxies independently given that state, then treatment given the state and Z, then the response given the state, W and treatment. The registered settings are fixed rank three. For each sample size and scenario, the replicate index maps deterministically to a seed recorded in the review materials via NumPy SeedSequence, with an independent stream for every attempted table.

### Structural equations

- **Structural parents.** `X_latent -> Z, X_latent -> W, X_latent -> A, X_latent -> Y, Z -> A, W -> Y, A -> Y`

```math
\begin{aligned}
X_{\mathrm{latent}}&\sim \mathrm{Categorical}(\pi),\\
Z\mid X_{\mathrm{latent}}=u&\sim\mathrm{Categorical}(P_Z[u,\cdot]),\\
W\mid X_{\mathrm{latent}}=u&\sim\mathrm{Categorical}(P_W[u,\cdot]),\\
A\mid X_{\mathrm{latent}}=u,Z=z&\sim\mathrm{Bernoulli}(P_A[u,z]),\\
Y\mid A=a,X_{\mathrm{latent}}=u,W=w&\sim\mathrm{Bernoulli}\{r(a,u,w)\},\\
r(a,u,w)&=b_0+b_1u+b_2w+a(d_0+d_1u+d_2w).
\end{aligned}
```

| Symbol | Meaning | Definition or setting |
| --- | --- | --- |
| $`X_{\mathrm{latent}},u,\pi`$ | Latent severity and its distribution | Class labels 0,1,2. A fixed normalized vector has strictly positive entries. |
| $`Z,z,W,w`$ | Categorical proxies | Observe labels 0,1,2. Independent draws given the latent class. |
| $`P_Z,P_W`$ | Proxy probability kernels | Each is a fixed 3 by 3 row-stochastic matrix with strictly positive entries. Rows index u. |
| $`A,a,P_A`$ | Treatment, arm and assignment table | A is 0 or 1. A fixed 3 by 3 table of probabilities in (0,1) uses u and z. |
| $`Y,r`$ | Binary response and risk function | Evaluate the displayed affine risk with an arm-dependent slope. |
| $`b_0,b_1,b_2,d_0,d_1,d_2`$ | Baseline and risk contrast coefficients | Fixed benchmark values in the private review configuration keep risk strictly inside (0,1). |

## Data-generating process and estimand

- **Estimand.** ATE. $`E[Y(1)-Y(0)]`$ on the risk-difference scale.
- **Truth check.** Sum $`\{d_0+d_1u+d_2w\}\pi_u P_W[u,w]`$ over the nine $`(u,w)`$ states. Independently solve both observed bridges and average their contrast with the marginal law of W.

## Benchmark comparison

- **Output and comparator.** Compare the two restricted-operator bridge estimates with arm-wise risk regression adjusted for Z and W as ordinary categorical covariates. Report failure if an empirical bridge matrix cannot be estimated or inverted. Methods return a point estimate and may return a nominal 95% interval for this scalar target.
- **Scoring and replication.** Attempt 1,000 independent tables per scenario and table size, pairing every table across methods. Within each setting, report bias and RMSE over valid point estimates. Report interval coverage over all attempted tables, with a missing or invalid interval counted as noncoverage, and mean interval length over valid intervals. Report point and interval failure counts separately, including nonfinite values and inverted interval bounds. If pooled, weight the scenario and size cells equally and report the cell results. The comparison is proposed.

## Materials and access

- **Public materials.** [Published article](https://doi.org/10.1093/biomet/asy038) and [version read](https://arxiv.org/pdf/1609.08816v4) and [companion source](https://pmc.ncbi.nlm.nih.gov/articles/PMC7746017/). The proposal cites the sources and describes the synthetic mechanism. The review materials include a separately written Python generator.
- **Reproduction and protected materials.** The matching review archive is `proximal-miao-2018-rank-three-proxies-v1.zip`. It contains the eight collection files, exact configurations, a replicate seed rule, source notes, a reference calculation and local check records. From the supplied student toolkit, run `python collect.py check path/to/extracted-mechanism --run --n 128` with Python 3.12 and numpy==2.3.5. Use the seed and scenario records in the review archive. Evaluation run settings and the smoke-check sample are available to the maintainer through private review.
