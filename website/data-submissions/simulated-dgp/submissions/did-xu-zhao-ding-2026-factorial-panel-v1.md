# Factorial DiD for a universal event with covariate-dependent modification

## Research question

- **Primary domain.** did
- **Keywords.** Factorial DiD; Conditional trends; Panel; Universal event
- **Question and intended use.** Difference-in-Differences. $`E[Y_1(1,1)-Y_1(1,0)-Y_1(0,1)+Y_1(0,0)]`$ over the units' common covariate distribution. This is a StatArena evaluation candidate.
- **Behavior under test.** Recover causal moderation by a baseline factor when the event is universal and exposure-effect heterogeneity also varies with X.

## Study design and data source

- **Motivation and references.** Xu, Y., Zhao, A., and Ding, P. (2026). Factorial difference-in-differences. JASA, 121(554). Sections 3–5, especially the two-wave design, factorial parallel trends and conditional standardization. Author-hosted article and appendices. The paper formalizes the design without reporting this numeric simulation. All coefficients and normal draws below are explicit benchmark design choices. The event reaches both baseline groups. Difference-in-differences estimates moderation of the event effect under conditional factorial parallel trends. [Published article](https://doi.org/10.1080/01621459.2026.2628343) and [version read](https://yiqingxu.org/papers/2025_fdid/fdid.pdf).
- **Population and sampling.** Independent people with an observed baseline factor and two measurements per person. Proposed table sizes are 500, 1,000. Rows are independent. The two outcomes share a person intercept.


## DAG and identification

- **Variables and causal structure.** X represents baseline covariate. G represents baseline factor. X_latent represents person intercept. Y0 represents baseline outcome. Y1 represents post-event outcome. Z represents exposure to universal event. The equations specify timing and independence.
- **DAG edges.** `X -> G, X -> Y0, X -> Y1, G -> Y0, G -> Y1, X_latent -> Y0, X_latent -> Y1, Z -> Y1`
- **Assumptions.** The pre-outcome is unaffected by the event. Conditioning on X makes G independent of the two potential outcome trends for each intervention. The event contrast varies with X, so an unadjusted group comparison mixes effect modification with imbalance in X.

## Variables and data-generating process

- **Variables and observed input.** The unit is one person with a paired outcome. Methods receive `X`, `G`, `Y0`, `Y1`. The latent states, disturbances and reference calculations stay in the review materials.
- **Draw order and scenarios.** Generate baseline covariates, intercept and innovations. Draw the baseline factor using X. Observe every unit before the event and after it. The registered settings are factorial panel. For each sample size and scenario, the replicate index maps deterministically to a seed recorded in the review materials via NumPy SeedSequence, with an independent stream for every attempted table.

### Structural equations

- **Structural parents.** `X -> G, X -> Y0, X -> Y1, G -> Y0, G -> Y1, X_latent -> Y0, X_latent -> Y1, Z -> Y1`

```math
\begin{aligned}
X,U,\epsilon_0,\epsilon_1&\overset{\mathrm{iid}}{\sim}\mathcal N(0,1),\quad
G\mid X\sim\mathrm{Bernoulli}\{[1+\exp(-0.6X)]^{-1}\},\\
Y_0(g,z)&=U+0.7g+X+\epsilon_0,\\
Y_1(g,z)&=U+0.7g+1+1.5X+(2+0.8X+mg)z+\epsilon_1,\\
Y_0&=Y_0(G,0),\qquad Y_1=Y_1(G,1).
\end{aligned}
```

| Symbol | Meaning | Definition or setting |
| --- | --- | --- |
| $`X,G,U,\epsilon_0,\epsilon_1`$ | Observed covariate, baseline factor, latent intercept and wave errors | All primitive draws except factor assignment are independent. |
| $`g,z,Z,Y_0(g,z),Y_1(g,z)`$ | Baseline-factor and event interventions and potential outcomes | Both factors are binary. The design observes the event for everyone at follow-up and for nobody at baseline. |
| $`Y_0,Y_1,m`$ | Observed outcomes and moderation coefficient | Fixed benchmark m=1.25. |

## Data-generating process and estimand

- **Estimand.** Causal moderation of the event effect. $`E[Y_1(1,1)-Y_1(1,0)-Y_1(0,1)+Y_1(0,0)]`$ over the units' common covariate distribution.
- **Truth check.** Compute the two event contrasts for fixed baseline and errors. Taking their difference cancels X-dependent modification.

## Benchmark comparison

- **Output and comparator.** Compare raw change-score DiD with an interacted covariate-standardized factorial DiD. Methods return a point estimate and may return a nominal 95% interval for this scalar target.
- **Scoring and replication.** Attempt 1,000 independent tables per scenario and table size, pairing every table across methods. Within each setting, report bias and RMSE over valid point estimates. Report interval coverage over all attempted tables, with a missing or invalid interval counted as noncoverage, and mean interval length over valid intervals. Report point and interval failure counts separately, including nonfinite values and inverted interval bounds. If pooled, weight the scenario and size cells equally and report the cell results. The comparison is proposed.

## Materials and access

- **Public materials.** [Published article](https://doi.org/10.1080/01621459.2026.2628343) and [version read](https://yiqingxu.org/papers/2025_fdid/fdid.pdf). The proposal cites the sources and describes the synthetic mechanism. The review materials include a separately written Python generator.
- **Reproduction and protected materials.** The matching review archive is `did-xu-zhao-ding-2026-factorial-panel-v1.zip`. It contains the eight collection files, exact configurations, a replicate seed rule, source notes, a reference calculation and local check records. From the supplied student toolkit, run `python collect.py check path/to/extracted-mechanism --run --n 128` with Python 3.12 and numpy==2.3.5. Use the seed and scenario records in the review archive. Evaluation run settings and the smoke-check sample are available to the maintainer through private review.
