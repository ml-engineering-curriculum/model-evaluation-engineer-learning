# Lab 02 — Cohen's Kappa and the Kappa Paradox on 20 Items

**Estimated duration:** 45 minutes.
**Covers:** chapter 04 (inter-annotator agreement and adjudication).
**Format:** guided calculator-level session. You compute Cohen's κ by hand on two supplied 20-item tables with identical raw agreement but very different marginals, verify in `scikit-learn`, and see the kappa paradox named by Feinstein & Cicchetti (1990) and Byrt et al. (1993) with the numbers in front of you.

## Prerequisites

- Chapter 04 read and understood.
- Python 3.11+ with `scikit-learn` installed (`pip install scikit-learn`). Optional: `statsmodels` for the weighted-κ aside at the end.
- A pocket calculator or a Python REPL for intermediate arithmetic.

## Objective

By the end of the lab you will:

1. Have computed `p_o`, `p_e`, and Cohen's κ by hand on two 20-item two-annotator tables.
2. Have reproduced each by-hand result with `sklearn.metrics.cohen_kappa_score` to 4 decimal places.
3. Have observed, directly on the numbers, that identical raw agreement (80%) produces κ = 0.60 in one table and κ ≈ −0.11 in the other — the chapter-04 kappa paradox.
4. Be able to state, in one sentence, what chapter 04 means by "report both raw agreement and κ so a reader can tell which regime they are in."

This lab deliberately does *not* ask you to run a labelling pilot (that is exercise-02), author instructions (chapter 03), or compute Fleiss / Krippendorff across three annotators. It is a tight calibration exercise on the one-pair-two-labels case where every mechanism is visible on 20 rows.

---

## Step 1 — the two tables

You have two annotators (`A`, `B`) and the same 20 items labelled binary (`1 = positive`, `0 = negative`) in two scenarios.

Open a Python REPL. Keep it open throughout.

```python
# Table 1: roughly balanced label prevalence
#   items 01-08: both positive
#   items 09-16: both negative
#   items 17-18: A positive, B negative
#   items 19-20: A negative, B positive
A1 = [1]*8 + [0]*8 + [1]*2 + [0]*2
B1 = [1]*8 + [0]*8 + [0]*2 + [1]*2

# Table 2: highly imbalanced label prevalence
#   items 01-16: both positive
#   items 17-18: A positive, B negative
#   items 19-20: A negative, B positive
A2 = [1]*16 + [1]*2 + [0]*2
B2 = [1]*16 + [0]*2 + [1]*2

assert len(A1) == len(B1) == len(A2) == len(B2) == 20
```

**Checkpoint:** `sum(a == b for a, b in zip(A1, B1))` should return `16` and the same for `A2, B2`. Both tables have exactly 16 agreements out of 20 items — raw agreement is **80% in both tables**. The difference is the marginal distribution, not the agreement count.

---

## Step 2 — the 2×2 contingency tables

Tabulate each one.

```python
from collections import Counter

def table(a, b):
    c = Counter(zip(a, b))
    return c[(1,1)], c[(1,0)], c[(0,1)], c[(0,0)]

print("Table 1 (both-pos, A+ B-, A- B+, both-neg):", table(A1, B1))
print("Table 2 (both-pos, A+ B-, A- B+, both-neg):", table(A2, B2))
```

**Expected output:**

```
Table 1 (both-pos, A+ B-, A- B+, both-neg): (8, 2, 2, 8)
Table 2 (both-pos, A+ B-, A- B+, both-neg): (16, 2, 2, 0)
```

The two tables:

**Table 1 (balanced):**

|             | B=1 | B=0 | total |
|-------------|----:|----:|------:|
| A=1         |   8 |   2 |    10 |
| A=0         |   2 |   8 |    10 |
| total       |  10 |  10 |    20 |

**Table 2 (imbalanced):**

|             | B=1 | B=0 | total |
|-------------|----:|----:|------:|
| A=1         |  16 |   2 |    18 |
| A=0         |   2 |   0 |     2 |
| total       |  18 |   2 |    20 |

---

## Step 3 — Cohen's κ by hand

The formula from chapter 04:

```
κ = (p_o − p_e) / (1 − p_e)

p_o = (# items where A and B agree) / n
p_e = Σ_i p_i^A · p_i^B    (sum over labels i, using each annotator's marginal frequency)
```

### Table 1

- `p_o = 16/20 = 0.80`
- Marginals: `p_A(1) = 10/20 = 0.50`, `p_A(0) = 0.50`; `p_B(1) = 10/20 = 0.50`, `p_B(0) = 0.50`.
- `p_e = 0.50·0.50 + 0.50·0.50 = 0.50`
- `κ_1 = (0.80 − 0.50) / (1 − 0.50) = 0.30 / 0.50 = 0.6000`

### Table 2

- `p_o = 16/20 = 0.80` (unchanged!)
- Marginals: `p_A(1) = 18/20 = 0.90`, `p_A(0) = 0.10`; `p_B(1) = 18/20 = 0.90`, `p_B(0) = 0.10`.
- `p_e = 0.90·0.90 + 0.10·0.10 = 0.81 + 0.01 = 0.82`
- `κ_2 = (0.80 − 0.82) / (1 − 0.82) = −0.02 / 0.18 = −0.1111…`

Write these down. **Table 1 κ = +0.60. Table 2 κ ≈ −0.11.** The raw agreement is identical.

