#gamified 

# Overview 

***Additive per-pass marginal model with a confidence-scaled first pass and geometric decay for QC passes***

GPT is now also suggesting to apply a recursive marginal rule 

We allocate a total task value $V$ between:

-   the **worker** (baseline contribution $v_0$), and
-   **QC** contributions from one or more QC-driven reworks (marginals
    $d_1,d_2,\dots$).

The first QC marginal is scaled by the model confidence $p_0$.
Subsequent marginals follow geometric decay with factor
$\gamma\in(0,1)$. Use the ex‑ante expected QC contribution for budgeting
and tuning; use the ex‑post realized marginals (or Shapley on the
realized coalition) to compute final payouts.

# Notation (same as before)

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


# Marginal definitions (confidence-scaled, geometric decay)

Define the first-pass marginal as: $$d_1 \;=\; \beta\,p_0\,V.$$ Define
geometric decay for $k\ge1$: $$d_k \;=\; d_1\,\gamma^{\,k-1}.$$ The
infinite sum of marginals is
$$\sum_{k=1}^{\infty} d_k \;=\; \frac{d_1}{1-\gamma},$$ provided
$0<\gamma<1$. If you require the marginals to fit the budget exactly,
compute the normalization factor
$$\alpha \;=\; \min\!\Big(1,\; \frac{V-v_0}{d_1/(1-\gamma)}\Big),
\qquad d_k \leftarrow \alpha\,d_k.$$

# Ex‑ante expected QC contribution

Before observing outcomes, the expected QC contribution is
$$\boxed{\displaystyle
\mathbb{E}[\mathrm{QC}]
\;=\; \sum_{k=1}^{\infty}
\Big[(1-p_0)\prod_{j=1}^{k-1}(1-p_j)\Big]\,d_k
}$$ where the factor $(1-p_0)\prod_{j=1}^{k-1}(1-p_j)$ is the
probability that the first $k-1$ checks/reworks failed and the $k$-th
marginal is realized.

With geometric marginals $d_k=d_1\gamma^{k-1}$ this becomes
$$\mathbb{E}[\mathrm{QC}]
= d_1\sum_{k=1}^{\infty}\Big[(1-p_0)\prod_{j=1}^{k-1}(1-p_j)\Big]\gamma^{k-1}.$$

If the rework success probabilities are constant $p_k=p_{\mathrm{re}}$
for all $k\ge1$, then $$\boxed{\displaystyle
\mathbb{E}[\mathrm{QC}] \;=\; d_1\frac{1-p_0}{1-(1-p_{\mathrm{re}})\gamma},
\qquad\text{provided } |(1-p_{\mathrm{re}})\gamma|<1.
}$$

# Ex‑post final payouts (additive marginals)

When the realized number of QC passes is $K$ (observed), the additive
payout rule gives: $$\boxed{\textbf{Worker payout} = v_0}
\qquad\text{and}\qquad
\boxed{\textbf{QC payout} = \sum_{k=1}^{K} d_k.}$$ If you normalized
marginals so $v_0+\sum_{k=1}^{\infty} d_k = V$, then when all passes
occur the payouts sum to $V$. For additive value functions the Shapley
value equals these marginals; for non‑additive interactions compute
Shapley on the realized coalition.

# Conditional update: QC reviewed once

Suppose QC reviewed once (first QC check occurred). Two observed
outcomes:

## Case 1: QC accepted on first review 

If the first review accepts (no rework required), then:
$$\text{Worker payout} = v_0,\qquad \text{QC payout} = 0$$ (or
optionally a small inspection fee $f_{\mathrm{inspect}}$ if you pay for
inspections).

## Case 2: QC rejected on first review 

If the first review rejects, the first marginal $d_1$ is realized
(either paid immediately or reserved until finalization). The immediate
realized payout (if paying per realized pass) is:
$$\text{Worker payout} = v_0,\qquad \text{QC (so far)} = d_1.$$

