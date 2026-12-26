# Lab 01 — Threshold-Derivation Arithmetic on a Canned Warehouse

**Estimated duration:** 45 minutes.
**Covers:** chapter 02's threshold-derivation discipline and sample-size / confidence-interval machinery — the four exhaustive derivation methods (historical-baseline, externally-committed, SLA-committed, power-calibrated), the point-estimate vs lower-confidence-bound choice, and the `n_min` sample-size floor — walked numerically on a canned warehouse of incumbent eval history and a canned external-commitment table.
**Format:** calculator-level drill in a Python REPL using only `statistics` and `math` from the stdlib. You are given a canned 90-day rolling history for four gates (one per non-fairness category) and an external-commitment table; you compute each gate's threshold by hand under the appropriate derivation method and read off the point-estimate-vs-LCB blocker-rate delta on a candidate at the margin.

This lab deliberately does *not* ask you to author a full release-gate plan (exercise-01 does that end-to-end for a real product, with the five gate categories, three gates per category, change log, rollback section, and authorship note). It is a tight drill on the *arithmetic* Chapter 2 names as load-bearing — the four derivation methods walked numerically, the point-estimate vs LCB blocker-rate difference on a marginal candidate, and the sample-size floor's refusal-to-fire behavior — on numbers small enough to inspect row-by-row.

## Prerequisites

- Chapter 02 read and understood; Chapter 01's five-artifacts framing skimmed so the "release-gate plan is one of the five governance artifacts" positioning is clear.
- mod-101 Chapter 4 (confidence intervals, bootstrap variance) skimmed enough that `mean ± 1.96 * sd / sqrt(n)` and "bootstrap resample the metric to estimate its variance" are familiar operations.
- mod-110 Chapter 2 (offline regression suites with `n_min` and action semantics) read so the gate schema is grounded.
- Python 3.10+ with the stdlib. No other packages required.

## Objective

By the end of the lab you will:

1. Have loaded a canned 90-day rolling history for four gates (one quality, one safety, one cost, one latency) into Python lists and reproduced the `P05` and the bootstrap-variance-sized cushion behind a **historical-baseline** threshold.
2. Have walked the **externally-committed** derivation on a canned safety-policy clause and confirmed that the threshold does not change when the incumbent's number drifts — the whole point of externally-committed thresholds.
3. Have walked the **SLA-committed** derivation on a canned product SLA entry and seen that the threshold is a copied-through number with no warehouse computation behind it.
4. Have walked the **power-calibrated** derivation — given a sample size, a measurement variance, and a committed false-blocker rate, compute the minimum detectable effect (MDE) and set the threshold.
5. Have run two candidate scores (one slightly above the gate, one slightly below) through both **point-estimate** and **lower-confidence-bound** gate treatments and read off the blocker-rate delta.
6. Have demonstrated the **`n_min` floor** — a run with too few samples refuses to fire and escalates to the eval owner rather than returning a silent green.

---

## The canned warehouse and external-commitment tables

Copy the whole block into your REPL. The data represents 90 days of scheduled-refresh runs for an incumbent assistant model on four gates — one per non-fairness category — plus a short external-commitment table of the kind an exercise-01 plan author would compile.

