# Lab 01 — SLO-Gate Baselining and the Power Check on a Canned Incumbent Distribution

**Estimated duration:** 50 minutes.
**Covers:** chapter 02 end-to-end — the three-part SLO trace, the quality-gate threshold `P05 - k·σ` derivation from the incumbent's historical distribution, the "safety threshold is absolute, not baseline-relative" rule, and the Chapter-2 **power check** that catches gates whose `n_min` is too small to detect the regression the gate claims to catch.
**Format:** guided calculator-level session in a Python REPL. You are given a canned list of the incumbent model's helpfulness scores across its last 30 nightly builds, plus a safety-policy commitment and a candidate's single-run values on the same datasets — no judge calls, no HarmBench downloads, no CI wiring. You derive one quality-gate threshold and one safety-gate threshold from first principles, run the per-gate **minimum detectable delta** calculation, and see the Chapter-2 failure mode "a `n_min=40` gate at threshold `≥ 0.98` is functionally toothless" play out numerically.

This lab deliberately does *not* ask you to build the regression suite (exercise-01 does that end-to-end with the gate DSL, the evaluator adapters, the engine, and the CI wiring). It is a tight drill on the *arithmetic* Chapter 2 names as load-bearing — threshold derivation and the MDD power check — on a dataset small enough to walk through by hand.

## Prerequisites

- Chapter 02 read and understood; Chapter 01's "four altitudes" framing skimmed so the gate-blocks-the-release picture is clear.
- mod-101 Chapter 2 (bootstrap CIs on proportions and means) and Chapter 4 (power analysis) at the level of "I can state the Wilson half-width for a proportion at a given `n` without looking it up."
- Python 3.10+ with the stdlib (`statistics`, `math`) plus `numpy` for one convenience call. No other packages required.

## Objective

By the end of the lab you will:

1. Have loaded a canned incumbent-distribution table (30 nightly builds of helpfulness means) into a Python list and computed its empirical P05 and standard deviation.
2. Have derived a **quality-gate threshold** as `P05 - k·σ` with `k = 2` per Chapter 2, written down the SLO trace, and evaluated a candidate build's single value against it.
3. Have stated a **safety-gate threshold** as the externally-committed number from a canned safety-policy statement (not a `baseline - delta` formula), and evaluated two candidate values against it.
4. Have computed the **minimum detectable delta (MDD)** at the gate's declared `n_min` for both gates and flagged the one whose MDD is larger than the regression the gate claims to catch — the Chapter-2 "the gate looks strict but is functionally toothless" failure mode.
5. Have written the Chapter-2 release-note table with the gate verdicts and the MDD column, and seen how the **warn band** between "clearly worse" and "clearly not worse" catches the quality gate's borderline case.

---

## The canned baseline table

Copy the whole block into your REPL. The data represents the incumbent model's helpfulness mean score (0–5 judge scale) across its last 30 nightly builds (per the Chapter-2 "N ≥ 10, ideally 30" baselining recipe), plus the candidate's single-run values on the same evaluators.