The expected remaining QC contribution (before further reworks)
conditional on the first rejection is $$\boxed{\displaystyle
\mathbb{E}[\text{QC remaining}\mid \text{reject at 1}]
\;=\; \sum_{k=2}^{\infty}\Big[\prod_{j=1}^{k-1}(1-p_j)\Big]\,d_k.
}$$ With geometric marginals and constant rework success
$p_{\mathrm{re}}$ this simplifies to
$$\mathbb{E}[\text{QC remaining}\mid \text{reject at 1}]
= d_2\sum_{m=0}^{\infty}\big[(1-p_{\mathrm{re}})\gamma\big]^m
= \frac{d_2}{1-(1-p_{\mathrm{re}})\gamma},$$ provided
$|(1-p_{\mathrm{re}})\gamma|<1$, where $d_2=d_1\gamma$.

Thus the total expected QC conditional on first rejection is
$$\boxed{\displaystyle
\mathbb{E}[\mathrm{QC}\mid \text{reject at 1}] = d_1 + \mathbb{E}[\text{QC remaining}\mid \text{reject at 1}].
}$$

The expected total realized value conditional on first rejection is
$$\mathbb{E}[\mathrm{Total}\mid \text{reject at 1}] = v_0 + \mathbb{E}[\mathrm{QC}\mid \text{reject at 1}].$$

# Worked numeric example

Parameters:
$$V=100,\quad v_0=70,\quad p_0=0.8,\quad \beta=0.25,\quad \gamma=0.4,\quad p_{\mathrm{re}}=0.9.$$
Compute marginals: $$d_1=\beta p_0 V = 0.25\cdot 0.8\cdot 100 = 20,
\quad d_2=20\cdot 0.4 = 8,\quad d_3=3.2,\dots$$

#### If QC rejects the first review:

$$\text{Immediate payout: Worker} = \$70,\quad \text{QC (so far)} = \$20.$$
Expected remaining QC (constant $p_{\mathrm{re}}=0.9$):
$$\mathbb{E}[\text{QC remaining}\mid \text{reject at 1}]
= \frac{d_2}{1-(1-p_{\mathrm{re}})\gamma}
= \frac{8}{1-(0.1)(0.4)} = \frac{8}{0.96} \approx 8.3333.$$ Total
expected QC conditional on rejection:
$$\mathbb{E}[\mathrm{QC}\mid \text{reject at 1}] \approx 20 + 8.3333 = 28.3333.$$
Expected total value conditional on rejection:
$$\mathbb{E}[\mathrm{Total}\mid \text{reject at 1}] \approx 70 + 28.3333 = 98.3333.$$

# Small Python snippet (compute marginals and final additive payout)

``` {.python language="Python"}
def compute_marginals(V, v0, p0, beta, gamma, max_passes=5):
    d1 = beta * p0 * V
    d = [d1 * (gamma**k) for k in range(max_passes)]  # d[0] = d1
    total_marginals = sum(d)
    if v0 + total_marginals > V:
        alpha = (V - v0) / total_marginals
        d = [alpha * di for di in d]
    return d  # list of length max_passes

def final_payout_additive(V, v0, p0, beta, gamma, K, max_passes=5):
    d = compute_marginals(V, v0, p0, beta, gamma, max_passes)
    qc_payout = sum(d[:K])  # K=0 => 0
    worker_payout = v0
    return worker_payout, qc_payout
```

# Notes and cautions 

-   Calibrate $p_0$ before using it to scale payouts; miscalibration
    distorts incentives.

-   Decide how to treat unrealized budget (if
    $\mathbb{E}[\mathrm{Total}]<V$): reserve, return, or allocate as
    bonus.

-   If reviewer reliability varies, consider modeling reviewer effects
    or using Dawid--Skene style de-noising before estimating $v_0$ or
    marginals.

-   Use Monte Carlo to tune $\beta,\gamma$ against historical
    distributions of $p_0$ and rework success rates.

-   For many contributors or non-additive interactions, compute Shapley
    (exact for small $n$, Monte Carlo approximation for large $n$).

