# Dynamic DiD with spatially correlated Gaussian predictors

## Research question

- **Primary domain.** did
- **Keywords.** Dynamic DiD; Time-varying covariates; Spatially correlated Gaussian covariates; Donor overlap
- **Question and intended use.** Difference-in-Differences. $`E[Y_{i,72}(1)-Y_{i,72}(0)\mid A_i=1]`$ after 24 post periods, in outcome units. This is a StatArena evaluation candidate.
- **Behavior under test.** The innovation has exponential spatial covariance, meaning nearby units cannot be treated as independent. Compare terminal DiD estimates when observed covariates have a matched donor subpopulation and an unmatched mixture component.

## Study design and data source

- **Motivation and references.** Zheng, X., and Chen, S. X. (2024). Dynamic synthetic control method for evaluating treatment effects in auto-regressive processes. JRSS-B, 86(1), 155–176. Section 4, Equation (4.1), setting (b), and Table 1. Extractor version is the author-hosted proofs. Author-hosted journal proof, Section 4, PDF pp. 13–14. Use the paper's dynamic treatment curve, 72 dates, 48 pre dates, and fixed 100 treated units at the benchmark sizes. Set the unspecified time intercept and pre-start state to zero. Assign donor-mixture membership once per unit rather than reassigning it each period. The innovation has exponential spatial covariance, meaning nearby units cannot be treated as independent. The spatial positions use a deterministic one-dimensional grid. This is a panel benchmark comparing ordinary DiD against adjusted comparisons; the source studies dynamic synthetic control. [Published article](https://doi.org/10.1093/jrsssb/qkad103) and [version read](https://songxichen.com/Uploads/Files/Publication/Zheng-Chen-2023-JRSSB-DSCM.pdf).
- **Population and sampling.** One 72-wave panel with one row per unit. A block of the first 100 units receives treatment after wave 48 at the planned sizes. Smoke-test tables below size 200 use the smaller of 100 and half the units for the treated block. Proposed table sizes are 200, 600. At fixed group, mixture assignment has a fixed count. Trajectories have within-unit dependence. Units within a table also share spatially correlated covariates.


## DAG and identification

- **Variables and causal structure.** A represents treated group. H represents control mixture membership. V represents covariate process. X represents time-varying observed predictors. Y_prev represents lagged untreated state. T represents time. Y represents observed outcome. S represents spatial coordinates. The equations specify timing and independence.
- **DAG edges.** `A -> H, H -> X, V -> X, X -> Y, Y_prev -> Y, T -> Y, A -> Y, S -> V`
- **Assumptions.** Treatment is absorbed after the shared intervention date and does not change the covariates. The untreated recursion uses the untreated history even after the policy. Raw DiD can fail under the shifted mixture. The equal-mean controls give overlap in covariate histories in all registered settings.

## Variables and data-generating process

- **Variables and observed input.** The unit is one unit trajectory. Methods receive `unit_id`, `A`, observed outcomes `Y_t01` through `Y_t72`, and the four `X{k}_t{tt}` predictor streams for waves 01–72, with the fixed observed spatial position `S`. The latent states, disturbances and reference calculations stay in the review materials.
- **Draw order and scenarios.** Designate treatment and draw the shifted half of the controls. Construct time-varying covariates and their innovations. Recursively generate the untreated trajectory, then add the policy response only to observed treated post-period outcomes. The registered settings are shift 1, shift 2, shift 3. For each sample size and scenario, the replicate index maps deterministically to a seed recorded in the review materials via NumPy SeedSequence, with an independent stream for every attempted table.

### Structural equations

- **Structural parents.** `A -> H, H -> X, V -> X, X -> Y, Y_prev -> Y, T -> Y, A -> Y, S -> V`

```math
\begin{aligned}
H_i&=0\ \text{if }A_i=1,\quad
\mu_i=(1,5,10,15)+dH_i(1,1,1,1),\\
S_i&=(i-1)/(n-1),\qquad (V_{itk})_{i=1}^n\sim\mathcal N_n(0,K),\\
K_{ij}&=\exp(-|S_i-S_j|),\qquad V_{\cdot tk}\text{ independent across }(t,k),\\
X_{itk}&=\mu_{ik}+V_{itk},\qquad
\epsilon_{it},\xi_{it}\overset{\mathrm{iid}}{\sim}\mathcal N(0,1),\\
Y_{i0}(0)&=0,\quad Y_{it}(0)=0.8Y_{i,t-1}(0)+\sum_{k=1}^4X_{itk}+\epsilon_{it},\\
\tau_t&=-30/[1+\exp\{-0.2(t-48-6)\}],\quad
Y_{it}=Y_{it}(0)+A_i\mathbf1\{t>48\}(\tau_t+\xi_{it}).
\end{aligned}
```

| Symbol | Meaning | Definition or setting |
| --- | --- | --- |
| $`i,j,k,t,n`$ | Unit, neighbor unit, covariate coordinate, period and sample size | Use four coordinates and 72 periods. |
| $`\mu_i,H_i,d,A_i,V_{itk},X_{itk}`$ | Unit mean, donor-mixture flag, shift, treatment group, innovation and observed covariate | H flags a uniformly selected half of never-treated units. It is latent. The shift d is 0, 0.5 or 1. |
| $`Y_{it}(0),\epsilon_{it},\xi_{it},\tau_t,Y_{it}`$ | Untreated trajectory, two noises, average dynamic response and observed outcome | The independent noises are standard normal. Treatment is on after t=48 only for group A=1. |
| $`S_i,K,V_{\cdot tk}`$ | Spatial position, covariance and a spatial innovation vector | Equally spaced positions. Gaussian draws are independent by period and coordinate. |

## Data-generating process and estimand

- **Estimand.** ATT. $`E[Y_{i,72}(1)-Y_{i,72}(0)\mid A_i=1]`$ after 24 post periods, in outcome units.
- **Truth check.** At the terminal date the difference is $`\tau_{72}+\xi_{i,72}`$. Average over the zero-mean shock.

## Benchmark comparison

- **Output and comparator.** Compare the before/after difference between groups against covariate-adjusted DiD and the source dynamic synthetic control using the same observed trajectories. Methods return a point estimate and may return a nominal 95% interval for this scalar target.
- **Scoring and replication.** Attempt 1,000 independent tables per scenario and table size, pairing every table across methods. Within each setting, report bias and RMSE over valid point estimates. Report interval coverage over all attempted tables, with a missing or invalid interval counted as noncoverage, and mean interval length over valid intervals. Report point and interval failure counts separately, including nonfinite values and inverted interval bounds. If pooled, weight the scenario and size cells equally and report the cell results. The comparison is proposed.

## Materials and access

- **Public materials.** [Published article](https://doi.org/10.1093/jrsssb/qkad103) and [version read](https://songxichen.com/Uploads/Files/Publication/Zheng-Chen-2023-JRSSB-DSCM.pdf). The proposal cites the sources and describes the synthetic mechanism. The review materials include a separately written Python generator.
- **Reproduction and protected materials.** The matching review archive is `did-zheng-chen-2024-spatial-gaussian-v1.zip`. It contains the eight collection files, exact configurations, a replicate seed rule, source notes, a reference calculation and local check records. From the supplied student toolkit, run `python collect.py check path/to/extracted-mechanism --run --n 128` with Python 3.12 and numpy==2.3.5. Use the seed and scenario records in the review archive. Evaluation run settings and the smoke-check sample are available to the maintainer through private review.
