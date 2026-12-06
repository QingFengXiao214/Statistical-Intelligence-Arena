# Factorial DiD in two nested repeated cross-sections

## Research question

- **Primary domain.** did
- **Keywords.** Factorial DiD; Nested sampling; Repeated cross-sections; Cluster dependence
- **Question and intended use.** Difference-in-Differences. $`E[Y_{ij1}(1,1)-Y_{ij1}(1,0)-Y_{ij1}(0,1)+Y_{ij1}(0,0)]`$ for a random cluster and subunit, measured in outcome units. This is a StatArena evaluation candidate.
- **Behavior under test.** Recover factorial moderation from repeated cross-sections and account for shared cluster-level changes when constructing intervals.

## Study design and data source

- **Motivation and references.** Xu, Y., Zhao, A., and Ding, P. (2026). Factorial difference-in-differences. JASA, 121(554). Section 6.1 and Appendix A2.4, panel-RCS layout and equations (A9)–(A10). Author-hosted article and appendices. Retain the same clusters in both waves and draw distinct subunits each wave. Adopt a Gaussian random cluster intercept and trend and four subunits per cluster and wave. These numerical settings instantiate the article's sampling framework. They are not reported simulation parameters. [Published article](https://doi.org/10.1080/01621459.2026.2628343) and [version read](https://yiqingxu.org/papers/2025_fdid/fdid.pdf).
- **Population and sampling.** Clusters are the independent draws, with four different individuals sampled within every cluster at each wave. The n argument is the number of rows and must be a positive multiple of eight. Proposed table sizes are 400, 800. Within-cluster outcomes share the cluster effect and trend, including across waves. Clusters are independent.
**Related mechanism.** The paired factorial panel uses the same individual twice and independent rows. Here the sampling units change between waves and the inference unit remains the cluster.

## DAG and identification

- **Variables and causal structure.** X represents cluster covariate. G represents cluster baseline factor. X_latent represents cluster intercept and trend. B represents subunit covariate. T represents post-period flag. Z represents universal event. Y represents outcome. The equations specify timing and independence.
- **DAG edges.** `X -> G, X -> Y, X_latent -> Y, B -> Y, G -> Y, T -> Y, Z -> Y`
- **Assumptions.** Cluster trend shocks are independent of group conditional on X. New subunit draws keep the same distribution in both waves. The event is universal at follow-up. No individual identifier is linked across waves.

## Variables and data-generating process

- **Variables and observed input.** The unit is one individual in a known cluster-wave. Methods receive `cluster_id`, `time`, `G`, `X`, `B`, `Y`. The latent states, disturbances and reference calculations stay in the review materials.
- **Draw order and scenarios.** Draw the independent cluster quantities and assign G within cluster. Draw distinct subunits and residuals at each wave, then calculate outcomes. The registered settings are nested resampling. For each sample size and scenario, the replicate index maps deterministically to a seed recorded in the review materials via NumPy SeedSequence, with an independent stream for every attempted table.

### Structural equations

- **Structural parents.** `X -> G, X -> Y, X_latent -> Y, B -> Y, G -> Y, T -> Y, Z -> Y`

```math
\begin{aligned}
X_i,U_i,V_i&\overset{\mathrm{iid}}{\sim}\mathcal N(0,1),\quad
G_i\mid X_i\sim\mathrm{Bernoulli}\{[1+\exp(-0.6X_i)]^{-1}\},\\
B_{ijt},\epsilon_{ijt}&\overset{\mathrm{iid}}{\sim}\mathcal N(0,1),\quad t\in\{0,1\},\quad 1\le j\le4,\\
Y_{ijt}(g,z)&=U_i+0.6X_i+g+0.5B_{ijt}+\epsilon_{ijt}\\
&\quad+t\{1+0.5X_i+V_i+z(3+mg)\},\\
Y_{ijt}&=Y_{ijt}(G_i,t).
\end{aligned}
```

| Symbol | Meaning | Definition or setting |
| --- | --- | --- |
| $`i,j,t`$ | Cluster, subunit and time indices | The t index is the observed time column. Subunit identities are wave-specific. |
| $`X_i,U_i,V_i,G_i`$ | Cluster covariate, latent intercept and trend, baseline factor | Independent normal cluster components, with G drawn conditional on X. |
| $`B_{ijt},\epsilon_{ijt},g,z,Z`$ | Subunit covariate and error, factor and event levels | Independent subunit draws across waves and clusters. Event level in the observed law equals the post flag. |
| $`Y_{ijt}(g,z),Y_{ijt},m`$ | Potential and observed outcome and moderation coefficient | The benchmark fixes m=1.5. |

## Data-generating process and estimand

- **Estimand.** Causal moderation of the event effect. $`E[Y_{ij1}(1,1)-Y_{ij1}(1,0)-Y_{ij1}(0,1)+Y_{ij1}(0,0)]`$ for a random cluster and subunit, measured in outcome units.
- **Truth check.** The shared cluster trend and fresh subunit terms cancel within the paired structural event contrasts used to compute the target.

## Benchmark comparison

- **Output and comparator.** Compare a covariate-standardized factorial DiD with cluster-based inference to intervals that treat subunit observations as independent. Methods return a point estimate and may return a nominal 95% interval for this scalar target.
- **Scoring and replication.** Attempt 1,000 independent tables per scenario and table size, pairing every table across methods. Within each setting, report bias and RMSE over valid point estimates. Report interval coverage over all attempted tables, with a missing or invalid interval counted as noncoverage, and mean interval length over valid intervals. Report point and interval failure counts separately, including nonfinite values and inverted interval bounds. If pooled, weight the scenario and size cells equally and report the cell results. The comparison is proposed.

## Materials and access

- **Public materials.** [Published article](https://doi.org/10.1080/01621459.2026.2628343) and [version read](https://yiqingxu.org/papers/2025_fdid/fdid.pdf). The proposal cites the sources and describes the synthetic mechanism. The review materials include a separately written Python generator.
- **Reproduction and protected materials.** The matching review archive is `did-xu-zhao-ding-2026-factorial-nested-rcs-v1.zip`. It contains the eight collection files, exact configurations, a replicate seed rule, source notes, a reference calculation and local check records. From the supplied student toolkit, run `python collect.py check path/to/extracted-mechanism --run --n 128` with Python 3.12 and numpy==2.3.5. Use the seed and scenario records in the review archive. Evaluation run settings and the smoke-check sample are available to the maintainer through private review.
