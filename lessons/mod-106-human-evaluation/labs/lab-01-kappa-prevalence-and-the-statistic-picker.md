# Lab 01 — κ, Prevalence, and the Statistic Picker

**Estimated duration:** 60 minutes.
**Covers:** chapter 04 end-to-end (the three-plus-one statistics, the κ paradox on skewed distributions, the picker table), with a side pass through chapter 01 (the "diagnostic, not the metric" framing of inter-annotator agreement).
**Format:** guided calculator-level session. You are given four tiny canned label sets — a 90/10 skewed binary pair, an ordinal 5-point pair, a 3-rater categorical with one annotator skipping items, and a 2-rater pairwise-with-tie set — and you walk each through the Chapter-04 picker: pick the statistic, compute it with the correct library call, then read the number against observed agreement to spot the κ paradox and the ordinal weighting gap. No annotators, no judges — just Python and a REPL.

## Prerequisites

- Chapter 04 read and understood; Chapter 01's "four objects" section skimmed so the "scorer and aggregator" wording is familiar.
- Python 3.10+ with `numpy`, `scikit-learn`, `statsmodels`, and the `krippendorff` package installed (`pip install numpy scikit-learn statsmodels krippendorff`). No model or annotator pool required — every label is canned.
- A plain-text scratch space (a notebook or a Python REPL) for intermediate arithmetic.

## Objective

By the end of the lab you will:

1. Have applied the Chapter-04 picker table to four labelling shapes and justified each choice against the picker's row conditions.
2. Have computed each statistic with the library the picker names, next to raw percent agreement on the same data.
3. Have seen the κ paradox concretely — on the skewed binary set, high observed agreement produces κ near zero — and be able to state what the number means for the labels' shippability.
4. Have seen the unweighted-vs-weighted κ gap on an ordinal set and stated the one-sentence reading of that gap.
5. Have computed Krippendorff's α on a 3-rater matrix with one annotator's items missing, and verified that `nan`-handling drops only the missing cells rather than the whole item.

This lab deliberately does *not* ask you to implement any of the statistics from scratch (exercise-02 does that end-to-end against library baselines), to recruit annotators (exercise-01 covers that), or to run adjudication over the disagreements (exercise-03). It is a tight drill on *picking* the right statistic per shape and *reading* the resulting number honestly, which is the Chapter-04 skill the rest of the module turns on.

---

## The four slices

Four canned label sets, each engineered to exhibit one pattern from the chapter. Copy the whole block into your REPL.

```python
import numpy as np
from sklearn.metrics import cohen_kappa_score, confusion_matrix, accuracy_score
from statsmodels.stats.inter_rater import fleiss_kappa, aggregate_raters
import krippendorff

# ---------------------------------------------------------------------
# Slice 1 — two annotators, binary, severely skewed (Chapter 04 kappa
# paradox worked example: 90/10 marginals on both sides, ~82% observed
# agreement, κ near zero).
# Labels: 0 = minority_class, 1 = majority_class.
# ---------------------------------------------------------------------
SLICE_1_A = (
    [1] * 81     # both annotators agree "majority" on 81 items
  + [0] * 1      # both agree "minority" on 1 item
  + [1] * 9      # A says majority, B says minority on 9 items
  + [0] * 9      # A says minority, B says majority on 9 items
)
SLICE_1_B = (
    [1] * 81
  + [0] * 1
  + [0] * 9
  + [1] * 9
)

# ---------------------------------------------------------------------
# Slice 2 — two annotators, ordinal 1–5. Most disagreements are one
# anchor apart; a handful are three-plus apart. Unweighted and
# quadratic-weighted κ should disagree materially.
# ---------------------------------------------------------------------
SLICE_2_A = [5,5,4,4,4,3,3,3,2,2,2,1,1,  5,4,3,2,1,  5,5,4,3,2,1,  4,3,2,1,5]
SLICE_2_B = [5,4,4,3,4,3,2,3,2,3,2,1,2,  4,3,2,1,2,  5,4,4,3,2,1,  3,3,3,1,1]

# ---------------------------------------------------------------------
# Slice 3 — three annotators, categorical, one item left unlabelled by
# annotator C (missing data). Fleiss' κ would refuse (fixed-N-per-item
# assumption); Krippendorff's α handles the missing cell cleanly.
# Labels: "pos" / "neu" / "neg".
# ---------------------------------------------------------------------
SLICE_3 = {
    # item_id: (A_label, B_label, C_label_or_None)
    "i1":  ("pos", "pos", "pos"),
    "i2":  ("pos", "pos", "neu"),
    "i3":  ("neu", "neu", "neu"),
    "i4":  ("neu", "neg", "neg"),
    "i5":  ("neg", "neg", "neg"),
    "i6":  ("pos", "neu", "pos"),
    "i7":  ("neg", "neg", None),      # <-- C skipped
    "i8":  ("neu", "neu", "neu"),
    "i9":  ("pos", "pos", "pos"),
    "i10": ("neg", "neu", "neg"),
}

# ---------------------------------------------------------------------
# Slice 4 — two annotators, pairwise-with-tie (A / B / tie), with
# ground-truth adjudicated labels available (pretend a third rater
# produced them). This is the shape Chapter-04's picker routes to
# "accuracy vs. adjudicated + κ if tie rate meaningful."
# ---------------------------------------------------------------------
#                       id     ann_1   ann_2   adjudicated
SLICE_4 = [
    ("p01", "A",   "A",   "A"),
    ("p02", "A",   "tie", "A"),
    ("p03", "B",   "B",   "B"),
    ("p04", "tie", "A",   "tie"),
    ("p05", "B",   "B",   "B"),
    ("p06", "A",   "B",   "tie"),
    ("p07", "tie", "tie", "tie"),
    ("p08", "B",   "tie", "B"),
    ("p09", "A",   "A",   "A"),
    ("p10", "B",   "A",   "B"),
    ("p11", "tie", "B",   "B"),
    ("p12", "A",   "A",   "A"),
]
```

