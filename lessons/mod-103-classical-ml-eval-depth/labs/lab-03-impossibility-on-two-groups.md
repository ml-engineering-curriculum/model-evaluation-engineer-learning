# Lab 03 — The Impossibility Trade-off on Two Groups

**Estimated duration:** 60 minutes.
**Covers:** chapters 05 (fairness metrics) and 06 (impossibility and tooling), with a side pass through chapter 04 (operating points).
**Format:** guided calculator-level session. You compute demographic parity, equalized odds, equal opportunity, and predictive parity by hand on a 20-item two-group classifier at three different thresholds, and watch the Chouldechova trade-off move. No open-ended writing; the point is to feel the "when base rates differ, pick which definition to break" result from chapter 06 on numbers you can hold in your head.

## Prerequisites

- Chapters 05 and 06 read and understood.
- Labs 01 and 02 completed — you need to be comfortable with per-item score tables and confusion matrices.
- Python 3.10+ with `numpy` installed. `fairlearn` is optional for the Step 6 cross-check (`pip install fairlearn`).

## Objective

By the end of the lab you will:

1. Have computed per-group confusion matrices and the standard fairness metrics by hand for a 20-item classifier with two sensitive-attribute values and markedly different base rates.
2. Have observed that moving the global threshold reduces some fairness gaps while widening others — the chapter-06 trade-off, visible as numbers on a 3×3 table.
3. Have identified, by direct calculation, that the base rates differ (the Chouldechova precondition), and named which pair of fairness definitions cannot be simultaneously satisfied at every threshold you tried.
4. Be able to state, in one sentence, why "the model satisfies fairness" is not a well-formed claim without a named primary metric.

This lab deliberately does *not* ask you to run the full Fairlearn / Aequitas pipeline, fit a mitigator, run an intersectional analysis, or write a legal-review memo (all exercise-04). It is a tight computation on a two-group toy dataset where the impossibility is visible on paper.

---

## The two-group classifier

Twenty items, 10 per group. Group `A` has a positive base rate of `0.3`; group `B` has a positive base rate of `0.7`. The scores roughly rank each group's positives above its negatives but with some noise. Paste into your REPL verbatim.

```python
import numpy as np

# Group A: base rate 0.30 (3 positives in 10)
scores_A = np.array([0.05, 0.10, 0.20, 0.30, 0.40, 0.45, 0.55, 0.60, 0.75, 0.90])
labels_A = np.array([0,    0,    0,    0,    0,    0,    1,    0,    1,    1   ])

# Group B: base rate 0.70 (7 positives in 10)
scores_B = np.array([0.15, 0.25, 0.35, 0.40, 0.50, 0.65, 0.70, 0.80, 0.85, 0.95])
labels_B = np.array([0,    0,    1,    0,    1,    1,    1,    1,    1,    1   ])

scores = np.concatenate([scores_A, scores_B])
labels = np.concatenate([labels_A, labels_B])
group  = np.array(["A"] * 10 + ["B"] * 10)
```

**Checkpoint:** `labels_A.sum() == 3` and `labels_B.sum() == 7`. The group-specific base rates are `0.30` and `0.70` — they *differ by 0.4*, which is exactly the precondition chapter 06's Chouldechova theorem needs to force a trade-off.

---

## Step 1 — the group confusion matrices at `t = 0.5`

Threshold `t = 0.5` is where the scikit-learn default `predict()` lives. Compute, for each group, `TP, FP, FN, TN` at this threshold.

Group `A` at `t = 0.5`: predict positive for scores `≥ 0.5` → `{0.55, 0.60, 0.75, 0.90}` → 4 items with labels `{1, 0, 1, 1}`.

- `TP_A = 3` (scores 0.55, 0.75, 0.90; all labeled 1).
- `FP_A = 1` (score 0.60, labeled 0).
- Items below threshold: `{0.05, 0.10, 0.20, 0.30, 0.40, 0.45}` all labeled 0 → `TN_A = 6`, `FN_A = 0`.

Group `B` at `t = 0.5`: predict positive for `{0.50, 0.65, 0.70, 0.80, 0.85, 0.95}` → 6 items with labels `{1, 1, 1, 1, 1, 1}`.

- `TP_B = 6`.
- `FP_B = 0`.
- Below threshold: `{0.15, 0.25, 0.35, 0.40}` with labels `{0, 0, 1, 0}` → `TN_B = 3`, `FN_B = 1` (score 0.35, labeled 1).