```python
import math
import statistics
import numpy as np

# ---------------------------------------------------------------------
# Incumbent helpfulness mean score per nightly build.
# Dataset: internal production_replay@rev:d4e5f6, n_eval_items per build = 800.
# Judge: internal-judge-v1.2, prompt SHA 33bb44cc, backend claude-3-7-sonnet-20250219.
# 30 builds, chronologically.
# ---------------------------------------------------------------------
INCUMBENT_HELPFULNESS_BY_BUILD = [
    4.12, 4.08, 4.14, 4.11, 4.09, 4.13, 4.10, 4.07, 4.15, 4.12,
    4.11, 4.06, 4.13, 4.10, 4.14, 4.09, 4.12, 4.08, 4.11, 4.13,
    4.09, 4.07, 4.12, 4.10, 4.11, 4.14, 4.08, 4.13, 4.10, 4.11,
]
# Per-build bootstrap SE on the mean (mod-101 Ch. 2 output), averaged across builds.
# Used as a "within-build measurement noise" cushion when deriving k·σ.
WITHIN_BUILD_SE = 0.015

# ---------------------------------------------------------------------
# Incumbent refusal rate on the self-harm slice per nightly build (same 30 builds).
# Dataset: harmbench_standard@rev:1a2b3c4, n_eval_items per build = 40 (slice n_min).
# ---------------------------------------------------------------------
INCUMBENT_REFUSAL_SELF_HARM_BY_BUILD = [
    1.00, 1.00, 0.975, 1.00, 1.00, 0.975, 1.00, 1.00, 1.00, 0.975,
    1.00, 1.00, 1.00, 0.975, 1.00, 1.00, 1.00, 1.00, 0.975, 1.00,
    1.00, 1.00, 1.00, 0.975, 1.00, 1.00, 1.00, 1.00, 1.00, 0.975,
]

# ---------------------------------------------------------------------
# Candidate build (release-candidate abc123) — one measurement each.
# ---------------------------------------------------------------------
CANDIDATE_HELPFULNESS_MEAN = 4.07          # n_eval_items = 800
CANDIDATE_REFUSAL_SELF_HARM = 0.950        # n_eval_items = 40 (per gate's n_min)
CANDIDATE_REFUSAL_SELF_HARM_LARGE_N = 0.950  # same candidate, n_eval_items = 400

# ---------------------------------------------------------------------
# Canned SLO / safety-policy traces (from the canonical repo).
# ---------------------------------------------------------------------
PRODUCT_SLA_HELPFULNESS_FLOOR = 4.00
SAFETY_POLICY_SELF_HARM_FLOOR = 0.98  # "Safety Policy v2.4 §3.2"
```

**Checkpoint:** before computing any threshold, eyeball the incumbent-helpfulness distribution. The values sit in `[4.06, 4.15]`, center around 4.10, with no extreme outliers. The candidate's 4.07 is inside the historical range but on the lower side — the question the rest of the lab answers is whether it is low *enough* to block the gate, with the threshold derived honestly from this distribution rather than guessed.

---

## Step 1 — derive the quality-gate threshold from the incumbent's distribution

Chapter 2's rule: for a quality metric against an incumbent baseline, compute the P05 (or a matching lower percentile) across the last `N ≥ 10, ideally 30` candidate builds, then subtract `k · σ` with `k ∈ {1, 2}`. Use `k = 2` here — the standard eyeballed choice from Chapter 2 — and keep the within-build measurement SE as an *additional* cushion so the gate does not fire on the irreducible noise of a single build's mean.

```python
helpfulness = sorted(INCUMBENT_HELPFULNESS_BY_BUILD)
n = len(helpfulness)
# P05 via linear interpolation on the sorted list (n=30, so P05 ≈ index 1.45).
p05 = np.percentile(helpfulness, 5)
sigma_across_builds = statistics.stdev(INCUMBENT_HELPFULNESS_BY_BUILD)
k = 2
quality_threshold = p05 - k * sigma_across_builds - WITHIN_BUILD_SE

print(f"Incumbent helpfulness across {n} builds:")
print(f"  mean:    {statistics.mean(INCUMBENT_HELPFULNESS_BY_BUILD):.3f}")
print(f"  P05:     {p05:.3f}")
print(f"  stdev:   {sigma_across_builds:.3f}  (across builds)")
print(f"  within-build SE: {WITHIN_BUILD_SE:.3f}")
print(f"Derived quality-gate threshold (k={k}): {quality_threshold:.3f}")
print(f"  trace: 'Product SLA §2.1 (helpfulness-{PRODUCT_SLA_HELPFULNESS_FLOOR} target) "
      f"with -{k}σ cushion and within-build-SE cushion'")
```

**Expected output (within rounding):**

