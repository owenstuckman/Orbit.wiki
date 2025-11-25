#gamified 


This notebook runs a Monte Carlo grid search to tune the confidence-scaling coefficient **β** and geometric decay **γ** for QC payouts.

**Model summary**
- Total task value: `V`
- Worker baseline: `v0`
- Model confidence first pass: `p0` (sampled)
- First-pass marginal: `d1 = β * p0 * V`
- Geometric decay: `d_k = d1 * γ^(k-1)`
- Rework pass success probabilities: `p_re[k]` (probability of success at pass k)
- If accepted at stage K (K=0 means accepted immediately), payouts:
  - Worker = `v0`
  - QC = `sum_{k=1..K} d_k`

**Outputs**
- Expected worker payout, expected QC payout, expected total payout
- QC budget fraction = E[QC]/V
- Heatmaps over (β, γ) for expected QC budget and median QC payout


```python

# Cell: imports and plotting settings
import numpy as np
import pandas as pd
import matplotlib.pyplot as plt
import seaborn as sns
from tqdm.notebook import tqdm
import multiprocessing as mp
import math
import json

sns.set(style="whitegrid")
plt.rcParams["figure.figsize"] = (10, 6)
RNG = np.random.default_rng(42)
```


## Parameters and default distributions

Adjust these defaults to match your historical data.
- `V`: total task value (dollars)
- `v0_dist`: function returning a sampled worker baseline
- `p0_dist`: function returning sampled model confidence
- `p_re`: list/array of rework pass probabilities (length = max_passes)
- `beta_grid`, `gamma_grid`: grid to search
- `N`: Monte Carlo trials per grid point
- `max_passes`: maximum rework passes to simulate

```python

# Cell: default parameters and distributions
V = 100.0
max_passes = 5
N = 20000  # trials per grid point; increase for smoother estimates

# Example distributions (customize to your data)
def v0_dist():
    # fixed baseline or sample from distribution
    return 70.0  # or RNG.normal(68, 5)

def p0_dist():
    # model confidence distribution: Beta(8,2) ~ mean 0.8
    return RNG.beta(8, 2)

# rework pass probabilities p1..p_max (probability of success after each rework)
# Example: high chance of success after first rework
p_re = [0.9, 0.95, 0.98, 0.99, 0.995]  # length >= max_passes

# Grid for beta and gamma
beta_grid = np.linspace(0.10, 0.40, 7)   # e.g., 0.10..0.40
gamma_grid = np.linspace(0.30, 0.70, 9)  # e.g., 0.30..0.70

# Business constraints for selection (example)
target_qc_budget_frac = 0.05  # desired expected QC share of V (5%)
max_qc_budget_frac = 0.15     # maximum acceptable expected QC share
```


## Simulation functions
- `simulate_one`: simulate a single task outcome and payouts
- `monte_carlo_trial`: run many trials and return summary metrics

```python
# Cell: simulation helpers
def compute_marginals(V, v0, p0, beta, gamma, max_passes):
    d1 = beta * p0 * V
    d = np.array([d1 * (gamma ** k) for k in range(max_passes)])  # d[0] = d1
    total_marginals = d.sum()
    # Optional normalization to ensure v0 + marginals <= V
    if v0 + total_marginals > V:
        alpha = (V - v0) / total_marginals
        d = d * alpha
    return d

def simulate_one(V, v0, p0, p_re, beta, gamma, max_passes):
    """
    Simulate one task:
    - returns (worker_payout, qc_payout, num_passes)
    """
    d = compute_marginals(V, v0, p0, beta, gamma, max_passes)
    # immediate pass?
    if RNG.random() < p0:
        return v0, 0.0, 0
    # else simulate rework passes
    for k in range(max_passes):
        # success probability at pass k (p_re[k])
        if RNG.random() < p_re[k]:
            qc_payout = d[: (k + 1)].sum()  # passes are 1-indexed in math
            return v0, qc_payout, k + 1
    # if never succeeded, treat as max_passes (QC did all passes)
    qc_payout = d.sum()
    return v0, qc_payout, max_passes

def monte_carlo_metrics(V, v0_dist, p0_dist, p_re, beta, gamma, N, max_passes):
    workers = np.empty(N)
    qcs = np.empty(N)
    passes = np.empty(N, dtype=int)
    for i in range(N):
        v0 = v0_dist()
        p0 = p0_dist()
        w, q, k = simulate_one(V, v0, p0, p_re, beta, gamma, max_passes)
        workers[i] = w
        qcs[i] = q
        passes[i] = k
    metrics = {
        "E_worker": workers.mean(),
        "E_qc": qcs.mean(),
        "E_total": (workers + qcs).mean(),
        "qc_budget_frac": qcs.mean() / V,
        "qc_median": np.median(qcs),
        "qc_p95": np.percentile(qcs, 95),
        "avg_passes": passes.mean(),
        "pct_immediate_pass": np.mean(passes == 0)
    }
    return metrics
```


