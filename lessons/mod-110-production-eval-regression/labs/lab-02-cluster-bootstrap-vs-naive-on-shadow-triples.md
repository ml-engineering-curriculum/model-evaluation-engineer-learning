# Lab 02 — Cluster-Bootstrap vs. Naïve-Bootstrap on Canned Shadow Triples

**Estimated duration:** 60 minutes.
**Covers:** chapter 03 end-to-end — the two Chapter-3 failure modes of the naïve `mean delta + t-test` on shadow traffic (sessions are the real unit of independence, not requests; heavy-tailed serving metrics lie in the mean but speak at the P95) — with a side pass through chapter 01's "non-IID traffic" framing. This is the arithmetic drill behind the Chapter-3 rule *"the cluster is the unit of independence, not the request."*
**Format:** guided calculator-level session in a Python REPL. You are given a canned list of 40 shadow triples — `(session_id, incumbent_score, candidate_score, incumbent_ttft_ms, candidate_ttft_ms)` — across 10 sessions. You compute the delta two ways: a **naïve request-level bootstrap** that resamples individual requests, and a **paired cluster bootstrap** that resamples sessions and keeps their requests together. The two give the same point estimate but materially different confidence intervals — on this lab's data, the naïve CI excludes zero (and would ship the candidate) while the cluster CI includes zero (and routes to a wider yellow / investigate decision), demonstrating Chapter 3's "ignore clustering and you will call differences significant that are not." You then repeat the exercise on the TTFT column and see the mean-vs-P95 chapter-3 point at full numeric force.

This lab deliberately does *not* ask you to build the shadow analysis pipeline (exercise-02 does that end-to-end with the schema, the evaluator adapters, the stratification engine, and the green / yellow / red verdict). It is a tight drill on the *arithmetic* Chapter 3 names as load-bearing — the cluster bootstrap and the heavy-tailed percentile reporting — on a dataset small enough to walk through the mechanics by hand.

## Prerequisites

- Chapter 03 read and understood; Chapter 01 skimmed so the non-IID / interference framing is familiar.
- mod-101 Chapter 2 (bootstrap CIs) and Chapter 3 (paired-sample comparisons) at the level of "I can state why a paired bootstrap is tighter than an unpaired one on the same data." The *cluster* bootstrap generalises paired bootstrapping from "pair by prompt_id" to "cluster by session_id."
- Python 3.10+ with the stdlib (`random`, `statistics`, `math`) plus `numpy` for percentile computation. No other packages required.

## Objective

By the end of the lab you will:

1. Have loaded a canned 40-triple shadow table (10 sessions × 4 requests each, designed so sessions share a latent "topic effect") into a Python list and computed the per-session paired delta and the aggregate mean delta.
2. Have computed the 95% CI on the aggregate delta two ways — a **naïve request-level bootstrap** (resample 40 request indices with replacement) and a **paired cluster bootstrap** (resample 10 session indices with replacement, take all 4 requests per resampled session) — with `random.seed(17)` and 2000 resamples each, and observed that the cluster CI is roughly 2× wider.
3. Have read off the Chapter-3 pathology from the output: the naïve CI excludes zero (would declare the candidate significantly better and promote to A/B); the cluster CI includes zero (would route to investigation because the per-session deltas swing from `-0.5` to `+0.6` and the "aggregate mean is positive" story collapses once you count sessions as the unit of evidence).
4. Have run the same bootstrap on a canned TTFT distribution with 36 requests in a normal cluster (inc ≈ 400 ms, cand ≈ 430 ms) and 4 requests in a long-context cluster (inc = 1200 ms, cand = 1800 ms), and read the Chapter-3 heavy-tail point off the numbers: the mean delta is +87 ms (looks small) but the P95 delta is +600 ms (SLA-breaking), and reporting only the mean hides the regression the SLA actually cares about.
5. Have written the Chapter-3 reporting shape — the paired-delta table with cluster-robust CI, plus the full TTFT distribution reported as `mean [P50, P90, P95, P99]` rather than the mean alone.

---

## The canned shadow triples

