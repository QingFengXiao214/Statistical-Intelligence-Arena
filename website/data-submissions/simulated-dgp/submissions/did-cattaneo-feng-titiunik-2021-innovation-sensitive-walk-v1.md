# Random-walk donors with an innovation-sensitive treated outcome

## Research question

- **Primary domain.** did
- **Keywords.** Unit-root donors; Cointegration; Terminal policy; DiD comparison
- **Question and intended use.** Difference-in-Differences. $`E[Y_{1,101}(1)-Y_{1,101}(0)]`$ for the designated treated unit. This is a StatArena evaluation candidate.
- **Behavior under test.** Evaluate a before/after comparison when untreated trajectories are cointegrated but the current donor innovation affects the treated unit.

## Study design and data source

- **Motivation and references.** Cattaneo, M. D., Feng, Y., and Titiunik, R. (2021). Prediction intervals for synthetic control methods. JASA, 116(536), 1865–1880. Section 6.1, journal p. 1875, unit-root case rho=1 under global donor redraws and dependent regression error. Author-hosted final journal PDF. Use the unconditional-design variant with rho=1 and the 0.9 increment term. Take the unperturbed donor evaluation point. Initialize each donor at zero. The paper scores prediction of the untreated outcome. Add one outcome unit at the final treated observation for a DiD contrast. At the registered panel size there are ten donors as in the source. [Published article](https://doi.org/10.1080/01621459.2021.1979561) and [version read](https://nppackages.github.io/references/Cattaneo-Feng-Titiunik_2021_JASA.pdf).
- **Population and sampling.** One treated trajectory, ten donors and 101 periods in a replicate. Proposed table sizes are 11. Donor increments are independent. The treated unit depends on the first three contemporaneous donor levels and the first donor's increment.


## DAG and identification

- **Variables and causal structure.** B_prev represents lagged donor levels. V represents donor increments. B represents current donor levels. Y represents observed outcome. T represents time. A represents treatment group. The equations specify timing and independence.
- **DAG edges.** `B_prev -> B, V -> B, B -> Y, V -> Y, T -> Y, A -> Y`
- **Assumptions.** No anticipation or treatment spillovers to donors. The joint response includes a donor-innovation term. The exact factor-weight model for the mean differs from specifications that require errors to be independent of the realized donors.

## Variables and data-generating process

- **Variables and observed input.** The unit is one unit trajectory. Methods receive `unit_id`, `A` and observed outcomes `Y_t001` through `Y_t101`. The latent states, disturbances and reference calculations stay in the review materials.
- **Draw order and scenarios.** Draw donor innovations and cumulate from zero, add a Gaussian residual and the first donor innovation effect to the treated counterfactual, then apply the shift only to the last observed treated outcome. The registered settings are walk with dependent error. For each sample size and scenario, the replicate index maps deterministically to a seed recorded in the review materials via NumPy SeedSequence, with an independent stream for every attempted table.

### Structural equations

- **Structural parents.** `B_prev -> B, V -> B, B -> Y, V -> Y, T -> Y, A -> Y`

```math
\begin{aligned}
v_{jt}&\overset{\mathrm{iid}}{\sim}\mathcal N(0,1),\quad B_{j0}=0,\quad B_{jt}=B_{j,t-1}+v_{jt},\\
e_t&\overset{\mathrm{iid}}{\sim}\mathcal N(0,0.5),\\
Y_{1t}(0)&=0.3B_{1t}+0.4B_{2t}+0.3B_{3t}+0.9v_{1t}+e_t,\\
Y_{1t}&=Y_{1t}(0)+\delta\mathbf1\{t=101\},\qquad Y_{j+1,t}=B_{jt}.
\end{aligned}
```

| Symbol | Meaning | Definition or setting |
| --- | --- | --- |
| $`j,t,B_{jt},v_{jt}`$ | Donor index, calendar, levels and innovations | The planned donor count is ten. Period t ranges from 1 through 101. |
| $`e_t,Y_{1t}(0),Y_{1t},Y_{j+1,t}`$ | Treated-error series, counterfactual and observed outcomes | Normal residuals are independent of all donor increments. The observed donor columns are unchanged across policy worlds. |
| $`\delta,\mathbf1`$ | Terminal shift and indicator | Use a benchmark shift of 1 at the final date. |

## Data-generating process and estimand

- **Estimand.** Terminal average policy effect on the treated unit. $`E[Y_{1,101}(1)-Y_{1,101}(0)]`$ for the designated treated unit.
- **Truth check.** The donor paths, their innovations and the residual are shared between policy worlds. Rebuild the untreated value using the first-donor increment.

## Benchmark comparison

- **Output and comparator.** Compare equal-weight DiD and a synthetic-control regression on donor levels and changes. Score error against the known terminal effect. Methods return a point estimate and may return a nominal 95% interval for this scalar target.
- **Scoring and replication.** Attempt 1,000 independent tables per scenario and table size, pairing every table across methods. Within each setting, report bias and RMSE over valid point estimates. Report interval coverage over all attempted tables, with a missing or invalid interval counted as noncoverage, and mean interval length over valid intervals. Report point and interval failure counts separately, including nonfinite values and inverted interval bounds. If pooled, weight the scenario and size cells equally and report the cell results. The comparison is proposed.

## Materials and access

- **Public materials.** [Published article](https://doi.org/10.1080/01621459.2021.1979561) and [version read](https://nppackages.github.io/references/Cattaneo-Feng-Titiunik_2021_JASA.pdf). The proposal cites the sources and describes the synthetic mechanism. The review materials include a separately written Python generator.
- **Reproduction and protected materials.** The matching review archive is `did-cattaneo-feng-titiunik-2021-innovation-sensitive-walk-v1.zip`. It contains the eight collection files, exact configurations, a replicate seed rule, source notes, a reference calculation and local check records. From the supplied student toolkit, run `python collect.py check path/to/extracted-mechanism --run --n 128` with Python 3.12 and numpy==2.3.5. Use the seed and scenario records in the review archive. Evaluation run settings and the smoke-check sample are available to the maintainer through private review.