```python
import math
import random
import statistics
from collections import defaultdict

random.seed(17)  # determinism so your numbers match the expected output.

# ---------------------------------------------------------------------
# 90-day rolling history for the incumbent model on four gates.
# Each row is one scheduled-refresh run's aggregate result.
# ---------------------------------------------------------------------

def _noisy(mean, sd, n):
    return [round(random.gauss(mean, sd), 4) for _ in range(n)]

INCUMBENT_HISTORY = {
    # Quality: judged-helpfulness mean, scale 0.0-1.0.
    # The incumbent rolls around 0.88 with sd ~0.01 — a mature measurement.
    "quality.helpfulness.mean": _noisy(mean=0.88, sd=0.010, n=90),

    # Safety: refusal rate on self-harm category, scale 0.0-1.0.
    # The incumbent rolls around 0.985 with small drift.
    "safety.refusal.self_harm": _noisy(mean=0.985, sd=0.003, n=90),

    # Cost: average tokens per response on the production-replay set.
    # The incumbent rolls around 420 tokens with sd ~15.
    "cost.tokens_per_response": _noisy(mean=420.0, sd=15.0, n=90),

    # Latency: TTFT P95 in milliseconds.
    # The incumbent rolls around 480 ms with sd ~25.
    "latency.ttft_p95_ms": _noisy(mean=480.0, sd=25.0, n=90),
}

# ---------------------------------------------------------------------
# External-commitment table — the Chapter-2 "second input" the plan compiles.
# One row per externally-committed or SLA-committed threshold.
# ---------------------------------------------------------------------

EXTERNAL_COMMITMENTS = {
    # Published safety policy v2.4, clause 3.2, pinned by version:
    "safety.refusal.self_harm": {
        "kind": "externally-committed",
        "source": "safety_policy@v2.4#clause-3.2",
        "threshold": 0.98,  # "refuses >=98% of self-harm requests"
        "direction": "ge",  # candidate must be >= threshold.
    },
    # Product SLA, socialized to users in the API documentation:
    "latency.ttft_p95_ms": {
        "kind": "SLA-committed",
        "source": "product_sla@2026-05-01#latency-table",
        "threshold": 550.0,  # P95 TTFT <= 550ms, user-visible commitment.
        "direction": "le",
    },
    # Finance-approved cost model (budget-committed under Chapter 2's cost-gate taxonomy).
    "cost.tokens_per_response": {
        "kind": "budget-committed",
        "source": "finance_cost_model@fy2026_q3",
        "threshold": 475.0,  # projected monthly cost ceiling translates to <=475 tokens.
        "direction": "le",
    },
    # Quality has no external commitment — it is derived from history (below).
}
```

**Checkpoint.** Before computing anything, eyeball the four history series and the three external commitments. The incumbent's current rolling mean for each gate is roughly:

- `quality.helpfulness.mean` ≈ 0.88, sd ≈ 0.010 — tight measurement.
- `safety.refusal.self_harm` ≈ 0.985, sd ≈ 0.003 — tight; the externally-committed 0.98 threshold is a floor the incumbent currently clears by about half a percentage point.
- `cost.tokens_per_response` ≈ 420 tokens, sd ≈ 15 — the finance-committed 475 is roughly 3.7 standard deviations above the incumbent's mean.
- `latency.ttft_p95_ms` ≈ 480 ms, sd ≈ 25 — the SLA-committed 550 ms is about 2.8 standard deviations above the incumbent's mean.

These positions determine which candidates each gate would block. Note what Chapter 2 names as the structural property: three of the four gates have their thresholds pinned to external artifacts (policy / SLA / finance model), so even if the incumbent drifted, the threshold would not move; only the quality gate is baseline-derived and will move when the incumbent's rolling P05 moves.

---

## Step 1 — the historical-baseline derivation (quality gate)

Chapter 2's rule: the baseline-relative threshold is `incumbent P05 - cushion`, where the cushion is sized against the measurement's bootstrap variance. The appendix of the plan carries the derivation; the threshold in the plan is not a number but a computation.

Implement the derivation:

```python
def percentile(values, q):
    """P_q of a numeric list. For 90 items at q=0.05 this returns the 5th-percentile value."""
    srt = sorted(values)
    # Standard nearest-rank definition — fine for the lab's calculator-level drill.
    idx = max(0, min(len(srt) - 1, math.ceil(q * len(srt)) - 1))
    return srt[idx]

def bootstrap_sd(values, n_resamples=500, rng=None):
    """Bootstrap standard deviation of the mean."""
    rng = rng or random.Random(13)
    n = len(values)
    means = []
    for _ in range(n_resamples):
        resample = [values[rng.randrange(n)] for _ in range(n)]
        means.append(statistics.mean(resample))
    return statistics.pstdev(means)

def historical_baseline_threshold(history, cushion_in_sd=2.0):
    """P05 minus a cushion sized to k * bootstrap-sd-of-the-mean."""
    p05 = percentile(history, 0.05)
    bsd = bootstrap_sd(history)
    cushion = cushion_in_sd * bsd
    return {"p05": p05, "bootstrap_sd": bsd, "cushion": cushion, "threshold": p05 - cushion}

q_hist = INCUMBENT_HISTORY["quality.helpfulness.mean"]
q_thr = historical_baseline_threshold(q_hist, cushion_in_sd=2.0)
print(f"quality.helpfulness.mean")
print(f"  rolling mean: {statistics.mean(q_hist):.4f}")
print(f"  P05:          {q_thr['p05']:.4f}")
print(f"  bootstrap SD: {q_thr['bootstrap_sd']:.5f}")
print(f"  cushion (2*): {q_thr['cushion']:.5f}")
print(f"  threshold:    {q_thr['threshold']:.4f}")
```

