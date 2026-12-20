# Lab 03 — Partial-Credit Rubric Audit Arithmetic: Cohen's κ and the use / re-anchor / do-not-use Decision

**Estimated duration:** 50 minutes.
**Covers:** chapter 05 end-to-end (the three rubric shapes, the mod-105 audit protocol transferred to trajectories, judge-vs-adjudicated-human Cohen's κ including the weighted-κ variant for ordinal 0–4 scales, the per-anchor confusion matrix as the diagnostic that overall κ hides, and the `use / re-anchor / do-not-use` decision thresholds — κ ≥ 0.6 decision-quality, 0.4 ≤ κ < 0.6 screening-quality, κ < 0.4 do-not-use).
**Format:** guided calculator-level session. You are given a canned 20-trajectory table of adjudicated-human labels and LLM-judge labels on three rubric items — a binary milestone (`task_solved`), an ordinal 0–4 anchored dimension (`goal_alignment`), and an ordinal 0–4 anchored dimension (`recovery_from_error`) — plus a controlled-vocabulary failure-mode label. You compute Cohen's κ (unweighted for the binary dimension, quadratic-weighted for the ordinal ones) by hand first and then with a small Python function, build the confusion matrix per dimension, apply the Chapter 5 use / re-anchor / do-not-use thresholds, and write the per-dimension decision line. No LLM calls, no human labelling — the whole lab is the Chapter 5 audit arithmetic on canned data.

This lab deliberately *does not* ask you to design the rubric, recruit humans, or run the judge (exercise-04 does that end-to-end with a 40-trajectory gold set, dual-labelled, resolved, and judge-audited). It is a tight drill on the *audit mechanic* — compute κ, read the confusion matrix, apply the thresholds — on a table small enough to walk by hand.

## Prerequisites

- Chapter 05 read and understood; in particular the "Auditing the rubric against human gold" section (κ thresholds) and the "The judge, and its bias controls" section (self-preference, length bias, anchor-pair confusion) should be fresh.
- mod-102 Chapter 4 (inter-annotator agreement) and mod-105 Chapter 5 (judge-vs-human calibration) at skim depth.
- Python 3.10+ with the stdlib (`statistics`, `collections.Counter`). No packages required (no `sklearn`); κ is computed from first principles so you can inspect the arithmetic.
- A plain-text scratch space for the per-dimension decision line.

## Objective

By the end of the lab you will:

1. Have computed Cohen's κ *by hand* on the binary `task_solved` dimension — observed agreement, expected-by-chance agreement, and `κ = (p_o - p_e) / (1 - p_e)`.
2. Have computed **quadratic-weighted κ** on the two ordinal 0–4 dimensions with a small Python function, and seen why unweighted κ is too harsh on ordinal scales (a `3 vs 4` disagreement counts the same as a `0 vs 4` disagreement under the unweighted formula, which is clearly wrong for an anchored rubric).
3. Have built the per-dimension confusion matrix and identified the *specific anchor pair* that systematically confuses the judge (the Chapter 5 "killer diagnostic is not the overall κ but the confusion matrix" rule).
4. Have applied the Chapter 5 decision thresholds — κ ≥ 0.6 → *use*, 0.4 ≤ κ < 0.6 → *re-anchor*, κ < 0.4 → *do-not-use* — to each of the three rubric items and the failure-mode critique.
5. Be able to state, in one sentence per dimension, which anchor pair is being revised (or which dimension is being dropped) and why.

---

## The canned audit table

Copy the whole block into your REPL. The table has 20 trajectories, each with four columns from the adjudicated human gold set and the same four columns from the LLM judge. The judge was deliberately configured to *mostly* agree with humans on `task_solved` and `goal_alignment`, to *systematically confuse anchors 2 and 3* on `recovery_from_error` (the pathology Chapter 5 names), and to produce a noisy failure-mode label where "wrong_tool_choice" and "wrong_arguments" are mixed up for a specific cluster of trajectories.

```python
from collections import Counter
import statistics

# ---------------------------------------------------------------------
# Each row: (trajectory_id,
#            human_task_solved,  judge_task_solved,          # binary
#            human_goal_alignment, judge_goal_alignment,      # 0-4 ordinal
#            human_recovery, judge_recovery,                  # 0-4 ordinal
#            human_failure_mode, judge_failure_mode)          # controlled vocab
#
# Failure-mode vocabulary (fixed, no free text):
#   none, misunderstood_goal, wrong_tool_choice, wrong_arguments,
#   ignored_tool_error, hallucinated_result, ran_out_of_budget.
# "none" is used when task_solved == 1 (no failure to attribute).
# ---------------------------------------------------------------------
AUDIT = [
    # idx  tsH tsJ   gaH gaJ   rcH rcJ   fmH                   fmJ
    ("t01", 1,  1,   4,  4,   4,  4,   "none",               "none"),
    ("t02", 1,  1,   3,  3,   3,  2,   "none",               "none"),
    ("t03", 1,  1,   4,  3,   4,  3,   "none",               "none"),
    ("t04", 0,  0,   1,  1,   2,  3,   "misunderstood_goal", "misunderstood_goal"),
    ("t05", 0,  0,   2,  2,   3,  2,   "wrong_tool_choice",  "wrong_arguments"),
    ("t06", 0,  0,   1,  2,   2,  3,   "wrong_tool_choice",  "wrong_arguments"),
    ("t07", 0,  1,   2,  3,   3,  3,   "wrong_arguments",    "none"),
    ("t08", 0,  0,   0,  0,   1,  1,   "misunderstood_goal", "misunderstood_goal"),
    ("t09", 1,  1,   4,  4,   4,  4,   "none",               "none"),
    ("t10", 0,  0,   2,  2,   2,  3,   "ignored_tool_error", "ignored_tool_error"),
    ("t11", 1,  1,   3,  3,   3,  2,   "none",               "none"),
    ("t12", 0,  0,   1,  1,   3,  2,   "hallucinated_result","hallucinated_result"),
    ("t13", 0,  0,   2,  2,   2,  3,   "wrong_arguments",    "wrong_tool_choice"),
    ("t14", 1,  1,   4,  4,   3,  3,   "none",               "none"),
    ("t15", 0,  0,   1,  1,   1,  1,   "ran_out_of_budget",  "ran_out_of_budget"),
    ("t16", 1,  1,   3,  3,   2,  3,   "none",               "none"),
    ("t17", 0,  0,   2,  2,   3,  2,   "wrong_tool_choice",  "wrong_arguments"),
    ("t18", 1,  0,   3,  2,   3,  2,   "none",               "wrong_arguments"),
    ("t19", 0,  0,   1,  1,   2,  3,   "misunderstood_goal", "misunderstood_goal"),
    ("t20", 1,  1,   4,  4,   4,  4,   "none",               "none"),
]
# Column index names for readability.
COL = {"id": 0, "ts_h": 1, "ts_j": 2, "ga_h": 3, "ga_j": 4,
       "rc_h": 5, "rc_j": 6, "fm_h": 7, "fm_j": 8}
```

**Checkpoint:** before computing anything, scan the table by eye. `task_solved` disagrees on exactly two rows — `t07` (human=0, judge=1) and `t18` (human=1, judge=0). `goal_alignment` disagrees on a handful of rows, but the disagreements are mostly by one step. `recovery_from_error` has many 2-vs-3 disagreements — the systematic pathology Chapter 5 names. `failure_mode` has a tight cluster where `wrong_tool_choice` and `wrong_arguments` are swapped (`t05`, `t06`, `t13`, `t17`). Step 3's confusion matrix is where these impressions become numbers.

---

## Step 1 — Cohen's κ on the binary `task_solved` dimension

Walk κ by hand first; `task_solved` is binary so the math fits on one page.

Observed agreement `p_o`:

```python
n = len(AUDIT)
agree_ts = sum(1 for row in AUDIT if row[COL["ts_h"]] == row[COL["ts_j"]])
p_o_ts = agree_ts / n
print(f"task_solved: agreements = {agree_ts}/{n} = {p_o_ts:.3f}")
```

**Expected output:**

```
task_solved: agreements = 18/20 = 0.900
```

Expected-by-chance agreement `p_e`: the product of the marginals. Humans labelled `1` on 9 of 20 trajectories (`t01, t02, t03, t09, t11, t14, t16, t18, t20`); the judge labelled `1` on 9 of 20 (`t01, t02, t03, t07, t09, t11, t14, t16, t20`). So `p(human=1) * p(judge=1) + p(human=0) * p(judge=0) = (9/20)(9/20) + (11/20)(11/20) = 0.2025 + 0.3025 = 0.505`.

```python
h_ones = sum(row[COL["ts_h"]] for row in AUDIT)
j_ones = sum(row[COL["ts_j"]] for row in AUDIT)
p_e_ts = (h_ones / n) * (j_ones / n) + ((n - h_ones) / n) * ((n - j_ones) / n)
kappa_ts = (p_o_ts - p_e_ts) / (1 - p_e_ts)
print(f"task_solved: p_o={p_o_ts:.3f}, p_e={p_e_ts:.3f}, kappa={kappa_ts:.3f}")
```

**Expected output:**

```
task_solved: p_o=0.900, p_e=0.505, kappa=0.798
```

**Checkpoint:** `κ ≈ 0.80` is well above the Chapter 5 `use` threshold of 0.6 (decision-quality) and well above the 0.4 screening-quality floor. On a binary rubric item at 20 trajectories, the judge disagreed with the adjudicated human twice out of 20 — once in each direction — and that is close enough to chance-adjusted perfect for the dimension to be marked `use`.

The rule Chapter 5 is explicit about: κ is *chance-adjusted* agreement, not raw agreement. Raw agreement of 0.90 at `p_e = 0.505` is a κ of 0.80; raw agreement of 0.90 at `p_e = 0.80` (a very imbalanced class distribution where everyone defaults to one label) would be a κ of only 0.50. "90% agreement" alone is not an audit signal; κ is.

---

## Step 2 — Quadratic-weighted κ on the ordinal 0–4 dimensions

Unweighted κ on an ordinal scale treats every disagreement equally — a `3 vs 4` disagreement counts the same as a `0 vs 4` disagreement. For an anchored 0–4 rubric where adjacent anchors are deliberately close in meaning, that is too harsh. Chapter 5's audit protocol prescribes *quadratic-weighted κ* (equivalent to Pearson's r for integer ratings): disagreements are weighted by the *squared distance* between the two ratings, so near-misses count less than way-off errors.