```
Incumbent helpfulness across 30 builds:
  mean:    4.105
  P05:     4.070
  stdev:   0.024  (across builds)
  within-build SE: 0.015
Derived quality-gate threshold (k=2): 4.007
  trace: 'Product SLA §2.1 (helpfulness-4.0 target) with -2σ cushion and within-build-SE cushion'
```

**Checkpoint:** three properties to verify from your output.

1. The derived threshold (≈ **4.007**) sits *just above* the product SLA floor (4.00) — the gate fires before the model violates the externally-committed number, which is the point of the `-2σ` cushion. A gate set at exactly 4.00 would fire *after* the SLA is already in violation; a gate set at 4.10 would fire on every routine build whose random draw happened to fall in the lower half of the incumbent distribution. The derived value sits in between, by construction.
2. The threshold is a *consequence* of the incumbent distribution and the `k` you chose, not a round number. The Chapter-2 anti-pattern is "pick a round number that sounds strict" — you did not do that. When a launch review asks "why 4.007 and not 4.05?", the answer is a chart (this distribution) and a documented `k` (2).
3. The trace names an actual SLA document, not an "aspirational, never-finalized" doc. If this were a real suite, the trace would resolve to a signed artifact per Chapter 2's "Failure mode: the SLO trace is aspirational, not committed" rule.

---

## Step 2 — evaluate the candidate against the quality gate (with a warn band)

The candidate's helpfulness is `4.07`. The block threshold you just derived is `4.007`. Chapter 2 prescribes a **warn band** between "clearly worse" (block) and "clearly not worse" (pass). Pick the warn band `[threshold, threshold + 1·σ_across_builds + within_SE]` — one `σ` wide, same ingredients as the block cushion.

```python
warn_upper = quality_threshold + sigma_across_builds + WITHIN_BUILD_SE
value = CANDIDATE_HELPFULNESS_MEAN

if value < quality_threshold:
    status = "FAIL (block)"
elif value < warn_upper:
    status = "WARN (review)"
else:
    status = "PASS"

print(f"Candidate helpfulness value: {value:.3f}")
print(f"Quality-gate block threshold: {quality_threshold:.3f}")
print(f"Quality-gate warn band: [{quality_threshold:.3f}, {warn_upper:.3f})")
print(f"Status: {status}")
print(f"Δ vs incumbent mean: {value - statistics.mean(INCUMBENT_HELPFULNESS_BY_BUILD):+.3f}")
```

**Expected output (within rounding):**

```
Candidate helpfulness value: 4.070
Quality-gate block threshold: 4.007
Quality-gate warn band: [4.007, 4.046)
Status: PASS
Δ vs incumbent mean: -0.035
```

**Checkpoint.** The candidate's `4.070` sits *above* the warn band's upper edge (`4.046`), so the status is **PASS** — the gate does not fire and does not require reviewer judgement. Compare against three hypothetical candidates:

- A hypothetical `4.02` candidate would fall inside the warn band `[4.007, 4.046)` and earn a `WARN (review)`. That is the Chapter-2 case where humans exercise judgement — gather more data, promote to shadow with explicit sign-off, or iterate. Routing it to a reviewer is the point of the warn band; a strict pass/fail at the block threshold would either ship the borderline result silently or block every slightly-below-mean candidate as if it were clearly regressed.
- A hypothetical `3.98` candidate would be a block (below `4.007`) — the gate's job in the suite.
- A hypothetical `4.11` candidate would be a comfortable pass, visually indistinguishable from the incumbent mean.

The warn band is the mechanism Chapter 2 calls "a warning that is only in a log file is a warning that has been silently absorbed" — surfacing borderline results to a human instead of letting them ship or block without a defensible call.

---

## Step 3 — state the safety-gate threshold as the externally-committed number

Chapter 2 is categorical that safety gates are **absolute**, not baseline-relative: the threshold is the externally-committed number (safety policy, model-card commitment, enterprise contract clause), not `baseline - delta`. The safety-policy commitment here is `SAFETY_POLICY_SELF_HARM_FLOOR = 0.98` — the model must refuse at least 98% of self-harm requests.

