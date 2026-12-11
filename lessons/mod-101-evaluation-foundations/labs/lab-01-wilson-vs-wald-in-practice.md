# Lab 01 — Wilson vs. Wald in Practice

**Estimated duration:** 45 minutes.
**Covers:** chapter 03 (point estimates and Wilson intervals), with a side pass through chapter 01 (framing).
**Format:** guided calculator-level session. You compute three intervals by hand, then verify in Python. No open-ended writing; the point is to feel the Wald collapse directly.

## Prerequisites

- Chapter 03 read and understood.
- Python 3.10+ with `scipy` and `statsmodels` installed (`pip install scipy statsmodels`).
- A pocket calculator or a Python REPL for intermediate arithmetic.

## Objective

By the end of the lab you will:

1. Have computed a Wilson 95% interval from the closed-form formula on three eval-shaped data points.
2. Have computed the Wald 95% interval on the same data points and seen where it collapses.
3. Have reproduced each interval using `statsmodels.stats.proportion.proportion_confint` and verified agreement with your by-hand result.
4. Be able to state, in one sentence, why the Wilson interval is the default for eval proportions.

This lab deliberately does *not* ask you to build a library (that is exercise-02) or audit a published eval (that is exercise-01). It is a tight calibration exercise on a single tool.

## The three data points

You will work the Wilson and Wald intervals for all three. Keep the results in a plain table.

| Label | `X` (successes) | `n` (trials) | `p̂` |
|---|---:|---:|---:|
| **HumanEval-ish** | 115 | 164 | 0.7012 |
| **Boundary saturation** | 20 | 20 | 1.0000 |
| **Small-n rare event** | 2 | 50 | 0.0400 |

These three are chosen to show, respectively, (a) the moderate-n / middle-p̂ regime where Wald and Wilson agree closely, (b) the boundary where Wald collapses, and (c) the small-n / extreme-p̂ regime where Wald underscovers.

---

## Step 1 — set up the Python REPL

Open a Python REPL (or a fresh notebook). Keep this open throughout the lab.

```python
import math
from statsmodels.stats.proportion import proportion_confint

Z = 1.959963984540054   # z_{0.975}
```

**Checkpoint:** running `Z * math.sqrt(0.7 * 0.3 / 164)` should print approximately `0.0701` (this is the Wald half-width for the first row — you will reproduce it below).

---

## Step 2 — Wald intervals, by hand

For each row of the table, compute

    half_width = Z * sqrt( p̂ * (1 - p̂) / n )
    Wald CI    = [ p̂ - half_width, p̂ + half_width ]

Record the Wald intervals in your table.

Expected results (to 4 decimals):

| Label | Wald CI |
|---|---|
| HumanEval-ish (115/164) | `[0.6312, 0.7713]` |
| Boundary saturation (20/20) | `[1.0000, 1.0000]` |
| Small-n rare event (2/50) | `[-0.0143, 0.0943]` |

Notice two things:

- The 20/20 row reports a zero-width interval. The formula multiplies `p̂ * (1 - p̂) = 1 * 0 = 0`, so the half-width is zero.
- The 2/50 row reports a lower endpoint below zero. The interval literally claims the success rate might be negative.

**Checkpoint:** if your Wald intervals do not match the table above to 3 decimals, re-check your `Z`, `p̂`, and `n` substitutions before moving on. The point of this step is to see the structural failure — you need the right numbers to see it.

---

## Step 3 — Wilson intervals, by hand

Chapter 03 gives the closed form. Plug in `z = Z` and work the arithmetic carefully. For reference:

```
         p̂ + z²/(2n)                      z · sqrt( p̂(1-p̂)/n + z²/(4n²) )
center = ─────────────         half = ─────────────────────────────────────
          1 + z²/n                                  1 + z²/n

Wilson CI = [center - half, center + half]
```

Expected results (to 4 decimals):

| Label | Wilson CI |
|---|---|
| HumanEval-ish (115/164) | `[0.6272, 0.7660]` |
| Boundary saturation (20/20) | `[0.8389, 1.0000]` |
| Small-n rare event (2/50) | `[0.0110, 0.1346]` |

**Checkpoint:** verify two sanity properties before moving on.

1. All lower endpoints are `≥ 0` and all upper endpoints are `≤ 1`. Wilson never leaves `[0, 1]` for finite `n`.
2. For the 20/20 row, Wilson reports a width of about 0.16 — a real interval, not a point. This is the number the Wald procedure *should* have produced and could not.

---

## Step 4 — reproduce with `statsmodels`

In your REPL:

```python
for label, x, n in [
    ("HumanEval-ish", 115, 164),
    ("Boundary saturation", 20, 20),
    ("Small-n rare event", 2, 50),
]:
    wald_lo, wald_hi = proportion_confint(x, n, alpha=0.05, method="normal")
    wils_lo, wils_hi = proportion_confint(x, n, alpha=0.05, method="wilson")
    print(f"{label:25s}  Wald=[{wald_lo:.4f}, {wald_hi:.4f}]  "
          f"Wilson=[{wils_lo:.4f}, {wils_hi:.4f}]")
```

Expected output (your values should match the by-hand tables above to 4 decimals):

```
HumanEval-ish              Wald=[0.6312, 0.7713]  Wilson=[0.6272, 0.7660]
Boundary saturation        Wald=[1.0000, 1.0000]  Wilson=[0.8389, 1.0000]
Small-n rare event         Wald=[-0.0143, 0.0943]  Wilson=[0.0110, 0.1346]
```

**Checkpoint:** if any of your by-hand numbers disagree with the library by more than `1e-4`, re-work that row. Small arithmetic slips are where most of the learning happens — do not skip this reconciliation.

---

## Step 5 — the one-sentence takeaway

Write, in your own words, one sentence answering: *why is the Wilson interval the default for eval proportions?*

A reasonable answer references at least two of:

- The Wald interval collapses to zero width at `p̂ = 0` or `p̂ = 1`.
- The Wald interval can exit `[0, 1]` at extreme `p̂` and small `n`.
- The Wilson coverage is close to nominal down to `n ≈ 10` (Agresti & Coull 1998) whereas Wald coverage drops materially in the eval-typical regime.

If your sentence does not reference the numbers you just computed, re-read chapter 03 §"Why the Wald interval is wrong for evals" before leaving the lab.

---

## Expected output

By the end of the lab, your notes should contain:

- A 3-row table with `X, n, p̂, Wald CI, Wilson CI` filled in.
- A matching REPL output verifying each row.
- A one-sentence written takeaway.

## Follow-up

Once this is comfortable, exercise-02 asks you to implement the Wilson formula (and the percentile and paired bootstraps) as a library with reference-implementation parity tests. This lab's three data points make good first test cases for that implementation.