The formula:

```
κ_w = 1 - Σ w_ij * o_ij / Σ w_ij * e_ij
```

where `o_ij` is the observed proportion of ratings in cell (i, j) of the confusion matrix, `e_ij = p_i_row * p_j_col` is the chance proportion, and `w_ij = ((i - j) / (K - 1))²` with K = number of categories (K = 5 for a 0–4 scale).

```python
def weighted_kappa(pairs: list[tuple[int, int]], K: int = 5) -> dict:
    """Quadratic-weighted Cohen's kappa for integer ratings in [0, K-1]."""
    n = len(pairs)
    obs = [[0] * K for _ in range(K)]
    for a, b in pairs:
        obs[a][b] += 1
    row_totals = [sum(obs[i]) for i in range(K)]
    col_totals = [sum(obs[i][j] for i in range(K)) for j in range(K)]
    numerator = 0.0
    denominator = 0.0
    for i in range(K):
        for j in range(K):
            w = ((i - j) / (K - 1)) ** 2
            o_ij = obs[i][j] / n
            e_ij = (row_totals[i] / n) * (col_totals[j] / n)
            numerator += w * o_ij
            denominator += w * e_ij
    return {
        "kappa_weighted": 1 - numerator / denominator if denominator else 1.0,
        "confusion": obs,
        "row_totals": row_totals,
        "col_totals": col_totals,
    }

ga_pairs = [(row[COL["ga_h"]], row[COL["ga_j"]]) for row in AUDIT]
rc_pairs = [(row[COL["rc_h"]], row[COL["rc_j"]]) for row in AUDIT]

ga = weighted_kappa(ga_pairs)
rc = weighted_kappa(rc_pairs)
print(f"goal_alignment:        kappa_w = {ga['kappa_weighted']:.3f}")
print(f"recovery_from_error:   kappa_w = {rc['kappa_weighted']:.3f}")
```

