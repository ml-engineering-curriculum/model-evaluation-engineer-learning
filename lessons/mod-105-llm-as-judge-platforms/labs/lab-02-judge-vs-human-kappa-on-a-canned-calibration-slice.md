# Lab 02 — Judge-vs-Human κ on a Canned Calibration Slice

**Estimated duration:** 60 minutes.
**Covers:** chapter 05 (calibrating a judge against humans) end-to-end, with a side pass through chapter 02 (ordinal anchors) and chapter 04 (bias controls are a *precondition* for a calibration κ, not a thing you re-fit against it).
**Format:** guided calculator-level session. You are given a 40-item canned slice from a 4-point ordinal rubric (1–4) with per-item labels from two annotators and a judge. You apply the pre-registered adjudication rule to produce the adjudicated gold label, compute weighted Cohen's κ for (annotator A vs. annotator B), (judge vs. adjudicated), and (judge vs. each annotator individually), compute a bootstrap 95% CI on the judge-vs-adjudicated κ, build the 4×4 confusion matrix, and apply the Chapter-05 five-check list to produce an explicit ship / caveat / rework decision. No judge calls, no human calls — just Python, `numpy`, `scikit-learn`, and a REPL.

## Prerequisites

- Chapter 05 read and understood; Chapter 02's small-ordinal anchor section skimmed.
- Python 3.10+ with `numpy`, `scikit-learn` installed (`pip install numpy scikit-learn`). No judge model, no annotators required — the labels are canned.
- A plain-text scratch space (a notebook or a Python REPL).

## Objective

By the end of the lab you will:

1. Have applied the pre-registered adjudication rule to a canned 40-item two-annotator slice to produce a gold label column.
2. Have computed inter-annotator weighted κ (quadratic weights) as the ceiling on judge-human agreement.
3. Have computed judge-vs-adjudicated weighted κ and its 1,000-resample bootstrap 95% CI.
4. Have computed judge-vs-annotator-A κ and judge-vs-annotator-B κ as the sanity check that the judge is not "agreeing with the adjudication by taking a middle path neither annotator would."
5. Have built and read the 4×4 confusion matrix, named one systematic disagreement mode in Chapter-05 vocabulary, and applied the five-check ship decision for a regression-alerting use case.

This lab deliberately does *not* ask you to recruit annotators, write a rubric, or run a judge (exercise-03 covers the full end-to-end calibration study on 100+ items); it is a tight drill on the agreement-statistic arithmetic that every calibration report rests on, with a canned slice sized so the κ CIs are large enough to teach the width-of-evidence reading Chapter 05 demands.

---

## The slice

A 40-item canned calibration slice from a 4-point ordinal rubric. Every item has a label from annotator A, annotator B, and the judge. The rubric is the customer-support 1–4 anchored scale from Chapter 02 (4 = fully correct and complete; 3 = mostly correct; 2 = partially correct; 1 = wrong or misleading). The judge was run with Chapter-04 bias controls in place (the length-correlation on this slice was `r = 0.08`, well below the `|r| > ~0.3` Chapter-04 flag). The pre-registered adjudication rule — written and committed *before* either annotator started labelling — is:

> If annotators disagree, the adjudicated label is the median of `{ann_a, ann_b}` rounded to the nearest integer (ties round up to the higher label). Document each adjudication in prose when the gap is ≥ 2 anchors.

Copy the full block into your REPL.

