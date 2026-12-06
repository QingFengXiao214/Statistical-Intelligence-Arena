# Two-period quadratic trends with baseline-dependent outcome variance

## Research question

- **Primary domain.** did
- **Keywords.** Two-wave DiD; Quadratic trend; Heteroskedasticity; Selection on baseline
- **Question and intended use.** Difference-in-Differences. $`E[Y_1(1)-Y_1(0)\mid A=1]`$ in outcome units. This is a StatArena evaluation candidate.
- **Behavior under test.** Test whether weighted or flexible DiD handles a quadratic untreated trend and heteroskedastic post outcomes under selection on baseline outcome.

## Study design and data source

- **Motivation and references.** Qin, J., and Zhang, B. (2008). Empirical-likelihood-based difference-in-differences estimators. JRSS-B, 70(2), 329–349. Section 4, Model 2, p. 342; Tables 1 and 2; Section 2 for the two-period target. Publisher's journal text, Sections 2 and 4, pp. 329–332 and 342. Read the conditional law with mean mu0 as the untreated post-period potential outcome. Reading its printed Y0 as the baseline gives a nondegenerate law conditional on itself. Keep the published quadratic means and treatment-selection grid. Set the unspecified common multiplier sigma to one as a benchmark normalization. The two potential post outcomes use one shared disturbance, identifying the ATT independently of that coupling. [Published article](https://doi.org/10.1111/j.1467-9868.2007.00638.x) and [version read](https://academic.oup.com/jrsssb/article-pdf/70/2/329/49780187/jrsssb_70_2_329.pdf#page=14).
- **Population and sampling.** IID synthetic units, each measured before and after the intervention. Proposed table sizes are 500, 1,000. Rows are independent. Y0 and Y1 are paired within a row.
**Related mechanism.** PR 255 uses Qin–Zhang Model 1, with linear outcome means. Model 2 squares both predictors in the conditional post mean while keeping the original treatment model and error scaling.

## DAG and identification

- **Variables and causal structure.** X represents baseline predictor. Y0 represents baseline outcome. A represents post-period treatment group. Y1 represents realized post outcome. The equations specify timing and independence.
- **DAG edges.** `X -> Y0, X -> A, Y0 -> A, X -> Y1, Y0 -> Y1, A -> Y1`
- **Assumptions.** Conditional on the baseline X and Y0, the post-period innovation is independent of assignment. Both groups use the same conditional untreated trend. This permits conditioning on Y0 as well as X. Pre outcomes are unaffected.

## Variables and data-generating process

- **Variables and observed input.** The unit is one unit with both outcomes. Methods receive `X`, `A`, `Y0`, `Y1`. The latent states, disturbances and reference calculations stay in the review materials.
- **Draw order and scenarios.** Draw X and the baseline noise. Assign treatment once, draw post noise, form the two potential post outcomes and retain the relevant arm. The registered settings are selection 1, selection 2, selection 3. For each sample size and scenario, the replicate index maps deterministically to a seed recorded in the review materials via NumPy SeedSequence, with an independent stream for every attempted table.

### Structural equations

- **Structural parents.** `X -> Y0, X -> A, Y0 -> A, X -> Y1, Y0 -> Y1, A -> Y1`

```math
\begin{aligned}
X,\epsilon_0,\epsilon_1&\overset{\mathrm{iid}}{\sim}\mathcal N(0,1),\qquad Y_0=1+0.6X+\epsilon_0,\\
A\mid X,Y_0&\sim\mathrm{Bernoulli}\{[1+\exp\{-1-b(Y_0+X)\}]^{-1}\},\\
Y_1(a)&=3Y_0^2+2X^2+2a+\sigma|Y_0|\epsilon_1,\quad a\in\{0,1\},\qquad
Y_1=Y_1(A).
\end{aligned}
```

| Symbol | Meaning | Definition or setting |
| --- | --- | --- |
| $`X,Y_0,A,Y_1`$ | Observed covariate, baseline, treatment and post outcome | The untreated and treated post means differ by two. |
| $`Y_1(a),a,\epsilon_0,\epsilon_1`$ | Potential post outcome, arm and innovations | Assignment draw and innovations are independent conditional on the displayed parents. |
| $`b,\sigma`$ | Selection slope and noise multiplier | Use b in {0.1, 0.2, 0.5}. The benchmark fixes sigma at one. |

## Data-generating process and estimand

- **Estimand.** ATT. $`E[Y_1(1)-Y_1(0)\mid A=1]`$ in outcome units.
- **Truth check.** Subtract the two structural post outcomes at the same baseline and shared error. The heteroskedastic term cancels.

## Benchmark comparison

- **Output and comparator.** Compare unadjusted change-score DiD, propensity-weighted DiD and outcome regression with the quadratic terms included. Methods return a point estimate and may return a nominal 95% interval for this scalar target.
- **Scoring and replication.** Attempt 1,000 independent tables per scenario and table size, pairing every table across methods. Within each setting, report bias and RMSE over valid point estimates. Report interval coverage over all attempted tables, with a missing or invalid interval counted as noncoverage, and mean interval length over valid intervals. Report point and interval failure counts separately, including nonfinite values and inverted interval bounds. If pooled, weight the scenario and size cells equally and report the cell results. The comparison is proposed.

## Materials and access

- **Public materials.** [Published article](https://doi.org/10.1111/j.1467-9868.2007.00638.x) and [version read](https://academic.oup.com/jrsssb/article-pdf/70/2/329/49780187/jrsssb_70_2_329.pdf#page=14). The proposal cites the sources and describes the synthetic mechanism. The review materials include a separately written Python generator.
- **Reproduction and protected materials.** The matching review archive is `did-qin-zhang-2008-quadratic-heteroskedastic-v1.zip`. It contains the eight collection files, exact configurations, a replicate seed rule, source notes, a reference calculation and local check records. From the supplied student toolkit, run `python collect.py check path/to/extracted-mechanism --run --n 128` with Python 3.12 and numpy==2.3.5. Use the seed and scenario records in the review archive. Evaluation run settings and the smoke-check sample are available to the maintainer through private review.