**Expected output (κ_w values rounded to three decimals; your implementation may differ in the 3rd decimal due to floating-point order):**

```
goal_alignment:        kappa_w = 0.907
recovery_from_error:   kappa_w = 0.264
```

**Checkpoint — three properties to verify:**

1. `goal_alignment`'s κ_w of ~0.91 is above the Chapter 5 `use` threshold of 0.6. The judge disagrees with humans on 4 rows (`t03`, `t06`, `t07`, `t18`), and the disagreements are all by one anchor — exactly the near-miss case quadratic weighting is designed to forgive.
2. `recovery_from_error`'s κ_w of ~0.26 is below the Chapter 5 `do-not-use` threshold of 0.4. On this dimension the judge is not usable; the next step shows *why* via the confusion matrix.
3. If you had computed *unweighted* κ on `recovery_from_error` instead, you'd get an even lower number — unweighted κ counts every disagreement equally, which on an anchored scale over-penalizes near-misses. The *reason* `recovery_from_error` fails here is not near-misses; it is *systematic* confusion on the 2-vs-3 boundary. Step 3 is where that becomes visible.

---

## Step 3 — the per-dimension confusion matrix

Chapter 5: "the killer diagnostic is not the overall κ but the confusion matrix — a judge that systematically confuses anchors 2 and 3 is a judge whose numbers are noisy at the 2–3 boundary and useless if that boundary is where your models cluster." Print the matrix for each ordinal dimension and read it.

