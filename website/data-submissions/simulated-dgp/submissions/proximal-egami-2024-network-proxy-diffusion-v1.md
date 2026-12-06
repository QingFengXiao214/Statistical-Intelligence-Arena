# Network peer effects when proxy disturbances spread across neighbors

## Research question

- **Primary domain.** proximal
- **Keywords.** Network dependence; Proxy diffusion; Negative-control exclusion
- **Question and intended use.** Proximal Causal Inference. $`n^{-1}\sum_i E[Y_i(1)-Y_i(0)]`$ for changing the exposure mapping $`A_i`$ from 0 to 1 while holding baseline states fixed, in units of the follow-up score. This is a StatArena evaluation candidate.
- **Behavior under test.** Test sensitivity of double-negative-control estimates when outcome-proxy innovations propagate over the graph. This adds cross-node proxy parents and breaks the negative-control exclusion structure.

## Study design and data source

- **Motivation and references.** Egami, N., and Tchetgen Tchetgen, E. J. (2024). Identification and estimation of causal peer effects using double negative controls for unmeasured network confounding. JRSS-B 86(2), 487–511. Online supplement Appendix E.2, pp. 33–34, equation list and Table A2. The base outcome and exposure laws are in Appendix E.1, pp. 30–31. Publisher-formatted article hosted by the author and the author's 47-page online supplement. Appendix E page numbers refer to the supplement. Use a deterministic degree-four ring lattice and omit rewiring and Add Health networks. The graph is recoverable from node_id and table size, including the wraparound. Use independent primitive innovation arrays and generate full network-dependent draws before exporting a node table. Exclude every latent factor, innovation and counterfactual. [Published article](https://doi.org/10.1093/jrsssb/qkad132) and [version read](https://naokiegami.com/paper/dnc_peer_SI.pdf) and [companion source](https://naokiegami.com/paper/dnc_peer.pdf).
- **Population and sampling.** A synthetic four-neighbor ring. A table is one network. Within-network dependence arises from distance-shell smoothing and peer exposure. Proposed table sizes are 1,000. Independent network replicates. Rows within a network are dependent.
**Related mechanism.** The catalogued small-world case averages a pre-exposure proxy across adjacent nodes. This contribution uses Section E.2 and also diffuses the proxy across distance shells before computing exposure and its proxy, opening a cross-node dependence path.

## DAG and identification

- **Variables and causal structure.** X_latent represents latent network factor vector. X represents baseline covariates. W represents auxiliary outcome proxy. Z represents neighbor exposure proxy. Y1 represents baseline score. A represents peer exposure. Y represents follow-up score. B represents unexported local proxy precursor. The equations specify timing and independence.
- **DAG edges.** `X_latent -> Y1, X_latent -> Y, X -> Y1, X -> Y, W -> Y1, W -> Z, W -> Y, Y1 -> A, Y1 -> Y, A -> Y, X_latent -> B, X -> B, B -> W`
- **Assumptions.** This experiment deliberately violates the source's negative-control assumption by allowing shared proxy disturbances to affect more than one node. Consistency and the exposure mapping still define the structural effect. There is no claim that the original DNC moment equation identifies it after diffusion. Compare methods as a robustness experiment.

## Variables and data-generating process

- **Variables and observed input.** The unit is one synthetic network per table, one node per row. Methods receive `node_id`, `X1`, `X2`, `X3`, `Z`, `W`, `Y1`, `A`, `Y`. The latent states, disturbances and reference calculations stay in the review materials.
- **Draw order and scenarios.** Draw independent Gaussian innovation arrays, smooth the observed and latent baseline vectors over distance shells, generate W and baseline Y1, compute Z and A from neighbors, then generate the follow-up outcome. The diagram treats indexed node arrays as single nodes. There are no cross-table links. The registered settings are diffusion small, diffusion moderate, diffusion large. For each sample size and scenario, the replicate index maps deterministically to a seed recorded in the review materials via NumPy SeedSequence, with an independent stream for every attempted table.

### Structural equations

- **Structural parents.** `X_latent -> Y1, X_latent -> Y, X -> Y1, X -> Y, W -> Y1, W -> Z, W -> Y, Y1 -> A, Y1 -> Y, A -> Y, X_latent -> B, X -> B, B -> W`

