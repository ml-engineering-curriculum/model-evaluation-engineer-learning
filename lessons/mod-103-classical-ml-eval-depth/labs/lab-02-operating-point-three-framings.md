# Lab 02 — Operating Point Selection: Three Framings on 10 Items

**Estimated duration:** 60 minutes.
**Covers:** chapter 04 (operating point selection under cost asymmetry).
**Format:** guided calculator-level session. You enumerate every confusion matrix on a 10-item classifier, pick an operating point three ways — expected-utility, Neyman–Pearson, and fixed-budget — and see on numbers you can hold in your head how the choice moves with the cost ratio. No open-ended writing; the point is to feel the "the default 0.5 is almost never right" claim from chapter 04 with the whole threshold space visible.

## Prerequisites

- Chapter 04 read and understood.
- Lab 01 completed (you need to be comfortable with per-item score tables).
- Python 3.10+ with `numpy` and `scikit-learn` installed.

## Objective

By the end of the lab you will:

1. Have built the full confusion-matrix table for a 10-item classifier — one row per distinct operating region — and verified it against `sklearn.metrics.precision_recall_curve`.
2. Have picked the expected-utility operating point under a stated cost matrix and compared the empirical minimum to the Bayes-optimal closed form.
3. Have picked the Neyman–Pearson operating point under an FPR constraint and the fixed-budget operating point under a `k`-cap.
4. Have run a sensitivity sweep on the cost ratio and observed how `t*` moves (and where it snaps to plateaus on small data).
5. Be able to state, in one sentence, why "we shipped at `0.5` because it was the default" is a specific, checkable failure mode rather than a stylistic preference.

This lab deliberately does *not* ask you to bootstrap CIs on the chosen threshold, run per-slice operating points, or build a cost-story memo (all exercise-03). It is a tight computation over the 11 distinct confusion matrices of a toy classifier so you can see the whole decision landscape.

---

## The toy classifier

Ten items, sorted ascending by score. Paste into your REPL verbatim.

```python
import numpy as np
scores = np.array([0.05, 0.12, 0.25, 0.33, 0.40, 0.55, 0.62, 0.74, 0.86, 0.92])
labels = np.array([0,    0,    1,    0,    1,    0,    1,    1,    1,    1   ])
```

Prevalence is `6 / 10 = 0.60`. Treat the scores as *approximately* probabilistic — we are going to compute the Bayes-optimal threshold from the cost matrix and then check whether the empirical minimum agrees.

**Checkpoint:** `labels.sum() == 6` and `labels[scores >= 0.5].sum() == 5` (five of six positives land above `0.5`).

---

## Step 1 — the confusion-matrix enumeration

For a monotone classifier, the confusion matrix changes only when the threshold crosses one of the 10 observed scores. That gives at most `n + 1 = 11` distinct regions. Build the table by hand.

Rule: at threshold `t`, predict positive iff `score ≥ t`. As `t` sweeps from `+∞` down to `0`, each new score "crosses" the threshold and flips from predicted-negative to predicted-positive.

| region | includes `score ∈` | `TP` | `FP` | `FN` | `TN` | precision | recall (TPR) | FPR |
|---:|---|---:|---:|---:|---:|---:|---:|---:|
| 0 | `t > 0.92`           | 0 | 0 | 6 | 4 | — | 0.000 | 0.000 |
| 1 | `0.86 < t ≤ 0.92`    | 1 | 0 | 5 | 4 | 1.000 | 0.167 | 0.000 |
| 2 | `0.74 < t ≤ 0.86`    | 2 | 0 | 4 | 4 | 1.000 | 0.333 | 0.000 |
| 3 | `0.62 < t ≤ 0.74`    | 3 | 0 | 3 | 4 | 1.000 | 0.500 | 0.000 |
| 4 | `0.55 < t ≤ 0.62`    | 4 | 0 | 2 | 4 | 1.000 | 0.667 | 0.000 |
| 5 | `0.40 < t ≤ 0.55`    | 4 | 1 | 2 | 3 | 0.800 | 0.667 | 0.250 |
| 6 | `0.33 < t ≤ 0.40`    | 5 | 1 | 1 | 3 | 0.833 | 0.833 | 0.250 |
| 7 | `0.25 < t ≤ 0.33`    | 5 | 2 | 1 | 2 | 0.714 | 0.833 | 0.500 |
| 8 | `0.12 < t ≤ 0.25`    | 6 | 2 | 0 | 2 | 0.750 | 1.000 | 0.500 |
| 9 | `0.05 < t ≤ 0.12`    | 6 | 3 | 0 | 1 | 0.667 | 1.000 | 0.750 |
| 10 | `t ≤ 0.05`          | 6 | 4 | 0 | 0 | 0.600 | 1.000 | 1.000 |