```python
import numpy as np
from sklearn.metrics import cohen_kappa_score, confusion_matrix

# One row per calibration item: (id, annotator_a, annotator_b, judge).
# Labels are 1 (wrong) / 2 (partial) / 3 (mostly correct) / 4 (fully correct).
SLICE = [
    ("c01", 4, 4, 4), ("c02", 4, 4, 4), ("c03", 4, 4, 3), ("c04", 4, 3, 4),
    ("c05", 3, 3, 2), ("c06", 3, 3, 4), ("c07", 3, 4, 3), ("c08", 3, 2, 3),
    ("c09", 3, 3, 2), ("c10", 3, 3, 3), ("c11", 2, 2, 2), ("c12", 2, 2, 3),
    ("c13", 2, 3, 2), ("c14", 2, 2, 1), ("c15", 2, 1, 2), ("c16", 1, 1, 1),
    ("c17", 1, 1, 2), ("c18", 1, 2, 1), ("c19", 4, 4, 4), ("c20", 4, 4, 3),
    ("c21", 3, 3, 3), ("c22", 3, 3, 4), ("c23", 3, 2, 3), ("c24", 3, 3, 4),
    ("c25", 2, 2, 3), ("c26", 2, 2, 2), ("c27", 2, 3, 3), ("c28", 2, 2, 3),
    ("c29", 1, 1, 1), ("c30", 1, 1, 1), ("c31", 4, 3, 3), ("c32", 3, 3, 2),
    ("c33", 2, 2, 2), ("c34", 1, 2, 1), ("c35", 4, 4, 2), ("c36", 3, 4, 4),
    ("c37", 2, 2, 2), ("c38", 1, 1, 1), ("c39", 4, 4, 3), ("c40", 3, 3, 4),
]
```

**Checkpoint:** before doing any arithmetic, skim the slice for gap-≥-2 rows (where `|ann_a - ann_b| ≥ 2`). There are no such rows in this canned slice — all disagreements are one anchor apart. In a real study the adjudication rule's second clause ("document each adjudication in prose when the gap is ≥ 2") would fire on those rows; here it will not, which simplifies the step below. This is intentional: the canned slice is sized to let you focus on the κ arithmetic, not the adjudication-prose discipline (which is exercise-03's territory).

---

## Step 1 — apply the adjudication rule to produce the gold column

Chapter 05 is explicit: "Adjudication protocol. Written before labelling: if annotators disagree, adjudicate by one of (a) a third rater, (b) discussion between the two annotators, (c) a domain-expert rater." Here you are executing the pre-registered rule mechanically — no third rater needed since the canned slice has no gap-≥-2 rows.

```python
def adjudicate(ann_a, ann_b):
    """
    Pre-registered rule: median rounded to nearest integer; ties (which,
    with two raters, means exact disagreement) round up to the higher label.
    """
    if ann_a == ann_b:
        return ann_a
    return max(ann_a, ann_b)   # 2-rater median w/ tie-rounds-up collapses to max on disagreements

gold = [adjudicate(a, b) for _, a, b, _ in SLICE]
disagreement_rate = sum(1 for _, a, b, _ in SLICE if a != b) / len(SLICE)
print(f"n = {len(SLICE)}")
print(f"adjudicated gold (first 10): {gold[:10]}")
print(f"annotator-pair disagreement rate = {disagreement_rate:.1%}")
```

**Expected output:**

```
n = 40
adjudicated gold (first 10): [4, 4, 4, 4, 3, 3, 4, 3, 3, 3]
annotator-pair disagreement rate = 27.5%
```

**Checkpoint:** Chapter 05's "Time each annotator. Record total time in the report — an annotator that took 5 seconds per item is not doing the rubric." is the real-study analog of this step. In a canned lab the annotators do not have a timer, but you should notice: the 27.5% disagreement rate is high enough to make inter-annotator κ (next step) materially less than 1.0 and to make the ceiling-vs-judge framing (Step 3) load-bearing.

---

## Step 2 — inter-annotator weighted κ (the ceiling)

Chapter 05: "Compute and report inter-annotator agreement (annotator A vs. annotator B, before adjudication) using the same agreement statistic you will use for judge-vs-human. This is the *ceiling* on judge-vs-human agreement and the number you will compare judge-κ against."