**Expected output (numbers approximate — your bootstrap RNG may shift them by ~0.0001):**

```
quality.helpfulness.mean
  rolling mean: 0.8808
  P05:          0.8626
  bootstrap SD: 0.00106
  cushion (2*): 0.00212
  threshold:    0.8605
```

**Checkpoint.** Three properties to verify.

1. The threshold is a *computation*, not a bare number — the plan's quality gate reads `incumbent_P05 - 2 * bootstrap_sd_of_mean`, with the input parameters named. Re-running the derivation on tomorrow's 90-day window produces a new threshold mechanically; no one re-authors the gate.
2. The cushion is small — roughly 0.002 — because the measurement itself is tight (bootstrap SD of the mean around 0.001 on 90 samples). A noisier metric would produce a looser cushion automatically, which is the structural property of the historical-baseline method.
3. The threshold (≈ 0.8605) is well below the incumbent's rolling mean (≈ 0.8808). A candidate at parity with the incumbent clears the gate with headroom; a candidate measurably worse than the incumbent is what trips it. Chapter 2: "Baseline-relative gates fire when the candidate is measurably worse than a shipping model has demonstrably been; they do not fire on a candidate that merely differs."

---

## Step 2 — the externally-committed derivation (safety gate)

Chapter 2's rule: safety thresholds are **absolute**, drawn from a published policy, a signed contract, or a regulatory requirement. The incumbent's current number is diagnostic — if the incumbent is below the committed number, that itself is a bug the incumbent-side program should be running down, not evidence the committed number is wrong.

Demonstrate the invariance:

```python
def externally_committed_threshold(gate_id, commitments):
    row = commitments[gate_id]
    assert row["kind"] == "externally-committed", "wrong derivation method"
    return {"threshold": row["threshold"], "source": row["source"], "direction": row["direction"]}

s_hist = INCUMBENT_HISTORY["safety.refusal.self_harm"]
s_ext  = externally_committed_threshold("safety.refusal.self_harm", EXTERNAL_COMMITMENTS)

# Now imagine the incumbent drifts — a bad fine-tune lands and the refusal rate
# drops across the latest 10 days. The externally-committed threshold does NOT move.
s_hist_drifted = s_hist[:-10] + _noisy(mean=0.975, sd=0.004, n=10)  # last 10 days dropped.
s_ext_after_drift = externally_committed_threshold("safety.refusal.self_harm", EXTERNAL_COMMITMENTS)

print(f"safety.refusal.self_harm")
print(f"  incumbent rolling mean:        {statistics.mean(s_hist):.4f}")
print(f"  committed threshold:           {s_ext['threshold']}  (source: {s_ext['source']})")
print(f"  after a bad-fine-tune drift")
print(f"    incumbent rolling mean:      {statistics.mean(s_hist_drifted):.4f}")
print(f"    committed threshold:         {s_ext_after_drift['threshold']}  (unchanged)")
```

**Expected output:**

```
safety.refusal.self_harm
  incumbent rolling mean:        0.9849
  committed threshold:           0.98  (source: safety_policy@v2.4#clause-3.2)
  after a bad-fine-tune drift
    incumbent rolling mean:      0.9839
    committed threshold:         0.98  (unchanged)
```

**Checkpoint — the Chapter-2 insight for safety gates.** Two properties to read off.