How to read a row: in region 6, pick any `t ∈ (0.33, 0.40]` — e.g. `t = 0.35` — and compute confusion-matrix counts; they are the same anywhere in the region. By convention we report the lower endpoint-plus-ε as the "chosen threshold" when we land in a region (so `t = 0.34` for region 6, `t = 0.13` for region 8, etc.).

**Checkpoint:** verify the three invariants that chapter 04 relies on.

1. Each row has `TP + FP + FN + TN = 10`.
2. `TP + FN` is constant across rows (it equals `6`, the number of positives).
3. `TP` and `FP` are monotone non-increasing as `t` increases (crossing a positive-labeled score removes a TP; crossing a negative-labeled score removes a FP).

If any row fails these invariants, re-label the crossed score for that transition — the usual slip is assigning a label to the wrong score in Step 0.

Now verify with `sklearn.metrics.precision_recall_curve`:

```python
from sklearn.metrics import precision_recall_curve, roc_curve

precision, recall, thr_pr = precision_recall_curve(labels, scores)
fpr, tpr, thr_roc = roc_curve(labels, scores)
for t, p, r in zip(thr_pr, precision, recall):
    print(f"t={t:.4f}  precision={p:.4f}  recall={r:.4f}")
```

The library returns one row per threshold change; the numbers match the `precision` and `recall` columns of your table (sklearn drops the `t → 0` region and adds a sentinel row at the end for the full-positive point, so expect one fewer row than your 11).

---

## Step 2 — expected-utility selection with `c_FP = 1`, `c_FN = 4`

Chapter 04's closed form for a well-calibrated classifier:

```
t* = c_FP / (c_FP + c_FN) = 1 / (1 + 4) = 0.2
```

So the Bayes-optimal threshold is `0.2`, which lives in **region 8** (`0.12 < t ≤ 0.25`). Confusion matrix there: `TP=6, FP=2, FN=0, TN=2`. Expected cost per item: `(1·2 + 4·0) / 10 = 0.20`.

Now verify empirically. Compute `cost = c_FP · FP + c_FN · FN` on every row of your table:

| region | `t` | `FP` | `FN` | `cost = FP + 4·FN` |
|---:|---:|---:|---:|---:|
| 0 | 0.95 | 0 | 6 | 24 |
| 1 | 0.90 | 0 | 5 | 20 |
| 2 | 0.80 | 0 | 4 | 16 |
| 3 | 0.70 | 0 | 3 | 12 |
| 4 | 0.58 | 0 | 2 | 8 |
| 5 | 0.50 | 1 | 2 | 9 |
| 6 | 0.35 | 1 | 1 | 5 |
| 7 | 0.30 | 2 | 1 | 6 |
| 8 | **0.20** | 2 | 0 | **2** |
| 9 | 0.10 | 3 | 0 | 3 |
| 10 | 0.00 | 4 | 0 | 4 |

Minimum cost is **2**, at **region 8**. The Bayes-optimal closed-form `t* = 0.2` lands in region 8. Agreement between the closed form and the empirical minimum is the best evidence you have that the scores are behaving probabilistically on this data — chapter 04's "the closed form is why calibration matters" working out in practice.

**Checkpoint:** verify the cost-at-`t = 0.5` (region 5, the `scikit-learn` default) is `9`, 4.5× the minimum cost of `2`. Shipping at `0.5` on this data would cost **4.5× more** than shipping at `0.2`. That is the concrete content of chapter 04's "the 0.5 default is almost never right."

---

## Step 3 — Neyman–Pearson under `FPR ≤ 0.25`

The constraint: false-positive rate on true negatives no more than `0.25` (at most 1 FP across 4 negatives). Maximize TPR subject to the constraint.

Scan your table's FPR column:

- Regions 0–4: `FPR = 0` ✓. Max TPR among these is `0.667` (region 4).
- Regions 5–6: `FPR = 0.250` ✓ (exactly at the boundary). TPR is `0.667` (region 5) and `0.833` (region 6). Max is `0.833` in region 6.
- Regions 7–10: `FPR ≥ 0.5` ✗.

So the Neyman–Pearson operating point under `FPR ≤ 0.25` is **region 6** (`0.33 < t ≤ 0.40`), threshold reported as `0.34`, achieving `TPR = 0.833` and `FPR = 0.250`.

**Checkpoint:** verify that this threshold is *different* from the expected-utility choice (`0.20`). Neyman–Pearson and expected utility answer different questions; chapter 04 calls out that they will usually agree only when the constraint and the cost ratio encode the same business trade-off, which they rarely do.

Compute both in Python to confirm:

```python
def pick_np(y_true, y_score, fpr_max):
    fpr, tpr, thr = roc_curve(y_true, y_score)
    ok = fpr <= fpr_max
    if not ok.any():
        raise ValueError("no threshold meets constraint")
    best = int(np.argmax(tpr[ok]))
    idx = np.flatnonzero(ok)[best]
    return float(thr[idx]), float(fpr[idx]), float(tpr[idx])

print("NP (FPR<=0.25):", pick_np(labels, scores, 0.25))
```