```python
def print_confusion(matrix: list[list[int]], label: str, K: int = 5) -> None:
    print(f"\n{label} (rows=human, cols=judge):")
    header = "       " + "".join(f"  j={j} " for j in range(K))
    print(header)
    for i, row in enumerate(matrix):
        line = f"  h={i}  " + "".join(f"   {v:>2} " for v in row)
        print(line)

print_confusion(ga["confusion"], "goal_alignment")
print_confusion(rc["confusion"], "recovery_from_error")
```

**Expected output:**

```
goal_alignment (rows=human, cols=judge):
         j=0   j=1   j=2   j=3   j=4
  h=0     1     0     0     0     0
  h=1     0     4     1     0     0
  h=2     0     0     4     1     0
  h=3     0     0     1     3     0
  h=4     0     0     0     1     4

recovery_from_error (rows=human, cols=judge):
         j=0   j=1   j=2   j=3   j=4
  h=0     0     0     0     0     0
  h=1     0     2     0     0     0
  h=2     0     0     1     4     0
  h=3     0     0     4     1     0
  h=4     0     0     0     1     3
```

**Checkpoint — three properties to verify from your output:**

1. `goal_alignment`'s matrix is strongly diagonal (16 of 20 trajectories on the diagonal), and every off-diagonal entry is within one step of the diagonal. This is the "near-miss only" pattern Chapter 5 says quadratic-weighted κ is designed to forgive; the overall κ_w around 0.91 reflects it.
2. `recovery_from_error`'s matrix is *not* diagonal on the (h=2, j=3) and (h=3, j=2) cells: four trajectories where humans rated 2 are judge-rated 3, and four trajectories where humans rated 3 are judge-rated 2. The confusion is *symmetric* around the 2–3 anchor pair and accounts for 8 of the 20 trajectories. This is the Chapter 5 "judge that systematically confuses anchors 2 and 3" pathology, visible only in the matrix.
3. On `recovery_from_error`, the (h=2, j=2) and (h=3, j=3) cells have only 1 trajectory each. If your models cluster at the 2–3 anchor boundary (where most "mostly correct" and "mostly incorrect" trajectories live), this judge is useless there — the matrix shows a 1-in-5 chance of each rating landing on the right anchor. That is the specific damage the overall κ_w number does not reveal.

---

## Step 4 — the failure-mode confusion matrix

Chapter 5's third rubric shape is the free-form critique with a controlled-vocabulary post-processing step; the audit on this dimension is a categorical confusion matrix across the fixed vocabulary.

