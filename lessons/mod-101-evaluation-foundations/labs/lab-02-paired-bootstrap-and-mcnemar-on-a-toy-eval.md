# Lab 02 — Paired Bootstrap and McNemar on a Toy Eval

**Estimated duration:** 60 minutes.
**Covers:** chapters 04 (paired bootstrap) and 05 (McNemar, sign test, power).
**Format:** guided walkthrough on a single supplied 50-item paired eval. You compute the same comparison three ways — two marginal Wilson CIs, a paired bootstrap, and McNemar — and see exactly why the first way disagrees with the other two.

## Prerequisites

- Chapters 04 and 05 read and understood.
- Lab 01 completed (you need to be comfortable with Wilson intervals).
- Python 3.10+ with `numpy`, `scipy`, `statsmodels` installed.

## Objective

By the end of the lab you will:

1. Have run McNemar's exact test on a 2×2 paired table by hand and in `statsmodels`.
2. Have implemented a 10-line paired bootstrap, run it against the same data, and obtained a CI on the margin.
3. Have computed two marginal Wilson intervals on the same data and observed the "overlapping marginals vs. significant paired test" phenomenon called out in chapter 04.
4. Have computed the minimum detectable effect for this eval and used it to make a verdict on the comparison.

This lab is a tight computation on a single fixed dataset. Exercise-03 is a diagnostic drill across 8 scenarios; exercise-02 asks you to build a full bootstrap library with reference-implementation tests. This lab is neither — it is a focused guided demonstration of *why* paired tests matter.

## The toy eval

Two classifiers, A and B, are evaluated on the same 50 items. Each item is independently labeled correct (1) or incorrect (0) for each classifier. The full paired outcome vector is provided below as two Python lists; copy them verbatim into your REPL.

```python
# The first 42 items: both classifiers right.
# Item 43 (index 42): A right, B wrong.          [the lone "b" cell]
# Items 44-49 (indices 43-48): A wrong, B right. [the six "c" cells]
# Item 50 (index 49): both wrong.
A = [1]*42 + [1] + [0]*6 + [0]   # 43 ones, 7 zeros  -> 43/50
B = [1]*42 + [0] + [1]*6 + [0]   # 48 ones, 2 zeros  -> 48/50
```

The point estimates are `p̂_A = 43/50 = 0.86` and `p̂_B = 48/50 = 0.96`. The margin is `+0.10`. The central question: is the margin statistically distinguishable from zero?

---

## Step 1 — build the 2×2 paired table

In the REPL:

```python
from collections import Counter
pairs = Counter(zip(A, B))
# cell (A, B) -> count
a_rb_r = pairs[(1, 1)]   # both right
a_rb_w = pairs[(1, 0)]   # A right, B wrong
a_wb_r = pairs[(0, 1)]   # A wrong, B right
a_wb_w = pairs[(0, 0)]   # both wrong
print(a_rb_r, a_rb_w, a_wb_r, a_wb_w)
```

**Expected output:** `42 1 6 1` — 42 items both got right, A got right / B got wrong on 1 item, A got wrong / B got right on 6 items, and 1 item both got wrong.

The 2×2 paired table is therefore:

|            | B right | B wrong |
|------------|--------:|--------:|
| A right    |      42 |       1 |
| A wrong    |       6 |       1 |

**Checkpoint:** verify that the cells sum to 50 and that the row sums match the marginal counts (43 for A, 7 for not-A; 48 for B, 2 for not-B).

---

## Step 2 — McNemar by hand (exact)

Discordant counts: `b = 1` (A right / B wrong) and `c = 6` (A wrong / B right). Total discordant: `b + c = 7`.

Because `b + c = 7 < 25`, the `χ²` approximation is unreliable (chapter 05). Compute the exact binomial McNemar p-value:

    p = 2 * P( Binomial(b + c, 0.5) >= max(b, c) )
      = 2 * P( Binomial(7, 0.5) >= 6 )
      = 2 * ( C(7,6) + C(7,7) ) / 2^7
      = 2 * ( 7 + 1 ) / 128
      = 16 / 128
      = 0.125

Write this down. The exact two-sided p-value is **0.125**.

Now verify with `statsmodels`:

```python
import numpy as np
from statsmodels.stats.contingency_tables import mcnemar
table = np.array([[42, 1], [6, 1]])
result = mcnemar(table, exact=True, correction=False)
print(f"statistic={result.statistic}, pvalue={result.pvalue:.6f}")
```

**Expected output:** `statistic=1.0, pvalue=0.125000`. (The `statistic` field for the exact test is `min(b, c)`.)

**Checkpoint:** verify your by-hand p-value matches the library to 6 decimals. If it doesn't, re-count the discordant cells from Step 1.

---

## Step 3 — the "marginals overlap" trap

Now compute Wilson 95% intervals on the two *marginal* proportions and inspect.

```python
from statsmodels.stats.proportion import proportion_confint
loA, hiA = proportion_confint(43, 50, alpha=0.05, method="wilson")
loB, hiB = proportion_confint(48, 50, alpha=0.05, method="wilson")
print(f"A: p̂=0.86  CI=[{loA:.4f}, {hiA:.4f}]")
print(f"B: p̂=0.96  CI=[{loB:.4f}, {hiB:.4f}]")
```

**Expected output (to 4 decimals):**

```
A: p̂=0.86  CI=[0.7381, 0.9305]
B: p̂=0.96  CI=[0.8654, 0.9890]
```

