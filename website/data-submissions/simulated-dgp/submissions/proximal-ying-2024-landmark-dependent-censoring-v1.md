# Dependent censoring with refreshed proxies at a landmark

## Research question

- **Primary domain.** proximal
- **Keywords.** Time-varying frailty; Dependent censoring; Landmark; Proportional hazards
- **Question and intended use.** Proximal Causal Inference. $`P(T>1.5)`$ in the full two-interval synthetic population. This is a StatArena evaluation candidate.
- **Behavior under test.** Recover marginal survival through two dependent-censoring intervals when the person-level frailty changes. Baseline proxy adjustment alone cannot recover the new censoring information.

## Study design and data source

- **Motivation and references.** Ying, A. (2024). Proximal survival analysis to handle dependent right censoring. JRSS-B 86(5), 1414–1434. Section 2 (time-indexed censoring and event proxies), Section 3.2 (censoring bridge), and Section 5.2 (initial marginal laws). arXiv:2208.07014v2, 2024-01-09. The journal PDF Section 5.2 agrees on the displayed simulation laws and query. The older author repository confirms the independent draw order and censoring cap, while its numeric settings differ. Reuse the paper's time-constant formulas within each interval. Introduce a second independent latent-risk draw at time 0.75 and refresh both proxies only in the observed risk set. The two intervals and querying survival at 1.5 are benchmark choices. The paper's baseline-only Table 1 simulation is a separate DGP. [Published article](https://doi.org/10.1093/jrsssb/qkae037) and [version read](https://arxiv.org/pdf/2208.07014v2) and [companion source](https://github.com/andrewyyp/Proximal_Survival_Analysis/blob/b83324ae5347a232580317ca47c6588141c288b4/data_generating.R).
- **Population and sampling.** Independent synthetic subjects followed until an event, dropout or administrative censoring. Proposed table sizes are 1,500, 3,000. Failure and censoring share X and the interval-specific latent risks. Subject-level draws are independent.
**Related mechanism.** The baseline simulation in PR 248 has one risk state and one proxy pair. This design has two risk periods and masks the updated proxies outside the risk set.

## DAG and identification

- **Variables and causal structure.** X represents baseline covariate. X_latent represents two interval-specific latent risks. P represents scheduled proxy draws. T represents latent event time. C represents censoring time. Y represents observed time. Delta represents event flag. R represents landmark at-risk flag. O represents recorded proxies. The equations specify timing and independence.
- **DAG edges.** `X -> P, X_latent -> P, X -> T, X -> C, X_latent -> T, X_latent -> C, T -> Y, C -> Y, T -> Delta, C -> Delta, Y -> R, P -> O, R -> O`
- **Assumptions.** Conditional on X and both frailties, the proxy errors and exponential budgets are independent. Censoring survival is positive before time 3. For subjects observed at the query time, both interval proxy values are available. For interval duration $`d`$, let $`b_z=-d/0.9`$, $`b_x=0.25d-0.3b_z`$ and $`b_0=0.1d-1.4b_z-(0.25b_z)^2/2`$. The conditional mean of $`\exp(b_0+b_xX+b_zZ)`$ equals the inverse censoring survival factor for that interval. Multiplying these bridge weights and restricting to the query-time risk set recovers marginal survival.

## Variables and data-generating process

- **Variables and observed input.** The unit is one subject. Methods receive `X`, `Z0`, `W0`, `Z1`, `W1`, `R`, `Y`, `Delta`. The latent states, disturbances and reference calculations stay in the review materials.
- **Draw order and scenarios.** Draw the baseline and the two latent risk states, proxy innovations and two unit-rate exponential budgets. Invert the accumulated piecewise hazard, apply administrative censoring, then record proxies using the at-risk flag. The registered settings are two risk intervals. For each sample size and scenario, the replicate index maps deterministically to a seed recorded in the review materials via NumPy SeedSequence, with an independent stream for every attempted table.

### Structural equations

- **Structural parents.** `X -> P, X_latent -> P, X -> T, X -> C, X_latent -> T, X_latent -> C, T -> Y, C -> Y, T -> Delta, C -> Delta, Y -> R, P -> O, R -> O`

```math
\begin{aligned}
X&=\max(0,0.6+e_X),\quad U_j=\max(0,0.6+e_{Uj}),\quad j=0,1,\quad s=0.75,\\
Z_j^*&=1.4+0.3X-0.9U_j+e_{Zj},\qquad W_j^*=0.6-0.2X+0.5U_j+e_{Wj},\\
\lambda_{Tj}&=0.25+0.3X+0.6U_j,\qquad \lambda_{Cj}=0.1+0.25X+U_j,\\
H_b(t)&=\lambda_{b0}\min(t,s)+\lambda_{b1}\max(t-s,0),\qquad b\in\{T,C\},\\
T&=H_T^{-1}(E_T),\quad C=\min\{3,H_C^{-1}(E_C)\},\quad Y=\min(T,C),\\
\Delta&=\mathbf1\{T\le C\},\qquad R=\mathbf1\{Y>s\},\\
(Z_0,W_0)&=(Z_0^*,W_0^*),\qquad (Z_1,W_1)=R(Z_1^*,W_1^*).
\end{aligned}
```

| Symbol | Meaning | Definition or setting |
| --- | --- | --- |
| $`X,U_j,j,s`$ | Baseline, latent frailty, interval and landmark | The interval index is 0 before s and 1 after s. |
| $`e_X,e_{Uj},e_{Zj},e_{Wj}`$ | Independent normal innovations | The first two types have SD 0.45, the proxy errors have SD 0.25. All have mean zero. |
| $`Z_j^*,W_j^*,Z_j,W_j,R`$ | Scheduled proxies and risk-set records | At R=0, second-interval zero codes denote unavailable measurements. |
| $`b,H_b,\lambda_{bj},E_b,T,C,Y,\Delta`$ | Hazard inversion and observed outcomes | The two budgets are independent Exp(1) draws. Invert each increasing cumulative hazard. Follow-up is capped at 3. |
| $`t,\mathbf1`$ | Time and indicator | The query is 1.5; indicator equals one when its event occurs. |

## Data-generating process and estimand

- **Estimand.** Marginal survival probability. $`P(T>1.5)`$ in the full two-interval synthetic population.
- **Truth check.** Compute $`E[\exp\{-H_T(1.5)\}]`$ by the rectified-normal Laplace transform in X, U0 and U1. The private check independently integrates the piecewise cumulative hazard over all three dimensions, including the masses at zero.

## Benchmark comparison

- **Output and comparator.** Compare the two-interval proximal censoring bridge with Kaplan–Meier and a measured-covariate censoring-weighted survival estimator. Methods return a point estimate and may return a nominal 95% interval for this scalar target.
- **Scoring and replication.** Attempt 1,000 independent tables per scenario and table size, pairing every table across methods. Within each setting, report bias and RMSE over valid point estimates. Report interval coverage over all attempted tables, with a missing or invalid interval counted as noncoverage, and mean interval length over valid intervals. Report point and interval failure counts separately, including nonfinite values and inverted interval bounds. If pooled, weight the scenario and size cells equally and report the cell results. The comparison is proposed.

## Materials and access

- **Public materials.** [Published article](https://doi.org/10.1093/jrsssb/qkae037) and [version read](https://arxiv.org/pdf/2208.07014v2) and [companion source](https://github.com/andrewyyp/Proximal_Survival_Analysis/blob/b83324ae5347a232580317ca47c6588141c288b4/data_generating.R). The proposal cites the sources and describes the synthetic mechanism. The review materials include a separately written Python generator.
- **Reproduction and protected materials.** The matching review archive is `proximal-ying-2024-landmark-dependent-censoring-v1.zip`. It contains the eight collection files, exact configurations, a replicate seed rule, source notes, a reference calculation and local check records. From the supplied student toolkit, run `python collect.py check path/to/extracted-mechanism --run --n 128` with Python 3.12 and numpy==2.3.5. Use the seed and scenario records in the review archive. Evaluation run settings and the smoke-check sample are available to the maintainer through private review.
