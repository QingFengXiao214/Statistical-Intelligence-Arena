# Population intervention indirect effect with a hidden mediator and confounding

## Research question

- **Question and intended use.** Proximal Causal Inference, task T03. $E[Y(A,M(A))-Y(A,M(0))]$ in outcome units under the natural exposure distribution. This is a StatArena evaluation candidate.
- **Behavior under test.** Estimate the indirect component of a population intervention without setting everyone's exposure to the same value and with unmeasured exposure–outcome confounding.

## Study design and data source

- **Motivation and references.** Ghassami, A., Yang, A. H., Shpitser, I., and Tchetgen Tchetgen, E. J. (2025). Causal inference with hidden mediators. Biometrika 112(1), asae037. Manuscript Figure 2(c) and Section 2.4, Section 3.1, Section 6 and Appendix C (PDF pp. 12–13, 22–24). Author run.py uses setup c in job_lookup with dim=5, and hidmed/linear_dgp.py defines the full sample law. arXiv:2111.02927v2, 2023-01-26, with the later author simulation repository used for run parameters. The preprint and repository differ in the sign convention, noise variances, coefficient scaling and sample grid. The implementation follows the executable author settings. The formal journal supplement was not checked equation by equation. Use the five-dimensional author code design setup c in run.py and hidmed/linear_dgp.py. Replicate the coefficient draw order with the author RandomState seed in the private configuration, then freeze coefficients across tables at the selected setting. The author code uses positive-argument expit and error variance 0.5. It differs from the earlier preprint Appendix C constants and sign notation. Declare one scalar benchmark target from the relevant model. Compute its structural truth directly instead of using the author routine's auxiliary target calculation. [Published article](https://doi.org/10.1093/biomet/asae037) and [version read](https://arxiv.org/pdf/2111.02927v2) and [companion source](https://github.com/syanga/hidmed/tree/c80bbbed2ef7f89691e699112efc64771144b650).
- **Population and sampling.** Independent synthetic individuals. The case uses five measured baseline covariates, two hidden mediators and two coordinates for each proxy. Coefficients are held fixed across replicates. Proposed table sizes are 1,250, 2,500, 5,000. Independent individuals and tables conditional on fixed parameters.

## DAG and identification

- **Variables and causal structure.** X represents five baseline covariates. A represents binary treatment. M represents two hidden mediators. Z represents two conditioning-side mediator proxies. W represents two bridge-side mediator proxies. Y represents continuous outcome. X_latent represents hidden exposure–outcome confounder. The equations specify timing and independence.
- **DAG edges.** `X -> A, X -> M, X -> W, X -> Z, X -> Y, A -> M, A -> Z, M -> W, M -> Z, M -> Y, W -> Y, X_latent -> A, X_latent -> Y, A -> Y`
- **Assumptions.** A hidden common cause affects A and Y, and an active A-to-Y direct edge rules out identification by a full front-door argument. $W\perp(A,Z)\mid(M,X)$ and $Z\perp Y\mid(M,A,X)$ under independent errors. The two Gaussian proxy loading matrices on $M$ have rank two in the submitted configuration. The outcome bridge $h_a(w,x)$ solves $E[Y\mid A=a,Z,X]=E[h_a(W,X)\mid A=a,Z,X]$. The linear $M$ contribution can be bridged via $(w-xB_{XW})B_{MW}^{-1}B_{MY}$, plus the other conditional mean terms. The Gaussian location families and positive treatment probabilities give the bridge relevance and overlap conditions. The source's model-specific mediation, hidden front-door or population intervention assumptions provide the identification step for the specified contrast.

## Variables and data-generating process

- **Variables and observed input.** The unit is one individual row. Methods receive `X1`, `X2`, `X3`, `X4`, `X5`, `A`, `Y`, `Z1`, `Z2`, `W1`, `W2`. The latent states, disturbances and reference calculations stay in the review materials.
- **Draw order and scenarios.** Set the coefficient matrices once for the scenario using the author's run configuration. Draw X and any active hidden common cause independently for each row, then A, M, W, Z and Y. Innovations for M, W, Z and Y are mutually independent and independent of baseline and assignment noises. The registered settings are author setup c. For each sample size and scenario, the replicate index maps deterministically to a seed recorded in the review materials via NumPy SeedSequence, with an independent stream for every attempted table.

### Structural equations

- **Structural parents.** `X -> A, X -> M, X -> W, X -> Z, X -> Y, A -> M, A -> Z, M -> W, M -> Z, M -> Y, W -> Y, X_latent -> A, X_latent -> Y, A -> Y`