Observe: the two intervals **overlap** in the region `[0.8654, 0.9305]`. A reader who eyeballs marginal-CI overlap would conclude "no significant difference."

The exact McNemar from Step 2 gave `p = 0.125`, which also fails to reject at `α = 0.05`. In this particular case both heuristics agree on the verdict, but they will *not* always agree — and when they disagree, the paired test is the correct arbiter. Overlapping marginal intervals are not a valid proxy for a paired test; they can hide real differences and invent fake ones.

The reason, from chapter 04: the marginal intervals carry the variance of `p̂_A` and `p̂_B` separately, not the covariance from pairing. On paired data the margin's standard error is driven by `b + c`, not by `n`.

---

## Step 4 — paired bootstrap on the margin

Implement the paired bootstrap for the margin `p̂_B − p̂_A`. Resample item indices, not A and B independently.

```python
import numpy as np

A_arr = np.array(A)
B_arr = np.array(B)
n = len(A_arr)

rng = np.random.default_rng(0)
B_resamples = 10_000

idx = rng.integers(0, n, size=(B_resamples, n))
A_boot = A_arr[idx].mean(axis=1)    # shape (B_resamples,)
B_boot = B_arr[idx].mean(axis=1)
delta_boot = B_boot - A_boot

lo, hi = np.percentile(delta_boot, [2.5, 97.5])
print(f"paired bootstrap 95% CI on B-A: [{lo:.4f}, {hi:.4f}]")
```

**Expected output:** the point estimate is `+0.10`; the 95% percentile CI lands near `[0.00, 0.20]`. (Resample means are multiples of `0.02` because the 50 paired outcomes contain only 7 non-zero differences, so percentile endpoints snap to that grid; across seeds the lower endpoint sits at `0.00` or `-0.02` and the upper endpoint sits at `0.20` or `0.22`.)

**Checkpoint:** re-run the same block with `rng = np.random.default_rng(1)` and `rng = np.random.default_rng(42)`. The lower endpoint will wobble around zero; sometimes the 95% CI includes zero, sometimes it just excludes it. This is the honest answer this eval supports: the margin is consistent with a real improvement, but at `n = 50` with `b + c = 7`, the eval cannot cleanly distinguish it from a null, and a report should not make a bright-line claim either way.

---

## Step 5 — why the marginal-CI reader gets this wrong

Compare your three answers:

| Procedure | Verdict on `H₀: Δ = 0` at α = 0.05 | What it uses |
|---|---|---|
| Two Wilson marginal CIs, eyeball overlap | fails to reject (overlap exists) | `p̂_A`, `p̂_B`, `n` |
| Paired bootstrap on the margin | fails to reject (CI includes 0) | per-item pairing, all 50 items |
| McNemar exact (binomial on `b + c = 7`) | fails to reject (`p = 0.125`) | only the 7 discordant items |

All three happen to agree on this dataset. Now imagine the same comparison with `b = 0, c = 7` (seven discordant items, all favoring B). McNemar exact p-value would be `2 * P(Binomial(7, 0.5) ≥ 7) = 2 * (1/128) = 0.0156`, a rejection at α = 0.05. But the two marginal Wilson CIs would still overlap substantially, because 43/50 and 50/50 have overlapping Wilson intervals. The marginal-overlap heuristic would say "no difference"; the paired test would say "significant difference." *This is the failure mode chapter 04 is warning about.* The marginal heuristic throws away the pairing information and is strictly less powerful.

**Checkpoint:** before moving on, convince yourself in one sentence why the marginal heuristic is worse. A good sentence names "the margin's variance depends on the discordant count `b + c`, which marginal intervals cannot see."

---

## Step 6 — power check with the MDE table

From chapter 05's MDE table, at 80% power and α = 0.05 two-sided, the minimum detectable effect on `P(B right | discordant)` above 0.5 is:

| Discordant `b + c` | MDE |
|---:|---:|
| 50 | ± 0.20 |
| 100 | ± 0.14 |
| 200 | ± 0.10 |

Our eval has `b + c = 7`. Even very large real preferences in the discordant subpopulation (say 90/10 favoring B) are hard to detect at `b + c = 7`: the exact-binomial two-sided p for `k = 7, m = 7` is only `2/128 = 0.0156`, but you need all 7 discordant items to fall on the same side — and small shifts in agreement can easily bury that signal.

The right conclusion for this lab's data is: **the eval is underpowered to call a 10-point margin in either direction.** Either run more items or accept the null-ish result. Any claim of "B beats A on this eval" is precisely the pattern chapter 05 warns about.

---

## Expected output

By the end of the lab, your notes should contain:

- The 2×2 paired table with cells `42, 1, 6, 1`.
- A by-hand McNemar exact p-value of `0.125`, matching `statsmodels`.
- Two Wilson intervals showing an overlap, and a one-sentence note that overlap is not a valid substitute for the paired test.
- A paired-bootstrap 95% CI on the margin, computed with a logged seed.
- A one-sentence power verdict referencing the MDE at `b + c = 7`.

## Follow-up

- Exercise-02 asks you to productionise the paired bootstrap as a library function; the 10-line implementation above is a reasonable starting point.
- Exercise-03 presents 8 scenarios for paired-test selection; scenarios 1 and 6 are structurally similar to this lab's data and can now be worked quickly.
- Lab 03 picks up from here and applies BH correction across multiple paired comparisons.