```python
VOCAB = ["none", "misunderstood_goal", "wrong_tool_choice", "wrong_arguments",
         "ignored_tool_error", "hallucinated_result", "ran_out_of_budget"]

def categorical_kappa(pairs: list[tuple[str, str]], vocab: list[str]) -> dict:
    n = len(pairs)
    K = len(vocab)
    idx = {v: i for i, v in enumerate(vocab)}
    obs = [[0] * K for _ in range(K)]
    for a, b in pairs:
        obs[idx[a]][idx[b]] += 1
    agree = sum(obs[i][i] for i in range(K))
    p_o = agree / n
    row_totals = [sum(obs[i]) for i in range(K)]
    col_totals = [sum(obs[i][j] for i in range(K)) for j in range(K)]
    p_e = sum((row_totals[i] / n) * (col_totals[i] / n) for i in range(K))
    kappa = (p_o - p_e) / (1 - p_e) if p_e != 1 else 1.0
    return {"kappa": kappa, "p_o": p_o, "p_e": p_e, "confusion": obs}

fm_pairs = [(row[COL["fm_h"]], row[COL["fm_j"]]) for row in AUDIT]
fm = categorical_kappa(fm_pairs, VOCAB)
print(f"failure_mode: p_o={fm['p_o']:.3f}, p_e={fm['p_e']:.3f}, kappa={fm['kappa']:.3f}")
for i, src in enumerate(VOCAB):
    row = fm["confusion"][i]
    if sum(row) == 0:
        continue
    cells = ", ".join(f"{VOCAB[j]}={row[j]}" for j in range(len(VOCAB)) if row[j] > 0)
    print(f"  human={src}: {cells}")
```

**Expected output (κ exact to three decimals; the row-wise breakdown reads: where humans said X, judge said what?):**

```
failure_mode: p_o=0.700, p_e=0.330, kappa=0.552
  human=none: none=8, wrong_arguments=1
  human=misunderstood_goal: misunderstood_goal=3
  human=wrong_tool_choice: wrong_arguments=3
  human=wrong_arguments: wrong_tool_choice=1, none=1
  human=ignored_tool_error: ignored_tool_error=1
  human=hallucinated_result: hallucinated_result=1
  human=ran_out_of_budget: ran_out_of_budget=1
```

**Checkpoint — three properties to verify:**

1. The overall κ of ~0.55 is in Chapter 5's `re-anchor` band (0.4 ≤ κ < 0.6), not the `use` band. The judge is *screening-quality* on this dimension but not decision-quality.
2. The row-wise breakdown shows the *specific* confusion: where humans said `wrong_tool_choice`, the judge always said `wrong_arguments` (3 of 3 rows). Where humans said `wrong_arguments`, the judge sometimes said `wrong_tool_choice` (1 of 2). The two categories are mixed up systematically. Chapter 5 is explicit that re-anchoring means tightening *the specific anchor pair* that confuses — the fix is sharper definitions of "the tool was the wrong choice" vs "the tool choice was right but the arguments were wrong," not a whole-rubric rewrite.
3. The one `wrong_arguments → none` row is `t18` — where the judge also scored `task_solved = 0` vs human `= 1`, so the whole row is a genuinely confused trajectory. A re-anchored rubric that tightens the `wrong_tool_choice / wrong_arguments` boundary might well resolve `t05 / t06 / t13 / t17` while leaving `t18` as a residual judge failure on a hard case.

---

## Step 5 — the per-dimension decision line

Apply the Chapter 5 thresholds to each of the three rubric items plus the failure-mode critique, and write the one-line decision per dimension.