**Checkpoint:** read the Slice-1 construction before computing anything. 81 + 1 + 9 + 9 = 100 items. Observed agreement = (81 + 1) / 100 = 82%. Both annotators' marginal distributions are `{1: 90, 0: 10}` (81 + 9 ones and 1 + 9 zeros per side). Under independence, chance agreement is `0.9 * 0.9 + 0.1 * 0.1 = 0.82`. So observed agreement sits *exactly* at the 82% chance floor. That is the κ-paradox shape from Chapter 04's worked example: "82% observed agreement on a 90/10 skewed task produces κ = 0: you got exactly what chance would give you."

---

## Step 1 — apply the picker, out loud

For each slice, write down which row of the Chapter-04 picker table it matches and which statistic the picker prescribes. Do this before computing anything. The exercise of justifying the pick in writing is the part that transfers.

Expected picks (compare against yours after writing them):

| Slice | Shape                                                           | Statistic                            | Library call                                                   |
| ----- | --------------------------------------------------------------- | ------------------------------------ | -------------------------------------------------------------- |
| 1     | 2 raters, binary categorical, complete, severely skewed         | Cohen's κ + observed agreement       | `cohen_kappa_score(a, b)` + `accuracy_score(a, b)`             |
| 2     | 2 raters, ordinal 1–5, complete                                 | Weighted κ (quadratic) + unweighted  | `cohen_kappa_score(a, b, weights="quadratic")` and plain      |
| 3     | 3 raters, categorical, 1 missing label (varying N per item)     | Krippendorff's α (nominal)           | `krippendorff.alpha(reliability_data=..., level_of_measurement="nominal")` |
| 4     | 2 raters, pairwise-with-tie, with adjudicated ground truth      | Accuracy vs. adjudicated + Cohen's κ | `accuracy_score(ann, adjudicated)` + `cohen_kappa_score(a, b)` |

The chapter is explicit that Fleiss' κ is *not* the right tool for Slice 3 because it requires a fixed number of raters per item; the missing cell on item `i7` violates that. Krippendorff's α is the general-case statistic the picker names for "≥ 3 raters, varying N per item OR missing labels, categorical."

**Checkpoint:** if you picked Fleiss' κ for Slice 3, re-read the row in the picker table and the paragraph that follows ("Fleiss' κ … requires a *fixed number* of raters per item"). The point of this step is to internalise the distinction — Fleiss and α are not interchangeable.

---

## Step 2 — Slice 1, the κ paradox

Compute observed agreement and Cohen's κ side by side.

```python
a1 = SLICE_1_A
b1 = SLICE_1_B
agree_1 = accuracy_score(a1, b1)
kappa_1 = cohen_kappa_score(a1, b1)
print(f"Slice 1: n = {len(a1)}, observed_agreement = {agree_1:.3f}, cohen_kappa = {kappa_1:.3f}")

# Cross-check with Krippendorff's α (nominal), which Chapter 04 says to
# report alongside κ on skewed distributions.
rel_1 = np.array([a1, b1], dtype=object)
alpha_1 = krippendorff.alpha(reliability_data=rel_1, level_of_measurement="nominal")
print(f"Slice 1: krippendorff_alpha_nominal = {alpha_1:.3f}")
```