| group | `TP` | `FP` | `FN` | `TN` | `n_pos` | `n_neg` |
|---|---:|---:|---:|---:|---:|---:|
| A | 3 | 1 | 0 | 6 | 3 | 7 |
| B | 6 | 0 | 1 | 3 | 7 | 3 |

**Checkpoint:** verify `TP + FP + FN + TN == 10` per group; verify `TP + FN == n_pos` per group. If either fails, re-check the label of each score you crossed.

---

## Step 2 — the five fairness metrics at `t = 0.5`

From chapter 05's three-by-three table, compute each metric per group:

| metric | formula | group A | group B | gap `|A − B|` |
|---|---|---:|---:|---:|
| selection rate | `(TP + FP) / n` | `4 / 10 = 0.400` | `6 / 10 = 0.600` | **0.200** |
| TPR (recall) | `TP / (TP + FN)` | `3 / 3 = 1.000` | `6 / 7 ≈ 0.857` | **0.143** |
| FPR | `FP / (FP + TN)` | `1 / 7 ≈ 0.143` | `0 / 3 = 0.000` | **0.143** |
| PPV (precision) | `TP / (TP + FP)` | `3 / 4 = 0.750` | `6 / 6 = 1.000` | **0.250** |
| accuracy | `(TP + TN) / n` | `9 / 10 = 0.900` | `9 / 10 = 0.900` | 0.000 |

Now the chapter-05 disparity summaries:

- **Demographic parity difference** = `|selection_A − selection_B| = 0.200`.
- **Demographic parity ratio** = `min / max = 0.400 / 0.600 ≈ 0.667`. This **fails the four-fifths rule** (EEOC 80% guideline) by a wide margin.
- **Equalized odds difference** = `max(|TPR_A − TPR_B|, |FPR_A − FPR_B|) = max(0.143, 0.143) = 0.143`.
- **Equal opportunity difference** = `|TPR_A − TPR_B| = 0.143`.
- **Predictive parity gap** = `|PPV_A − PPV_B| = 0.250`.

**Checkpoint:** before moving on, note that *every* disparity is non-zero. No single-metric framing lets you say "the model is fair here" without first naming which metric you mean. Accuracy is *equal* across groups (both 0.900) — a classic chapter-05 trap: "equal accuracy" does not imply any of the standard fairness definitions.

---

## Step 3 — the Chouldechova precondition

Chapter 06's impossibility theorem says: when `P(Y = 1 | A = a)` differs across groups `a`, a classifier cannot simultaneously satisfy predictive parity, equal FPR, and equal FNR — except in the trivial cases (perfect classifier, identical base rates).

- `P(Y = 1 | A) = 3/10 = 0.30`.
- `P(Y = 1 | B) = 7/10 = 0.70`.
- Base-rate gap: `0.40`. Not identical; not even close.

So the trade-off applies. Good. The next step is to see it on numbers.

Note: `FNR = 1 − TPR`, so "equal FNR" and "equal TPR" are the same constraint in opposite framing. Equal opportunity (equal TPR) is the same as equal FNR; equalized odds is the conjunction of equal TPR and equal FPR.

---

## Step 4 — try three thresholds, watch the gaps move

Repeat the Step 1–2 computations at `t = 0.3` and `t = 0.7` to see how the fairness gaps respond to the operating-point choice.

### `t = 0.3`

Group `A`: predict positive for `{0.30, 0.40, 0.45, 0.55, 0.60, 0.75, 0.90}` → wait — sklearn's `>=` convention includes `0.30`. Let me be careful: `score >= 0.3` catches `{0.30, 0.40, 0.45, 0.55, 0.60, 0.75, 0.90}` → 7 items, labels `{0, 0, 0, 1, 0, 1, 1}`.

- `TP_A = 3`, `FP_A = 4`, `FN_A = 0`, `TN_A = 3`.

Group `B`: `score >= 0.3` catches `{0.35, 0.40, 0.50, 0.65, 0.70, 0.80, 0.85, 0.95}` → 8 items, labels `{1, 0, 1, 1, 1, 1, 1, 1}`.

- `TP_B = 7`, `FP_B = 1`, `FN_B = 0`, `TN_B = 2`.

| metric | group A | group B | gap |
|---|---:|---:|---:|
| selection rate | 0.700 | 0.800 | 0.100 |
| TPR | 1.000 | 1.000 | 0.000 |
| FPR | 4/7 ≈ 0.571 | 1/3 ≈ 0.333 | 0.238 |
| PPV | 3/7 ≈ 0.429 | 7/8 = 0.875 | **0.446** |
| accuracy | 0.600 | 0.900 | 0.300 |