**Checkpoint:** if either κ is off by more than 0.0001, re-derive `p_e` — the paradox hinges on how fast `p_e` approaches `p_o` as prevalence skews. At `p_A(1) = p_B(1) = 0.95`, `p_e` would already be `0.905`, and 80% raw agreement would give a strongly negative κ.

---

## Step 4 — verify with `sklearn`

```python
from sklearn.metrics import cohen_kappa_score
print(f"Table 1: kappa = {cohen_kappa_score(A1, B1):.4f}")
print(f"Table 2: kappa = {cohen_kappa_score(A2, B2):.4f}")
```

**Expected output (to 4 decimals):**

```
Table 1: kappa = 0.6000
Table 2: kappa = -0.1111
```

**Checkpoint:** both numbers match your by-hand results to 4 decimals. If not, re-check marginals — the most common mistake is summing marginal products across one annotator's distribution twice instead of across *both* annotators.

---

## Step 5 — what the paradox is telling you

You just saw: 80% raw agreement, same item count, same disagreement count — but κ changed from "substantial agreement" by Landis–Koch (0.6) to "worse than chance" (−0.11). The second table's annotators mostly answered "positive" and got lots of agreements by picking the base rate, not by measuring the item.

Chapter 04 names this explicitly: *"On highly imbalanced label distributions, κ can be low even when agreement is high — the 'kappa paradox' (Feinstein & Cicchetti 1990; Byrt et al. 1993). Report both raw agreement and κ so a reader can tell which regime they are in."*

Fill in one sentence in your notes answering: *given a report that quotes only one of the two numbers, under what circumstances could the number mislead?* A reasonable answer references:

- Reporting only raw agreement hides base-rate inflation (the Table 2 story — 80% raw agreement, κ ≈ 0).
- Reporting only κ hides the fact that two annotators might be achieving a high raw-agreement number through base-rate play (the diagnostic reader still wants to see `p_o`).

---

## Step 6 — operational targets, and what Table 2 forces you to do

Chapter 04 gives task-specific κ targets:

- Decision-rule tasks: κ ≥ 0.85.
- Judgment tasks: κ ≥ 0.70 is a strong result; κ ≈ 0.60 is often the realistic ceiling.
- Safety-critical evals: κ ≥ 0.90, with below-bar items adjudication-required by policy.

**Table 1 verdict.** If this is a judgment task, κ = 0.60 is at the low end of the realistic range; you'd report it, note the ceiling, and consider whether the instructions have exploitable ambiguity (chapter 03's "disagreement log → instruction revision" loop).

**Table 2 verdict.** κ ≈ −0.11 is a *diagnostic* — the kappa says the annotators are not measuring the construct, they're playing the base rate. A chapter-04 reader does not just raise the IAA target or run more annotators; they open the disagreement log and ask whether the label is under-specified or whether the construct itself is ill-defined. If the residual disagreements are about the *phenomenon* (the construct), the answer is in chapter 03's "stop and rethink the construct" rule, not in more annotation.

Write one sentence on which of these two verdicts applies to your own eval context (judgment vs. decision-rule) and what target you would pre-register.

---

## Step 7 — optional: weighted κ and why it matters for ordinal labels

For ordinal labels (Likert 1–5, severity Low/Med/High) a disagreement between "1" and "5" is worse than "3" vs. "4". Unweighted κ treats them the same. Weighted κ applies a penalty matrix.

Toy demonstration — 5 items on a 1–5 Likert:

```python
A3 = [1, 2, 3, 4, 5]
B3 = [1, 2, 3, 4, 1]   # big disagreement on the last item only

print("Unweighted κ: ", round(cohen_kappa_score(A3, B3), 4))
print("Linear-weighted κ: ", round(cohen_kappa_score(A3, B3, weights="linear"), 4))
print("Quadratic-weighted κ:", round(cohen_kappa_score(A3, B3, weights="quadratic"), 4))
```

**Expected output:**

```
Unweighted κ:  0.75
Linear-weighted κ:  0.6
Quadratic-weighted κ: 0.2
```

The quadratic weight penalises the "5 vs. 1" disagreement harshly, because its ordinal distance is 4 and the penalty goes as the square.

Chapter 04's rule: *"When you present a Likert κ, always say which weighting; the numbers differ substantially."* You just saw a 3× spread on 5 rows.

---

## Expected output

By the end of the lab, your notes should contain:

- Two 2×2 tables with cells `(8, 2, 2, 8)` and `(16, 2, 2, 0)`.
- By-hand `p_o`, `p_e`, κ for each table, plus the matching `sklearn` output.
- A one-sentence description of what raw agreement hides on Table 2 and what κ hides on Table 1.
- A one-sentence verdict on which κ target your real eval context should pre-register.
- (Optional Step 7.) The three Likert κ numbers with the weighting label on each.

## Follow-up

- Exercise-02 asks you to run the full three-annotator labelling pilot, compute Fleiss' κ and Krippendorff's α with bootstrap CIs, and adjudicate the residual. The κ mechanics from this lab are its first building block; the 20-item tables here are a good first-pass test input for the bootstrap wrapper you will write.
- Chapter 06 names any re-labelling under revised instructions as a MINOR version bump (`dataset_hash` moves). Lab 01's manifest tooling is the mechanical check for that rule.