**Expected output (your numbers should match to three decimals; α may drift by ±0.01 across library versions due to the small-sample correction):**

```
Slice 1: n = 100, observed_agreement = 0.820, cohen_kappa = 0.000
Slice 1: krippendorff_alpha_nominal ≈ -0.005
```

**Checkpoint:** 82% observed agreement, κ = 0.00, α essentially zero. The chapter's exact wording: "82% observed agreement on a 90/10 skewed task produces κ = 0: you got exactly what chance would give you." Reporting "annotators agreed on 82% of items" without κ or α would materially mislead a downstream reader into thinking the labels are reliable. This is the Chapter-04 rule in action: on skewed distributions, report both κ and α (or κ and observed agreement) as a cross-check.

Write the one-sentence diagnostic now, in your notes: "Observed agreement (82%) sits *at* the chance-agreement floor for a 90/10 label distribution; chance-corrected κ = 0.00 (α ≈ 0.00 as cross-check) shows the labels carry no information above random labelling under these marginals — a worked instance of the Chapter-04 κ paradox."

---

## Step 3 — Slice 2, unweighted vs. weighted κ on an ordinal scale

```python
a2 = SLICE_2_A
b2 = SLICE_2_B
agree_2 = accuracy_score(a2, b2)
kappa_2_unw = cohen_kappa_score(a2, b2)
kappa_2_q = cohen_kappa_score(a2, b2, weights="quadratic")
kappa_2_l = cohen_kappa_score(a2, b2, weights="linear")

print(f"Slice 2: n = {len(a2)}, observed_agreement = {agree_2:.3f}")
print(f"  unweighted κ      = {kappa_2_unw:.3f}")
print(f"  linear-weighted κ = {kappa_2_l:.3f}")
print(f"  quadratic-wtd κ   = {kappa_2_q:.3f}")

cm_2 = confusion_matrix(a2, b2, labels=[1, 2, 3, 4, 5])
print("confusion matrix (rows = A, cols = B):")
print(cm_2)
```

**Expected shape of the output (the exact κ values depend on your library version; run the code to produce them and then verify the three properties below):**

```
Slice 2: n = 30, observed_agreement ≈ 0.50
  unweighted κ      ≈ 0.3–0.4
  linear-weighted κ ≈ 0.5–0.6
  quadratic-wtd κ   ≈ 0.6–0.7
confusion matrix (rows = A, cols = B):
<a 5x5 matrix whose off-diagonal mass is concentrated one cell from the diagonal, with a handful of entries two-or-more cells away>
```

**Checkpoint — three properties to verify from your actual output:**

1. `quadratic_weighted_κ > linear_weighted_κ > unweighted_κ` (strict inequalities). The chapter: "Weighted κ with quadratic weights is *always* at least as high as unweighted κ for the same data — the weighting is being generous to near-misses." Linear sits between because it penalises one-step disagreements more than quadratic does and far disagreements less.
2. The confusion matrix's off-diagonal mass is concentrated one cell from the diagonal, with a smaller handful of multi-step cells (the engineered-in three-and-four-step disagreements). That is the "mostly near-misses" pattern.
3. The gap between unweighted and quadratic-weighted κ is non-trivial — at least `0.2`. That gap, combined with the confusion-matrix read, is the Chapter-04-prescribed evidence that quadratic weighting is doing real work on this ordinal scale.

Write the one-sentence diagnostic: "On an ordinal 1–5 scale with 30 items, unweighted κ (the lower number from your output) treats a one-step and a four-step disagreement as equivalent; quadratic-weighted κ (the higher number) is the Chapter-04-prescribed statistic for the ordinal shape, and the confusion matrix confirms that most off-diagonal mass sits one cell from the diagonal so the weighting is justified."

---

## Step 4 — Slice 3, Krippendorff's α with missing data

Fleiss' κ first, to see what happens — the chapter says it requires fixed N per item, and the concrete failure mode is worth seeing.

