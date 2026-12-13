# Lab 01 — ECE and Reliability Diagrams by Hand

**Estimated duration:** 45 minutes.
**Covers:** chapter 02 (calibration and reliability diagrams), with a side pass through chapter 01 (per-slice framing).
**Format:** guided calculator-level session. You compute per-bin averages, ECE, and MCE by hand on a 10-item classifier under two binning strategies, then verify in Python with `sklearn.calibration.calibration_curve`. No open-ended writing; the point is to feel the fixed-vs-quantile gap directly.

## Prerequisites

- Chapter 02 read and understood.
- Python 3.10+ with `numpy` and `scikit-learn` installed (`pip install numpy scikit-learn`).
- A pocket calculator or a Python REPL for intermediate arithmetic.

## Objective

By the end of the lab you will:

1. Have computed the bin-by-bin `(mean_score, empirical_rate)` points of a reliability diagram under both fixed-width and quantile (adaptive) binning on 10 items.
2. Have computed ECE and MCE under each strategy and seen them diverge on the same data.
3. Have reproduced each by-hand number with `sklearn.calibration.calibration_curve` and the ECE/MCE formulas from chapter 02.
4. Be able to state, in one sentence, why chapter 02 prefers adaptive binning for the scalar ECE and why the score histogram is a required companion to any reliability diagram.

This lab deliberately does *not* ask you to fit a recalibrator (that is exercise-02), build a bootstrap CI (mod-101 Chapter 4), or compute per-slice ECE at scale. It is a tight calibration exercise on the arithmetic that every ECE report rests on.

---

## The toy classifier

Ten items. Scores sorted ascending, labels listed alongside. Copy into your REPL verbatim.

```python
import numpy as np
scores = np.array([0.10, 0.22, 0.73, 0.79, 0.85, 0.87, 0.91, 0.93, 0.95, 0.97])
labels = np.array([0,    0,    1,    0,    1,    0,    1,    0,    1,    1   ])
```

Base rate is `5 / 10 = 0.50`. Mean score is `7.28 / 10 = 0.728` — the aggregate score is well above the aggregate positive rate, which is the model-is-overconfident shape chapter 02 names.

**Checkpoint:** `labels.sum() == 5` and `scores.mean().round(4) == 0.728`.

---

## Step 1 — fixed-width binning, 5 bins

The bin edges are `np.linspace(0, 1, 6) = [0.0, 0.2, 0.4, 0.6, 0.8, 1.0]`. Assign each item to a bin (left-closed, right-open, with the last bin closed on the right):

| bin | range | items (score, label) | `n_bin` | `mean_score` | empirical `ȳ` | gap `|ȳ − p̄|` |
|---:|---|---|---:|---:|---:|---:|
| 0 | [0.0, 0.2) | (0.10, 0) | 1 | 0.100 | 0.000 | 0.100 |
| 1 | [0.2, 0.4) | (0.22, 0) | 1 | 0.220 | 0.000 | 0.220 |
| 2 | [0.4, 0.6) | — | 0 | — | — | — |
| 3 | [0.6, 0.8) | (0.73, 1), (0.79, 0) | 2 | 0.760 | 0.500 | 0.260 |
| 4 | [0.8, 1.0] | (0.85, 1), (0.87, 0), (0.91, 1), (0.93, 0), (0.95, 1), (0.97, 1) | 6 | 0.9133 | 0.6667 | 0.2467 |

Bin 2 is empty — chapter 02's bin-density-imbalance problem in miniature, on 10 items.

`ECE_fixed = Σ_m (n_m / n) · |ȳ_m − p̄_m|`:

```
ECE_fixed = (1/10)·0.100 + (1/10)·0.220 + (2/10)·0.260 + (6/10)·0.2467
          = 0.0100 + 0.0220 + 0.0520 + 0.1480
          = 0.2320
```

`MCE_fixed = max_m |ȳ_m − p̄_m| = 0.260` — in bin 3 (the `(0.73, 1), (0.79, 0)` pair).

**Checkpoint:** verify each row of the table before summing. The most common slip is getting bin 4's mean wrong — it's `(0.85+0.87+0.91+0.93+0.95+0.97)/6 = 5.48/6 ≈ 0.9133`, not the midpoint of `[0.8, 1.0]`.

---

## Step 2 — quantile binning, 5 bins

Adaptive binning puts an equal number of samples in each bin: with `n = 10` and `n_bins = 5`, that is **2 items per bin** in strict order. Pair up consecutive items from your sorted arrays:

