# Geodesic difference-in-differences for compositional outcomes

## Research question

- **Primary domain.** did
- **Keywords.** Geodesic DiD; Compositional outcome; Spherical Fréchet mean
- **Question and intended use.** Difference-in-Differences. $`d_S(\nu^0_{11},\nu^1_{11})`$ between treated-group counterfactual and treated post Fréchet centers on the square-root sphere, where $`d_S(x,y)=\arccos(x^\top y)`$. This is a StatArena evaluation candidate.
- **Behavior under test.** Test DiD for bounded compositions, where the untreated change is parallel in spherical geometry and arithmetic component changes do not inherit that model.

## Study design and data source

- **Motivation and references.** Zhou, Y., Kurisu, D., Otsu, T., and Müller, H.-G. (2026). Geodesic difference-in-differences. Biometrika, asag054. Main Example 6, Definition 2 and Assumption 2; Supplement S.3.6, PDF p. 48, for the square-root sphere and geodesic transport. Author manuscript arXiv:2501.17436v2. Construct three-part compositions on a common short positive spherical arc. All angles, distributions and effect sizes are declared benchmark settings. Use spherical distance between the two treated post barycenters as scalar truth. This differs from the source's three simulation examples in Section 5. [Published article](https://doi.org/10.1093/biomet/asag054) and [version read](https://arxiv.org/pdf/2501.17436v2) and [companion source](https://github.com/yidongzhou/geodesic-did).
- **Population and sampling.** Independent synthetic individuals with two measurements, each a three-part composition with positive entries summing to one. Proposed table sizes are 500, 1,000. Rows are independent. The baseline-group angle shift links both measurements within a row.
**Related mechanisms.** The open Zhou proposals 251–253 concern univariate distributions, multivariate mixtures and networks. The composition here is each row's three-part outcome, with Example 6's square-root spherical metric.

## DAG and identification

- **Variables and causal structure.** A represents treatment group. P0 represents pre-period composition. P1 represents post-period composition. The equations specify timing and independence.
- **DAG edges.** `A -> P0, A -> P1`
- **Assumptions.** All latent points share a great circle in a common convex arc strictly inside the positive orthant. For untreated outcomes the intrinsic group means rotate by the same angle. The outcome is observed under natural group assignment, with no anticipation.

## Variables and data-generating process

- **Variables and observed input.** The unit is one individual with two compositions. Methods receive `A`, `Y0_1`, `Y0_2`, `Y0_3`, `Y1_1`, `Y1_2`, `Y1_3`. The latent states, disturbances and reference calculations stay in the review materials.
- **Draw order and scenarios.** Draw group and independent noise for the two angular coordinates, map onto the positive sphere and square each coordinate to yield a composition. The registered settings are positive sphere arc. For each sample size and scenario, the replicate index maps deterministically to a seed recorded in the review materials via NumPy SeedSequence, with an independent stream for every attempted table.

### Structural equations

- **Structural parents.** `A -> P0, A -> P1`

```math
\begin{aligned}
A&\sim\mathrm{Bernoulli}(0.5),\quad
\epsilon_0,\epsilon_1\overset{\mathrm{iid}}{\sim}\mathrm{Uniform}(-0.035,0.035),\\
u&=(1,1,1)^\top/\sqrt3,\quad v=(1,-1,0)^\top/\sqrt2,\quad
q(\theta)=u\cos\theta+v\sin\theta,\\
\theta_0&=0.15A+\epsilon_0,\quad
\theta_1(a)=0.15A+0.1+a\delta+\epsilon_1,\\
P_{0j}&=q_j(\theta_0)^2,\quad P_{1j}=q_j(\theta_1(A))^2,\qquad j=1,2,3.
\end{aligned}
```

| Symbol | Meaning | Definition or setting |
| --- | --- | --- |
| $`A,a,\epsilon_0,\epsilon_1`$ | Group, post arm and angular innovations | The two innovations are independent of group and of each other. |
| $`u,v,q,\theta_0,\theta_1(a),\delta`$ | Center, tangent, sphere map, angles and intervention shift | Angles are in radians. Use delta=0.12. |
| $`P_{0j},P_{1j},j`$ | Observed composition parts, coordinate index | Columns are Y0_1–Y0_3 and Y1_1–Y1_3. Every composition maps back by taking coordinate-wise square roots. |

## Data-generating process and estimand

- **Estimand.** Length of geodesic ATT (GATT). $`d_S(\nu^0_{11},\nu^1_{11})`$ between treated-group counterfactual and treated post Fréchet centers on the square-root sphere, where $`d_S(x,y)=\arccos(x^\top y)`$.
- **Truth check.** The Fréchet center on the shared short arc is the mean angle. The two treated post centers differ by the stated angular shift. Verify from their inner product.

## Benchmark comparison

- **Output and comparator.** Compare the source transported Fréchet center DiD against componentwise DiD projected back onto the simplex. Score the resulting geodesic length. Methods return a point estimate and may return a nominal 95% interval for this scalar target.
- **Scoring and replication.** Attempt 1,000 independent tables per scenario and table size, pairing every table across methods. Within each setting, report bias and RMSE over valid point estimates. Report interval coverage over all attempted tables, with a missing or invalid interval counted as noncoverage, and mean interval length over valid intervals. Report point and interval failure counts separately, including nonfinite values and inverted interval bounds. If pooled, weight the scenario and size cells equally and report the cell results. The comparison is proposed.

## Materials and access

- **Public materials.** [Published article](https://doi.org/10.1093/biomet/asag054) and [version read](https://arxiv.org/pdf/2501.17436v2) and [companion source](https://github.com/yidongzhou/geodesic-did). The proposal cites the sources and describes the synthetic mechanism. The review materials include a separately written Python generator.
- **Reproduction and protected materials.** The matching review archive is `did-zhou-2026-geodesic-compositional-arc-v1.zip`. It contains the eight collection files, exact configurations, a replicate seed rule, source notes, a reference calculation and local check records. From the supplied student toolkit, run `python collect.py check path/to/extracted-mechanism --run --n 128` with Python 3.12 and numpy==2.3.5. Use the seed and scenario records in the review archive. Evaluation run settings and the smoke-check sample are available to the maintainer through private review.
