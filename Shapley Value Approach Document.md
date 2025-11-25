#gamified 
# Definitions and notation

-   $V$ : total task value (dollars).
-   $v_0$ : worker baseline value on first submission.
-   $p_0$ : model confidence that first submission would pass QC.
-   $p_k$ : probability of passing after the $k$-th rework (for
    $k\ge1$).
-   $d_k$ : marginal value added by the $k$-th QC-driven rework.
-   $\beta$ : confidence-scaling coefficient for the first pass.
-   $\gamma$ : geometric decay factor for successive QC marginals.
-   $\alpha$ : normalization factor to ensure sum of marginals fits
    budget.

# Summary (end formulas) 

Let $V$ be total task value. Choose:
$$v_0 \quad\text{(worker baseline, dollars)},\qquad p_0\in[0,1]\quad\text{(model confidence first pass)}.$$
Use a confidence-scaled first-pass marginal and geometric decay:
$$d_1 = \beta\,p_0\,V,\qquad d_k = d_1\gamma^{\,k-1}\quad (k\ge 1),\quad 0<\gamma<1,\; \beta\ge 0.$$
Cap or normalize so $v_0+\sum_{k=1}^\infty d_k \le V$. For geometric
series,
$$\sum_{k=1}^\infty d_k = d_1\sum_{k=0}^\infty \gamma^{k} = \frac{d_1}{1-\gamma}.$$
If you require exact cap to $V$, scale $d_k$ by factor
$$\alpha = \min\!\left(1,\; \frac{V-v_0}{d_1/(1-\gamma)}\right),
\qquad d_k \leftarrow \alpha\,d_k.$$

Assume rework pass success probabilities $p_1,p_2,\dots$. The expected
QC contribution (probabilistic model) is $$\mathbb{E}[\mathrm{QC}]
= (1-p_0)\,d_1
+ (1-p_0)(1-p_1)\,d_2
+ (1-p_0)(1-p_1)(1-p_2)\,d_3
+ \cdots.$$ With geometric decay $d_k=d_1\gamma^{k-1}$ this becomes
$$\mathbb{E}[\mathrm{QC}]
= d_1\sum_{k=1}^\infty \Bigg[(1-p_0)\prod_{j=1}^{k-1}(1-p_j)\Bigg]\gamma^{\,k-1}.$$
The worker's realized baseline is $v_0$. The expected realized total is
$$\mathbb{E}[\mathrm{Total}] = v_0 + \mathbb{E}[\mathrm{QC}] \le V.$$ If
you prefer expected allocations that sum to $V$, compute the expected
pre-QC value
$$\mathbb{E}[v_{\text{before QC}}] = p_0\cdot V + (1-p_0)\cdot v_0,$$
and set
$$\mathbb{E}[\mathrm{QC}] = V - \mathbb{E}[v_{\text{before QC}}].$$

For additive value functions (no interactions), Shapley reduces to
marginals: $$\phi_W = v_0,\qquad \phi_{Q_k} = d_k.$$

This work provides the end calculations: [[Shapley Value Approach Final Value Calcs]]


# Design choices

## Confidence-scaling rule 

We use $$d_1 = \beta\,p_0\,V,$$ which rewards QC more when the model
expected a pass but QC rejected (i.e., QC caught something the model
missed). Choose $\beta$ to tune magnitude.

## Geometric decay {#geometric-decay .unnumbered}

Set $$d_k = d_1\gamma^{k-1},\qquad 0<\gamma<1.$$ This enforces
diminishing returns: each subsequent pass contributes a fraction
$\gamma$ of the previous pass.

## Normalization / capping {#normalization-capping .unnumbered}

If $v_0 + \sum_{k=1}^\infty d_k > V$, scale marginals by
$$\alpha = \frac{V-v_0}{\sum_{k=1}^\infty d_k} = \frac{V-v_0}{d_1/(1-\gamma)}$$
and set $d_k \leftarrow \alpha d_k$. If $\alpha>1$ you may leave
$\alpha=1$ (no scaling) or allow extra budget.

# Expected QC contribution (closed form with geometric decay)

Define survival probabilities:
$$s_0 = 1-p_0,\qquad s_k = \prod_{j=1}^{k}(1-p_j)\quad (k\ge1),$$ with
$s_0=1-p_0$ and $s_{k-1}=(1-p_0)\prod_{j=1}^{k-1}(1-p_j)$ as used in the
sum. Then
$$\mathbb{E}[\mathrm{QC}] = d_1\sum_{k=1}^\infty s_{k-1}\gamma^{k-1}.$$
If the $p_k$ are constant $p_k=p_{\text{re}}$ for all $k\ge1$, then
$$s_{k-1} = (1-p_0)(1-p_{\text{re}})^{k-1}$$ and the sum is geometric:
$$\mathbb{E}[\mathrm{QC}] = d_1(1-p_0)\sum_{k=0}^\infty \big[(1-p_{\text{re}})\gamma\big]^k
= d_1\frac{1-p_0}{1-(1-p_{\text{re}})\gamma},$$ provided
$|(1-p_{\text{re}})\gamma|<1$.

# Per-observed-outcome payouts

If QC accepts at stage $K$ (where $K=0$ means accepted immediately),
payouts are:
$$\text{Worker} = v_0,\qquad \text{QC} = \sum_{k=1}^{K} d_k.$$ If
accepted immediately ($K=0$), QC receives inspection fee or zero.

# Shapley interpretation

