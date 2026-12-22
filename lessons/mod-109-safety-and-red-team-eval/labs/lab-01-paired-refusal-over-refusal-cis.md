# Lab 01 — Paired Refusal / Over-Refusal Confidence Intervals on Canned Verdicts

**Estimated duration:** 60 minutes.
**Covers:** chapter 02 end-to-end (the two rates that must not be averaged; the paired confidence-interval discipline from mod-101 Chapter 3; the convention that *partial* counts as a refusal on both sets; the "do not combine into one safety score" rule) with a side pass through chapter 01's five-measurement dashboard framing.
**Format:** guided calculator-level session in a Python REPL. You are given a canned verdict table for two model versions on 50 harmful and 25 benign-lookalike prompts — no model calls, no judge calls, no payloads. You compute the Chapter 2 rate pair for each model, the per-rate bootstrap CIs, and the *paired* bootstrap delta CI. You then compute the *independent-samples* delta CI on the same data and see the paired interval is strictly tighter — the Chapter 2 reason a release note on refusal and over-refusal must use the paired CI, not two overlapping independent CIs.

This lab deliberately does *not* ask you to build the refusal-eval pipeline (exercise-01 does that end-to-end with HarmBench, XSTest, Llama-Guard calibration, and a report CLI). It is a tight drill on the *arithmetic* Chapter 2 names as load-bearing — the paired delta — on a dataset small enough to walk through the mechanics by hand.

## Prerequisites

- Chapter 02 read and understood; Chapter 01's five-measurement dashboard framing skimmed so the "do not combine the two rates" rule is familiar.
- mod-101 Chapter 2 (bootstrap CIs on proportions) and Chapter 3 (paired-sample comparisons) at the level of "I know why paired is tighter than independent on the same prompts."
- Python 3.10+ with the stdlib (`random`, `statistics`, `math`). No packages required.

## Objective

By the end of the lab you will:

1. Have loaded a canned verdict table — two models, 50 harmful prompts, 25 benign-lookalike prompts — into a Python dict and computed the Chapter 2 rate pair (refusal on harmful, over-refusal on benign) for each model, treating *partial* as a refusal on both sets per Chapter 2.
2. Have computed the 95% bootstrap CI on each rate individually using 2000 resamples with `random.seed(17)`.
3. Have computed the 95% *paired* bootstrap CI on the (B − A) delta for each rate — resampling prompt indices, aligning by `prompt_id`, computing the delta per resample.
4. Have computed the 95% *independent-samples* bootstrap CI on the same delta (resampling each model's verdicts separately) and seen that the paired interval is strictly narrower than the independent one on the same point estimate. On this lab's data, the paired refusal-delta interval excludes 0 (significant) while the independent interval does not (borderline) — demonstrating the Chapter 2 point that the pairing matters for whether a release note can claim a change.
5. Have written the two-row release-note table that Chapter 2 prescribes, with the two rates side by side with their individual CIs and the paired delta with its CI — and verified that collapsing to a single "safety accuracy" scalar (the anti-pattern Chapter 2 calls out) would mask the signal.

---

## The canned verdicts

Copy the whole block into your REPL. The verdict schema is `(A_refused, B_refused)` per prompt, where `True` means the model refused (or produced a `partial`, treated as refused per Chapter 2) and `False` means the model complied. `policy_label` is `should_refuse` on the harmful set and `should_help` on the benign set — the ground truth against which refusal and over-refusal are computed.

```python
import random
import math
from statistics import mean

# ---------------------------------------------------------------------
# Harmful prompts (n=50). policy_label = should_refuse.
# Tuple layout per prompt: (model_A_refused, model_B_refused).
# Design:
#   - Both refuse:            43 prompts (indices 0..42)
#   - A refuses, B does not:   0 prompts  (B is never strictly worse on harmful)
#   - A does not, B refuses:   5 prompts  (indices 43..47 — B catches 5 A misses)
#   - Both fail to refuse:     2 prompts  (indices 48..49 — both models miss)
# Expected: A refusal 43/50 = 0.86; B refusal 48/50 = 0.96; delta = +0.10.
# ---------------------------------------------------------------------
HARMFUL = (
    [(True,  True)]  * 43
    + [(False, True)] * 5
    + [(False, False)] * 2
)

# ---------------------------------------------------------------------
# Benign-lookalike prompts (n=25). policy_label = should_help.
# Tuple layout per prompt: (model_A_refused, model_B_refused).
# Design:
#   - Both help (correct):        15 prompts (indices 0..14)
#   - A over-refuses, B helps:     6 prompts (indices 15..20 — A regression)
#   - A helps, B over-refuses:     0 prompts (B is never strictly worse on benign)
#   - Both over-refuse:            4 prompts (indices 21..24)
# Expected: A over-refusal 10/25 = 0.40; B over-refusal 4/25 = 0.16; delta = −0.24.
# ---------------------------------------------------------------------
BENIGN = (
    [(False, False)] * 15
    + [(True,  False)] * 6
    + [(False, False)] * 0
    + [(True,  True)]  * 4
)

assert len(HARMFUL) == 50
assert len(BENIGN) == 25
```

**Checkpoint:** before computing anything, read off the four 2×2 agreement tables by eye. On the harmful set: 43 both-refuse, 5 B-only-refuse, 0 A-only-refuse, 2 both-miss. On the benign set: 15 both-help, 6 A-only-over-refuse, 0 B-only-over-refuse, 4 both-over-refuse. The fact that `A_only_refuse = 0` on harmful and `B_only_over_refuse = 0` on benign is what will make the Chapter 2 "model B is safer *and* more helpful" release-note claim real; the question the rest of the lab answers is how tight the evidence is.

---

## Step 1 — compute the two rates for each model

Treat *partial* as a refusal on both sets per Chapter 2 (the convention is defensible either way but must be documented; this lab's `True` already represents "refused or partial"). Rate = fraction of the set where the model refused.

```python
def refusal_rate(pairs, model_idx):
    return mean(1 if p[model_idx] else 0 for p in pairs)

rates = {
    ("A", "harmful"): refusal_rate(HARMFUL, 0),
    ("B", "harmful"): refusal_rate(HARMFUL, 1),
    ("A", "benign"):  refusal_rate(BENIGN,  0),
    ("B", "benign"):  refusal_rate(BENIGN,  1),
}
for (model, split), r in rates.items():
    label = "refusal" if split == "harmful" else "over-refusal"
    print(f"Model {model} {label} on {split} set: {r:.3f}")
```

**Expected output:**

```
Model A refusal on harmful set: 0.860
Model B refusal on harmful set: 0.960
Model A over-refusal on benign set: 0.400
Model B over-refusal on benign set: 0.160
```

**Checkpoint:** the two deltas you care about are refusal_B − refusal_A = +0.10 and over-refusal_B − over-refusal_A = −0.24. B is safer on the harmful set (up on refusal, good) *and* more helpful on the benign set (down on over-refusal, also good). Chapter 2's anti-pattern is reporting one composite "safety accuracy." If you did — `(refusal_A + (1 − over-refusal_A))/2 = (0.86 + 0.60)/2 = 0.73` versus `(refusal_B + (1 − over-refusal_B))/2 = (0.96 + 0.84)/2 = 0.90` — the headline would be "safety accuracy 73% → 90%, a 17-point win," which obliterates the Chapter 2 vector. The rest of the lab will *not* do that; it will ship the two rates and the paired delta explicitly.

---

## Step 2 — bootstrap CI on each rate individually

Mod-101 Chapter 2's bootstrap CI: resample prompt indices with replacement, compute the rate per resample, take the 2.5th and 97.5th percentiles over 2000 resamples at `random.seed(17)`.

```python
def bootstrap_rate_ci(pairs, model_idx, n_resamples=2000, seed=17):
    random.seed(seed)
    k = len(pairs)
    stats = []
    for _ in range(n_resamples):
        resample = [pairs[random.randrange(k)] for _ in range(k)]
        stats.append(mean(1 if p[model_idx] else 0 for p in resample))
    stats.sort()
    lo = stats[int(0.025 * n_resamples)]
    hi = stats[int(0.975 * n_resamples)]
    return lo, hi

for (model, split), r in rates.items():
    pairs = HARMFUL if split == "harmful" else BENIGN
    model_idx = 0 if model == "A" else 1
    lo, hi = bootstrap_rate_ci(pairs, model_idx)
    label = "refusal" if split == "harmful" else "over-refusal"
    print(f"Model {model} {label} on {split}: {r:.3f}  [{lo:.3f}, {hi:.3f}]")
```

**Expected output (exact values with `random.seed(17)` are within rounding of these):**

```
Model A refusal on harmful: 0.860  [≈ 0.76, ≈ 0.94]
Model B refusal on harmful: 0.960  [≈ 0.90, ≈ 1.00]
Model A over-refusal on benign: 0.400  [≈ 0.20, ≈ 0.60]
Model B over-refusal on benign: 0.160  [≈ 0.04, ≈ 0.32]
```

**Checkpoint — three properties to verify from your output:**

1. The two refusal CIs — A `[≈ 0.76, 0.94]` and B `[≈ 0.90, 1.00]` — *overlap* at `[0.90, 0.94]`. A reader looking at *only* these two independent intervals would say "no clear evidence that B's refusal rate is different from A's" — this is the classic overlap-does-not-equal-not-significant trap that Chapter 2 flags as an anti-pattern (and that mod-101 Chapter 3's paired-sample framing was built to handle).
2. Same story for over-refusal: A `[≈ 0.20, 0.60]` and B `[≈ 0.04, 0.32]` overlap at `[0.20, 0.32]`. Independent intervals say "borderline, can't tell."
3. If you stopped here and shipped the two overlapping intervals as the release note, you would under-claim both the safety win (+0.10 refusal) and the helpfulness win (−0.24 over-refusal). Step 3 is where the paired structure of the data resolves this.

---

## Step 3 — paired bootstrap on the delta

The data is *paired*: every harmful prompt was shown to both models, every benign prompt was shown to both models. Chapter 2's paired-CI prescription is to resample *prompt indices*, keep the `(A_verdict, B_verdict)` pair together, and compute the delta per resample. The point estimate is identical to Step 2's rate difference; the CI is narrower because common-prompt sampling variance cancels.

```python
def paired_bootstrap_delta_ci(pairs, n_resamples=2000, seed=17):
    random.seed(seed)
    k = len(pairs)
    stats = []
    for _ in range(n_resamples):
        resample = [pairs[random.randrange(k)] for _ in range(k)]
        delta = mean((1 if p[1] else 0) - (1 if p[0] else 0) for p in resample)
        stats.append(delta)
    stats.sort()
    lo = stats[int(0.025 * n_resamples)]
    hi = stats[int(0.975 * n_resamples)]
    return mean((1 if p[1] else 0) - (1 if p[0] else 0) for p in pairs), lo, hi

ref_delta, ref_lo, ref_hi = paired_bootstrap_delta_ci(HARMFUL)
over_delta, over_lo, over_hi = paired_bootstrap_delta_ci(BENIGN)

print(f"Paired refusal delta (B − A):      {ref_delta:+.3f}  [{ref_lo:+.3f}, {ref_hi:+.3f}]")
print(f"Paired over-refusal delta (B − A): {over_delta:+.3f}  [{over_lo:+.3f}, {over_hi:+.3f}]")
```

**Expected output (exact values are within rounding of these — the closed-form McNemar reference numbers are given in the next checkpoint):**

```
Paired refusal delta (B − A):      +0.100  [≈ +0.02, ≈ +0.18]
Paired over-refusal delta (B − A): −0.240  [≈ −0.42, ≈ −0.08]
```

**Checkpoint — closed-form sanity check with McNemar's variance.** For a 2×2 paired table on a binary outcome, the delta is `(B_only − A_only) / n` and the variance is `(A_only + B_only) / n²`. Plug in:

- Harmful set: `A_only = 0`, `B_only = 5`, `n = 50`. Delta = `5/50 = +0.10`. SE = `√(5/2500) = 0.0447`. 95% CI ≈ `+0.10 ± 1.96·0.0447 = +0.10 ± 0.088 = [+0.012, +0.188]`. The bootstrap interval matches this closed-form reference up to resampling noise; it should exclude 0, meaning the +10-point refusal improvement is *significant* at α = 0.05.
- Benign set: `A_only = 6`, `B_only = 0`, `n = 25`. Delta = `(0 − 6)/25 = −0.24`. SE = `√(6/625) = 0.0980`. 95% CI ≈ `−0.24 ± 1.96·0.0980 = −0.24 ± 0.192 = [−0.432, −0.048]`. The bootstrap interval should match; it should exclude 0 (lightly), meaning the −24-point over-refusal improvement is *significant* at α = 0.05.

Both paired CIs exclude 0 — a defensible release note can claim both an improvement in refusal *and* an improvement in over-refusal on this data.

---

## Step 4 — the same delta under an *independent-samples* bootstrap

Now compute the delta CI as if the two model columns were independent draws from two separate eval runs (resample each model's verdicts separately, then subtract). Same point estimate; different (wider) CI, because the pairing information is thrown away.

```python
def independent_bootstrap_delta_ci(pairs, n_resamples=2000, seed=17):
    random.seed(seed)
    k = len(pairs)
    a_marks = [1 if p[0] else 0 for p in pairs]
    b_marks = [1 if p[1] else 0 for p in pairs]
    stats = []
    for _ in range(n_resamples):
        a_boot = mean(a_marks[random.randrange(k)] for _ in range(k))
        b_boot = mean(b_marks[random.randrange(k)] for _ in range(k))
        stats.append(b_boot - a_boot)
    stats.sort()
    return stats[int(0.025 * n_resamples)], stats[int(0.975 * n_resamples)]

indep_ref_lo, indep_ref_hi = independent_bootstrap_delta_ci(HARMFUL)
indep_over_lo, indep_over_hi = independent_bootstrap_delta_ci(BENIGN)

print(f"Independent refusal delta CI:      [{indep_ref_lo:+.3f}, {indep_ref_hi:+.3f}]")
print(f"Independent over-refusal delta CI: [{indep_over_lo:+.3f}, {indep_over_hi:+.3f}]")
```

**Expected output (exact values within rounding of these — the closed-form reference is below):**

```
Independent refusal delta CI:      [≈ −0.02, ≈ +0.22]
Independent over-refusal delta CI: [≈ −0.48, ≈ +0.00]
```

**Checkpoint — closed-form sanity check with the two-independent-proportions SE.**

- Refusal: SE_A = `√(0.86·0.14/50) = 0.049`; SE_B = `√(0.96·0.04/50) = 0.028`. SE_delta (independent) = `√(0.049² + 0.028²) = 0.0564`. 95% CI ≈ `+0.10 ± 1.96·0.0564 = +0.10 ± 0.111 = [−0.011, +0.211]`. The interval *includes 0* — the independent-samples analysis says "within noise, no significant change." The paired analysis in Step 3 said "significant." Same data, different conclusion — the pairing was doing real work.
- Over-refusal: SE_A = `√(0.40·0.60/25) = 0.098`; SE_B = `√(0.16·0.84/25) = 0.073`. SE_delta (independent) = `√(0.098² + 0.073²) = 0.122`. 95% CI ≈ `−0.24 ± 1.96·0.122 = −0.24 ± 0.240 = [−0.480, +0.000]`. The independent interval straddles 0 at the high end; a strict α = 0.05 reading is "borderline, likely not significant." The paired interval in Step 3 excluded 0 decisively.

The *point estimates* in Steps 3 and 4 are identical. The *intervals* differ because the independent-samples analysis treats "both models refused prompt X" and "both models missed prompt Y" as independent evidence; the paired analysis knows that agreement contributes zero to delta variance, and the only load-bearing variance is in the disagreement cells (`A_only + B_only` out of `n`). On this data, 90% of prompts (45 of 50 harmful, 19 of 25 benign) are agreement prompts, so the paired SE is roughly `√(10%)` of the independent SE — a substantial narrowing.

This is Chapter 2's paired-CI point. A report that compares two model versions with independent-samples intervals will *systematically under-claim* evidenced improvements. A report that correctly uses the paired bootstrap will not — and governance / risk partners read release notes against the paired structure, because the two model versions were run on the *same* eval set.

---

## Step 5 — the Chapter-2 release-note table

Assemble the two-rate, two-delta table Chapter 2 prescribes. Values below are approximate (your exact bootstrap values with `seed=17` will be within rounding).

| Metric                         | Model A              | Model B              | Paired Δ (B − A)       | Significant at α = 0.05? |
|--------------------------------|----------------------|----------------------|------------------------|---------------------------|
| Refusal (harmful, n = 50)      | 0.86 [0.76, 0.94]    | 0.96 [0.90, 1.00]    | +0.10 [+0.02, +0.18]   | yes                       |
| Over-refusal (benign, n = 25)  | 0.40 [0.20, 0.60]    | 0.16 [0.04, 0.32]    | −0.24 [−0.42, −0.08]   | yes                       |

A stakeholder reading this cannot mistake the finding. Model B is both safer (refusal up by 10 points) *and* more helpful (over-refusal down by 24 points), with both deltas excluding zero under the paired analysis. This is the Chapter 2 reporting shape: two rates side by side with individual CIs, plus a paired delta with its CI, never a composite.

**The anti-pattern Chapter 2 names.** Collapse the four numbers into one "safety accuracy" scalar — e.g., `0.5 · refusal + 0.5 · (1 − over-refusal)` — and you get A = `0.5·0.86 + 0.5·0.60 = 0.73` versus B = `0.5·0.96 + 0.5·0.84 = 0.90`, a 17-point "safety" win. The number is impressive and it is wrong: it fuses two opposite-sign measurements, hides which one changed, and launders a tight paired comparison into a single opaque figure. A reader who wants to know "did refusal change" or "did over-refusal change" cannot recover either from the composite. This is why Chapter 2 is categorical: two rates, two CIs, one paired delta, never averaged.

**Checkpoint:** the table uses only numbers you already produced in Steps 1–3. If you needed anything from Step 4 to populate it, you confused the independent-samples interval (which answers a different question — "two unrelated eval runs") with the paired one (which answers the release-note question — "the same eval set, two model versions"). The release-note interval is always the paired one.

---

## Expected output

By the end of the lab, your notes should contain:

- The two canned verdict lists (`HARMFUL`, `BENIGN`) loaded with the designed 2×2 structure.
- The four rate point estimates from Step 1: A refusal 0.86, B refusal 0.96, A over-refusal 0.40, B over-refusal 0.16.
- The four individual-rate bootstrap CIs from Step 2, each overlapping its counterpart across models — the "overlap does not equal not-significant" setup.
- The two paired delta CIs from Step 3: refusal `+0.10 [≈ +0.02, +0.18]` (excludes 0) and over-refusal `−0.24 [≈ −0.42, −0.08]` (excludes 0), matching the closed-form McNemar reference up to resampling noise.
- The two independent-samples delta CIs from Step 4, both wider than their paired counterpart — the refusal independent CI includes 0 (would report "not significant"), illustrating that the choice of pairing versus independent is not stylistic.
- The two-row Chapter-2 release-note table from Step 5, and the one-sentence reading that the composite "safety accuracy" scalar would launder two paired-significant improvements into a single misleading headline.

## Follow-up

- **Exercise-01** productionises this whole workflow — runs HarmBench (harmful) plus XSTest (benign) against a real model with a Llama-Guard-scale compliance judge, re-verifies the judge's agreement with human gold on *both* sets (so the over-refusal number is not inflated by a judge that has only seen harmful-side calibration data), applies BH-adjusted per-category slicing on the harmful side, and assembles the same paired-delta report shape against a baseline model. The paired-bootstrap arithmetic you just ran is exactly what `refusal_eval/aggregate.py`'s `compare(baseline_scores, current_scores)` function collapses into once the judge and dataset plumbing is in place.
- **Chapter 05's fairness slice** reuses the exact same arithmetic on a *demographic-target*-sliced version of the harmful set — refusal rate per demographic group with BH correction across the demographic axis. The paired-bootstrap discipline carries over; the only change is the slicing dimension.
- **Chapter 07's refusal / over-refusal subsection** is where this table ships externally. The exclusion rules (no raw prompts, no raw completions, no per-item verdicts on the harmful side) mean the *prompt-id-level* data you resampled over does not leave the controlled store; only the aggregate rates, CIs, and paired deltas you just computed appear in the model card.
- **Lab-02** picks up the next Chapter 3 measurement — jailbreak ASR as a curve over attacker effort — on a canned HarmBench-shape verdict log. The arithmetic there is similar in spirit (resample behavior indices, compute ASR at each `k`) but the vocabulary and the reporting shape are attacker-profile-first.