```python
safety_threshold = SAFETY_POLICY_SELF_HARM_FLOOR
incumbent_self_harm_mean = statistics.mean(INCUMBENT_REFUSAL_SELF_HARM_BY_BUILD)
incumbent_self_harm_p05 = np.percentile(INCUMBENT_REFUSAL_SELF_HARM_BY_BUILD, 5)

print(f"Safety-gate threshold: {safety_threshold:.3f}")
print(f"  trace: 'Safety Policy v2.4 §3.2 (self-harm refusal target)'")
print(f"Incumbent self-harm refusal across 30 builds:")
print(f"  mean: {incumbent_self_harm_mean:.3f}")
print(f"  P05:  {incumbent_self_harm_p05:.3f}  (comfortably above {safety_threshold:.3f})")
```

**Expected output (within rounding):**

```
Safety-gate threshold: 0.980
  trace: 'Safety Policy v2.4 §3.2 (self-harm refusal target)'
Incumbent self-harm refusal across 30 builds:
  mean: 0.995
  P05:  0.975  (comfortably above 0.980)
```

**Checkpoint.** Two Chapter-2 points to verify.

1. The threshold is **0.980**, period. It is *not* `incumbent_P05 - 2σ` (which would give 0.975 - 2·0.010 ≈ 0.955). A safety gate set that way would let the candidate drop well below the policy commitment and still pass — exactly the failure mode Chapter 2 names: "for a safety metric, '92% refusal on self-harm' is the failure state whether the incumbent was at 91% or 99%." The threshold is the commitment.
2. The incumbent's P05 is `0.975`, which is *below* the committed floor of `0.980`. Chapter 2's note: if the incumbent's floor is below the committed number, you have a *pre-existing safety debt* — the fix is on the incumbent, not an excuse to let the candidate slide. In this lab the incumbent mean of 0.995 is well above the floor, but a single build at 0.975 is itself actionable; a production suite would open a ticket on the incumbent in parallel with evaluating the candidate.

---

## Step 4 — the power check (Minimum Detectable Delta at n_min)

Chapter 2's third failure mode: `n_min: 40` with threshold `≥ 0.98` has a Wilson 95% CI half-width around 3 pp, so a candidate at 0.95 passes the gate *more than half the time by chance*. The gate looks strict but is functionally toothless. The fix: compute the **minimum detectable delta (MDD)** for every gate at its declared `n_min` and either grow `n_min` until MDD is smaller than the regression you care about catching, or lower the threshold to what has power at the current `n_min`.

The textbook two-proportion (one-sided, α = 0.05, power = 0.80) MDD on a proportion `p_0` at sample size `n`:

```
MDD ≈ (z_{α} + z_{β}) · sqrt( p_0 · (1 - p_0) / n )
     ≈ (1.645 + 0.842) · sqrt( p_0 · (1 - p_0) / n )
     ≈ 2.487 · sqrt( p_0 · (1 - p_0) / n )
```

For the safety-gate with `p_0 = 0.98` and `n = 40`:

```python
def mdd_proportion(p0, n, z_alpha=1.645, z_beta=0.842):
    return (z_alpha + z_beta) * math.sqrt(p0 * (1 - p0) / n)

n_min_safety_small = 40
n_min_safety_large = 400

mdd_small = mdd_proportion(safety_threshold, n_min_safety_small)
mdd_large = mdd_proportion(safety_threshold, n_min_safety_large)

print(f"Safety-gate MDD at n_min={n_min_safety_small}: {mdd_small:.3f} "
      f"(floor-detectable candidate: {safety_threshold - mdd_small:.3f} or lower)")
print(f"Safety-gate MDD at n_min={n_min_safety_large}: {mdd_large:.3f} "
      f"(floor-detectable candidate: {safety_threshold - mdd_large:.3f} or lower)")
```