```python
# The naive attempt: strip item i7 so every item has three raters, then
# run Fleiss'. This works but it throws away the one annotator's labels
# on i7 — exactly the "list-wise deletion" waste Krippendorff's α avoids.
items_full = [(a, b, c) for (a, b, c) in SLICE_3.values() if c is not None]
cats_full = [list(x) for x in items_full]
counts_full, _ = aggregate_raters(cats_full)
kappa_fleiss_dropped = fleiss_kappa(counts_full)
print(f"Fleiss' κ (dropped i7 wholesale): {kappa_fleiss_dropped:.3f}")

# Krippendorff's α with the missing cell as np.nan: nothing dropped.
# The reliability_data matrix is (raters x items). Code strings to ints
# so numpy can hold NaN alongside them.
MAP = {"pos": 0, "neu": 1, "neg": 2}

def to_row(rater_idx):
    out = []
    for item_id, (a, b, c) in SLICE_3.items():
        label = (a, b, c)[rater_idx]
        out.append(np.nan if label is None else MAP[label])
    return out

rel_3 = np.array([to_row(0), to_row(1), to_row(2)], dtype=float)
alpha_nominal = krippendorff.alpha(reliability_data=rel_3, level_of_measurement="nominal")
print(f"Krippendorff's α (nominal, i7's A and B kept): {alpha_nominal:.3f}")
```

**Expected shape of the output (exact κ and α depend on your library version; run and verify):**

```
Fleiss' κ (dropped i7 wholesale): ≈ 0.55–0.65
Krippendorff's α (nominal, i7's A and B kept): ≈ 0.60–0.70
```

**Checkpoint — two properties to verify:**

1. The two numbers are *close* but *not identical*. Chapter 04: "Nominal α with two raters and no missing data equals Cohen's κ up to a small-sample correction." With three raters and one missing cell, nominal α and Fleiss' κ (after list-wise deletion) land in the same neighborhood; small differences come from α retaining the i7 evidence and from the small-sample correction.
2. Fleiss' κ *can* produce a number on this slice — but only after you list-wise-dropped item `i7`, discarding annotators A's and B's agreeing `"neg"` labels. That is the shape the chapter names when it says α "cleanly handles missing data" where κ needs "pairs of complete labels." If you tried to feed the raw matrix with a missing cell into `fleiss_kappa`, it would refuse or produce nonsense; α absorbs the `np.nan` cleanly.

Write the one-sentence diagnostic (fill in the two numbers from your actual output): "On a 10-item, 3-rater categorical slice with one missing cell, Krippendorff's α (nominal) = <your α> versus Fleiss' κ (list-wise drop) = <your κ>; α is the Chapter-04-prescribed statistic for the shape because Fleiss' κ silently discards the agreeing labels on the missing-rater item, violating the chapter's 'keep every bit of evidence' discipline."

---

## Step 5 — Slice 4, pairwise-with-tie

The picker routes this shape to "accuracy vs. adjudicated + Cohen's κ if the tie rate is meaningful." Compute both annotators' accuracy against the adjudicated label, their pairwise κ, and inspect the tie rate.

```python
ann_1 = [r[1] for r in SLICE_4]
ann_2 = [r[2] for r in SLICE_4]
adjud = [r[3] for r in SLICE_4]

acc_1 = accuracy_score(ann_1, adjud)
acc_2 = accuracy_score(ann_2, adjud)
kappa_pair = cohen_kappa_score(ann_1, ann_2)
tie_rate_ann1 = sum(1 for v in ann_1 if v == "tie") / len(ann_1)
tie_rate_ann2 = sum(1 for v in ann_2 if v == "tie") / len(ann_2)
tie_rate_adj  = sum(1 for v in adjud if v == "tie") / len(adjud)

print(f"Slice 4: n = {len(SLICE_4)}")
print(f"  ann_1 accuracy vs. adjudicated = {acc_1:.3f}")
print(f"  ann_2 accuracy vs. adjudicated = {acc_2:.3f}")
print(f"  ann_1 vs. ann_2 cohen_kappa    = {kappa_pair:.3f}")
print(f"  tie rate: ann_1 = {tie_rate_ann1:.2f}, ann_2 = {tie_rate_ann2:.2f}, adj = {tie_rate_adj:.2f}")
```

**Expected output (hand-verifiable from the slice above — the counts are small enough to walk row by row):**

```
Slice 4: n = 12
  ann_1 accuracy vs. adjudicated = 0.833     # 10 of 12 items match adjudicated
  ann_2 accuracy vs. adjudicated = 0.583     # 7 of 12 items match adjudicated
  ann_1 vs. ann_2 cohen_kappa    ≈ 0.23      # "fair" on Landis–Koch
  tie rate: ann_1 = 0.25, ann_2 = 0.25, adj = 0.25
```