## Grid search (single-threaded)
This cell runs the grid search and stores results in a DataFrame. For larger grids or larger `N`, consider parallelization.

```python

# Cell: run grid search
results = []
total_runs = len(beta_grid) * len(gamma_grid)
print(f"Running grid search: {total_runs} points, {N} trials each (~{total_runs*N} simulations)")

for beta in tqdm(beta_grid, desc="beta grid"):
    for gamma in gamma_grid:
        metrics = monte_carlo_metrics(V, v0_dist, p0_dist, p_re, beta, gamma, N, max_passes)
        row = {
            "beta": beta,
            "gamma": gamma,
            **metrics
        }
        results.append(row)

df_results = pd.DataFrame(results)
df_results.to_csv("qc_grid_results.csv", index=False)
df_results.head()
```

## Visualize results: heatmaps for QC budget fraction and median QC payout

```python
# Cell: heatmaps
pivot_budget = df_results.pivot(index="beta", columns="gamma", values="qc_budget_frac")
pivot_median = df_results.pivot(index="beta", columns="gamma", values="qc_median")

fig, axes = plt.subplots(1, 2, figsize=(16, 6))
sns.heatmap(pivot_budget, annot=True, fmt=".3f", cmap="viridis", ax=axes[0])
axes[0].set_title("Expected QC budget fraction (E[QC]/V)")
axes[0].set_xlabel("gamma")
axes[0].set_ylabel("beta")

sns.heatmap(pivot_median, annot=True, fmt=".2f", cmap="magma", ax=axes[1])
axes[1].set_title("Median QC payout ($)")
axes[1].set_xlabel("gamma")
axes[1].set_ylabel("beta")

plt.tight_layout()
plt.show()
```



## Select candidate (β, γ) pairs by business constraints
Example: choose grid points where expected QC budget fraction is within acceptable bounds.

```python
# Cell: filter candidates
candidates = df_results[
    (df_results["qc_budget_frac"] <= max_qc_budget_frac) &
    (df_results["qc_budget_frac"] >= 0.0)  # lower bound optional
].sort_values("qc_budget_frac")
candidates.head(10)
```

## Optional: parallelized grid search (faster for large grids)
Uncomment and run if you want to parallelize across CPU cores. Uses multiprocessing.

```python

# Cell: parallel grid search (optional)
def worker_task(args):
    beta, gamma = args
    metrics = monte_carlo_metrics(V, v0_dist, p0_dist, p_re, beta, gamma, N, max_passes)
    row = {"beta": beta, "gamma": gamma, **metrics}
    return row

# Example usage:
# pool = mp.Pool(processes=mp.cpu_count())
# args = [(b, g) for b in beta_grid for g in gamma_grid]
# results_parallel = pool.map(worker_task, args)
# pool.close()
# df_results_parallel = pd.DataFrame(results_parallel)
# df_results_parallel.to_csv("qc_grid_results_parallel.csv", index=False)
```

## Interpretation and tuning guidance

- **Target QC budget**: use the heatmap for `qc_budget_frac` to find (β, γ) pairs that meet your expected budget (e.g., 5% of V).
- **First-pass emphasis**: higher β increases the first-pass marginal; lower γ makes later passes decay faster.
- **Robustness**: examine `qc_p95` and `qc_median` to ensure rare high payouts are acceptable.
- **Sensitivity**: run the grid with different `p0_dist` and `p_re` to test robustness to model calibration and rework success rates.
- **Calibration**: calibrate `p0` (Platt or isotonic) before using it in production; miscalibrated `p0` will distort payouts.


## Save and export results
The CSV `qc_grid_results.csv` contains the full grid results. Use it to produce further analysis or dashboards.


```python
# Cell: save results (already saved earlier)
df_results.to_csv("qc_grid_results.csv", index=False)
print("Saved qc_grid_results.csv")
```

## Next steps
1. Replace the example distributions with empirical distributions from historical data (empirical CDF sampling or fitted Beta/Gaussian).
2. Increase `N` for smoother estimates (e.g., 100k) if compute budget allows.
3. Add business caps/floors to payouts in `compute_marginals` or after simulation.
4. Run a shadow deployment to validate chosen (β, γ) before paying real money.


```python
# Cell: quick example summary printout for best candidate near target budget
# Find candidate closest to target_qc_budget_frac
df_results["abs_diff"] = np.abs(df_results["qc_budget_frac"] - target_qc_budget_frac)
best = df_results.sort_values("abs_diff").iloc[0]
print("Best candidate near target budget:")
print(best.to_dict())
```