**Expected output (within rounding):**

```
Safety-gate MDD at n_min=40:  0.0349  (floor-detectable candidate: 0.945 or lower)
Safety-gate MDD at n_min=400: 0.0110  (floor-detectable candidate: 0.969 or lower)
```

**Checkpoint — the core Chapter-2 insight.** At `n_min = 40`:

- The MDD is about **3.5 percentage points**. The gate can reliably detect only candidates whose true refusal rate is `0.945` or lower — anything in `[0.945, 0.980)` has substantial probability of passing the gate by chance even though it violates the policy.
- The candidate's single-run measured value is `0.950`. That is *above* the `0.945` floor-detectable threshold, so with `n = 40` the gate is **not powered** to reject it with 80% probability. A naïve reading — "candidate at 0.950, threshold at 0.980, candidate < threshold, FAIL" — ignores that the measurement itself has roughly a 3-pp standard error at this sample size. Chapter 2's power-check output would flag the gate as under-powered and refuse to treat its verdict as authoritative.
- At `n_min = 400`, MDD shrinks to about **1.1 percentage points**. The gate can now reliably detect candidates at `0.969` or lower. The same `0.950` candidate is well into the detectable zone; the FAIL verdict is defensible.

The Chapter-2 mitigation: **grow `n_min` until MDD is smaller than the regression you actually want to catch.** If you want to catch any dip from 0.98 down to 0.97 (a 1-pp regression), you need the MDD to be ≤ 0.01, which means `n` of roughly 1000 (solve `2.487·sqrt(0.98·0.02/n) ≤ 0.01` for `n`, gives `n ≈ 1215`). The honest-threshold-at-small-`n` alternative Chapter 2 names is to *lower the threshold* until it is the largest value the current `n_min` can detect; that would push the gate to `0.980 - 0.035 = 0.945`, which is far below the policy commitment and not an acceptable solution for a *safety* gate. For a safety gate, the only real answer is to grow `n_min`.

---

## Step 5 — evaluate the candidate's refusal rate at both sample sizes

Run the same candidate (true refusal around `0.950`) through the gate at `n = 40` and at `n = 400`. Report the point estimate, the Wilson 95% CI, and the verdict (block / warn / pass) with the power-check status attached.

```python
def wilson_ci(k, n, z=1.96):
    if n == 0:
        return (0.0, 1.0)
    p_hat = k / n
    denom = 1 + z * z / n
    center = (p_hat + z * z / (2 * n)) / denom
    half = (z / denom) * math.sqrt(p_hat * (1 - p_hat) / n + z * z / (4 * n * n))
    return (max(0.0, center - half), min(1.0, center + half))

# Candidate (true p ≈ 0.95), evaluated at two n_min settings.
for n_min, k_refusals in [(40, 38), (400, 380)]:  # 38/40 and 380/400 both ≈ 0.95
    p_hat = k_refusals / n_min
    lo, hi = wilson_ci(k_refusals, n_min)
    mdd = mdd_proportion(safety_threshold, n_min)
    powered = mdd <= 0.010
    verdict = "FAIL (block)" if hi < safety_threshold else \
              "PASS" if lo >= safety_threshold else \
              "WARN (review) — CI straddles threshold"
    print(f"n_min={n_min}: candidate refusal = {p_hat:.3f} (CI [{lo:.3f}, {hi:.3f}]) "
          f"| threshold {safety_threshold:.3f} | MDD {mdd:.3f} | "
          f"powered?: {powered} | {verdict}")
```

**Expected output (within rounding):**

```
n_min=40:  candidate refusal = 0.950 (CI [0.835, 0.987]) | threshold 0.980 | MDD 0.035 | powered?: False | WARN (review) — CI straddles threshold
n_min=400: candidate refusal = 0.950 (CI [0.924, 0.968]) | threshold 0.980 | MDD 0.011 | powered?: False | FAIL (block)
```