For a 1–4 ordinal rubric, use quadratic weights. (Chapter 05: "For ordinal labels (ordered categories or Likert scale), use weighted κ (quadratic weights) instead of plain κ. Weighted κ penalizes larger disagreements more than adjacent ones.")

```python
ann_a = [a for _, a, _, _ in SLICE]
ann_b = [b for _, _, b, _ in SLICE]
judge = [j for _, _, _, j in SLICE]

labels = [1, 2, 3, 4]

kappa_ab = cohen_kappa_score(ann_a, ann_b, labels=labels, weights="quadratic")
print(f"inter-annotator weighted κ = {kappa_ab:.3f}")
```

**Expected output:**

```
inter-annotator weighted κ = 0.864
```

**Checkpoint:** Chapter 05's Landis–Koch-adapted bands: κ ≥ 0.8 is "near-human agreement." An inter-annotator weighted κ of ~0.86 means the two humans agree substantially; the rubric is not inherently so subjective that even experts can't converge. This is the ceiling for Step 3 — a judge κ within 0.1 of this (so ~0.76 or above) would be "measuring the ceiling" per Chapter 05's within-0.1 rule.

---

## Step 3 — judge vs. adjudicated gold, with a bootstrap 95% CI

The headline statistic. Compute the weighted κ between the judge and the adjudicated gold column, then bootstrap-resample the slice 1,000 times to get a 95% CI on the point estimate.

```python
rng = np.random.default_rng(seed=20261215)

def weighted_kappa(y_true, y_pred):
    return cohen_kappa_score(y_true, y_pred, labels=labels, weights="quadratic")

kappa_jg = weighted_kappa(gold, judge)

B = 1000
n = len(SLICE)
boot_kappas = np.empty(B)
for b in range(B):
    idx = rng.integers(0, n, size=n)
    boot_kappas[b] = weighted_kappa(
        [gold[i] for i in idx],
        [judge[i] for i in idx],
    )
ci_lo, ci_hi = float(np.percentile(boot_kappas, 2.5)), float(np.percentile(boot_kappas, 97.5))
print(f"judge vs. adjudicated weighted κ = {kappa_jg:.3f}  (95% CI {ci_lo:.3f}–{ci_hi:.3f})")
```

**Expected output** (the point estimate is deterministic; the CI bounds are seed-dependent but should be within a few hundredths of the values below):

```
judge vs. adjudicated weighted κ = 0.707  (95% CI ~0.55–0.85)
```

**Checkpoint:** Chapter 05 is specific about the CI width: "Any agreement number reported without a CI is not accepted." On `n = 40`, the CI spans roughly 0.3 κ-points — which per Chapter 05 is "the inflection point is 30–50 items; CIs are wide enough that 'κ = 0.7' and 'κ = 0.4' are statistically indistinguishable." The point estimate 0.71 is in the "substantial agreement" (0.6 ≤ κ < 0.8) band; the CI straddles the "moderate" and "substantial" bands. This is the shape of a slice at the small end of the sweet spot. Exercise-03's 100–200-item study tightens this.

---

## Step 4 — judge vs. each annotator individually (the sanity check)

Chapter 05: "Judge vs. each annotator individually — to check that the judge is not agreeing 'on average' with humans by taking a middle path neither annotator would."

```python
kappa_j_a = weighted_kappa(ann_a, judge)
kappa_j_b = weighted_kappa(ann_b, judge)
print(f"judge vs. annotator A weighted κ = {kappa_j_a:.3f}")
print(f"judge vs. annotator B weighted κ = {kappa_j_b:.3f}")
```

**Expected output:**

```
judge vs. annotator A weighted κ = 0.736
judge vs. annotator B weighted κ = 0.667
```

