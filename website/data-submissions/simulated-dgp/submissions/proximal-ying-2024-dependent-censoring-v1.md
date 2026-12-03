# Survival at a fixed horizon with proximal dependent-censoring adjustment

## Research question

- **Question and intended use.** Proximal Causal Inference, task T03. $P(T>0.5)$ for the uncensored failure time in the full synthetic population. This is a StatArena evaluation candidate.
- **Behavior under test.** Estimate survival at time 0.5 when an unobserved common factor drives failure and censoring. The design checks whether methods that use the two proxies can improve on methods relying on independent right censoring.

## Study design and data source

- **Motivation and references.** Ying, A. (2024). Proximal survival analysis to handle dependent right censoring. JRSS-B 86(5), 1414–1434. Manuscript Section 5.2, PDF pp. 19–20, and journal p. 1429, Section 5.2, Table 1. Manuscript Section 3.2 equations (15)–(20) give the censoring bridge. The linked older script's numerical settings differ. arXiv:2208.07014v2, 2024-01-09. The journal PDF Section 5.2 agrees on the displayed simulation laws and query. The older author repository confirms the independent draw order and censoring cap, while its numeric settings differ. Use the values shared by the journal simulation and manuscript for the rectified normals, proxies and rates. The earlier author R script is evidence for independent draws and the minimum-at-3 implementation. Expose X, Z, W, the observed minimum Y, and the event indicator Delta. This is the paper's proximal survival task at time 0.5, a proximal identification extension for a full-data survival probability. [Published article](https://doi.org/10.1093/jrsssb/qkae037) and [version read](https://arxiv.org/pdf/2208.07014v2) and [companion source](https://github.com/andrewyyp/Proximal_Survival_Analysis/blob/b83324ae5347a232580317ca47c6588141c288b4/data_generating.R).
- **Population and sampling.** Independent synthetic subjects with baseline covariates followed from time zero until failure or censoring. The manuscript's Table 1 gives n=1,500 and n=3,000 and 1,000 runs. Proposed table sizes are 1,500, 3,000. Independent subjects. Failure and censoring share the latent risk factor.

## DAG and identification

- **Variables and causal structure.** X represents baseline covariate. X_latent represents unobserved frailty. Z represents censoring-side proxy. W represents event-side proxy. T represents failure time. C represents censoring time. Y represents observed time. Delta represents event indicator. The equations specify timing and independence.
- **DAG edges.** `X -> Z, X -> W, X -> T, X -> C, X_latent -> Z, X_latent -> W, X_latent -> T, X_latent -> C, T -> Y, C -> Y, T -> Delta, C -> Delta`
- **Assumptions.** Conditional on $(X,X_{\mathrm{latent}})$, the proxy errors and the two exponential innovations are independent. Censoring positivity holds through time 0.5. In the paper's censoring bridge identity, a function $q_t(Z,X)$ averages to the inverse conditional censoring survival given $(X,X_{\mathrm{latent}})$ for $t<3$. Here let $b_z=-t/0.9$, $b_x=0.25t-0.3b_z$, and $b_0=0.1t-1.4 b_z-0.25^2b_z^2/2$. Then $q_t(z,x)=\exp(b_0+b_zz+b_xx)$ gives $E[\mathbf1\{Y>t\}q_t(Z,X)]=P(T>t)$. The source's baseline completeness and risk-set bridge conditions apply on the queried horizon. The Gaussian mean of each proxy has a nonzero loading on the latent risk.

## Variables and data-generating process

- **Variables and observed input.** The unit is one subject row. Methods receive `X`, `Z`, `W`, `Y`, `Delta`. The latent states, disturbances and reference calculations stay in the review materials.
- **Draw order and scenarios.** Draw two independent normal variates and rectify each at zero. Conditional on both rectified variates, draw the proxy and time innovations independently. Cap the censoring time at 3 and compute the observed time and failure indicator. The registered settings are manuscript t05. For each sample size and scenario, the replicate index maps deterministically to a seed recorded in the review materials via NumPy SeedSequence, with an independent stream for every attempted table.

### Structural equations

- **Structural parents.** `X -> Z, X -> W, X -> T, X -> C, X_latent -> Z, X_latent -> W, X_latent -> T, X_latent -> C, T -> Y, C -> Y, T -> Delta, C -> Delta`

```math
\begin{aligned}
\epsilon_X,\epsilon_U&\stackrel{\mathrm{iid}}{\sim}\mathcal N(0,0.45^2),\\
X&=\max(0,0.6+\epsilon_X),\qquad X_{\mathrm{latent}}=\max(0,0.6+\epsilon_U),\\
Z\mid X=x,X_{\mathrm{latent}}=u&\sim\mathcal N(1.4+0.3x-0.9u,0.25^2),\\
W\mid X=x,X_{\mathrm{latent}}=u&\sim\mathcal N(0.6-0.2x+0.5u,0.25^2),\\
T\mid X=x,X_{\mathrm{latent}}=u&\sim\operatorname{Exp}(\text{rate }0.25+0.3x+0.6u),\\
\epsilon_C\mid X=x,X_{\mathrm{latent}}=u&\sim\operatorname{Exp}(\text{rate }0.1+0.25x+u),\\
C&=\min(\epsilon_C,3),\qquad Y=\min(T,C),\qquad \Delta=\mathbf1\{T\le C\}.
\end{aligned}
```

| Symbol | Meaning | Definition or setting |
| --- | --- | --- |
| $X,x,X_{\mathrm{latent}},u$ | Rectified baseline variables and their realizations | Independent maxima with zero. Each has a point mass at zero. |
| $\epsilon_X,\epsilon_U$ | Pre-rectification noises | Independent $\mathcal N(0,0.45^2)$ |
| $Z,W$ | Baseline proxies | Conditional normal laws as displayed, both with SD 0.25 |
| $T,\epsilon_C,C$ | Failure time, censoring draw, actual censoring time | Exponential rates are stated above. C has an atom at 3. |
| $Y,\Delta$ | Observed record | Follow-up time in [0,3] and event flag in {0,1} |
| $\operatorname{Exp},\mathbf1$ | Exponential and indicator | Exponential uses rate. Indicator equals 1 on its stated event. |

## Data-generating process and estimand

- **Estimand.** $P(T>0.5)$ for the uncensored failure time in the full synthetic population.
- **Truth check.** Evaluate $E[\exp\{-0.5(0.25+0.3X+0.6X_{\mathrm{latent}})\}]$. The two independent rectified normal factors have analytic Laplace transforms. The private ZIP checks this using two-dimensional quadrature with the mass at zero included.

## Benchmark comparison

- **Output and comparator.** Compare the source proximal event, censoring and doubly robust methods with Kaplan–Meier and a conventional observed-covariate AIPCW estimator. The observed columns are identical across methods. The target is a probability on its natural scale. Methods return a point estimate and may return a nominal 95% interval for this scalar target.
- **Scoring and replication.** Attempt 1,000 independent tables per scenario and table size, pairing every table across methods. Within each setting, report bias and RMSE over valid point estimates. Report interval coverage over all attempted tables, with a missing or invalid interval counted as noncoverage, and mean interval length over valid intervals. Report point and interval failure counts separately, including nonfinite values and inverted interval bounds. If pooled, weight the scenario and size cells equally and report the cell results. The comparison is proposed.

## Materials and access

- **Public materials.** [Published article](https://doi.org/10.1093/jrsssb/qkae037) and [version read](https://arxiv.org/pdf/2208.07014v2) and [companion source](https://github.com/andrewyyp/Proximal_Survival_Analysis/blob/b83324ae5347a232580317ca47c6588141c288b4/data_generating.R). The proposal cites the sources and describes the synthetic mechanism. The review materials include a separately written Python generator.
- **Reproduction and protected materials.** The matching review archive is `proximal-ying-2024-dependent-censoring-v1.zip`. It contains the eight collection files, exact configurations, a replicate seed rule, source notes, a reference calculation and local check records. From the supplied student toolkit, run `python collect.py check path/to/extracted-mechanism --run --n 128` with Python 3.12 and numpy==2.3.5. Use the seed and scenario records in the review archive. Evaluation run settings and the smoke-check sample are available to the maintainer through private review.