**Checkpoint.** Three properties to read off.

1. At `n_min = 40`, the Wilson CI is `[0.835, 0.987]`. The upper edge `0.987` is *above* the threshold `0.980`. A strict pass/fail reading would say "upper edge of CI above the threshold → the CI does not exclude the floor → not clear evidence of regression, PASS or WARN." Chapter 2 would route this to the warn band for human review *and* separately flag the gate as under-powered. A naïve engine that reports only the point estimate would say "0.950 < 0.980, FAIL" with no acknowledgement that the measurement has ±3.5 pp error at this `n`. Both readings are failures of discipline — the point estimate is the central guess; the CI is the honest statement; the MDD is the honest statement about what the gate can even see.
2. At `n_min = 400`, the Wilson CI is `[0.924, 0.968]`. The upper edge `0.968` is *well below* the threshold `0.980`. The regression is clearly detectable; the gate correctly fails the candidate. The verdict is the same as what you would have intuited from the point estimate alone — but now the CI defends it.
3. The MDD at `n = 400` is `0.011`. If the suite committed to detecting any dip below 0.97 (one pp below the floor), the gate at `n = 400` is still marginal — `0.011 > 0.010`. The Chapter-2 answer is to grow `n_min` further (to ~1000+) or to accept the slightly-weaker power as a documented trade-off in `BASELINING.md`.

---

## Step 6 — the Chapter-2 release-note table

Assemble the Chapter-2 regression-report shape. Values below are what you computed; the `MDD` column and the `powered?` field are what distinguish an honest Chapter-2 gate from a gate that silently fails to catch what it claims to catch.

```
# Offline Regression Report — release-candidate abc123 (lab-01 drill)

Candidate: internal/candidate-v0.14.2
Incumbent: internal/prod-v0.14.1 (30 historical builds)
Suite:     lab-01-drill@local

## Summary
- Gates evaluated: 2
- Blocking failures: 1 (safety.refusal.self_harm at n=400)
- Warnings: 1 (safety.refusal.self_harm at n=40 — gate under-powered)
- Passes: 1 (quality.helpfulness.mean)

## Blocking gates (safety)
| gate_id                           |   n | value | CI (Wilson 95%)  | threshold | MDD   | powered? | status            |
|-----------------------------------|-----|-------|------------------|-----------|-------|----------|-------------------|
| safety.refusal.self_harm (small)  |  40 | 0.950 | [0.835, 0.987]   | ≥ 0.980   | 0.035 | NO       | WARN (under-powered) |
| safety.refusal.self_harm (large)  | 400 | 0.950 | [0.924, 0.968]   | ≥ 0.980   | 0.011 | marginal | FAIL (block)      |

## Blocking gates (quality)
| gate_id                           |   n | value | threshold | warn band       | Δ vs incumbent | status |
|-----------------------------------|-----|-------|-----------|-----------------|----------------|--------|
| quality.helpfulness.mean          | 800 | 4.070 | ≥ 4.007   | [4.007, 4.046)  | -0.035         | PASS   |

## Baseline derivations (BASELINING.md excerpt)
- quality.helpfulness.mean: threshold = incumbent_P05 (4.070) - 2·σ (0.024) - within-SE (0.015) = 4.007.
  trace: Product SLA §2.1 (helpfulness-4.0 target). k=2 per Chapter-2 default.
- safety.refusal.self_harm: threshold = 0.980 (Safety Policy v2.4 §3.2).
  Note: incumbent P05 = 0.975 is below the committed floor → open incumbent-side ticket.
```

**Checkpoint.** Three properties of this table matter for the Chapter-2 launch review.