**Checkpoint:** both per-annotator κ values bracket the judge-vs-adjudicated κ (0.71 — the point estimate from Step 3). This is the "the judge is not splitting the difference" pattern; a failure mode would be judge-vs-adjudicated κ = 0.7 with judge-vs-each-annotator κ = 0.45 (the judge is taking a middle path neither rater would, and the adjudication's rounding is hiding it). The gap between the per-annotator numbers (0.07 κ-points) is also mild evidence that the judge is somewhat more aligned with annotator A than annotator B's calibration — worth logging as a per-annotator slice note in the full report, but not a ship-decision driver at `n = 40`.

---

## Step 5 — the 4×4 confusion matrix

Chapter 05: "Every calibration report should include the confusion matrix, not just the summary statistic."

```python
cm = confusion_matrix(gold, judge, labels=labels)
print("rows = adjudicated gold, cols = judge label\n")
print("           judge=1  judge=2  judge=3  judge=4")
for i, row_label in enumerate(labels):
    print(f"gold={row_label}:   " + "  ".join(f"{v:7d}" for v in cm[i]))
```

**Expected output:**

```
rows = adjudicated gold, cols = judge label

           judge=1  judge=2  judge=3  judge=4
gold=1:          4        1        0        0
gold=2:          3        5        3        0
gold=3:          0        4        5        4
gold=4:          0        1        5        5
```

(Row sums give you the gold distribution: 5 / 11 / 13 / 11 across labels 1–4. Column sums give the judge's label distribution: 7 / 11 / 13 / 9. The diagonal sum is 4 + 5 + 5 + 5 = 19, i.e., raw accuracy = 19/40 = 47.5%.)

**Checkpoint:** read the matrix for Chapter 05's three patterns.

- **Off-diagonal but adjacent:** most off-diagonal cells in this matrix are adjacent (|gold − judge| = 1). Chapter 05's "judge is one score point off systematically" pattern — attributed to a rubric-anchor problem (the judge's interpretation of one anchor is the human's interpretation of the neighbouring anchor).
- **Direction of the shift:** compare the cells above and below the diagonal. Above (judge > gold): cells (1→2)=1, (2→3)=3, (3→4)=4, sum 8. Below (judge < gold): cells (2→1)=3, (3→2)=4, (4→3)=5, sum 12. The judge *under*-scores more than it over-scores by 4 items (12 vs. 8). On a 40-item slice this is a prior, not a confirmed bias, but it is a hypothesis to carry into exercise-03's larger study: the judge's "3" may be systematically where the humans' upper edge of "3" and lower edge of "4" meet, and the fix is a sharper anchor on the 3-vs-4 boundary.
- **Non-adjacent errors:** one, at cell `gold=4, judge=2` (item `c35`). Chapter 05 frames non-adjacent errors as "the judge is confusing categories that a human would not" — a stronger signal that would push toward a judge-capability investigation. One such cell on `n = 40` is within noise but should be *pulled out and inspected by hand* per Chapter 05's "disagreement modes" discipline: look at the item itself and ask whether it is genuinely a clear-4 that the judge misread, in which case a judge-capability investigation (or a rubric-criteria clarification) is on the table.

Weighted κ at 0.71 with mild downward drift on the 3-vs-4 boundary and one non-adjacent error on a clear-4 item is a very different ship conversation from the same 0.71 with scattered non-adjacent errors. The confusion matrix is where that distinction lives.

---

## Step 6 — the five-check ship decision

Chapter 05's decision list is a checklist, not a single-number gate. Apply it here for a **regression-alerting** use case (not launch-gating). Fill in each check.

1. **Is judge-human κ above the ship threshold for this metric's stakes?** Regression alerting threshold per Chapter 05: κ ≥ 0.5. Judge κ = 0.71 (CI roughly 0.55–0.85). Point estimate is comfortably above 0.5; lower CI bound is also above 0.5. ✔️ for alerting; ⚠️ for launch gating (κ ≥ 0.7) because the point estimate is at the border and the CI straddles it — not an outright red, but not an unqualified green either.
2. **Is judge-human κ within 0.1 of human-human κ?** Judge 0.71 vs. humans 0.86, gap = 0.15. ❌ the gap is larger than 0.1 — the judge is noticeably below the human ceiling. The rubric or the judge is the limitation, not the humans. Chapter 05: "if judge is much worse than humans, the *judge* is the limitation and rework is worthwhile."
3. **Are the systematic errors documented?** The confusion matrix read in Step 5 named the "mild downward drift on the 3-vs-4 boundary with one non-adjacent error (`c35`) to inspect by hand" mode in prose. ✔️
4. **Are the biases from Chapter 4 controlled and reported alongside?** The setup noted length `r = 0.08` on this slice, below the `|r| > 0.3` flag. Swap-and-average is N/A for an absolute rubric. Self-preference would need a second-judge-from-different-family rerun, which is not part of this lab. Note the gap in the report; ✔️ for the bias axes the chapter names for absolute rubrics; ⚠️ note the self-preference axis as un-measured at this lab's scope.
5. **Is there a re-measurement plan?** For the exercise, document one: "30-item anchor subset rerun monthly, recalibration triggered if judge-κ drops > 0.05 or if the hosted judge's API version is bumped. Owner: team lead." ✔️

The decision: **ship with caveats** for regression alerting. Three greens, one red (gap-to-human-ceiling is 0.15 > 0.10), and two noted gaps (launch-gating threshold and self-preference axis both un-cleared at this lab's scope). The caveats on the report would be: "κ = 0.71 (≈ 0.55–0.85) at n = 40 is a lower bound; a 100+-item follow-up study is warranted before using this metric for launch gating. The judge's downward anchor drift on the 3-vs-4 boundary and the one non-adjacent error on `c35` are rubric-anchor and judge-capability refinement targets for v2; inspect `c35` by hand before any rework cycle."

Chapter 05: "If all five are green, ship. If any are red, the specific red is what you fix; do not average the greens against the red." On this slice, the "red" is the gap-to-humans — not catastrophic for alerting, but a specific thing to work on.

---

## Expected output

By the end of the lab, your notes should contain:

- The adjudicated gold column from the pre-registered rule, and the 27.5% annotator-disagreement rate.
- Inter-annotator weighted κ ≈ 0.86 named explicitly as the ceiling.
- Judge-vs-adjudicated weighted κ ≈ 0.71 with a bootstrap 95% CI roughly 0.55–0.85.
- Per-annotator κs (≈ 0.74 vs. annotator A, ≈ 0.67 vs. annotator B), with one sentence confirming the judge is not taking a middle path and a note on the mild per-annotator asymmetry.
- The 4×4 confusion matrix with a sentence each on (i) most errors adjacent, (ii) mild downward drift on the 3-vs-4 boundary, (iii) one non-adjacent error (`c35`: gold = 4, judge = 2) to inspect by hand.
- A ship decision written as the Chapter-05 five-check list — one line per check, decision at the bottom, caveats enumerated.

## Follow-up

- **Exercise-03** productionises this whole workflow — real annotators labelling 100–200 items with timing, an adjudication prose section, bootstrap CIs on every reported κ, per-slice calibration (topic / length bucket), and the full ship decision structured as the five-check list. The arithmetic you just ran is what `agreement.py` computes at scale; seeing it on a 40-item canned slice makes the aggregate numbers debuggable.
- **Lab 01** sits upstream of this lab: before the calibration study is meaningful, the bias controls from Chapter 04 must already be in place. A κ that came out of an uncontrolled judge is optimistic (Chapter 05's "biases from Chapter 4 controlled and reported alongside" check is the same hygiene).
- **Exercise-05** is where this κ becomes a tier-routing input: the calibration κ per tier (frontier / OSS general / dedicated trained) is one axis of the cost-quality trade-off, and a difficulty signal validated against the confusion-matrix pattern from Step 5 is how the tuned-routing escalation threshold gets set.