**Expected output (threshold value depends on sklearn's reporting convention; the TPR and FPR must match the table):**

```
NP (FPR<=0.25): (0.4, 0.25, 0.8333333333333334)
```

`sklearn.metrics.roc_curve` reports the threshold as the upper edge of the region (here `0.40`); treat the chosen operating point as "any `t ∈ (0.33, 0.40]`." Document which convention your pipeline uses — it matters if a reader re-runs predictions at exactly `t = 0.40`.

---

## Step 4 — fixed budget, `k = 3` positive predictions per day

The team can review 3 items; pick the threshold that yields exactly 3 positive predictions, which is the top-3 by score.

Top 3 scores: `0.92, 0.86, 0.74` — items 10, 9, 8. Their labels are `1, 1, 1`.

From the table, "exactly 3 positives" is **region 3** (`0.62 < t ≤ 0.74`). Threshold reported as `0.70`. Confusion matrix: `TP=3, FP=0, FN=3, TN=4`. Precision `1.000`, recall `0.500`.

Chapter 04: *"Report the threshold, the expected precision at that budget (i.e. the fraction of the `k` selected items that will be true positives), and how the budget-vs-precision curve looks in the neighborhood."* For `k = 2` (region 2), precision is still `1.0`; for `k = 4` (region 4), precision is `1.0` and recall rises to `0.667`; for `k = 5` (region 6), precision drops to `0.833`. The reviewer can trade budget for recall along that curve.

**Checkpoint:** the three framings produce three *different* operating points on the same data:

| framing | region | threshold | precision | recall | FPR |
|---|---:|---:|---:|---:|---:|
| expected utility (`c_FN/c_FP = 4`) | 8 | 0.20 | 0.750 | 1.000 | 0.500 |
| Neyman–Pearson (`FPR ≤ 0.25`) | 6 | 0.34 | 0.833 | 0.833 | 0.250 |
| fixed budget (`k = 3`) | 3 | 0.70 | 1.000 | 0.500 | 0.000 |

Each framing answers a different business question. Chapter 04's "report the framing" rule is the point of this comparison: without naming which of these three you did, a reader cannot tell whether `0.70` is a wise operating point or just a convenient number.

---

## Step 5 — sensitivity sweep on the cost ratio

Chapter 04: *"Small perturbations of the cost ratio and how much `t*` moves. If a 10% change in `c_FN / c_FP` moves the threshold by an order of magnitude, the operating point is fragile and the business should know."*

Sweep the ratio and fill in the "region of the empirical minimum" column:

| `c_FN / c_FP` | Bayes-optimal `t*` (formula) | empirical min-cost region |
|---:|---:|---|
| 0.1 | `10 / 11 ≈ 0.909` | region 4 (`0.55 < t ≤ 0.62`), cost `= 2` |
| 0.5 | `2 / 3 ≈ 0.667` | region 4, cost `= 2` |
| 1 | `0.500` | *tied* between regions 4, 6, and 8 — all cost `= 2` |
| 2 | `1 / 3 ≈ 0.333` | region 8 (`0.12 < t ≤ 0.25`), cost `= 2` |
| 4 | `0.200` | region 8, cost `= 2` |
| 10 | `1 / 11 ≈ 0.091` | region 8, cost `= 2` |

Verify at least one row by hand before trusting the whole column. For `ratio = 0.5`, `cost = 2·FP + FN` per row:

- Region 3: `0 + 3 = 3`.
- Region 4: `0 + 2 = 2`. ← min.
- Region 5: `2 + 2 = 4`.
- Region 6: `2 + 1 = 3`.
- Region 8: `4 + 0 = 4`.

So at `ratio = 0.5`, min cost is `2` in region 4. ✓

**What this shows.** The Bayes-optimal `t*` moves smoothly from `0.91` to `0.09` as the cost ratio grows from `0.1` to `10`. The *empirical* minimum snaps between three plateaus (regions 4, 6, 8) and tolerates big ratio changes without moving. On small-`n` data the operating point is often "more stable than the formula suggests" because the finite data gives you only a handful of achievable confusion matrices. That stability is a mixed blessing:

- **Good news.** Your chosen threshold is robust to small cost-ratio perturbations. A sensitivity-report line "`t*` is stable across `ratio ∈ [2, 10]`" is strong defensible evidence.
- **Bad news.** The Bayes-optimal closed form is giving you a *continuous* recommendation that a discretized minimum cannot honor. If a product reviewer asks "what if the cost ratio were `3.5`?" the closed form says "`t* ≈ 0.22`" but your table says "still region 8, nothing changes" — and those are not the same claim.

Write one sentence in your notes: *for this classifier and this ratio range, is the operating point fragile or robust, and what does your answer imply about the number of eval items you would want before shipping?*

---

## Step 6 — the `0.5` default, made specific

The scikit-learn convention `model.predict(X)` uses threshold `0.5`. From your table, threshold `0.5` is in **region 5**: `TP=4, FP=1, FN=2, TN=3`. Precision `0.800`, recall `0.667`, FPR `0.250`.

Compute the cost at `t = 0.5` for each ratio in Step 5:

| `c_FN / c_FP` | cost at `t = 0.5` (region 5) | cost at empirical min | ratio |
|---:|---:|---:|---:|
| 0.1 | `10 + 2 = 12` | 2 (region 4) | 6× |
| 0.5 | `2 + 2 = 4` | 2 (region 4) | 2× |
| 1 | `1 + 2 = 3` | 2 | 1.5× |
| 2 | `1 + 4 = 5` | 2 (region 8) | 2.5× |
| 4 | `1 + 8 = 9` | 2 (region 8) | 4.5× |
| 10 | `1 + 20 = 21` | 2 (region 8) | 10.5× |

On this data, shipping at `0.5` costs anywhere from `1.5×` to `10.5×` the minimum, depending on the ratio. Chapter 04: *"Never ship a classifier at `0.5` because it was the default."* The specific thing being named is that a threshold chosen without the cost framing is systematically off, and the magnitude of "off" grows with the asymmetry.

---

## Expected output

By the end of the lab, your notes should contain:

- The 11-row confusion-matrix enumeration table, verified against `precision_recall_curve`.
- Three chosen operating points — one per framing — with their thresholds, confusion matrices, and a one-sentence note on which business question each answers.
- The sensitivity sweep table with the empirical-min column filled in for six cost ratios.
- The cost-at-`0.5` comparison showing the multiplier vs. the empirical min.
- A one-sentence fragile-or-robust verdict on the operating point for this data.

## Follow-up

- Exercise-03 asks you to run the full three-framing analysis on a realistic cost story with bootstrap CIs on the chosen threshold, a per-slice operating-point section, and a shipping memo. The enumeration pattern in Step 1 is the computational kernel of `choose_threshold_expected_cost` from chapter 04 — reuse it.
- Chapters 2–3 argue the closed-form `t*` is meaningful only on calibrated scores. A natural extension of this lab is to miscalibrate the scores (e.g., raise each score to the `0.5` power so the model is systematically overconfident) and rerun Step 2 — you should see the empirical minimum drift away from the closed-form `0.2` prediction.
- Lab 03 picks up where this ends: once the threshold is chosen, fairness measurement asks whether the per-group confusion matrices at that threshold are tolerable — and whether they can be made tolerable at all without per-group thresholds.