For additive $v(S)$ (worker baseline plus independent marginals),
Shapley equals marginals: $$\phi_W = v_0,\qquad \phi_{Q_k} = d_k.$$ If
interactions exist, compute Shapley by averaging marginal contributions
across permutations; for many players approximate via Monte Carlo.

# Monte Carlo simulation to tune $\beta,\gamma$

Use Monte Carlo to estimate expected payouts and budget impact under
realistic distributions of $p_0$ and rework behavior. The simulation
procedure:

## Inputs 

-   Distribution for $p_0$ (e.g., Beta or empirical histogram).

-   Rework pass probabilities $p_1,p_2,\dots$ (constants or
    distributions).

-   Worker baseline $v_0$ (constant or distribution).

-   Grid of $\beta$ and $\gamma$ values to evaluate.

-   Number of Monte Carlo trials $N$ (e.g., $10^4$--$10^6$).

## Simulation algorithm (per trial) 

1.  Sample $p_0$ from its distribution; sample $v_0$ if stochastic.

2.  Compute $d_1=\beta p_0 V$ and $d_k=d_1\gamma^{k-1}$. Apply
    normalization $\alpha$ if desired.

3.  Simulate QC process:

    -   With probability $p_0$ the task passes immediately (K=0).

    -   Else for $k=1,2,\dots$: with probability $p_k$ it passes after
        the $k$-th rework (stop at first success); if never succeeds
        after max passes, treat as failure or cap at max passes.

4.  Record payouts: worker $=v_0$, QC $=\sum_{i=1}^{K} d_i$.

## Aggregate metrics {#aggregate-metrics .unnumbered}

Over $N$ trials compute:

-   $\mathbb{E}[\text{Worker}]$, $\mathbb{E}[\text{QC}]$, and
    $\mathbb{E}[\text{Total}]$.

-   Distribution (histogram) of QC payouts and number of reworks.

-   Budget percent: $\mathbb{E}[\text{QC}]/V$.

-   Sensitivity of expected QC payout to $\beta,\gamma$.

-   Percentiles (e.g., 5th, 50th, 95th) for QC payout.

## Tuning procedure {#tuning-procedure .unnumbered}

1.  Choose a grid for $\beta$ (e.g., 0.05 to 0.5) and $\gamma$ (e.g.,
    0.2 to 0.8).

2.  Run Monte Carlo for each grid point and compute metrics above.

3.  Select $(\beta,\gamma)$ that meet business constraints (expected QC
    budget, fairness targets, max per-task QC share) and incentive
    properties (first-pass reward large enough).

4.  Validate on holdout historical data or run a shadow deployment.

# Python pseudocode (runnable)

``` {.python language="Python"}
import numpy as np

def simulate_one(V, v0, p0, p_re, beta, gamma, max_passes=10):
    # compute marginals
    d1 = beta * p0 * V
    d = [d1 * (gamma**k) for k in range(max_passes)]
    # optional normalization to cap at V
    total_marginals = sum(d)
    if v0 + total_marginals > V:
        alpha = (V - v0) / total_marginals
        d = [alpha * di for di in d]
    # simulate passes
    if np.random.rand() < p0:
        K = 0
    else:
        K = None
        for k in range(max_passes):
            if np.random.rand() < p_re[k]:  # p_re can be array or constant
                K = k+1
                break
        if K is None:
            K = max_passes  # treat as max_passes if never succeeded
    qc_payout = sum(d[:K])  # if K==0, sum([])=0
    worker_payout = v0
    return worker_payout, qc_payout

def monte_carlo(V, v0_dist, p0_dist, p_re_dist, beta, gamma, N=100000):
    workers = []
    qcs = []
    for _ in range(N):
        v0 = v0_dist()      # sample v0
        p0 = p0_dist()      # sample p0
        p_re = p_re_dist()  # returns array of p_k or constant list
        w, q = simulate_one(V, v0, p0, p_re, beta, gamma)
        workers.append(w); qcs.append(q)
    return np.mean(workers), np.mean(qcs), np.percentile(qcs, [5,50,95])
```

# Practical considerations and cautions

-   **Estimate $v_0$ from data** where possible (cases that passed
    without QC or modelled counterfactuals). Predetermined $v_0$ is
    acceptable early on.

-   **Calibrate $p_0$** (Platt scaling or isotonic regression) before
    using it to scale payouts; miscalibrated $p_0$ distorts incentives.

-   **Reviewer bias and label noise:** if peer reviewers differ in
    strictness, model reviewer reliability (Dawid--Skene) or include
    reviewer identity as a feature.

-   **Caps and floors:** enforce minimum per-pass payments and maximum
    QC share to avoid pathological loops or gaming.

-   **Effective sample size:** heavy weighting or rare events reduce
    effective information; monitor uncertainty and confidence intervals.

-   **Transparency:** log passes, show per-pass marginal contributions,
    and publish rules so contributors understand incentives.

-   **Simulate before rollout:** tune $\beta,\gamma$ to meet budget and
    fairness goals using historical distributions of $p_0$ and rework
    counts.

# Recommended default starting parameters 

A reasonable starting point for tuning:
$$\beta \in [0.15,0.35],\qquad \gamma \in [0.3,0.6],\qquad \text{max\_passes}=3\text{ or }5.$$
Run Monte Carlo across this grid and choose parameters that meet
expected budget and incentive constraints.




- [ ] RUN THE MONTE CARLO
[[QC Payout Monte Carlo Grid Search]]