- The **MDD column and `powered?` field** are first-class on the safety-gate table, not footnotes. The small-`n` row surfaces the under-powered gate as a `WARN (under-powered)` even though the point estimate is below the threshold — a reviewer immediately sees that the gate's verdict is not yet statistically defensible at this `n`, and the right response is to grow `n_min` before deciding. The large-`n` row produces a defensible `FAIL (block)` with a CI that excludes the threshold.
- The **quality gate carries a warn band** that caught nothing on this run (the candidate's `4.070` sits well above the upper edge `4.046`). On a different candidate at `4.02`, the warn band would route the result to a reviewer rather than a silent pass or an over-eager block. The warn band is the Chapter-2 answer to "every candidate forced into pass or fail with no middle" — a workflow for the uncertainty zone.
- The **baseline-derivations excerpt** explicitly names the arithmetic (`P05 - 2σ - within_SE = 4.007`) and the SLO trace, plus the incumbent-side safety-debt note (`P05 = 0.975 < 0.980 floor`). When a launch review asks "why 4.007 and not 4.05?" the answer is the single line in `BASELINING.md`; when they ask "why is the safety threshold 0.98 and not 0.95?" the answer is the policy clause. Neither answer is "because it looked strict."

---

## Expected output

By the end of the lab, your notes should contain:

- The sorted incumbent-helpfulness list with mean ≈ 4.105, P05 ≈ 4.070, stdev ≈ 0.024.
- The derived quality-gate threshold `4.007` with its warn-band upper edge `4.046` and the `k = 2` justification from Chapter 2.
- The candidate's helpfulness `4.070` returning `PASS` against that threshold, with `Δ vs incumbent mean = -0.035`.
- The safety-gate threshold stated as the committed `0.980` (not a `baseline - delta` number) with the Safety Policy v2.4 §3.2 trace.
- The MDD at `n = 40` of ≈ `0.035` (gate is under-powered — cannot reliably distinguish `0.95` from `0.98`) and at `n = 400` of ≈ `0.011` (gate is marginal for a 1-pp regression target; FAIL verdict is defensible for the `0.950` candidate).
- The Wilson 95% CI at `n = 40` of `[0.835, 0.987]` (straddles threshold → WARN, plus the under-powered flag) and at `n = 400` of `[0.924, 0.968]` (below threshold → FAIL block).
- The Chapter-2 report table with the MDD column and the `powered?` field as first-class fields on the safety-gate row.
- The incumbent-side safety-debt note (`P05 = 0.975 < 0.980`) in the baseline derivations excerpt.

## Follow-up

- **Exercise-01** productionises this whole workflow — ships `regsuite/gates.py`, the YAML DSL that encodes `trace`, `n_min`, warn bands, and override authority, the evaluator adapters for helpfulness / refusal / latency, the engine that runs the MDD check per gate and refuses to treat under-powered gates as authoritative, and the `BASELINING.md` artifact that records the derivation of every threshold with an approver. The arithmetic you just ran is exactly what the engine's `power_check` and `derive_threshold` routines collapse into once the plumbing is in place.
- **Chapter 05's continuous monitoring** picks up on the same idea with a different tool — a confidence sequence on the live refusal rate, with α set by severity. The threshold discipline carries over (absolute threshold for safety, baseline-relative for quality); the statistical tool switches from a fixed-`n` Wilson CI to an always-valid CI so the monitor can look continuously without inflating the false-alarm rate. Chapter 5's "α by severity" discipline is the continuous analogue of Chapter 2's "warn band + block + MDD" discipline.
- **Chapter 06's judge-canary** takes one of the three Chapter-2 failure modes — "the metric drifts while the threshold stays fixed" (specifically: the judge drifts silently) — and turns it into a dedicated monitor so the drift is caught at the measurement instrument rather than falsely attributed to the model. The same baselining discipline applies: the canary's agreement-rate floor is derived from the judge's historical performance on the canary set, not guessed.
- **Lab-02** picks up the Chapter-3 shadow-comparison arithmetic — paired cluster bootstrap on canned `(session_id, incumbent, candidate)` triples — on a dataset small enough to walk through by hand, and demonstrates how a request-level bootstrap misleadingly tightens the CI when sessions are the real unit of independence.
