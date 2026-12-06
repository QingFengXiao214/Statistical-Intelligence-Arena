# Binary peer effects with an exposure-affected proxy

## Research question

- **Primary domain.** proximal
- **Keywords.** Peer effects; Binary outcomes; Probit; Proxy exclusion
- **Question and intended use.** Proximal Causal Inference. $`n^{-1}\sum_{i=1}^n E[Y_i(1)-Y_i(0)\mid G]`$ with the binary follow-up measured on the risk-difference scale. This is a StatArena evaluation candidate.
- **Behavior under test.** Evaluate peer exposure contrasts on a binary risk scale when the equation for the putative negative-control outcome depends on exposure.

## Study design and data source

- **Motivation and references.** Egami, N., and Tchetgen Tchetgen, E. J. (2024). Identification and estimation of causal peer effects using double negative controls for unmeasured network confounding. JRSS-B 86(2), 487–511. Supplement E.5, printed pp. 39–40, Equations in items 1–5 and Table A5. Main Eq. (8) defines ACPE. Publisher-formatted article hosted by the author and the author's 47-page online supplement. Appendix E page numbers refer to the supplement. Use a fixed degree-four ring and truncate distance shells at 12 to keep the finite-ring target constant across the registered sizes. Interpret the stated normal second parameters as variances. Keep W dependent on A as printed. The printed response law and W law do not imply the bridge or approximate truth stated after those laws. The target is derived from the displayed response law. [Published article](https://doi.org/10.1093/jrsssb/qkad132) and [version read](https://naokiegami.com/paper/dnc_peer_SI.pdf) and [companion source](https://naokiegami.com/paper/dnc_peer.pdf).
- **Population and sampling.** One synthetic network per table with the fixed labeled ring. Proposed table sizes are 500, 1,000. Within-network dependence follows the distance shells and local neighbor averages. Networks are independent.
**Related mechanism.** The catalog's Egami small-world case uses linear continuous outcomes and a pre-exposure proxy. This design uses two binary probabilities and an exposure-dependent proxy.

## DAG and identification

- **Variables and causal structure.** X_latent represents network-smoothed latent variable. X represents node auxiliary measurement. Y0 represents binary baseline. Z represents neighbor auxiliary mean. A represents neighbor baseline mean. W represents exposure-affected proxy. Y represents binary follow-up. The equations specify timing and independence.
- **DAG edges.** `X_latent -> X, X_latent -> Y0, X -> Z, Y0 -> A, Z -> W, A -> W, Z -> Y, A -> Y`
- **Assumptions.** This implementation isolates a failure of negative-control exclusion through A to W. The displayed law makes the conditional mean of Y given A and Z available to a correctly specified probit comparator. Changing the scalar exposure means setting the index input of the focal node and retaining its baseline network and Z.

## Variables and data-generating process

- **Variables and observed input.** The unit is one node. Methods receive `node_id`, `X`, `Y0`, `A`, `Z`, `W`, `Y`. The latent states, disturbances and reference calculations stay in the review materials.
- **Draw order and scenarios.** Draw latent innovations and measurement errors, smooth the latent column, generate binary baselines, take neighbor means, then sample the two final variables with independent errors. The registered settings are literal probit with exclusion failure. For each sample size and scenario, the replicate index maps deterministically to a seed recorded in the review materials via NumPy SeedSequence, with an independent stream for every attempted table.

### Structural equations

- **Structural parents.** `X_latent -> X, X_latent -> Y0, X -> Z, Y0 -> A, Z -> W, A -> W, Z -> Y, A -> Y`

```math
\begin{aligned}
U_i&=\sum_{\ell=0}^{12}\frac{0.8^\ell}{|\mathcal N_\ell(i)|}\sum_{j\in\mathcal N_\ell(i)}e_{Uj},\\
X_i&=2U_i+e_{Xi},\qquad Y_{0i}\mid U_i\sim\mathrm{Bernoulli}\{\Phi(0.2+U_i)\},\\
Z_i&=\frac14\sum_{j\in\mathcal N_1(i)}X_j,\qquad A_i=\frac14\sum_{j\in\mathcal N_1(i)}Y_{0j},\\
W_i&=Z_i+A_i+e_{Wi},\qquad
Y_i\mid Z_i,A_i\sim\mathrm{Bernoulli}\{\Phi(b_1(Z_i-1.2A_i)+b_2A_i)\},\\
(b_1,b_2)&=\frac{(0.3,0.6)}{\sqrt{1+(0.5\cdot0.3)^2}}.
\end{aligned}
```

| Symbol | Meaning | Definition or setting |
| --- | --- | --- |
| $`i,j,\ell,\mathcal N_\ell(i)`$ | Focal node, other node and distance shell | Use edges to offsets ±1 and ±2 with wraparound. Shell 0 contains only the focal node. |
| $`U_i,e_{Ui},e_{Xi},e_{Wi}`$ | Latent factor and independent normal innovations | Normal variances 0.5, 0.1 and 0.5 respectively for the errors. |
| $`X_i,Y_{0i},A_i,Z_i,W_i,Y_i`$ | Observed node values | Binary draws have independent uniform sampling noises. Nodes supply one row each. |
| $`\Phi,b_1,b_2`$ | Standard-normal CDF and probit slopes | The slopes use the scale shown above. |

## Data-generating process and estimand

- **Estimand.** Average causal peer effect (ACPE). $`n^{-1}\sum_{i=1}^n E[Y_i(1)-Y_i(0)\mid G]`$ with the binary follow-up measured on the risk-difference scale.
- **Truth check.** Calculate the variance of the Gaussian neighbor average from the cyclic convolution. The normal-CDF convolution then integrates the probit contrast. A direct shell sum and Gaussian quadrature validate the reference.

## Benchmark comparison

- **Output and comparator.** Compare the source-type negative-control adjustment with probit standardization on A and Z using the same table; report the stress-test bias under proxy exclusion failure. Methods return a point estimate and may return a nominal 95% interval for this scalar target.
- **Scoring and replication.** Attempt 1,000 independent tables per scenario and table size, pairing every table across methods. Within each setting, report bias and RMSE over valid point estimates. Report interval coverage over all attempted tables, with a missing or invalid interval counted as noncoverage, and mean interval length over valid intervals. Report point and interval failure counts separately, including nonfinite values and inverted interval bounds. If pooled, weight the scenario and size cells equally and report the cell results. The comparison is proposed.

## Materials and access

- **Public materials.** [Published article](https://doi.org/10.1093/jrsssb/qkad132) and [version read](https://naokiegami.com/paper/dnc_peer_SI.pdf) and [companion source](https://naokiegami.com/paper/dnc_peer.pdf). The proposal cites the sources and describes the synthetic mechanism. The review materials include a separately written Python generator.
- **Reproduction and protected materials.** The matching review archive is `proximal-egami-2024-probit-network-exclusion-stress-v1.zip`. It contains the eight collection files, exact configurations, a replicate seed rule, source notes, a reference calculation and local check records. From the supplied student toolkit, run `python collect.py check path/to/extracted-mechanism --run --n 128` with Python 3.12 and numpy==2.3.5. Use the seed and scenario records in the review archive. Evaluation run settings and the smoke-check sample are available to the maintainer through private review.
