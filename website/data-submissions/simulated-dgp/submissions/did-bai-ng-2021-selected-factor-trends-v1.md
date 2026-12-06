# Simultaneous adoption with selection on latent factor loadings

## Research question

- **Primary domain.** did
- **Keywords.** Interactive effects; Nonparallel trends; Latent selection; Simultaneous adoption
- **Question and intended use.** Difference-in-Differences. $`E[Y_{it}(1)-Y_{it}(0)\mid A_i=1]`$ at any post date, averaged across the treated superpopulation. This is a StatArena evaluation candidate.
- **Behavior under test.** Evaluate ordinary DiD under latent selection and nonparallel mean changes, with a different average effect among treated units.

## Study design and data source

- **Motivation and references.** Bai, J., and Ng, S. (2021). Matrix completion, counterfactuals, and factor analysis of missing data. JASA, 116(536), 1746–1763. Section 4.2, PDF pp. 16–17 (rank-two simulated common component), Section 5, pp. 17–18 (common treatment date and ATT). Author manuscript, Section 4.2 and Section 5. Keep the two-dimensional Gaussian draws and diagonal covariance from Section 4.2. Add selection by the sign of the first loading, a shift in the first common factor after the intervention date and a loading-dependent treatment response. These additions define a comparative panel and are benchmark choices. The original matrix completion study does not report this treatment law. [Published article](https://doi.org/10.1080/01621459.2021.1967163) and [version read](https://arxiv.org/pdf/1910.06677).
- **Population and sampling.** A panel with 200 periods, 100 pre and 100 post, generated using a shared two-dimensional factor path. Proposed table sizes are 200, 400. Units share the common factor at each date. Loadings and unit-period residuals are independent across units conditional on the path.


## DAG and identification

- **Variables and causal structure.** T represents time index. F represents common factors. X_latent represents unit loadings. A represents treatment group. Y represents observed outcome. The equations specify timing and independence.
- **DAG edges.** `T -> F, X_latent -> A, X_latent -> Y, F -> Y, T -> Y, A -> Y`
- **Assumptions.** No treatment anticipations or spillovers. Treatment is selected on the unobserved first loading. The untreated trend averages differ after the factor mean shift. DiD is a misspecified comparator and a factor estimator uses the pre-treatment and never-treated blocks.

## Variables and data-generating process

- **Variables and observed input.** The unit is one unit trajectory. Methods receive `unit_id`, `A` and observed outcomes `Y_t001` through `Y_t200`. The latent states, disturbances and reference calculations stay in the review materials.
- **Draw order and scenarios.** Draw the unit loadings and independent Gaussian common factors, shift the first factor after time 100, assign treatment by the loading and generate outcomes. The registered settings are selected loadings. For each sample size and scenario, the replicate index maps deterministically to a seed recorded in the review materials via NumPy SeedSequence, with an independent stream for every attempted table.

### Structural equations

- **Structural parents.** `T -> F, X_latent -> A, X_latent -> Y, F -> Y, T -> Y, A -> Y`

```math
\begin{aligned}
D&=\mathrm{diag}(1,0.5),\quad
\Lambda_i,F_t^\circ\sim\mathcal N_2(0,D),\quad \epsilon_{it}\overset{\mathrm{iid}}{\sim}\mathcal N(0,1),\\
A_i&=\mathbf1\{\Lambda_{i1}>0\},\quad
F_t=F_t^\circ+(\mathbf1\{t>100\},0)^\top,\\
Y_{it}(0)&=\Lambda_i^\top F_t+\epsilon_{it},\qquad
Y_{it}=Y_{it}(0)+A_i\mathbf1\{t>100\}(1+0.5\Lambda_{i1}).
\end{aligned}
```

| Symbol | Meaning | Definition or setting |
| --- | --- | --- |
| $`D,\Lambda_i,F_t^\circ,F_t`$ | Factor covariance, unit loading and common factors | Independent across units or times before the mean shift, and independent of each other. |
| $`i,t,A_i,\epsilon_{it}`$ | Unit and time indices, group and innovation | The planned horizon is 200; innovations are independent of both factors and loadings. |
| $`Y_{it}(0),Y_{it},\mathbf1`$ | Potential and observed outcomes, indicator | The two terms in the heterogeneous shift are explicit benchmark settings. |

## Data-generating process and estimand

- **Estimand.** ATT. $`E[Y_{it}(1)-Y_{it}(0)\mid A_i=1]`$ at any post date, averaged across the treated superpopulation.
- **Truth check.** Use the mean of a standard Gaussian conditional on being positive. A separate integration over the positive half-axis checks the result.

## Benchmark comparison

- **Output and comparator.** Compare unweighted DiD and a factor-imputation estimator using both pre-treatment and never-treated observations. Methods return a point estimate and may return a nominal 95% interval for this scalar target.
- **Scoring and replication.** Attempt 1,000 independent tables per scenario and table size, pairing every table across methods. Within each setting, report bias and RMSE over valid point estimates. Report interval coverage over all attempted tables, with a missing or invalid interval counted as noncoverage, and mean interval length over valid intervals. Report point and interval failure counts separately, including nonfinite values and inverted interval bounds. If pooled, weight the scenario and size cells equally and report the cell results. The comparison is proposed.

## Materials and access

- **Public materials.** [Published article](https://doi.org/10.1080/01621459.2021.1967163) and [version read](https://arxiv.org/pdf/1910.06677). The proposal cites the sources and describes the synthetic mechanism. The review materials include a separately written Python generator.
- **Reproduction and protected materials.** The matching review archive is `did-bai-ng-2021-selected-factor-trends-v1.zip`. It contains the eight collection files, exact configurations, a replicate seed rule, source notes, a reference calculation and local check records. From the supplied student toolkit, run `python collect.py check path/to/extracted-mechanism --run --n 128` with Python 3.12 and numpy==2.3.5. Use the seed and scenario records in the review archive. Evaluation run settings and the smoke-check sample are available to the maintainer through private review.