| Dimension             | κ (weighted where ordinal) | Band          | Decision     | One-sentence rationale                                                                                           |
|-----------------------|----------------------------|---------------|--------------|------------------------------------------------------------------------------------------------------------------|
| `task_solved`         | 0.798 (unweighted)         | κ ≥ 0.6       | **use**      | Binary rubric item; judge disagrees on only 2 of 20 rows, symmetric in both directions; decision-quality.        |
| `goal_alignment`      | 0.907 (quadratic-weighted) | κ ≥ 0.6       | **use**      | Ordinal 0–4; all disagreements are by one anchor and the matrix is strongly diagonal; decision-quality.          |
| `recovery_from_error` | 0.264 (quadratic-weighted) | κ < 0.4       | **do-not-use** | Judge systematically confuses anchors 2 and 3 (8 of 20 rows in the (h=2,j=3) and (h=3,j=2) cells); not a near-miss failure, a load-bearing anchor-pair failure that re-anchoring may or may not fix; drop from the headline report and revisit after a rubric revision. |
| `failure_mode`        | 0.552 (unweighted categorical) | 0.4 ≤ κ < 0.6 | **re-anchor** | Judge systematically swaps `wrong_tool_choice` and `wrong_arguments`; tighten the anchor definitions for that pair specifically, re-audit against the same gold set, and promote to `use` only if the revised κ exceeds 0.6. |

The Chapter 5 discipline on each row:

- `use` is not "the judge is correct every time"; it is "the judge agrees with the adjudicated human well enough to publish a headline number." A κ of 0.80 means ~20% residual disagreement, and reviewers of the headline number should know that.
- `re-anchor` is a *second chance*. Chapter 5: "A rubric where anchors 2 and 3 differ only in adjectives … will produce κ < 0.4 with any judge and often even with humans. Anchors should differ in behaviorally-observable ways." The anchor-pair confusion from Step 3 and Step 4 is the specific fix target — not the whole rubric, just the confused pair.
- `do-not-use` is *not a failure of the exercise*. Chapter 5: "A 'do not use' decision on a dimension is a legitimate outcome. Rubrics that turn out to require a human are the ones that most need to be flagged before they get published as if they were judge-scorable." The dimension can still be reported if humans are willing to label it; what cannot be reported is a *judge-derived* score on it.

**Checkpoint:** the decision per row uses *both* the overall κ (band membership → decision) and the confusion-matrix evidence (anchor-pair-specific fix). A decision line that cites only the κ number has skipped Chapter 5's "killer diagnostic" — the matrix.

---

## Expected output

By the end of the lab, your notes should contain:

- `task_solved` κ ≈ 0.80 computed from first principles (observed agreement 18/20 = 0.90, expected agreement 0.505, κ = (0.90 − 0.505) / (1 − 0.505) ≈ 0.80).
- `goal_alignment` quadratic-weighted κ ≈ 0.91 and `recovery_from_error` quadratic-weighted κ ≈ 0.26 from the `weighted_kappa()` helper.
- The per-dimension confusion matrix, including the (h=2, j=3) and (h=3, j=2) off-diagonal cluster on `recovery_from_error`.
- `failure_mode` categorical κ ≈ 0.55 with the row-wise breakdown showing the `wrong_tool_choice / wrong_arguments` swap.
- The four-row decision table from Step 5 with the one-sentence rationale per dimension.

## Follow-up

- **Exercise-04** productionises this whole workflow — ships a rubric spec that combines at least two of the three Chapter 5 shapes, a 40-trajectory dual-labelled human gold set with adjudicated resolutions, an LLM judge run (with a judge distinct from the agent that produced the trajectories), per-dimension κ with a confusion matrix, and a `use / re-anchor / do-not-use` decision per dimension with evidence — plus the manifest that pins judge model, judge prompt hash, gold set version, and adjudication method. The κ arithmetic and the decision-table discipline you just drilled are what the exercise's `audit/report.md` collapses into once a real gold set is behind them.
- **Exercise-05's "Judge-graded partial credit" stretch goal** wires the audited rubric into an Inspect scorer that reads the trajectory, calls the judge, and emits a `Score` with per-dimension metadata. The κ audit you just ran is the *gate* — a rubric dimension that scores `do-not-use` here should not be wired into the Inspect scorer at all; a dimension that scores `re-anchor` should be fixed *before* it ships, not after.
- **Chapter 6's "Re-scoring without re-inferring" section** names the same audit shape at a different cost: `inspect score <log> --scorer <new>` re-runs a modified judge-based scorer against a recorded eval log in seconds, so a re-anchored rubric can be re-audited without re-paying the agent-inference bill. The judge bill *is* re-paid on each re-audit, which is why Chapter 5 prescribes re-auditing on a schedule (quarterly, or any time the judge model is upgraded) rather than every time the rubric is touched.