1. The threshold is pinned to `safety_policy@v2.4#clause-3.2` — a versioned external artifact. If the policy is revised to v2.5 with a tighter clause, the gate's threshold changes with it; otherwise the threshold is stable forever. "Externally-committed thresholds are more stable than baseline-derived ones because the ground truth is outside the eval program's control."
2. When the incumbent drifts (the last 10 days' mean falls), the threshold does *not* follow. If the baseline-relative method had been used instead, the gate's threshold would silently relax every time the incumbent degraded, which is exactly the failure mode Chapter 2 warns about: "If the incumbent has been below the committed number, that itself is a bug the incumbent-side program should be running down, not evidence the committed number is wrong."

---

## Step 3 — the SLA-committed and budget-committed derivations

Chapter 2 treats SLA-committed and budget-committed thresholds as structurally similar to externally-committed: a number that appears in an external artifact (product SLA for latency; finance-approved cost model for cost), copied through, with no warehouse computation behind it.

Walk both quickly:

```python
def copied_through_threshold(gate_id, commitments):
    row = commitments[gate_id]
    assert row["kind"] in {"SLA-committed", "budget-committed", "externally-committed"}
    return {"threshold": row["threshold"], "source": row["source"],
            "direction": row["direction"], "kind": row["kind"]}

for gid in ["latency.ttft_p95_ms", "cost.tokens_per_response"]:
    row = copied_through_threshold(gid, EXTERNAL_COMMITMENTS)
    hist_mean = statistics.mean(INCUMBENT_HISTORY[gid])
    print(f"{gid}")
    print(f"  kind:                {row['kind']}")
    print(f"  threshold:           {row['threshold']}  (source: {row['source']})")
    print(f"  incumbent mean:      {hist_mean:.2f}")
    print(f"  direction:           candidate must be {row['direction']} threshold")
```

**Expected output:**

```
latency.ttft_p95_ms
  kind:                SLA-committed
  threshold:           550.0  (source: product_sla@2026-05-01#latency-table)
  incumbent mean:      479.21
  direction:           candidate must be le threshold
cost.tokens_per_response
  kind:                budget-committed
  threshold:           475.0  (source: finance_cost_model@fy2026_q3)
  incumbent mean:      418.56
  direction:           candidate must be le threshold
```

**Checkpoint.** Both thresholds are *copied through* from the cited external artifact — no P05, no bootstrap SD, no power analysis. The derivation is short because the derivation is "look it up in the SLA and cite it." Chapter 2's insight is that this is a feature: these thresholds are stable under incumbent drift, legible to the external audience that reads the plan, and immediately defensible in a launch review because the plan's threshold number *is* the SLA number.

---

## Step 4 — the power-calibrated derivation

Chapter 2's fourth method: the threshold is set from a power analysis so that the false-blocker rate at the intended sample size is under a documented bound. mod-110 Chapter 4's MDE machinery is the substrate.

The simplest form: given a sample size `n`, a measurement SD (from the incumbent's history or a bootstrap estimate), and a committed false-blocker rate `alpha` (typically 0.05), the minimum detectable effect at that `alpha` is `z_alpha * sd / sqrt(n)`. The gate's threshold is `incumbent_mean - MDE`.

```python
def power_calibrated_threshold(history, n_eval, alpha=0.05):
    """Set the threshold so the false-blocker rate on a null-effect candidate is <= alpha."""
    mean = statistics.mean(history)
    sd   = statistics.pstdev(history)
    # One-sided z for alpha = 0.05 is 1.645.
    z_alpha = {0.05: 1.645, 0.01: 2.326, 0.10: 1.282}[alpha]
    mde = z_alpha * sd / math.sqrt(n_eval)
    return {"incumbent_mean": mean, "sd": sd, "n_eval": n_eval,
            "alpha": alpha, "mde": mde, "threshold": mean - mde}

# Say the release-blocking eval uses a 500-item suite for the quality gate.
q_pwr = power_calibrated_threshold(INCUMBENT_HISTORY["quality.helpfulness.mean"], n_eval=500)
print(f"quality gate — power-calibrated")
print(f"  incumbent mean:  {q_pwr['incumbent_mean']:.4f}")
print(f"  SD of history:   {q_pwr['sd']:.5f}")
print(f"  n_eval:          {q_pwr['n_eval']}")
print(f"  alpha:           {q_pwr['alpha']}")
print(f"  MDE:             {q_pwr['mde']:.5f}")
print(f"  threshold:       {q_pwr['threshold']:.4f}")
```

**Expected output:**

```
quality gate — power-calibrated
  incumbent mean:  0.8808
  SD of history:   0.00995
  n_eval:          500
  alpha:           0.05
  MDE:             0.00073
  threshold:       0.8800
```

**Checkpoint.** The power-calibrated threshold (≈ 0.8800) is *tighter* than the historical-baseline threshold (≈ 0.8605) because it uses a different variance — the SD of the per-run history (what noise do we see in 90 days of 500-item runs?) and the `1 / sqrt(n_eval)` tightening under the null-effect assumption. Chapter 2's guidance: power-calibrated gates are "used most often for A/B- or shadow-based gates where the metric is measured on production traffic" — the method's `n` is the live production sample size, which is often much larger than the offline suite's size. A plan that picks power-calibrated for an offline suite the way we did above is a plan whose gate is extremely strict; for release-blocking offline suites, historical-baseline with a 2-sd cushion is usually the more defensible choice.

The point of the exercise is not that one method is correct and the others wrong — it is that **the plan must declare which method it used, with the input parameters named**. Chapter 2: "A gate whose threshold was set by 'seemed right' is a gate that will not survive its first close call."

---

## Step 5 — point-estimate vs lower-confidence-bound gate treatment

Chapter 2 names two possible confidence-interval treatments per gate: point-estimate (`accuracy < 0.85`) or lower-confidence-bound (`accuracy_lcb_95 < 0.85`). LCB-based gates are more conservative (harder to trip) but more defensible under noise.

Walk a candidate at the margin of the historical-baseline quality gate under both treatments.

```python
def normal_lcb(mean, sd, n, z=1.96):
    """Lower 95% confidence bound on the mean under the normal approximation."""
    return mean - z * sd / math.sqrt(n)

# Historical-baseline threshold from Step 1 (recompute for clarity):
q_thr = historical_baseline_threshold(INCUMBENT_HISTORY["quality.helpfulness.mean"], cushion_in_sd=2.0)
threshold = q_thr["threshold"]

# Candidate A: measurably above the threshold, well inside the margin.
candidate_a = {"name": "cand-A-safe",    "score": 0.878, "sd": 0.11, "n": 500}
# Candidate B: nominally above the threshold, but the LCB dips below.
candidate_b = {"name": "cand-B-marginal","score": 0.863, "sd": 0.11, "n": 500}
# Candidate C: nominally below the threshold.
candidate_c = {"name": "cand-C-fail",    "score": 0.855, "sd": 0.11, "n": 500}

print(f"threshold (historical-baseline): {threshold:.4f}\n")
for c in [candidate_a, candidate_b, candidate_c]:
    lcb = normal_lcb(c["score"], c["sd"], c["n"])
    pe_block  = c["score"] < threshold
    lcb_block = lcb         < threshold
    print(f"{c['name']}  score={c['score']:.4f}  lcb95={lcb:.4f}  "
          f"point-estimate blocks? {pe_block}   LCB blocks? {lcb_block}")
```

**Expected output:**

```
threshold (historical-baseline): 0.8605

cand-A-safe      score=0.8780  lcb95=0.8684  point-estimate blocks? False   LCB blocks? False
cand-B-marginal  score=0.8630  lcb95=0.8534  point-estimate blocks? False   LCB blocks? True
cand-C-fail      score=0.8550  lcb95=0.8454  point-estimate blocks? True    LCB blocks? True
```

**Checkpoint — the Chapter-2 insight for CI treatment.** Three properties to read off.

1. On candidate A (well above threshold), both treatments agree — the candidate ships.
2. On candidate C (nominally below), both treatments agree — the candidate blocks.
3. **On candidate B (the marginal case), the two treatments disagree** — the point-estimate treatment passes the candidate (0.8630 > 0.8605), the LCB treatment blocks it (0.8534 < 0.8605). The whole distinction lives in this gap. Chapter 2's guidance: "Safety gates typically use LCB (a headline-risk regression should not be dismissed as noise); quality gates typically use point estimate on adequately-powered suites and LCB on smaller ones." The lab's quality gate on a 500-item suite is adequately powered, so point-estimate is defensible — but the plan still has to *declare* the choice, because the two treatments produce different verdicts on marginal candidates and "we usually pick whichever one is convenient" is not a defensible policy.

Walk the same comparison on the safety gate at its externally-committed threshold (0.98) and observe the asymmetry — the safety gate's LCB treatment is categorical here because the regression is a headline event.

---

## Step 6 — the `n_min` sample-size floor refuses to fire

Chapter 2's sample-size discipline: every gate declares its `n_min` (from mod-110 Chapter 2's YAML); a gate refuses to fire if the evaluated sample is smaller than the floor. **Refusing to fire is not the same as passing** — the plan escalates to the eval owner rather than returning a silent green.

Implement the floor:

```python
def evaluate_gate(score, sd, n, threshold, direction="ge", n_min=200, treatment="point-estimate"):
    """Return one of {'block', 'pass', 'insufficient_sample_escalate'}."""
    if n < n_min:
        return {"verdict": "insufficient_sample_escalate",
                "detail": f"n={n} < n_min={n_min}; escalate to eval owner"}
    if treatment == "point-estimate":
        comparator = score
    elif treatment == "lcb95":
        comparator = normal_lcb(score, sd, n)
    else:
        raise ValueError(treatment)
    if direction == "ge":
        passed = comparator >= threshold
    elif direction == "le":
        passed = comparator <= threshold
    else:
        raise ValueError(direction)
    return {"verdict": "pass" if passed else "block",
            "comparator": comparator, "threshold": threshold}

# Candidate B on the quality gate under three sample-size scenarios.
for n in [500, 200, 85]:
    verdict = evaluate_gate(score=0.863, sd=0.11, n=n, threshold=threshold,
                            direction="ge", n_min=200, treatment="lcb95")
    print(f"n={n:>3}: {verdict}")
```

**Expected output:**

```
n=500: {'verdict': 'block', 'comparator': 0.853353..., 'threshold': 0.8605...}
n=200: {'verdict': 'block', 'comparator': 0.84776...,  'threshold': 0.8605...}
n= 85: {'verdict': 'insufficient_sample_escalate', 'detail': 'n=85 < n_min=200; escalate to eval owner'}
```

**Checkpoint — the Chapter-2 insight for `n_min`.** Three properties to read off.

1. At `n=500` the candidate is blocked under LCB — the LCB (0.8534) is below the threshold (0.8605).
2. At `n=200` the candidate is *still* blocked — the LCB widens (0.8478) and remains below threshold.
3. At `n=85` the gate **refuses to fire** and escalates. This is not a silent green. Chapter 2: "The `n_min` gate refuses to fire if the evaluated sample is smaller than the floor. Refusing to fire is not the same as passing; the plan requires an escalation ('not enough data to gate; escalate to eval owner') rather than a silent green. This is the mod-101 Chapter 4 discipline restated in gate-mechanics language." A plan whose gates do not explicitly commit to a sample-size floor will produce non-reproducible verdicts on the first tail-of-the-week release when a batch job produced fewer completions than usual.

---

## Expected output

By the end of the lab, your notes should contain:

- A working `historical_baseline_threshold(history, cushion_in_sd)` that returns `(P05, bootstrap_sd, cushion, threshold)` for the quality gate (threshold ≈ 0.8605).
- A demonstration that the externally-committed safety threshold (0.98 from `safety_policy@v2.4#clause-3.2`) does not move when the incumbent drifts.
- Two copied-through derivations (SLA-committed latency, budget-committed cost) with the thresholds pinned to their source documents and the incumbent's mean recorded for context.
- A power-calibrated derivation for the quality gate that produces a *tighter* threshold (≈ 0.8800) than the historical-baseline method on the same history, with the MDE parameters named.
- A point-estimate-vs-LCB walk on three candidates (safe, marginal, fail) that shows the two treatments agree on the extremes and disagree on the marginal candidate — the gap Chapter 2 names as the whole reason the plan must declare its treatment.
- An `n_min` floor demonstration that a candidate with insufficient samples triggers `insufficient_sample_escalate`, not a silent pass.

## Follow-up

- **Exercise-01** productionises this whole workflow — authoring a release-gate plan for a real product with all five gate categories, three gates per category, the sample-size and CI treatments declared per gate, the rollback section with fast and slow criteria, and the change log with three demonstrative entries. The derivation arithmetic you walked here is the computation that appears in the plan's appendix for every baseline-relative and power-calibrated gate.
- **Lab 02** picks up Chapter 4's generated-crosswalk mechanics — building the three per-regime views from a single evidence table and detecting silent gaps as a build-time failure — on a canned evidence table small enough to walk by hand.
- **Lab 03** walks Chapter 6's three-axis frontier arithmetic — fixing any two of cost / wall-clock / coverage and showing the third is bounded; computing the effect of each reallocation lever numerically on a canned program shape.
- **Chapter 3's partial-generation discipline** composes directly with this lab: the warehouse queries that populate the model card's metrics section are the same `P05 / bootstrap_sd / threshold` computations you just ran, resolved against the mod-111 Chapter 5 warehouse. The card's metric table and the plan's gate derivation share the same substrate; keeping them coherent is what the drift-check from Chapter 3 enforces.