```math
\begin{aligned}
i,j&\in\{0,\ldots,n-1\},\qquad d(i,j)=\big\lceil\min(|i-j|,n-|i-j|)/2\big\rceil,\\
N_s(i)&=\{j:d(i,j)=s\},\quad
K_\rho(f)_i=\sum_{s:N_s(i)\ne\varnothing}\frac{\rho^s}{|N_s(i)|}\sum_{j\in N_s(i)} f_j,\\
\overline f_i&=\{f_{i-2}+f_{i-1}+f_{i+1}+f_{i+2}\}/4,\\
X_{ik}&=K_{0.8}(\epsilon_{X,k})_i,\quad k=1,2,3,\qquad S_i=\sum_{k=1}^3 X_{ik},\\
X_{\mathrm{latent},i\ell}&=K_{0.8}(\epsilon_{U,\ell})_i,\quad \ell=1,\ldots,L,\\
B_i&=X_{\mathrm{latent},i1}+0.05S_i+\epsilon_{W,i},\qquad W_i=K_{\rho_C}(B)_i,\\
Y_{1i}&=X_{\mathrm{latent},i1}+0.05W_i-S_i+\epsilon_{1,i},\\
Z_i&=\overline W_i,\quad A_i=\overline{Y_1}_i,\\
Y_i&=0.3 A_i+0.2Y_{1i}+3X_{\mathrm{latent},i1}+0.05W_i-S_i+\epsilon_{Y,i}.
\end{aligned}
```

| Symbol | Meaning | Definition or setting |
| --- | --- | --- |
| $`i,j,n,k`$ | Node indices, network size and observed covariate index | $`n`$ is a sample size listed above. Indices wrap modulo $`n`$. node_id is $`i+1`$. |
| $`d,N_s,K_\rho,\overline f`$ | Distance, distance shell, Gaussian smoother, neighbor average | $`d`$ is the four-neighbor ring distance. Sum the nonempty shells using the displayed weights. Average the four adjacent nodes at offsets −2, −1, +1, +2. |
| $`X,S_i,X_{\mathrm{latent}},\ell,L`$ | Observed covariates, sum and latent factors | Three observed coordinates. One latent factor coordinate(s) per node. The shell decay is 0.8. |
| $`\epsilon_{X,k},\epsilon_{U,\ell},\epsilon_W,\epsilon_1,\epsilon_Y`$ | Innovation arrays | All coordinates and all innovation types are independent $`\mathcal N(0,1)`$ before network smoothing. |
| $`W,Z`$ | Observed outcome- and treatment-side proxies | W is the synthetic auxiliary score. Z averages W at distance one. |
| $`Y_1,A,Y`$ | Baseline score, peer exposure, follow-up outcome | A is the neighbor baseline average. Y is generated by the displayed equation with effect 0.3. |
| $`B,\rho_C`$ | Local precursor and proxy-spillover decay | $`B`$ stays internal. $`\rho_C`$ is 0.02, 0.10 or 0.50 as in Appendix E.2. |

## Data-generating process and estimand

- **Estimand.** Average causal peer effect (ACPE). $`n^{-1}\sum_i E[Y_i(1)-Y_i(0)]`$ for changing the exposure mapping $`A_i`$ from 0 to 1 while holding baseline states fixed, in units of the follow-up score.
- **Truth check.** Replace $`A_i`$ in the last equation by 1 and 0 while holding baseline draws and all disturbances fixed. The paired difference is 0.3 at every node. The private checks also compare the implemented network smoother to direct shell sums.

## Benchmark comparison

- **Output and comparator.** Compare the source linear DNC estimator and an OLS comparator adjusting for Y1, W and X. Reconstruct the common graph from node_id. Use network HAC intervals for both methods when available, with graph distance and the source Parzen kernel. For a violation design, report the impact on point bias and interval coverage. Methods return a point estimate and may return a nominal 95% interval for this scalar target.
- **Scoring and replication.** Attempt 1,000 independent tables per scenario and table size, pairing every table across methods. Within each setting, report bias and RMSE over valid point estimates. Report interval coverage over all attempted tables, with a missing or invalid interval counted as noncoverage, and mean interval length over valid intervals. Report point and interval failure counts separately, including nonfinite values and inverted interval bounds. If pooled, weight the scenario and size cells equally and report the cell results. The comparison is proposed.

## Materials and access

- **Public materials.** [Published article](https://doi.org/10.1093/jrsssb/qkad132) and [version read](https://naokiegami.com/paper/dnc_peer_SI.pdf) and [companion source](https://naokiegami.com/paper/dnc_peer.pdf). The proposal cites the sources and describes the synthetic mechanism. The review materials include a separately written Python generator.
- **Reproduction and protected materials.** The matching review archive is `proximal-egami-2024-network-proxy-diffusion-v1.zip`. It contains the eight collection files, exact configurations, a replicate seed rule, source notes, a reference calculation and local check records. From the supplied student toolkit, run `python collect.py check path/to/extracted-mechanism --run --n 128` with Python 3.12 and numpy==2.3.5. Use the seed and scenario records in the review archive. Evaluation run settings and the smoke-check sample are available to the maintainer through private review.