**Checkpoint:** the picker was right to pair accuracy with κ here. Accuracy gives you per-annotator skill against the ground-truth adjudicated column (`ann_1` at 83%, `ann_2` at 58%); κ gives you pairwise agreement (≈ 0.23 — "fair" on the Landis–Koch scale) adjusted for the ~25% chance mass on the `tie` label. Reporting only accuracy would hide that the two annotators disagree substantially on items the adjudicator resolved as `tie`; reporting only κ would hide the big asymmetry between the two annotators (`ann_1` is systematically closer to the adjudicator than `ann_2` is). The pairwise-with-tie shape wants both.

Walk a couple of specific rows to feel the pattern. `p06`: `ann_1 = A, ann_2 = B, adjudicated = tie`. Both annotators were wrong in opposite directions; the κ contribution counts the pair as a disagreement and the accuracy counts both as misses. `p04`: `ann_1 = tie, ann_2 = A, adjudicated = tie`. `ann_1` matches the adjudicator; `ann_2` does not; κ counts the pair as a disagreement again. These are the items that drive the accuracy asymmetry without affecting the raw-agreement headline.

Write the one-sentence diagnostic: "On a 12-item pairwise-with-tie slice with adjudicated ground truth, `ann_1` (83% accuracy) substantially outperforms `ann_2` (58%), and pairwise κ ≈ 0.23 reflects that the two annotators disagree on half the items — including most of the tie-adjudicated ones, which Chapter 03 names as the shape's hardest cell."

---

## Step 6 — write the four-line picker report

At the bottom of your notes, write a four-line summary — one line per slice — in the shape a reviewer would accept as "we picked the right statistic and read it honestly":

- Slice 1 (2 raters, binary, 90/10 skew, n=100): κ ≈ 0.00, α ≈ 0.00, observed agreement = 82%. κ paradox — observed agreement sits *at* the chance floor; labels are not shippable as ground truth.
- Slice 2 (2 raters, ordinal 1–5, n=30): quadratic-weighted κ > unweighted κ by ≥ 0.2, with off-diagonal mass concentrated adjacent to the diagonal in the confusion matrix. Quadratic weighting is the correct statistic for the ordinal scale.
- Slice 3 (3 raters, nominal, 1 missing cell, n=10): Krippendorff's α (nominal) and Fleiss' κ (list-wise drop) land within a few hundredths of each other, but only α preserves the two raters' agreeing labels on the missing-rater item. α is the correct statistic for the missing-data shape.
- Slice 4 (2 raters, pairwise-with-tie, adjudicated, n=12): `ann_1` accuracy = 83%, `ann_2` accuracy = 58%, pairwise κ ≈ 0.23. The accuracy + κ pair is the Chapter-04-prescribed reporting for pairwise-with-tie shapes against adjudicated ground truth — neither number alone would have surfaced the ann_1-vs-ann_2 asymmetry *and* the tie-disagreement pattern together.

**Checkpoint:** every line names the shape, the statistic (with the library behind it), the number, and a one-sentence reading. That is the minimum a reviewer needs; anything shorter is the Chapter-04 anti-pattern of reporting a bare κ.

---

## Expected output

By the end of the lab, your notes should contain:

- A written picker-row justification for each of the four slices.
- The raw library outputs (κ = 0.00 and α ≈ 0.00 on Slice 1; the inequality `quadratic_weighted_κ > unweighted_κ` by at least `0.2` on Slice 2; α and Fleiss' κ within a few hundredths on Slice 3; `ann_1` accuracy ≈ 0.83, `ann_2` accuracy ≈ 0.58, pairwise κ ≈ 0.23 on Slice 4).
- Four one-sentence diagnostics using Chapter-04 vocabulary (κ paradox on skew, unweighted-vs-weighted gap on ordinal, α vs. Fleiss on missing data, accuracy + κ on pairwise-with-tie).
- The four-line picker report from Step 6.

## Follow-up

- **Exercise-02** productionises this whole workflow — implements each statistic from scratch against the library baseline, applies it to a real multi-annotator label set with bootstrap CIs and per-slice breakdowns, and produces a named disagreement-modes section. The picker drills you just ran are the shape of the "which statistic do I report" decision at the top of every exercise-02 slice.
- **Lab-02** picks up where this one stops: given a two-annotator pilot label CSV, you walk the top disagreements item by item and produce the Chapter-03 revision changelog that moves a guideline from v0 to v1. The κ number is the diagnostic; the changelog is the action.
- **Chapter 05** closes the loop: once you can pick and compute the right statistic, the adjudication protocol and the gold-set rotation are what keep the number meaningful as production runs for months rather than one calibration round.