| bin | items (score, label) | `n_bin` | `mean_score` | empirical `ȳ` | gap `|ȳ − p̄|` |
|---:|---|---:|---:|---:|---:|
| Q0 | (0.10, 0), (0.22, 0) | 2 | 0.160 | 0.000 | 0.160 |
| Q1 | (0.73, 1), (0.79, 0) | 2 | 0.760 | 0.500 | 0.260 |
| Q2 | (0.85, 1), (0.87, 0) | 2 | 0.860 | 0.500 | 0.360 |
| Q3 | (0.91, 1), (0.93, 0) | 2 | 0.920 | 0.500 | 0.420 |
| Q4 | (0.95, 1), (0.97, 1) | 2 | 0.960 | 1.000 | 0.040 |

Every bin is non-empty; every bin has the same weight.

```
ECE_quantile = (2/10)·(0.160 + 0.260 + 0.360 + 0.420 + 0.040)
             = 0.2 · 1.240
             = 0.2480
```

`MCE_quantile = max gap = 0.420` — in bin Q3 (the `(0.91, 1), (0.93, 0)` pair).

**Checkpoint:** before moving on, compare the two scalar summaries:

| | Fixed-width 5 | Quantile 5 |
|---|---:|---:|
| ECE | 0.2320 | 0.2480 |
| MCE | 0.260 | 0.420 |

The ECE values are close. The MCE values differ by a factor of ~1.6×. The quantile split exposes a worse-bin disparity that the fixed-width split averaged away in the one big `[0.8, 1.0]` bucket. Chapter 02's justification for MCE — "what is the worst bin, which is where the safety-relevant decisions live" — is doing work here.

---

## Step 3 — reproduce with `sklearn`

In your REPL:

```python
from sklearn.calibration import calibration_curve

for strategy in ["uniform", "quantile"]:
    prob_true, prob_pred = calibration_curve(labels, scores, n_bins=5, strategy=strategy)
    print(f"{strategy}:")
    print(f"  prob_pred (mean_score): {np.round(prob_pred, 4)}")
    print(f"  prob_true (empirical):  {np.round(prob_true, 4)}")
```

**Expected output:**

```
uniform:
  prob_pred (mean_score): [0.1    0.22   0.76   0.9133]
  prob_true (empirical):  [0.     0.     0.5    0.6667]
quantile:
  prob_pred (mean_score): [0.16 0.76 0.86 0.92 0.96]
  prob_true (empirical):  [0.   0.5  0.5  0.5  1.  ]
```

Note `calibration_curve` drops empty bins by default — the fixed-width output has 4 rows (bins 0, 1, 3, 4; bin 2 was empty), while the quantile output has all 5.

Now assemble ECE from these points. The convenience helper from chapter 02 recomputes the bin weights on the retained bins; here it's easier to drop the helper and run the sum you already did by hand, since `calibration_curve` strips the bin counts:

```python
def ece_and_mce(y_true, y_score, n_bins, strategy):
    y_true = np.asarray(y_true)
    y_score = np.asarray(y_score)
    if strategy == "uniform":
        edges = np.linspace(0.0, 1.0, n_bins + 1)
    else:
        edges = np.quantile(y_score, np.linspace(0, 1, n_bins + 1))
    ece = 0.0
    mce = 0.0
    n = len(y_score)
    for lo, hi, last in zip(edges[:-1], edges[1:],
                            [False] * (n_bins - 1) + [True]):
        in_bin = (y_score >= lo) & ((y_score <= hi) if last else (y_score < hi))
        n_bin = int(in_bin.sum())
        if n_bin == 0:
            continue
        p_bar = float(y_score[in_bin].mean())
        y_bar = float(y_true[in_bin].mean())
        gap = abs(y_bar - p_bar)
        ece += (n_bin / n) * gap
        mce = max(mce, gap)
    return round(ece, 4), round(mce, 4)

print("fixed:   ECE, MCE =", ece_and_mce(labels, scores, 5, "uniform"))
print("quantile: ECE, MCE =", ece_and_mce(labels, scores, 5, "quantile"))
```

**Expected output:**

```
fixed:   ECE, MCE = (0.232, 0.26)
quantile: ECE, MCE = (0.248, 0.42)
```

**Checkpoint:** the four scalars match your by-hand table exactly. If they don't, re-check the bin assignment of each item — the common slip is placing scores that fall on a bin edge in the wrong bin (sklearn's convention is left-closed except for the final bin, which is closed on both sides).