```math
\begin{aligned}
X&\sim\mathcal N_5(0,I_5),\\
X_{\mathrm{latent}}&\sim\mathcal N(0,0.5),\qquad X\perp X_{\mathrm{latent}},\\
A\mid X=x,X_{\mathrm{latent}}=u&\sim\operatorname{Bernoulli}\big(\operatorname{expit}\{xB_{XA}+uB_{UA}\}\big),\\
M&=XB_{XM}+AB_{AM}+\epsilon_M,\\
W&=MB_{MW}+XB_{XW}+\epsilon_W,\\
Z&=MB_{MZ}+XB_{XZ}+AB_{AZ}+\epsilon_Z,\\
Y&=XB_{XY}+X_{\mathrm{latent}}B_{UY}+AB_{AY}+MB_{MY}+WB_{WY}+\epsilon_Y,\\
\epsilon_M,\epsilon_W,\epsilon_Z&\stackrel{\mathrm{ind}}{\sim}\mathcal N_2(0,0.5I_2),\qquad \epsilon_Y\sim\mathcal N(0,0.5).
\end{aligned}
```

| Symbol | Meaning | Definition or setting |
| --- | --- | --- |
| $X,x,I_k$ | Baseline covariate vector, its realization and identity matrix | Five standard independent Gaussian covariates per row |
| $A$ | Observed exposure | Bernoulli via the stated positive-logit convention |
| $M$ | Mediating vector | Two hidden coordinates |
| $Z,W$ | Two mediator proxy vectors | Each proxy has two observed coordinates. W can affect Y. |
| $Y$ | Continuous outcome | Gaussian conditional on the substantive parents, variance 0.5 |
| $\epsilon_M,\epsilon_W,\epsilon_Z,\epsilon_Y$ | Innovations | Gaussian covariance 0.5 times identity, independent of each other and of the upstream draws. |
| $\operatorname{expit}(s)$ | Probability link | $1/(1+\exp(-s))$. |
| $B_{rs}$ | Fixed coefficient matrices from parent r to child s | Each matrix has parent dimension by child dimension. The author's code uses signed uniform draws of magnitude 0.5–1 scaled by inverse square root of parent dimension for X, M and W rows. Treatment index coefficients additionally use factor 0.4. The X-to-Y factor is 2 and the latent-to-Y factor is −3 when active. A has unscaled outgoing coefficients. |
| $X_{\mathrm{latent}},u$ | Hidden common cause | Scalar centered normal with variance 0.5. |

## Data-generating process and estimand

- **Estimand.** $E[Y(A,M(A))-Y(A,M(0))]$ in outcome units under the natural exposure distribution.
- **Truth check.** Keep the observed treatment mechanism. Only units with $A=1$ have a mediator shift, so the target is $P(A=1)B_{AM}(B_{MY}+B_{MW}B_{WY})$. The treatment score has a centered symmetric normal law, giving $P(A=1)=1/2$. The private ZIP checks the result by paired structural interventions.

## Benchmark comparison

- **Output and comparator.** Compare the source proximal outcome regression and multiply robust estimators combined to target the stated contrast. As a baseline, use regression on the same inputs with W as a surrogate mediator in the corresponding plug-in formula. Report separately the assumption needed by that surrogate analysis. Methods return a point estimate and may return a nominal 95% interval for this scalar target.
- **Scoring and replication.** Attempt 1,000 independent tables per scenario and table size, pairing every table across methods. Within each setting, report bias and RMSE over valid point estimates. Report interval coverage over all attempted tables, with a missing or invalid interval counted as noncoverage, and mean interval length over valid intervals. Report point and interval failure counts separately, including nonfinite values and inverted interval bounds. If pooled, weight the scenario and size cells equally and report the cell results. The comparison is proposed.

## Materials and access

- **Public materials.** [Published article](https://doi.org/10.1093/biomet/asae037) and [version read](https://arxiv.org/pdf/2111.02927v2) and [companion source](https://github.com/syanga/hidmed/tree/c80bbbed2ef7f89691e699112efc64771144b650). The proposal cites the sources and describes the synthetic mechanism. The review materials include a separately written Python generator.
- **Reproduction and protected materials.** The matching review archive is `proximal-ghassami-2025-population-indirect-v1.zip`. It contains the eight collection files, exact configurations, a replicate seed rule, source notes, a reference calculation and local check records. From the supplied student toolkit, run `python collect.py check path/to/extracted-mechanism --run --n 128` with Python 3.12 and numpy==2.3.5. Use the seed and scenario records in the review archive. Evaluation run settings and the smoke-check sample are available to the maintainer through private review.
