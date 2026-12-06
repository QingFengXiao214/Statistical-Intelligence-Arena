# Proximal mediation under observed exchangeability

## Research question

- **Primary domain.** proximal
- **Keywords.** Proximal mediation; Observed exchangeability; Measured mediator; Natural direct effect
- **Question and intended use.** Proximal Causal Inference. $`E[Y(1,M(0))-Y(0,M(0))]`$ in outcome units. Z and W take their natural values for the outcome arm, with M held at its untreated value. This is a StatArena evaluation candidate.
- **Behavior under test.** Remove the latent-to-treatment, latent-to-mediator and direct latent-to-outcome arrows. The latent factor can still affect W, so the treatment-free proxy remains outcome-relevant. Test how the change affects estimation of the direct effect excluding the pathway through the observed mediator M.

## Study design and data source

- **Motivation and references.** Dukes, O., Shpitser, I., and Tchetgen Tchetgen, E. J. (2023). Proximal mediation analysis. Biometrika, 110(4), 973–987. Section 4, Experiment 5 and Supplement Table 3. The joint baseline and shared regression laws are in the opening paragraphs of Section 4. Author manuscript v2, Section 4 and Table 3 of the supplement. Remove the latent-to-treatment, latent-to-mediator and direct latent-to-outcome arrows. The latent factor can still affect W, so the treatment-free proxy remains outcome-relevant. Implement the stated structural change using the Section 4 baseline for other quantities. The manuscript mentions further adjustments to make working models fit but does not enumerate them there. No undocumented coefficient adjustments are assumed. [Published article](https://doi.org/10.1093/biomet/asad015) and [version read](https://arxiv.org/pdf/2109.11904v2).
- **Population and sampling.** Synthetic individuals with observed baseline covariates and a continuous measured mediator. Proposed table sizes are 1,000, 2,000. Rows and replicate tables are independent. Within each row the three baseline variables have the displayed covariance.
**Related mechanism.** The catalogued Dukes baseline uses the Appendix baseline graph. Remove the latent-to-treatment, latent-to-mediator and direct latent-to-outcome arrows. The latent factor can still affect W, so the treatment-free proxy remains outcome-relevant.

## DAG and identification

- **Variables and causal structure.** X represents baseline covariates. X_latent represents latent factor. A represents binary treatment. Z represents treatment-side proxy. W represents outcome-side proxy. M represents observed mediator. Y represents outcome. The equations specify timing and independence.
- **DAG edges.** `X -> X_latent, X -> A, X -> Z, X -> W, X -> M, X -> Y, X_latent -> Z, X_latent -> W, A -> Z, A -> M, A -> Y, M -> Y, W -> Y`
- **Assumptions.** Remove the latent-to-treatment, latent-to-mediator and direct latent-to-outcome arrows. The latent factor can still affect W, so the treatment-free proxy remains outcome-relevant. Treat all errors as independent of one another and of the baseline. The nested contrast is well defined by the structural interventions even when a proximal restriction fails.

## Variables and data-generating process

- **Variables and observed input.** The unit is one individual. Methods receive `X1`, `X2`, `A`, `Z`, `W`, `M`, `Y`. The latent states, disturbances and reference calculations stay in the review materials.
- **Draw order and scenarios.** Draw correlated baseline variables, assign A, then draw Z, W and M with independent residuals and compute Y. The registered settings are experiment 5. For each sample size and scenario, the replicate index maps deterministically to a seed recorded in the review materials via NumPy SeedSequence, with an independent stream for every attempted table.

### Structural equations

- **Structural parents.** `X -> X_latent, X -> A, X -> Z, X -> W, X -> M, X -> Y, X_latent -> Z, X_latent -> W, A -> Z, A -> M, A -> Y, M -> Y, W -> Y`

```math
\begin{aligned}
X_1,X_2&\overset{\mathrm{iid}}{\sim}\mathcal N(0.25,0.25),\quad S=X_1+X_2,\\
U&=0.2(S-0.5)+\sqrt{0.98}\epsilon_U,\qquad
A\mid S,U\sim\mathrm{Bernoulli}\{(1+\exp(0.5S+c_AU))^{-1}\},\\
Z&=0.2-0.52A+0.2S-U+\epsilon_Z,\qquad W=0.3+0.2S-0.6U+c_W A+\epsilon_W,\\
M&=-0.3A-0.5S+c_M U+\epsilon_M,\\
Y&=2+2A+M+2W-S-c_YU+c_ZZ+2\epsilon_Y.
\end{aligned}
```

| Symbol | Meaning | Definition or setting |
| --- | --- | --- |
| $`X_1,X_2,S,U`$ | Baseline covariates, their sum and latent variable | U is X_latent in the graph. The factorization gives Cov(X1,U)=Cov(X2,U)=0.05. |
| $`A,Z,W,M,Y`$ | Observed treatment, proxies, mediator and outcome | One of each per row. The potential mediator is generated with its own arm when computing truth. |
| $`\epsilon_U,\epsilon_Z,\epsilon_W,\epsilon_M,\epsilon_Y`$ | Gaussian innovations | Independent standard normals, independent of X and the treatment assignment draw. |
| $`c_A,c_W,c_M,c_Y,c_Z`$ | Coefficients selecting the published intervention to the law | Fixed at (0, 0, 0, 0, 0) for this experiment. A coefficient of zero removes its arrow. |

## Data-generating process and estimand

- **Estimand.** NDE. $`E[Y(1,M(0))-Y(0,M(0))]`$ in outcome units. Z and W take their natural values for the outcome arm, with M held at its untreated value.
- **Truth check.** The mediator and disturbances cancel in the paired intervention. Sum the direct coefficient and the contributions $`2c_W`$ and $`-0.52c_Z`$ from the auxiliary pathways.

## Benchmark comparison

- **Output and comparator.** Compare source proximal mediation estimators with covariate-adjusted nested regression. Keep the observed input and target the same across methods. Methods return a point estimate and may return a nominal 95% interval for this scalar target.
- **Scoring and replication.** Attempt 1,000 independent tables per scenario and table size, pairing every table across methods. Within each setting, report bias and RMSE over valid point estimates. Report interval coverage over all attempted tables, with a missing or invalid interval counted as noncoverage, and mean interval length over valid intervals. Report point and interval failure counts separately, including nonfinite values and inverted interval bounds. If pooled, weight the scenario and size cells equally and report the cell results. The comparison is proposed.

## Materials and access

- **Public materials.** [Published article](https://doi.org/10.1093/biomet/asad015) and [version read](https://arxiv.org/pdf/2109.11904v2). The proposal cites the sources and describes the synthetic mechanism. The review materials include a separately written Python generator.
- **Reproduction and protected materials.** The matching review archive is `proximal-dukes-2023-observed-exchangeability-v1.zip`. It contains the eight collection files, exact configurations, a replicate seed rule, source notes, a reference calculation and local check records. From the supplied student toolkit, run `python collect.py check path/to/extracted-mechanism --run --n 128` with Python 3.12 and numpy==2.3.5. Use the seed and scenario records in the review archive. Evaluation run settings and the smoke-check sample are available to the maintainer through private review.