Copy the whole block into your REPL. The schema is `(session_id, inc_judge, cand_judge, inc_ttft_ms, cand_ttft_ms)` per request. Judge scores are constant within a session to make the "sessions are the real unit of independence" point sharply numeric; a real shadow would have within-session jitter but the clustered structure is what is pedagogically load-bearing here. TTFTs are also constant within a session for the same reason; the four requests from session `S05` form a heavy-tailed subset modelling a long-context request pattern (Chapter 3's "long-context prompts, agentic multi-step tasks, users who paste enormous documents" cluster).

```python
import random
import math
import statistics
import numpy as np
from collections import defaultdict

# ---------------------------------------------------------------------
# Per-session triple values. 10 sessions × 4 requests each = 40 triples.
# Judge score constant within session (pedagogical simplification —
# real shadows have within-session jitter; the clustered structure is
# what matters for the CI mechanics).
# TTFTs also constant within session; S05 is the long-context session.
# ---------------------------------------------------------------------
SESSIONS = [
    # session_id, inc_judge, cand_judge, inc_ttft_ms, cand_ttft_ms
    ("S01", 4.0, 4.5,  400,  430),
    ("S02", 3.0, 3.4,  400,  430),
    ("S03", 4.5, 4.1,  400,  430),
    ("S04", 3.5, 3.7,  400,  430),
    ("S05", 4.0, 4.6, 1200, 1800),  # long-context session (heavy tail)
    ("S06", 3.2, 2.9,  400,  430),
    ("S07", 4.1, 4.5,  400,  430),
    ("S08", 3.8, 4.1,  400,  430),
    ("S09", 4.2, 3.7,  400,  430),
    ("S10", 3.5, 3.8,  400,  430),
]
REQS_PER_SESSION = 4

# Unroll to per-request records for the naive bootstrap.
TRIPLES = []
for sid, inc_j, cand_j, inc_t, cand_t in SESSIONS:
    for _ in range(REQS_PER_SESSION):
        TRIPLES.append({
            "session_id": sid,
            "inc_judge": inc_j,
            "cand_judge": cand_j,
            "inc_ttft": inc_t,
            "cand_ttft": cand_t,
        })

assert len(TRIPLES) == 40
assert len({t["session_id"] for t in TRIPLES}) == 10
```

**Checkpoint:** before computing any CI, eyeball the per-session judge deltas by hand.

- S01 +0.5, S02 +0.4, S03 −0.4, S04 +0.2, S05 +0.6, S06 −0.3, S07 +0.4, S08 +0.3, S09 −0.5, S10 +0.3.
- Mean across sessions: +0.15 (small positive).
- But individual sessions swing from −0.5 to +0.6 — the aggregate `+0.15` is not an obvious signal; three sessions (S03, S06, S09) are *worse*, and the two biggest wins (S01, S05) are not qualitatively different in size from the biggest losses (S09, S03). The question the rest of the lab answers is: given this per-session spread, how much evidence does the aggregate carry about whether the candidate is actually better?

---

## Step 1 — compute the aggregate judge delta two different-shape ways

Two equally-defensible point estimates of the "candidate minus incumbent" judge delta:

- **Request-weighted mean delta** — average all 40 per-request deltas. Longer sessions contribute more weight. In this lab's data, every session has the same length (4), so this equals the session-weighted mean.
- **Session-weighted mean delta** — average the 10 per-session deltas (each session is one observation). The Chapter-3 cluster-bootstrap resamples at this level of granularity.

```python
request_deltas = [t["cand_judge"] - t["inc_judge"] for t in TRIPLES]
session_deltas = [cand_j - inc_j for _, inc_j, cand_j, _, _ in SESSIONS]

print(f"Request-weighted mean judge delta (n={len(request_deltas)}): "
      f"{statistics.mean(request_deltas):+.3f}")
print(f"Session-weighted mean judge delta (n={len(session_deltas)}):  "
      f"{statistics.mean(session_deltas):+.3f}")
print()
print("Per-session deltas (for eyeballing the spread):")
for (sid, inc_j, cand_j, _, _) in SESSIONS:
    print(f"  {sid}: {inc_j:.1f} → {cand_j:.1f}  delta {cand_j - inc_j:+.2f}")
print(f"  stdev across session deltas: {statistics.stdev(session_deltas):.3f}")
```

**Expected output (within rounding):**

```
Request-weighted mean judge delta (n=40): +0.150
Session-weighted mean judge delta (n=10):  +0.150

Per-session deltas (for eyeballing the spread):
  S01: 4.0 → 4.5  delta +0.50
  S02: 3.0 → 3.4  delta +0.40
  S03: 4.5 → 4.1  delta -0.40
  S04: 3.5 → 3.7  delta +0.20
  S05: 4.0 → 4.6  delta +0.60
  S06: 3.2 → 2.9  delta -0.30
  S07: 4.1 → 4.5  delta +0.40
  S08: 3.8 → 4.1  delta +0.30
  S09: 4.2 → 3.7  delta -0.50
  S10: 3.5 → 3.8  delta +0.30
  stdev across session deltas: 0.398
```

**Checkpoint.** Both point estimates are `+0.150`. The point estimate is *not* where the bootstrap choices will diverge — Chapter 3's argument is about the CI, not the mean. The session-delta standard deviation of `0.398` is the between-session spread that the cluster bootstrap captures and the naïve request-level bootstrap throws away.

---

## Step 2 — the naïve request-level bootstrap

Chapter 3's anti-pattern: treat every request as one independent draw from the request distribution, resample the 40 requests with replacement, compute the mean per resample, take the 2.5th and 97.5th percentiles. This is what a pipeline would do if it ignored the `session_id` column — which, per Chapter 3, is the single most common statistical mistake in production eval.

```python
def naive_request_bootstrap_ci(deltas, n_boot=2000, seed=17):
    random.seed(seed)
    n = len(deltas)
    stats = []
    for _ in range(n_boot):
        resample = [deltas[random.randrange(n)] for _ in range(n)]
        stats.append(statistics.mean(resample))
    stats.sort()
    lo = stats[int(0.025 * n_boot)]
    hi = stats[int(0.975 * n_boot)]
    return lo, hi

naive_lo, naive_hi = naive_request_bootstrap_ci(request_deltas)
print(f"Naive request-level bootstrap CI (n={len(request_deltas)}, 2000 resamples): "
      f"[{naive_lo:+.3f}, {naive_hi:+.3f}]")
```

**Expected output (within rounding — exact values with `random.seed(17)`):**

```
Naive request-level bootstrap CI (n=40, 2000 resamples): [≈ +0.030, ≈ +0.270]
```

**Checkpoint — closed-form sanity check.** The sample variance of the 40 request-level deltas is `(4 · sum_of_squared_session_deviations) / 39 = 4 · 1.425 / 39 ≈ 0.1462`; the request-level standard error is `sqrt(0.1462 / 40) ≈ 0.0604`; the 95% CI is approximately `0.150 ± 1.96 · 0.0604 = [0.031, 0.269]`. The bootstrap CI matches up to resampling noise.

**Read the Chapter-3 pathology.** The naïve CI `[+0.030, +0.270]` **excludes zero**. A launch review reading this one line would conclude "candidate is significantly better than incumbent; promote to A/B." The next step explains why this conclusion is not supported by the data when sessions are the unit of independence.

---

## Step 3 — the paired cluster bootstrap

Chapter 3's prescription: the *session* is the unit of independence, not the request. Resample session indices with replacement; for each resampled session, take *all four* of its triples; compute the mean delta across the flattened resample. The point estimate stays at `+0.150`; the CI reflects the true between-session variance.

```python
def cluster_bootstrap_ci(sessions, reqs_per_session, n_boot=2000, seed=17):
    random.seed(seed)
    n_sessions = len(sessions)
    stats = []
    for _ in range(n_boot):
        resampled_sids = [random.randrange(n_sessions) for _ in range(n_sessions)]
        # Expand each resampled session to its reqs_per_session delta values.
        flat_deltas = []
        for i in resampled_sids:
            _, inc_j, cand_j, _, _ = sessions[i]
            flat_deltas.extend([cand_j - inc_j] * reqs_per_session)
        stats.append(statistics.mean(flat_deltas))
    stats.sort()
    lo = stats[int(0.025 * n_boot)]
    hi = stats[int(0.975 * n_boot)]
    return lo, hi

cluster_lo, cluster_hi = cluster_bootstrap_ci(SESSIONS, REQS_PER_SESSION)
print(f"Cluster bootstrap CI (n_sessions=10, 2000 resamples): "
      f"[{cluster_lo:+.3f}, {cluster_hi:+.3f}]")

print()
print(f"Naive width:   {naive_hi - naive_lo:+.3f}")
print(f"Cluster width: {cluster_hi - cluster_lo:+.3f}")
print(f"Ratio:         {(cluster_hi - cluster_lo) / (naive_hi - naive_lo):.2f}×")
```

**Expected output (within rounding — exact values with `random.seed(17)`):**

```
Cluster bootstrap CI (n_sessions=10, 2000 resamples): [≈ -0.10, ≈ +0.39]

Naive width:   ≈ 0.240
Cluster width: ≈ 0.490
Ratio:         ≈ 2.05×
```

**Checkpoint — closed-form sanity check.** The sample variance of the 10 session-level deltas is `1.425 / 9 ≈ 0.1583`; the cluster-level standard error on the mean is `sqrt(0.1583 / 10) ≈ 0.1259`; the 95% CI is approximately `0.150 ± 1.96 · 0.1259 = [−0.097, +0.397]`. The bootstrap matches up to resampling noise.

**Read the Chapter-3 result.** Three properties to verify from your output:

1. The cluster CI `[−0.10, +0.39]` **includes zero**. The naïve CI said "promote to A/B"; the cluster CI says "within noise given 10 independent sessions — investigate before promoting." Same data, same point estimate, two different decisions. Chapter 3 is categorical about which is correct: *the cluster is the unit of independence*, and the naïve CI is systematically too tight because it treats four requests from the same session as four independent pieces of evidence when they are really one.
2. The cluster CI is roughly **twice as wide** as the naïve CI. The ratio depends on `reqs_per_session`: in this lab the "effective sample size" penalty is approximately `sqrt(reqs_per_session) = 2×`, a specific instance of the Chapter-3 rule that the *design effect* for clustered data grows with the within-cluster correlation and the cluster size. Longer sessions and higher within-session correlation widen the CI further; this lab's constant-within-session scores are the extreme case where the effective sample size equals the number of sessions.
3. The sign of your ship/hold decision flipped. This is the Chapter-3 point that justifies the extra plumbing: if your pipeline resamples requests, you will report confidence intervals that let the candidate ship on evidence that is not actually there. A production shadow analysis that misses this will produce a false-positive promotion at exactly the moment the right call is "investigate."

---

## Step 4 — the heavy-tailed TTFT distribution

Chapter 3's third non-IID violation is heavy tails. The TTFT column in this lab's data is constant within session but varies between sessions: 36 requests at `(inc=400, cand=430)` and 4 requests (session S05, long-context) at `(inc=1200, cand=1800)`. The Chapter-3 rule is that the mean lies about SLA-relevant behaviour; the P95 and P99 tell the real story.

```python
inc_ttft_all = [t["inc_ttft"] for t in TRIPLES]
cand_ttft_all = [t["cand_ttft"] for t in TRIPLES]

def summary_stats(values):
    arr = np.array(values)
    return {
        "mean": float(np.mean(arr)),
        "p50": float(np.percentile(arr, 50)),
        "p90": float(np.percentile(arr, 90)),
        "p95": float(np.percentile(arr, 95)),
        "p99": float(np.percentile(arr, 99)),
    }

inc_s = summary_stats(inc_ttft_all)
cand_s = summary_stats(cand_ttft_all)
print(f"{'metric':<10}  {'inc_ttft':>10}  {'cand_ttft':>10}  {'delta':>8}")
for k in ("mean", "p50", "p90", "p95", "p99"):
    print(f"{k:<10}  {inc_s[k]:>10.1f}  {cand_s[k]:>10.1f}  {cand_s[k]-inc_s[k]:>+8.1f}")
```

**Expected output (within rounding — exact percentile values from numpy's linear interpolation):**

```
metric       inc_ttft   cand_ttft     delta
mean            480.0       567.0     +87.0
p50             400.0       430.0     +30.0
p90             592.0       884.0    +292.0
p95            1200.0      1800.0    +600.0
p99            1200.0      1800.0    +600.0
```

**Checkpoint — read the Chapter-3 heavy-tail point off the numbers.**

- The **mean delta is `+87 ms`** — a shadow report that quoted only the mean would say "TTFT regressed by 87 ms on average, probably within noise." The release might still ship.
- The **P50 delta is `+30 ms`** — the median request got slightly slower, not dramatically.
- The **P95 delta is `+600 ms`** — the SLA-relevant tail got six times worse. On a P95 chat SLA at 500 ms that was already tight at the incumbent's 1200 ms, the candidate's 1800 ms is almost certainly out of SLA.
- The **mean and the P95 point in the same direction here (both positive) but differ by almost an order of magnitude in size.** Chapter 3's rule: the percentile that the SLA cares about is a *product decision*, not an eval decision, and the shadow report must present the full distribution so the launch review can read the SLA against the number it actually cares about.

A shadow report that says "mean TTFT +87 ms, within acceptable noise" and does not report P95 has silenced the information that would have blocked the release.

---

## Step 5 — the Chapter-3 reporting shape

Assemble the two artifacts into a single release-note table in the Chapter-3 reporting shape. Values below are what you computed; the cluster-robust CI column and the per-percentile breakdown are what distinguish a defensible shadow report from the Chapter-3 anti-pattern.

```
# Shadow Report — release-candidate abc123 vs incumbent prod-v0.14.1 (lab-02 drill)

Window: lab-02 canned triples (10 sessions × 4 requests = 40 requests)
Cluster unit for CIs: session_id (n_sessions = 10)
Judge:  internal-judge-v1.2 (canned scores for pedagogy)

## Quality metrics (paired, judge-graded)
| metric                  | inc mean | cand mean |     Δ | naive CI (ignores clustering) | cluster CI (session-level, correct) | decision |
|-------------------------|----------|-----------|-------|-------------------------------|-------------------------------------|----------|
| helpfulness (0–5)       |     3.78 |      3.93 | +0.15 | [+0.03, +0.27] (excludes 0)   | [−0.10, +0.39] (includes 0)         | yellow — investigate; promote to A/B only after a longer shadow |

## Serving metrics (heavy-tailed — full distribution)
| metric    | inc mean | cand mean |  inc P50 | cand P50 | inc P90 | cand P90 | inc P95 | cand P95 | ΔP95 |
|-----------|----------|-----------|----------|----------|---------|----------|---------|----------|------|
| TTFT (ms) |     480  |      567  |      400 |      430 |     592 |      884 |    1200 |     1800 | +600 |

## Chapter-3 reading
- Judge delta point estimate is +0.15 (in either weighting).
- Ignoring session clustering (naive bootstrap) gives a tight CI [+0.03, +0.27] that excludes 0. Ignoring the 10-way session structure and treating 40 requests as independent is the Chapter-3 anti-pattern — "the CI will look tighter than the reality, and you will call differences significant that are not."
- Using the session as the cluster unit (cluster bootstrap) gives CI [−0.10, +0.39] that includes 0. On 10 sessions with between-session stdev 0.40, +0.15 is not distinguishable from noise; three of the ten sessions are negative.
- Decision: yellow / investigate. Do not promote to A/B on the strength of the aggregate alone; either run the shadow for more sessions, or stratify by the axis that explains the between-session spread.
- TTFT: mean delta +87 ms is misleading. P95 delta +600 ms is SLA-breaking under any interactive-chat P95 SLA in the sub-second range (the Chapter-3 heavy-tail rule). Report the full distribution; let the launch review read the SLA against the percentile it actually promises.
```

**Checkpoint.** Three properties of this table matter for the Chapter-3 launch review.

- The **naïve CI and the cluster CI are both shown**, with a one-line explanation of why they disagree and which is correct. Hiding the naïve column would be more concise but would lose the pedagogical point — showing it side-by-side is what makes "the unit of independence matters" legible to someone who is seeing the result for the first time.
- The **TTFT report shape is distribution, not mean**. The `mean [P50, P90, P95, P99]` columns exist exactly so a launch review can read the SLA at the percentile it was promised. Chapter 3's "mean TTFT is nearly useless; P95 and P99 are what the SLA lives on" rule is enforced by the shape of the table, not by a reviewer remembering to ask.
- The **decision is `yellow — investigate`, not green or red.** The per-session spread is large relative to the aggregate delta; the right next step is to extend the shadow window (more sessions) or to stratify (find the latent axis that explains the between-session variation). Pre-registering the green / yellow / red thresholds before running the shadow — exercise-02's `SHADOW_PLAN.md` deliverable — is what keeps this decision defensible when the numbers come in.

---

## Expected output

By the end of the lab, your notes should contain:

- The 40-triple shadow table (10 sessions × 4 requests) loaded with constant-within-session judge scores and the heavy-tailed TTFT structure, verified by the length and cluster-count asserts.
- Both point estimates of the judge delta (`+0.150` under either weighting on this uniform-length data), plus the per-session delta list with its between-session stdev of `0.398`.
- The naïve request-level bootstrap CI `[+0.030, +0.270]` (excludes zero, "significant" verdict) and its closed-form Wald reference (`0.15 ± 1.96 · 0.0604`).
- The paired cluster bootstrap CI `[−0.10, +0.39]` (includes zero, "within noise" verdict) and its closed-form reference (`0.15 ± 1.96 · 0.126`), roughly 2× wider than the naïve CI.
- The TTFT distribution table showing mean `+87 ms` but P95 `+600 ms` — the Chapter-3 heavy-tail rule at full numeric force.
- The Chapter-3 reporting-shape table that presents both CIs side by side, the full TTFT percentile breakdown, and a `yellow / investigate` verdict that reflects the per-session spread.

## Follow-up

- **Exercise-02** productionises this workflow — defines the `ShadowTriple` schema, ships the paired cluster bootstrap as a reusable function with a unit test that verifies the CI widens correctly under session-level correlation, stratifies by weekday / weekend, mobile / desktop, English / non-English, and new / tenured cohorts, reports serving metrics as full distributions per Chapter 3, and emits a verdict against a pre-registered `SHADOW_PLAN.md`. The cluster-bootstrap arithmetic you just ran is what `shadow_analysis/bootstrap.py`'s `paired_cluster_bootstrap(triples, cluster_key="session_id")` collapses into once the schema and the evaluators are in place.
- **Chapter 04's A/B** carries the Chapter-3 cluster-unit discipline into the experimental setting — the randomization unit must be the smallest unit at which SUTVA is plausible for the primary outcome (session for turn-level metrics, user for retention metrics), and the CIs must be at the randomization unit (cluster bootstrap by that unit). The same arithmetic you ran here is what the A/B analysis uses on the user-level primary metric; the plumbing differs (exposure assignment is logged in advance; the two arms are separate samples rather than two columns of a paired observation) but the core "cluster is the unit of independence, not the request" rule is identical.
- **Chapter 05's continuous monitoring** picks up on the heavy-tail point: when the live TTFT metric slides, a confidence sequence on the P95 (not on the mean) is the right monitor shape. The same `mean [P50, P90, P95, P99]` reporting discipline carries over, with α set by severity and the Chapter-5 "fixed-`n` for shadow and A/B; confidence sequences for always-on monitors" rule placing the tool.
- **Lab-03** picks up the Chapter-4 CUPED variance-reduction arithmetic — compute `θ = Cov(Y, X) / Var(X)` on a canned user-level pre/during dataset, form the adjusted outcome, and see the `(1 - ρ²)` variance reduction compared to a naïve difference of means. The cluster-vs-naïve-bootstrap mechanic from this lab is the Chapter-3 analogue for shadow; the CUPED mechanic from lab-03 is the Chapter-4 analogue for A/B. Both are variance-reduction stories told on the same underlying arithmetic: identify the structure the naïve pipeline ignored, and spend a few lines of code to recover the information it lost.
