# Signed donor contrast under a sharp-null intervention

## Research question

- **Primary domain.** did
- **Keywords.** DiD placebo; Signed donor contrast; AR errors; Common factors
- **Question and intended use.** Difference-in-Differences. $`E[Y_{1,21}(1)-Y_{1,21}(0)]`$ for designated unit 1. All shocks are shared between policy worlds. This is a StatArena evaluation candidate.
- **Behavior under test.** Test false positives for ordinary DiD when the untreated trajectory is a signed difference of two controls.

## Study design and data source

- **Motivation and references.** Chernozhukov, V., Wüthrich, K., and Zhu, Y. (2021). An exact and robust conformal inference method for counterfactual and synthetic controls. JASA, 116(536), 1849–1864. Appendix G, PDF pp. 54–56, DGP4 and Appendix Tables I.1–I.4; Section 2.3.1 for the DiD comparator. Versioned author manuscript arXiv:1712.09089v10. Select the source weight rule with the first donor coefficient 1 and the second -1. Use 20 pre-periods and a single null post period. Initialize the serial errors at their stated stationary variance. [Published article](https://doi.org/10.1080/01621459.2021.1920957) and [version read](https://arxiv.org/pdf/1712.09089v10).
- **Population and sampling.** One designated treated unit and J=n-1 donors, with treatment assigned only at the last date. Proposed table sizes are 21, 51. Rows share the common factors. Error series are independent across units and have the recorded autocorrelation.
**Related mechanisms.** Equal-weight DGP1 (PR 254 and the legacy catalog) lets the common shock pass to the treated outcome. DGP4 cancels it with a positive and negative donor coefficient, so the parallel-trend comparator changes qualitatively.

## DAG and identification

- **Variables and causal structure.** T represents time index. X represents donor loading. F1 represents common factor one. F2 represents common factor two. D represents donor series. Y represents candidate treated outcome and donor observations. The equations specify timing and independence.
- **DAG edges.** `T -> F2, X -> D, F1 -> D, F2 -> D, D -> Y`
- **Assumptions.** The sharp null holds between both policy worlds. The signed weight rule cancels the first common factor in the treated unit. An equal-weighted comparator continues to load on that factor. Donors are unaffected by the treatment.

## Variables and data-generating process

- **Variables and observed input.** The unit is one row per unit trajectory. Methods receive `unit_id`, `A` and observed outcomes `Y_t01` through `Y_t21`. The latent states, disturbances and reference calculations stay in the review materials.
- **Draw order and scenarios.** Draw factor series and independent stationary-start AR errors, then generate donor and treated series. Keep the terminal outcome and known group indicator for the placebo comparison. The registered settings are stationary factor, trending factor. For each sample size and scenario, the replicate index maps deterministically to a seed recorded in the review materials via NumPy SeedSequence, with an independent stream for every attempted table.

### Structural equations

- **Structural parents.** `T -> F2, X -> D, F1 -> D, F2 -> D, D -> Y`

```math
\begin{aligned}
F_{1t},\zeta_t&\overset{\mathrm{iid}}{\sim}\mathcal N(0,1),\qquad F_{2t}=\delta t+\zeta_t,\\
e_{j1},u_1&\overset{\mathrm{iid}}{\sim}\mathcal N(0,1),\\
e_{jt}&=\rho e_{j,t-1}+\xi_{jt},\quad u_t=\rho u_{t-1}+v_t,\quad
\xi_{jt},v_t\overset{\mathrm{iid}}{\sim}\mathcal N(0,1-\rho^2),\\
\lambda_j&=(j-1)/J,\quad D_{jt}=\lambda_j+F_{1t}+\lambda_jF_{2t}+e_{jt},\quad 2\le j\le J+1,\\
Y_{1t}(0)&=D_{2t}-D_{3t}+u_t,\quad
Y_{1,21}(1)=Y_{1,21}(0),\\
Y_{1t}&=Y_{1t}(0),\qquad Y_{jt}=D_{jt}\quad (j\ge2).
\end{aligned}
```

| Symbol | Meaning | Definition or setting |
| --- | --- | --- |
| $`t,j,J,\lambda_j`$ | Period, unit index, donor count and fixed loading | t=1 through 21. Unit 1 is designated treated. Its observed response is the untreated law under the sharp null. |
| $`F_{1t},F_{2t},\zeta_t,\delta`$ | Common factors, normal shock and time-trend switch | Use delta 0 (stationary factor) or 1 (trending factor). |
| $`e_{jt},u_t,\xi_{jt},v_t,\rho`$ | Unit error series and innovations | Innovations start at t=2 and are independent of factors and initial errors. Registered rho=0.6. |
| $`D_{jt},Y_{1t}(0),Y_{1,21}(1),Y_{1t},Y_{jt}`$ | Donor, potential and observed outcomes | The first two donor rows enter the signed contrast. |

## Data-generating process and estimand

- **Estimand.** Terminal policy effect under the sharp null. $`E[Y_{1,21}(1)-Y_{1,21}(0)]`$ for designated unit 1. All shocks are shared between policy worlds.
- **Truth check.** Use the same signed donor inputs and treated-unit error when comparing policy worlds. The added policy component is zero.

## Benchmark comparison

- **Output and comparator.** Compare equal-weight DiD with the signed-factor counterfactual method; report interval coverage and terminal false rejection at the declared level. Methods return a point estimate and may return a nominal 95% interval for this scalar target.
- **Scoring and replication.** Attempt 1,000 independent tables per scenario and table size, pairing every table across methods. Within each setting, report bias and RMSE over valid point estimates. Report interval coverage over all attempted tables, with a missing or invalid interval counted as noncoverage, and mean interval length over valid intervals. Report point and interval failure counts separately, including nonfinite values and inverted interval bounds. If pooled, weight the scenario and size cells equally and report the cell results. The comparison is proposed.

## Materials and access

- **Public materials.** [Published article](https://doi.org/10.1080/01621459.2021.1920957) and [version read](https://arxiv.org/pdf/1712.09089v10). The proposal cites the sources and describes the synthetic mechanism. The review materials include a separately written Python generator.
- **Reproduction and protected materials.** The matching review archive is `did-chernozhukov-2021-signed-donor-placebo-v1.zip`. It contains the eight collection files, exact configurations, a replicate seed rule, source notes, a reference calculation and local check records. From the supplied student toolkit, run `python collect.py check path/to/extracted-mechanism --run --n 128` with Python 3.12 and numpy==2.3.5. Use the seed and scenario records in the review archive. Evaluation run settings and the smoke-check sample are available to the maintainer through private review.
