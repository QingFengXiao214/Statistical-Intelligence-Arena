# Direct log-odds with high-dimensional binary surrogate outcomes

## Research question

- **Primary domain.** proximal
- **Keywords.** Binary outcome bank; Latent embedding; Surrogate control outcomes
- **Question and intended use.** Proximal Causal Inference. $`\log\{p(1,u)/(1-p(1,u))\}-\log\{p(0,u)/(1-p(0,u))\}`$ for the first primary outcome at fixed U=u, with $`p(a,u)=P(Y_1=1\mid A=a,U=u)`$. This is a StatArena evaluation candidate.
- **Behavior under test.** Separate a direct exposure effect from its effect through the latent embedding using a panel of binary surrogate controls.

## Study design and data source

- **Motivation and references.** Du, J.-H., Roeder, K., and Wasserman, L. (2026). Assumption-lean post-integrated inference with surrogate-control outcomes. Biometrika 113(2), asag004. Section 2 and Figure 3 (surrogate-control outcome roles); Section 4 and Figure 4, pp. 15–16 (logistic simulation). Author manuscript titled Assumption-Lean Post-Integrated Inference with Surrogate Control Outcomes. Use the source latent rank, dimensions, distributions, control count and two noise levels. Set the first primary coordinate to the nonnull value to define a common scalar target across replicates. Each table redraws the loadings. The benchmark assesses a scalar direct log-odds contrast, while the source reports multiple-testing metrics. [Published article](https://doi.org/10.1093/biomet/asag004) and [version read](https://arxiv.org/pdf/2410.04996).
- **Population and sampling.** Synthetic observations with 500 negative-control outcomes and 500 primary outcomes. Proposed table sizes are 250, 500. Rows are independent conditional on table-specific loadings. Binary coordinates are conditionally independent given those loadings, A and U.
**Related mechanism.** This design uses a broad set of binary surrogate controls and targets the log-odds contrast at fixed latent state. The earlier hidden-mediator proposal used two two-dimensional Gaussian proxy sets and a population intervention indirect effect.

## DAG and identification

- **Variables and causal structure.** A represents continuous exposure. X_latent represents latent embedding. W represents 500 binary surrogate controls. Y represents 500 binary primary outcomes. The equations specify timing and independence.
- **DAG edges.** `A -> X_latent, X_latent -> W, X_latent -> Y, A -> Y`
- **Assumptions.** The surrogate controls have no direct exposure coefficient. Their relation to A through U is expected. The graph uses a shared pool of surrogate measurements as in the source rather than separately designated treatment and outcome proxies. Comparisons should use the source post-integrated or negative-control approaches that accept this design.

## Variables and data-generating process

- **Variables and observed input.** The unit is one individual with multiple binary outcomes. Methods receive `A`, surrogate outcome columns `W001` through `W500`, and primary outcome columns `Y001` through `Y500`. The latent states, disturbances and reference calculations stay in the review materials.
- **Draw order and scenarios.** Draw independent table-level coefficients, then exposure and latent residuals for each individual. Draw every outcome conditionally independently from its logistic probability. The registered settings are sd 08, sd 10. For each sample size and scenario, the replicate index maps deterministically to a seed recorded in the review materials via NumPy SeedSequence, with an independent stream for every attempted table.

### Structural equations

- **Structural parents.** `A -> X_latent, X_latent -> W, X_latent -> Y, A -> Y`

```math
\begin{aligned}
A_i&\sim\mathcal N(0,1),\qquad U_i=A_i\alpha+\epsilon_i,\quad
\epsilon_i\sim\mathcal N_{r}(0,\sigma^2 I_r),\\
\alpha_k&\sim\mathrm{Uniform}(-1,1),\qquad
\sqrt r\,\eta_{kj}\sim\mathrm{Uniform}(-1,1),\\
\beta_j&=0\ (j\le 500),\quad \beta_{501}=2,\quad
\beta_j\sim 2\,\mathrm{Bernoulli}(0.2)\ (j>501),\\
V_{ij}\mid A_i,U_i,\beta_j,\eta_j&\sim\mathrm{Bernoulli}
\{[1+\exp(-A_i\beta_j-U_i^\top\eta_j)]^{-1}\},\\
W_{ij}&=V_{ij}\ (j\le500),\qquad Y_{ij}=V_{i,500+j}\ (1\le j\le500).
\end{aligned}
```

| Symbol | Meaning | Definition or setting |
| --- | --- | --- |
| $`i,j,k,r`$ | Row, outcome index, latent coordinate and rank | Draw 1000 outcomes and use rank r=10. |
| $`A_i,U_i,\epsilon_i,I_r,\sigma`$ | Exposure and latent-state construction | I is the identity matrix. The two registered settings are SD 0.8 and SD 1. |
| $`\alpha,\eta_j,\beta_j`$ | Table-level coefficients | Draw non-fixed coefficients independently across indices and arrays. Fix the controls and focal coefficient as shown. |
| $`V_{ij},W_{ij},Y_{ij}`$ | Underlying binary coordinates, controls and primary outcomes | The 500 W columns and 500 Y columns share the same latent embedding. |

## Data-generating process and estimand

- **Estimand.** Controlled direct log-odds contrast. $`\log\{p(1,u)/(1-p(1,u))\}-\log\{p(0,u)/(1-p(0,u))\}`$ for the first primary outcome at fixed U=u, with $`p(a,u)=P(Y_1=1\mid A=a,U=u)`$.
- **Truth check.** At identical U, latent terms cancel from the paired log odds. Confirm by forming conditional probabilities at both exposures, transforming back to log odds and verifying that the controls have zero direct contrast.

## Benchmark comparison

- **Output and comparator.** Compare logistic regression on A alone with estimates constructed by the source post-integrated method using observed surrogate outcomes. Methods return a point estimate and may return a nominal 95% interval for this scalar target.
- **Scoring and replication.** Attempt 1,000 independent tables per scenario and table size, pairing every table across methods. Within each setting, report bias and RMSE over valid point estimates. Report interval coverage over all attempted tables, with a missing or invalid interval counted as noncoverage, and mean interval length over valid intervals. Report point and interval failure counts separately, including nonfinite values and inverted interval bounds. If pooled, weight the scenario and size cells equally and report the cell results. The comparison is proposed.

## Materials and access

- **Public materials.** [Published article](https://doi.org/10.1093/biomet/asag004) and [version read](https://arxiv.org/pdf/2410.04996). The proposal cites the sources and describes the synthetic mechanism. The review materials include a separately written Python generator.
- **Reproduction and protected materials.** The matching review archive is `proximal-du-2026-binary-surrogate-outcomes-v1.zip`. It contains the eight collection files, exact configurations, a replicate seed rule, source notes, a reference calculation and local check records. From the supplied student toolkit, run `python collect.py check path/to/extracted-mechanism --run --n 128` with Python 3.12 and numpy==2.3.5. Use the seed and scenario records in the review archive. Evaluation run settings and the smoke-check sample are available to the maintainer through private review.
