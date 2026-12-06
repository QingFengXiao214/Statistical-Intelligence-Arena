# Proxy-based effect restoration with two correlated latent factors

## Research question

- **Primary domain.** proximal
- **Keywords.** Continuous treatment; Linear effect restoration; Two latent factors
- **Question and intended use.** Proximal Causal Inference. $`E[Y\mid do(A=a+1)]-E[Y\mid do(A=a)]=\tau`$ for any real $`a`$, in standardized outcome units per standardized exposure unit. This is a StatArena evaluation candidate.
- **Behavior under test.** Estimate a one-unit effect in a two-factor latent graph using proxy covariance restoration. This illustrates identification when neither ordinary adjustment nor treating the exposure proxy as an unconditionally valid instrument addresses the latent structure.

## Study design and data source

- **Motivation and references.** Kuroki, M., and Pearl, J. (2014). Measurement bias and effect restoration in causal inference. Biometrika 101(2), 423–437. Sections 4.3–4.4, equation (11), Figure 3 and Table 1, early-view PDF pp. 11–13. The source exposure is X, called A here. W is represented by W1 conditional on W2. Biometrika typeset early-view PDF hosted by UCLA, with internal pagination 1–15. Reconstruct a linear Gaussian SEM on the Figure 3 graph from the public rounded Table 1, with both latent factors and each measured variable scaled to variance one. Match the six proxy correlations and the six correlations of A and Y with W2, Z1 and Z2. The three remaining moments (W1 with A, W1 with Y, and A with Y) are determined by the calibrated SEM and differ from the displayed table. The private review records all differences. Use a continuous standardized exposure score in a simulation. No individual data and no empirical effect estimate are used as the benchmark truth. The reported 0.183 in the source illustration is recorded separately from the reconstructed SEM effect. [Published article](https://doi.org/10.1093/biomet/ast066) and [version read](https://ftp.cs.ucla.edu/pub/stat_ser/r366-reprint.pdf).
- **Population and sampling.** I.i.d. synthetic standardized Gaussian records. The design uses published aggregate correlations from the Head Start illustration to set moments. Proposed table sizes are 500, 2,000. Independent synthetic rows, with correlated latent factors within a row.
**Related mechanisms.** The Kuroki categorical case uses binary treatment and an arrow from a treatment proxy to treatment. The direct outcome-proxy case uses a one-factor model with an arrow from W to Y. This two-correlated-factor calibration targets the standardized treatment slope.

## DAG and identification

- **Variables and causal structure.** X_latent1 represents hidden socioeconomic factor. X_latent2 represents hidden educational factor. W1 represents outcome-side proxy. W2 represents conditioning proxy. Z1 represents conditional instrument. Z2 represents exposure-side auxiliary proxy. A represents continuous exposure. Y represents continuous outcome. The equations specify timing and independence.
- **DAG edges.** `X_latent1 -> X_latent2, X_latent2 -> W1, X_latent2 -> W2, X_latent1 -> Z1, X_latent1 -> Z2, W2 -> Z2, X_latent1 -> A, X_latent2 -> A, Z1 -> A, X_latent1 -> Y, X_latent2 -> Y, A -> Y`
- **Assumptions.** Assume a linear SEM with independent disturbances and consistency under interventions on A. The $`X_{\mathrm{latent},1}\to X_{\mathrm{latent},2}`$ arrow is a Gaussian draw factorization of the paper's correlated latent pair. Treat $`W_2`$ as observed conditioning information. Theorem 2(i-c) and (ii) characterize the proxy-assisted restoration. In the Gaussian case the two $`Z`$-covariances conditional on $`W_2`$ identify the coefficient of $`A`$ in the linear outcome bridge using $`W_1`$. The denominator of equation (11) is verified to be nonzero in the calibrated design.

## Variables and data-generating process

- **Variables and observed input.** The unit is one synthetic individual row. Methods receive `W1`, `W2`, `Z1`, `Z2`, `A`, `Y`. The latent states, disturbances and reference calculations stay in the review materials.
- **Draw order and scenarios.** Draw the correlated latent factors, then W1, W2, Z1, Z2, A and Y. Each of the last six variables has its own independent normal disturbance. The registered settings are table 1 synthetic calibration. For each sample size and scenario, the replicate index maps deterministically to a seed recorded in the review materials via NumPy SeedSequence, with an independent stream for every attempted table.

### Structural equations

- **Structural parents.** `X_latent1 -> X_latent2, X_latent2 -> W1, X_latent2 -> W2, X_latent1 -> Z1, X_latent1 -> Z2, W2 -> Z2, X_latent1 -> A, X_latent2 -> A, Z1 -> A, X_latent1 -> Y, X_latent2 -> Y, A -> Y`

```math
\begin{aligned}
X_{\mathrm{latent},1}&\sim\mathcal N(0,1),\quad
X_{\mathrm{latent},2}=\rho X_{\mathrm{latent},1}+\sqrt{1-\rho^2}\epsilon_U,\quad
\epsilon_U\sim\mathcal N(0,1),\\
W_1&=\ell_1 X_{\mathrm{latent},2}+\epsilon_{W1},\quad
W_2=\ell_2 X_{\mathrm{latent},2}+\epsilon_{W2},\\
Z_1&=b_1 X_{\mathrm{latent},1}+\epsilon_{Z1},\\
Z_2&=b_2 X_{\mathrm{latent},1}+dW_2+\epsilon_{Z2},\\
A&=a_1X_{\mathrm{latent},1}+a_2X_{\mathrm{latent},2}+a_3 Z_1+\epsilon_A,\\
Y&=c_1X_{\mathrm{latent},1}+c_2X_{\mathrm{latent},2}+\tau A+\epsilon_Y.
\end{aligned}
```

| Symbol | Meaning | Definition or setting |
| --- | --- | --- |
| $`X_{\mathrm{latent},1},X_{\mathrm{latent},2},\rho`$ | Latent factors and correlation | Standard Gaussian with positive latent correlation fixed by the aggregate covariance calibration. |
| $`W_1,W_2,Z_1,Z_2`$ | Proxy measurements | Four continuous standardized columns from the displayed equations. |
| $`A,Y`$ | Standardized treatment and outcome | Continuous under the Gaussian calibration. |
| $`\ell_1,\ell_2,b_1,b_2,d,a_1,a_2,a_3,c_1,c_2,\tau`$ | Fixed path coefficients | Derive from Table 1 under unit variances. The exact calibrated settings and rounding residual are in the private review ZIP. |
| $`\epsilon_U,\epsilon_{W1},\epsilon_{W2},\epsilon_{Z1},\epsilon_{Z2},\epsilon_A,\epsilon_Y`$ | Independent Gaussian disturbances | Center at zero. Set positive variances to attain unit marginal variances under the fitted paths. The private configuration contains the exact vector. |

## Data-generating process and estimand

- **Estimand.** Standardized treatment coefficient. $`E[Y\mid do(A=a+1)]-E[Y\mid do(A=a)]=\tau`$ for any real $`a`$, in standardized outcome units per standardized exposure unit.
- **Truth check.** Recover the structural slope independently using partial covariances given $`W_2`$. With $`s_{RS}=\mathrm{Cov}(R,S\mid W_2)`$, evaluate $`(s_{Z_1Y}s_{Z_2W_1}-s_{Z_2Y}s_{Z_1W_1})/(s_{Z_1A}s_{Z_2W_1}-s_{Z_2A}s_{Z_1W_1})`$.

## Benchmark comparison

- **Output and comparator.** Compare the source partial-covariance restoration and the equivalent linear bridge with OLS of Y on A and all four proxies. Use the same synthetic rows. Report denominator failures and interval availability. Methods return a point estimate and may return a nominal 95% interval for this scalar target.
- **Scoring and replication.** Attempt 1,000 independent tables per scenario and table size, pairing every table across methods. Within each setting, report bias and RMSE over valid point estimates. Report interval coverage over all attempted tables, with a missing or invalid interval counted as noncoverage, and mean interval length over valid intervals. Report point and interval failure counts separately, including nonfinite values and inverted interval bounds. If pooled, weight the scenario and size cells equally and report the cell results. The comparison is proposed.

## Materials and access

- **Public materials.** [Published article](https://doi.org/10.1093/biomet/ast066) and [version read](https://ftp.cs.ucla.edu/pub/stat_ser/r366-reprint.pdf). The proposal cites the sources and describes the synthetic mechanism. The review materials include a separately written Python generator.
- **Reproduction and protected materials.** The matching review archive is `proximal-kuroki-2014-calibrated-effect-restoration-v1.zip`. It contains the eight collection files, exact configurations, a replicate seed rule, source notes, a reference calculation and local check records. From the supplied student toolkit, run `python collect.py check path/to/extracted-mechanism --run --n 128` with Python 3.12 and numpy==2.3.5. Use the seed and scenario records in the review archive. Evaluation run settings and the smoke-check sample are available to the maintainer through private review.