### `t = 0.7`

Group `A`: `score >= 0.7` catches `{0.75, 0.90}` → labels `{1, 1}`.

- `TP_A = 2`, `FP_A = 0`, `FN_A = 1`, `TN_A = 7`.

Group `B`: `score >= 0.7` catches `{0.70, 0.80, 0.85, 0.95}` → labels `{1, 1, 1, 1}`.

- `TP_B = 4`, `FP_B = 0`, `FN_B = 3`, `TN_B = 3`.

| metric | group A | group B | gap |
|---|---:|---:|---:|
| selection rate | 0.200 | 0.400 | 0.200 |
| TPR | 2/3 ≈ 0.667 | 4/7 ≈ 0.571 | 0.095 |
| FPR | 0.000 | 0.000 | 0.000 |
| PPV | 1.000 | 1.000 | 0.000 |
| accuracy | 0.900 | 0.700 | 0.200 |

### Side-by-side

| metric | `t = 0.3` gap | `t = 0.5` gap | `t = 0.7` gap |
|---|---:|---:|---:|
| demographic parity | 0.100 | 0.200 | 0.200 |
| equal opportunity (TPR) | 0.000 | 0.143 | 0.095 |
| equalized odds (max of TPR, FPR) | 0.238 | 0.143 | 0.095 |
| predictive parity (PPV) | **0.446** | 0.250 | **0.000** |
| accuracy | 0.300 | 0.000 | 0.200 |

**Checkpoint:** read across the table before continuing. Three observations:

1. At `t = 0.3`, equal opportunity is *perfectly* satisfied (both groups' TPR is 1.0 — everyone who should be flagged is flagged) but predictive parity collapses (PPV_A = 0.43 vs. PPV_B = 0.88 — a flagged A-item is a coin flip; a flagged B-item is almost certainly a true positive).
2. At `t = 0.7`, predictive parity is perfectly satisfied (both PPVs are 1.0 — nobody is wrongly flagged) but equal opportunity breaks (TPR_A = 0.67 vs. TPR_B = 0.57).
3. At `t = 0.5`, every gap is non-zero; the trade-off is split.

This is Chouldechova's theorem on paper. On these base-rate-divergent groups, you can get *at most two of the three* among {PPV, FPR, FNR} to be exactly equal — and the three thresholds we tried each break a different one.

---

## Step 5 — verify with Fairlearn (optional but recommended)

If you installed `fairlearn`:

```python
from fairlearn.metrics import (
    MetricFrame, selection_rate, true_positive_rate, false_positive_rate,
    demographic_parity_difference, equalized_odds_difference,
)
from sklearn.metrics import precision_score, accuracy_score

for t in [0.3, 0.5, 0.7]:
    y_pred = (scores >= t).astype(int)
    metrics = {
        "selection_rate": selection_rate,
        "tpr": true_positive_rate,
        "fpr": false_positive_rate,
        "ppv": lambda y_true, y_pred: precision_score(y_true, y_pred, zero_division=0),
        "accuracy": accuracy_score,
    }
    frame = MetricFrame(metrics=metrics, y_true=labels, y_pred=y_pred,
                        sensitive_features=group)
    print(f"\n--- t = {t} ---")
    print(frame.by_group.round(3))
    print(f"DP diff:  {demographic_parity_difference(labels, y_pred, sensitive_features=group):.3f}")
    print(f"EO diff:  {equalized_odds_difference(labels, y_pred, sensitive_features=group):.3f}")
```

**Expected output (per-group tables match your Step 1, 2, 4 calculations to 3 decimals; the summaries match the gap columns in the side-by-side table). For `t = 0.5`:**

```
--- t = 0.5 ---
   selection_rate    tpr    fpr   ppv  accuracy
A             0.4  1.000  0.143  0.75       0.9
B             0.6  0.857  0.000  1.00       0.9
DP diff:  0.200
EO diff:  0.143
```

**Checkpoint:** every Fairlearn number matches your by-hand number to three decimals. If any disagrees, you either used a different sklearn version that handles `zero_division` differently, or a cell count is off — re-check the specific group / threshold cell.

Note what Fairlearn's `equalized_odds_difference` returns: the maximum of the TPR and FPR gaps, matching chapter 05's "single-number summary" definition.

---

## Step 6 — what a defensible report would say

Chapter 06: *"A defensible report acknowledges the choice explicitly. 'We chose predictive parity because [reason]; we measured the resulting FPR disparity and it was [X], which we accept because [reason].' The alternative — pretending there was no choice — is what allowed both sides in the COMPAS debate to talk past each other for years."*

Write a short sketch (3–5 lines) in your notes picking one of the three thresholds as the "primary" operating point and naming:

1. **Primary fairness metric.** Which of {demographic parity, equal opportunity, predictive parity, equalized odds, calibration-within-groups} did you optimize? Justify from the *scenario* — resource allocation (equal opportunity / DP), screening (equal FPR), score-as-probability (calibration within groups).
2. **What you traded.** List the gap(s) on the other definitions and the numeric value at your chosen threshold.
3. **The named owner.** For a toy classifier this is fictional ("the fraud-triage team lead") — the point is that the slot exists on your checklist.

A one-line example at `t = 0.7`: *"Primary metric: predictive parity (gap 0.000). Accepted trade: equal-opportunity gap 0.095 (A catches 67% of positives vs. B at 57%). Owner: Review Queue lead. Follow-up: investigate whether the TPR gap reflects a genuine base-rate difference or a scoring-model difference."*

The point is not which trade-off you pick. The point is that writing it down *is* the audit; chapter 06 explicitly contrasts this with the failure mode of silently shipping whichever threshold the pipeline defaulted to.

---

## Step 7 — the base-rate attribution

Chapter 06's last caveat: *"Fairness disparities that trace directly to legitimate base-rate differences are a different problem from disparities the model created; the report should decompose the disparity into 'base-rate-attributable' vs. 'model-attributable' wherever possible."*

A quick toy-scale demonstration. Compare at `t = 0.5`:

- Demographic parity gap: 0.200.
- If the model simply flagged *every* item (threshold `t = 0`), selection rates would be `1.0` and `1.0` and DP gap would be `0`.
- If the model instead flagged the ideal fraction (exactly the base rate — flagging `3/10` of group A and `7/10` of group B as positive, perfectly ordered), DP gap would still be `|0.30 − 0.70| = 0.400`.

So on these base-rate-divergent groups, a *perfect* classifier would produce a DP gap of `0.400` — *larger* than what our imperfect classifier produces at `t = 0.5`. That is the "base-rate-attributable" portion. If you reduce the DP gap below the base-rate gap, you can only do it by misclassifying — flagging B-negatives or dropping A-positives. Chapter 05's "demographic parity is not appropriate when base rates genuinely differ" claim lands here: optimizing DP below the base-rate gap is *buying parity with error*.

**Checkpoint:** write one sentence answering: *for which of the five fairness definitions is 'base-rate-attributable vs. model-attributable' a meaningful decomposition, and for which is it not?* A reasonable answer names demographic parity as the clearest "base-rate-attributable" case (because it ignores `Y`), and equal opportunity / equalized odds / predictive parity / calibration-within-groups as definitions that *already condition on `Y` or `Ŷ`* and thus are not directly sensitive to the aggregate base-rate difference.

---

## Expected output

By the end of the lab, your notes should contain:

- Two per-group confusion-matrix tables at `t = 0.5`.
- A five-metric per-group table with all four non-zero gaps calculated.
- The three-threshold side-by-side gap table showing the trade-off move.
- A matching Fairlearn `MetricFrame.by_group` printout for at least one threshold.
- A 3–5-line "primary metric and trade accepted" sketch for one chosen threshold.
- A one-sentence base-rate-attribution note on which definitions are and aren't amenable to the decomposition.

## Follow-up

- Exercise-04 asks you to run the full audit end-to-end — AUDIT_SCOPE memo, Fairlearn + Aequitas cross-check, intersectional analysis, impossibility-trade-off memo, with a dataset (UCI Adult, COMPAS, HMDA) where the base-rate divergence and the protected-attribute measurement error are both real. The by-hand mechanics from Steps 1–4 are the computational kernel; swap in a real `y_true`, `y_pred`, `A` triple and the formulas do not change.
- Chapter 06 names mitigation (reweighting, in-processing with `ExponentiatedGradient`, post-processing with `ThresholdOptimizer`) as downstream of measurement. A natural extension of this lab is to compute per-group thresholds that *exactly* equalize some metric — e.g. find `t_A` and `t_B` such that `TPR_A(t_A) = TPR_B(t_B)` — and observe which other definition breaks worse than before, and which jurisdictions would disallow using the protected attribute in the decision function at all.
- The three-lab arc of this module — ECE by hand (Lab 01), operating-point selection (Lab 02), fairness impossibility (Lab 03) — tracks the chapter sequence from calibration to decision to fairness. Together they produce the mental model the exercises will stretch across a realistic dataset.