---

## Step 4 — Brier as the single-number cross-check

Chapter 02 names Brier score as the proper-scoring-rule single-number summary. Compute it and compare to ECE:

```python
from sklearn.metrics import brier_score_loss
print("Brier:", round(brier_score_loss(labels, scores), 4))
```

**Expected output:**

```
Brier: 0.2411
```

Brier integrates miscalibration with resolution (chapter 02's Murphy decomposition), so it doesn't match ECE numerically — the comparison is "both agree the model's probabilities are far from right." If Brier is ~0.24 on a 50%-prevalence problem (a trivial predictor would score `0.25`), the model is barely better than predicting the base rate in squared-error terms; the reliability failure from Steps 1–2 is the main reason.

---

## Step 5 — the score-histogram companion

Chapter 02: *"Always plot the histogram of scores as a companion. A reliability diagram with beautiful bin averages that all live in `[0, 0.05]` and `[0.95, 1.0]` is a very different story than one whose scores are spread across `[0, 1]`."*

Count items in each fixed-width bin:

| fixed bin | `n_bin` | fraction of items |
|---:|---:|---:|
| 0 | 1 | 0.10 |
| 1 | 1 | 0.10 |
| 2 | 0 | 0.00 |
| 3 | 2 | 0.20 |
| 4 | 6 | 0.60 |

60% of items pile into the last bin. A reader who sees four reliability points at `(0.10, 0), (0.22, 0), (0.76, 0.5), (0.91, 0.67)` and no histogram does not know that 60% of the decisions ride on the single rightmost point — and that is where this classifier is most wrong (gap `≈ 0.25`). The histogram is what makes that visible.

Write one sentence in your notes: *for this dataset, if you had to publish a single ECE number on a dashboard, would you pick fixed-width or quantile, and why?* A defensible answer names the quantile ECE as more stable to bin-count choice and less dominated by the lone dense bin, while noting that the quantile diagram is harder to read directly because the bin widths are irregular.

---

## Step 6 — what the module-01 companion would say

Chapter 02 ends its calibration-report checklist with "per-slice calibration — flag slices with ECE more than 2× the aggregate." Simulate that at miniature scale: split the 10 items by score (first 5 vs. last 5 — a stand-in for a "low-score-slice" vs. "high-score-slice" axis).

By the quantile table from Step 2:

- **Low-score half (Q0 + Q1):** gaps `0.160, 0.260`. Weighted ECE = `0.5·(0.160) + 0.5·(0.260) = 0.210`.
- **High-score half (Q2 + Q3 + Q4):** gaps `0.360, 0.420, 0.040`. Weighted ECE = `(1/3)·(0.360 + 0.420 + 0.040) = 0.273`.

Aggregate quantile ECE was `0.248`. Neither half exceeds `2 × 0.248 = 0.496`, so the chapter-02 "flag the slice" threshold doesn't fire here. But Q3's gap of `0.420` is above that `2×` threshold on its own — a single-bin story that per-slice ECE, averaged over 3 bins, flattens. Granularity of the slice axis matters.

---

## Expected output

By the end of the lab, your notes should contain:

- Two filled-in bin tables (fixed-width 5, quantile 5) with `n_bin`, `mean_score`, `empirical ȳ`, and `|ȳ − p̄|` per bin.
- `ECE_fixed = 0.232`, `MCE_fixed = 0.260`, `ECE_quantile = 0.248`, `MCE_quantile = 0.420`.
- Matching `sklearn.calibration.calibration_curve` output for both strategies.
- `Brier = 0.2411` and a one-sentence note on why it doesn't equal ECE.
- One sentence picking fixed-width vs. quantile for a dashboard summary and the reason.

## Follow-up

- Exercise-02 asks you to productionise the whole workflow — fit Platt, isotonic, and temperature scaling on a calibration split and compare across diagnostics with bootstrap CIs. The `ece_and_mce` helper from Step 3 is a reasonable starting point for that work.
- Chapter 03 names bootstrap CIs on ECE as mandatory before a shipping claim (mod-101 Chapter 4). A natural extension of this lab is to wrap the helper in a bootstrap, resample `(scores, labels)` with replacement, and watch how wide the ECE CI is on `n = 10`. The answer — very wide — is exactly why chapter 02 says "with `n ≤ 5000`, ECE has a bootstrap CI wider than half the score range."
- Lab 02 picks up from this calibration backdrop and asks what *threshold* you should ship once you have (or do not have) calibrated probabilities.
