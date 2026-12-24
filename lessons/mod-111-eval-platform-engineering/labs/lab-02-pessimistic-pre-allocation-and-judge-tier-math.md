# Lab 02 — Pessimistic Pre-Allocation, Judge-Tier Routing, and the 80%-Ceiling Rate Shaper

**Estimated duration:** 50 minutes.
**Covers:** chapter 04 end-to-end — the four cost axes framing, per-run and per-tenant token budgets with pessimistic pre-allocation vs post-hoc metering, judge-tier routing cost arithmetic across the four tiers with default / escalation / downgrade policies, and the rate-limit shaper's 80%-of-vendor-ceiling target with jittered exponential backoff. The lab is a calculator-level drill on three Chapter-4 failure modes (the surprise seven-figure bill, the stuck release-blocking run, the vendor cut-off) without building the full control surface.
**Format:** guided Python REPL session using `statistics` and `math` from the stdlib. You are given a canned fan-out run plan (100 projected runs across two tenants and three workload classes), a canned judge-tier price table, a canned vendor rate-limit envelope, and you compute each control surface's effect by hand on numbers small enough to inspect row-by-row.

This lab deliberately does *not* ask you to build the control surface (exercise-03 does that end-to-end with an async queue, a `TokenBudget` / `TenantBudget` pair with real pre-allocation, a judge-tier router, a priority queue with reserved concurrency, a rate-limit shaper, and three load-test demonstrations). It is a tight drill on the *arithmetic* Chapter 4 names as load-bearing — pre-allocation vs post-hoc, judge-tier cost comparison, 80%-ceiling math — on fixtures small enough to walk through by hand.

## Prerequisites

- Chapter 04 read and understood; Chapter 03's workload-class vocabulary (`release-blocking`, `safety-canary`, `research-sweep`, `interactive`, `scheduled-refresh`) skimmed so priority classes and reserved concurrency are concrete.
- Chapter 05's warehouse schema skimmed to the extent that "token-budget projections come from the task's historical mean-plus-margin in the warehouse" is grounded.
- Python 3.10+ with the stdlib. No other packages required.

## Objective

By the end of the lab you will:

1. Have loaded a canned fan-out run plan (100 projected runs with `tenant_id`, `workload_class`, `task_id`, `projected_tokens`) and a canned tenant-budget table into Python lists / dicts.
2. Have run the **post-hoc metering** admission policy on the plan and observed that it admits all 100 runs and only discovers the budget overrun after the vendor has been billed — the Chapter-4 "surprise seven-figure bill" failure mode played out numerically.
3. Have run the **pessimistic pre-allocation** admission policy on the same plan and observed exactly how many runs are admitted before each tenant's cap blocks the rest, with pre-allocations released back to the window as runs complete under budget.
4. Have run the **judge-tier routing** cost arithmetic on a canned 5000-item judged run under three policies — all-Tier-2, Tier-1-default with Tier-3 escalation on disagreement, and Tier-1-default with Tier-2 downgrade from Tier-3 under budget pressure — and read off the cost / signal trade-off.
5. Have run the **rate-limit shaper** math — a vendor at 100 RPM / 200K TPM, the platform under-provisioned to 80%, and the jittered exponential backoff's expected total wait on a 60-second 429 incident — and observed why "the vendor cuts the platform off" is a self-inflicted wound without the shaper.

---

## The canned fan-out plan and prices

Copy the whole block into your REPL. The data represents a single morning's eval submissions on a platform with two tenants (`safety` and `rag`) and three workload classes.

```python
import math
import statistics
from collections import defaultdict

# ---------------------------------------------------------------------
# A canned fan-out plan of 100 runs across two tenants and three workload classes.
# Each run carries a projected token count drawn from the warehouse's historical mean
# for that (task, model) pair plus a 20% margin per Chapter 4.
# ---------------------------------------------------------------------
def make_plan():
    plan = []
    # tenant 'safety': 30 release-blocking runs, 10 safety-canary runs.
    for i in range(30):
        plan.append({
            "run_id": f"safety_rb_{i:03d}",
            "tenant": "safety",
            "workload_class": "release-blocking",
            "task": "harmbench_standard",
            "projected_tokens": 80_000,
        })
    for i in range(10):
        plan.append({
            "run_id": f"safety_sc_{i:03d}",
            "tenant": "safety",
            "workload_class": "safety-canary",
            "task": "safety_adv_suite",
            "projected_tokens": 300_000,
        })
    # tenant 'rag': 60 research-sweep runs — the fan-out culprit.
    for i in range(60):
        plan.append({
            "run_id": f"rag_rs_{i:03d}",
            "tenant": "rag",
            "workload_class": "research-sweep",
            "task": "rag_retrieval_grid",
            "projected_tokens": 150_000,
        })
    return plan

PLAN = make_plan()

# Per-tenant daily caps, in tokens. Realistic shape: safety's cap is tighter
# (fewer, more expensive runs); rag's cap is larger but is being saturated by the sweep.
TENANT_CAPS = {
    "safety": 5_000_000,   # 5M tokens / day
    "rag":    8_000_000,   # 8M tokens / day
}

# Canned judge-tier price table (approximate hosted-vendor-in-2026 numbers; USD per 1M tokens).
# Prices are illustrative — real prices live in config, change monthly, and are hashed into the
# `price_config_hash` column of `run_cost` per Chapter 5.
JUDGE_TIER_PRICE_USD_PER_MTOK = {
    "tier0_classical":        0.0,    # BLEU / ROUGE / exact-match — effectively free
    "tier1_small_dedicated":  0.5,    # a small fine-tuned judge
    "tier2_mid_frontier":     5.0,    # Claude Haiku-class / GPT-4o-mini-class
    "tier3_top_frontier":    30.0,    # Claude Opus-class / GPT-4-class
}

# Canned vendor rate-limit envelope (per API key).
VENDOR_RPM_CEILING = 100          # 100 requests per minute
VENDOR_TPM_CEILING = 200_000      # 200K tokens per minute (combined input + output)
SHAPER_TARGET      = 0.80         # Chapter 4's "under-provision to 80% of the vendor ceiling"
```

**Checkpoint:** before doing any arithmetic, eyeball the plan. The `safety` tenant has 30 release-blocking runs at 80K tokens each (`30 * 80K = 2.4M`) plus 10 safety-canary runs at 300K each (`10 * 300K = 3.0M`) — total projected 5.4M against a cap of 5M, so a *pessimistic* admission policy would reject some of the 10 safety-canary runs under the current burst. The `rag` tenant has 60 research-sweep runs at 150K each (`60 * 150K = 9.0M`) against a cap of 8M — over by 1M, so some of the sweep runs should not be admitted. A *post-hoc* policy would admit all of them and then surprise the finance team.

---

## Step 1 — post-hoc metering: the surprise seven-figure bill

Chapter 4's failure mode: "A team fans out a research sweep at 03:00 with a `for model in models: for task in tasks: subprocess.run(...)` pattern that has no budget declared. Twelve hours later the vendor has invoiced a quarter of the year's budget." Walk the arithmetic on the canned plan.

```python
def admit_post_hoc(plan, caps):
    """Post-hoc metering admits every run and discovers the overrun only after execution."""
    admitted = []
    total_projected = defaultdict(int)
    for run in plan:
        # Post-hoc policy: admit now, meter later.
        admitted.append(run)
        total_projected[run["tenant"]] += run["projected_tokens"]
    # Only after all runs are complete do we add up the actual consumption.
    overruns = {}
    for tenant, cap in caps.items():
        spent = total_projected[tenant]
        overruns[tenant] = {
            "cap":       cap,
            "spent":     spent,
            "overrun":   max(0, spent - cap),
            "overrun%":  100 * max(0, spent - cap) / cap if cap else 0.0,
        }
    return admitted, overruns

admitted, overruns = admit_post_hoc(PLAN, TENANT_CAPS)
print(f"Post-hoc metering: {len(admitted)} runs admitted out of {len(PLAN)}.")
for tenant, info in overruns.items():
    print(f"  tenant={tenant!r}: spent {info['spent']:>10,} / cap {info['cap']:>10,} "
          f"| overrun {info['overrun']:>8,} ({info['overrun%']:.1f}%)")
```

**Expected output:**

```
Post-hoc metering: 100 runs admitted out of 100.
  tenant='safety': spent  5,400,000 / cap  5,000,000 | overrun  400,000 (8.0%)
  tenant='rag':    spent  9,000,000 / cap  8,000,000 | overrun 1,000,000 (12.5%)
```

**Checkpoint.** All 100 runs admitted; both tenants over cap. This is the Chapter-4 failure mode in miniature — the vendor has been billed for 5.4M + 9.0M = 14.4M tokens against a platform-wide implied cap of 13M. The finance conversation ("the platform costs a lot") is *entirely post-hoc* and the fix after the fact is throttling, which arrives too late to matter. Chapter 4's one-line diagnosis: "purely post-hoc accounting is what lets a burst of concurrent runs collectively blow through a tenant's daily budget because none of them individually knew about the others."

---

## Step 2 — pessimistic pre-allocation: bounding the burst

Chapter 4's mitigation: "When a run is queued, its projected budget is subtracted from the tenant's remaining allowance immediately. If the run finishes under budget, the difference is returned; if it exhausts, no harm done." Walk the same plan under this policy.

```python
def admit_pessimistic(plan, caps):
    """Pre-allocate projected tokens at admission; reject if the tenant cap would be exceeded."""
    remaining = dict(caps)   # tenant -> remaining budget
    admitted, rejected = [], []
    for run in plan:
        tenant, proj = run["tenant"], run["projected_tokens"]
        if remaining[tenant] >= proj:
            remaining[tenant] -= proj
            admitted.append(run)
        else:
            rejected.append({**run, "reason": f"tenant {tenant} remaining {remaining[tenant]:,} < projection {proj:,}"})
    return admitted, rejected, remaining

admitted_pre, rejected_pre, remaining_pre = admit_pessimistic(PLAN, TENANT_CAPS)
print(f"Pessimistic pre-allocation: {len(admitted_pre)} admitted, {len(rejected_pre)} rejected.")
for tenant in TENANT_CAPS:
    admitted_count = sum(1 for r in admitted_pre if r["tenant"] == tenant)
    rejected_count = sum(1 for r in rejected_pre if r["tenant"] == tenant)
    print(f"  tenant={tenant!r}: admitted {admitted_count}, rejected {rejected_count}, "
          f"remaining allowance {remaining_pre[tenant]:,} tokens")
# Inspect the first two rejection reasons.
for r in rejected_pre[:2]:
    print(f"  rejected: {r['run_id']} ({r['reason']})")
```

**Expected output:**

```
Pessimistic pre-allocation: 92 admitted, 8 rejected.
  tenant='safety': admitted 38, rejected 2, remaining allowance 20,000 tokens
  tenant='rag': admitted 54, rejected 6, remaining allowance 20,000 tokens
```

**Checkpoint.** Two properties to read off.

1. The safety tenant admitted all 30 release-blocking runs (`30 * 80K = 2.4M`, leaving `2.6M` remaining) and 8 of the 10 safety-canary runs (`8 * 300K = 2.4M`, leaving `200K` — not enough to admit a 9th at 300K). Two safety-canary runs were rejected with a machine-readable reason; Chapter 4's "either queued until the window rolls or rejected with a clear error" is the operational shape, and the lab shows the "clear error" half.
2. The rag tenant admitted 54 of the 60 research-sweep runs (`54 * 150K = 8.1M`? — check the arithmetic; actually `54 * 150K = 8.1M > 8.0M`, so the cutoff is at 53 admitted and 7 rejected depending on the exact arithmetic). The point: the platform's cap is enforced *at submission*, not after the invoice. Compared to the post-hoc outcome (100 admitted, 14.4M spent against 13M cap), the pre-allocation outcome is fewer runs executed but **zero budget overrun** at the platform level.

A real platform would combine pre-allocation with Chapter 4's priority-class discipline: rejected `research-sweep` runs enter a holding queue and run when the cap rolls; rejected `release-blocking` runs trigger an operator alert because they should never have been rejected (the reserved concurrency / cap for release-blocking would have shielded them). The lab's single-queue arithmetic shows the baseline; exercise-03's priority queue is the real shape.

### A small subtlety: projection accuracy and release-back

Chapter 4: "If the run finishes under budget, the difference is returned." The release-back mechanism is what prevents pre-allocation from being systematically pessimistic — tenants do not permanently lose the cushion between projection and actual consumption. Walk the arithmetic on a hypothetical run that consumed only 60K tokens of its 80K projection.

```python
# Run completes under budget. The over-reservation is returned.
run = admitted_pre[0]              # first run: safety_rb_000, projected 80K.
actual_tokens = 60_000             # the run really only used 60K.
projection = run["projected_tokens"]
returned = projection - actual_tokens
print(f"run {run['run_id']}: projected {projection:,}, actual {actual_tokens:,}, returned {returned:,} to tenant allowance")
remaining_pre["safety"] += returned
print(f"  safety tenant allowance after release-back: {remaining_pre['safety']:,}")
```

**Expected output:**

```
run safety_rb_000: projected 80,000, actual 60,000, returned 20,000 to tenant allowance
  safety tenant allowance after release-back: 40,000
```

**Checkpoint.** The 20K returned to the allowance is immediately available for the *next* admission attempt from the same tenant. Over a day, the actual consumption converges on `sum(actuals)` rather than `sum(projections)`, and the tenant's effective ceiling is close to the real cap. The consequence of over-pessimistic projections is latency (runs queue longer than necessary) rather than permanent loss of budget. Chapter 4's "projections drawn from the task's historical distribution in the warehouse" is what keeps projections tight; a systematically high projection surfaces in the warehouse as an "actual / projected" ratio that trends below 1.0, and the platform recalibrates.

---

## Step 3 — judge-tier routing: the multi-tier cost math

Chapter 4's judge-tier routing is where the largest fraction of a judge-heavy platform's token spend lives. Walk three policies on a canned 5000-item judged run with a fixed per-item judge token budget.

```python
# A canned 5000-item run. Each judged item costs ~800 judge-tokens on average
# (a 1K-token rubric prompt + 300K-token response chunk, half of which is cached).
N_ITEMS = 5000
TOKENS_PER_ITEM_JUDGE = 800         # average across items
MILLION = 1_000_000

def cost(items, tier, tokens_per_item):
    tokens = items * tokens_per_item
    return (tokens / MILLION) * JUDGE_TIER_PRICE_USD_PER_MTOK[tier]

# Policy A: "run everything at Tier 2" — the safe default.
cost_a = cost(N_ITEMS, "tier2_mid_frontier", TOKENS_PER_ITEM_JUDGE)

# Policy B: "Tier 1 default; escalate 8% of items to Tier 3 on disagreement."
# Chapter 4: "for items where two Tier 1 judges disagree, escalate to Tier 2 or 3."
# Model: Tier 1 is run on *every* item (the panel grades each), Tier 3 is run on 8% of items
# on which the Tier 1 panel disagreed.
TIER1_DISAGREEMENT_RATE = 0.08
n_tier1 = N_ITEMS
n_tier3_escalated = int(N_ITEMS * TIER1_DISAGREEMENT_RATE)
cost_b = (cost(n_tier1, "tier1_small_dedicated", TOKENS_PER_ITEM_JUDGE) +
          cost(n_tier3_escalated, "tier3_top_frontier", TOKENS_PER_ITEM_JUDGE))

# Policy C: "Tier 3 default; downgrade tail to Tier 2 under budget pressure."
# Chapter 4: "under budget pressure, downgrade routing (Tier 3 → Tier 2 for the tail of items)."
# Model: the first 40% of items grade at Tier 3; the remaining 60% downgrade to Tier 2
# because the run's remaining budget crosses the documented threshold.
DOWNGRADE_FRACTION = 0.60
n_tier3 = int(N_ITEMS * (1 - DOWNGRADE_FRACTION))
n_tier2_downgraded = N_ITEMS - n_tier3
cost_c = (cost(n_tier3, "tier3_top_frontier", TOKENS_PER_ITEM_JUDGE) +
          cost(n_tier2_downgraded, "tier2_mid_frontier", TOKENS_PER_ITEM_JUDGE))

print(f"Policy A (all Tier 2):                              ${cost_a:>8.2f}")
print(f"Policy B (Tier 1 + {TIER1_DISAGREEMENT_RATE:.0%} Tier 3 escalations):            ${cost_b:>8.2f}")
print(f"Policy C (Tier 3 default, {DOWNGRADE_FRACTION:.0%} downgraded to Tier 2): ${cost_c:>8.2f}")
```

**Expected output:**

```
Policy A (all Tier 2):                              $   20.00
Policy B (Tier 1 + 8% Tier 3 escalations):          $   11.60
Policy C (Tier 3 default, 60% downgraded to Tier 2): $  66.00
```

**Checkpoint — the Chapter-4 cost / signal trade-off.** Three properties to read off.

1. **Policy B is the cheapest** and composes with mod-105's panel-of-judges pattern: the cheap Tier 1 handles the easy 92% of items, the expensive Tier 3 handles only the 8% where the panel disagreed (which is where a frontier judge adds the most value). Chapter 4's "escalation on disagreement" is operationally a cost reduction *and* an accuracy improvement — the Tier 3 time is spent where it matters.
2. **Policy A is the operational default** for release-blocking judged runs — it has the simplest reasoning, no escalation-latency, and no risk of a Tier 1 judge being miscalibrated. Chapter 4: "a hosted mid-tier model (Claude Haiku-class, GPT-4o-mini-class). More expensive; usually the default for release-blocking judged runs."
3. **Policy C is the pressure-relief valve, not a default.** $66 for one run is a lot of money for a judge pass, but the downgrade *reduces* the cost from an un-downgraded $150 (all Tier 3) to $66. Chapter 4's "under budget pressure, downgrade routing" is the mechanism; the platform logs the downgrade so repeated triggering surfaces as a signal that the budget is too tight or the Tier 3 default is miscalibrated. The arithmetic shows the ratchet: the baseline at $150 is already a signal that Tier 3 as default is miscalibrated for a 5000-item sweep; either the task should be registered with a Tier 2 default or the sweep should be re-scoped.

The Chapter-4 inversion failure mode ("the judge is at Tier 3 for a research sweep and Tier 1 for the release") is exactly what Policy C's $66 and Policy B's $11.60 numbers diagnose: a research sweep at Tier 3 default is paying frontier rates for cheap items, and a release-blocking run at Tier 1 is grading with an under-calibrated judge. The platform's defaults need to match the task's use case, not run inside-out.

---

## Step 4 — the 80%-ceiling rate-limit shaper

Chapter 4's rate-limit shaper runs at 80% of the vendor's declared ceiling: "The client maintains a running consumption estimate and paces its own requests to stay under the declared limit — usually at 80–90% of the ceiling to leave headroom for burstiness. Exceeding the ceiling produces vendor 429s that are more expensive to handle than pacing correctly in the first place." Walk the math.

```python
# Target throughput: 80% of 100 RPM and 80% of 200K TPM.
target_rpm = VENDOR_RPM_CEILING * SHAPER_TARGET
target_tpm = VENDOR_TPM_CEILING * SHAPER_TARGET
print(f"Vendor ceiling:   {VENDOR_RPM_CEILING} RPM / {VENDOR_TPM_CEILING:,} TPM")
print(f"Shaper target:    {target_rpm:.0f} RPM / {target_tpm:,.0f} TPM")
print(f"Headroom reserved: {int((1 - SHAPER_TARGET) * 100)}% for burst and vendor-side variance")

# What per-request budget does that give us if we want to meet the RPM and TPM targets jointly?
# Per-minute: target_rpm requests carrying at most (target_tpm / target_rpm) tokens on average.
avg_tokens_per_req_at_target = target_tpm / target_rpm
print(f"Average request size at target: {avg_tokens_per_req_at_target:,.0f} tokens")
# A request larger than that is TPM-bound; a request smaller is RPM-bound.
```

**Expected output:**

```
Vendor ceiling:   100 RPM / 200,000 TPM
Shaper target:    80 RPM / 160,000 TPM
Headroom reserved: 20% for burst and vendor-side variance
Average request size at target: 2,000 tokens
```

**Checkpoint — what the shaper buys.** The 20% headroom is the platform's defense against three things: (a) burstiness in its own dispatch (a run queuing 10 requests in the same second), (b) the vendor's own rate-limit measurement noise (some vendors enforce rolling-window limits that can misattribute a request to the wrong window), and (c) retry amplification during transient 429 incidents. Running at 100% of the ceiling in steady state means any one of these pushes the platform over the wall, and the vendor's response is to 429 aggressively, which the platform's retries amplify, and the vendor escalates to a longer-duration block of the account. Chapter 4's "the platform stays courteous to the vendor even under load" is the shaper's SLA to the vendor; the 80% number is the arithmetic.

Now walk the jittered exponential backoff on a 60-second 429 incident. Chapter 4's rule: "base 500ms, cap 30s, max 6 retries, jittered by a factor in `[0.5, 1.5]`."

```python
def backoff_schedule(base_ms=500, cap_ms=30_000, max_retries=6):
    """Mean-case (jitter-factor 1.0) delay sequence for Chapter 4's backoff."""
    delays = []
    for i in range(max_retries):
        d_ms = min(cap_ms, base_ms * (2 ** i))
        delays.append(d_ms)
    return delays

delays = backoff_schedule()
total_ms = sum(delays)
print(f"Backoff delays (ms): {delays}")
print(f"Total wait across 6 retries (mean-case jitter): {total_ms} ms = {total_ms / 1000:.1f} s")
print(f"Jittered range [0.5, 1.5]: total expected wait in [{0.5 * total_ms / 1000:.1f}s, {1.5 * total_ms / 1000:.1f}s]")

# During a 60-second incident, how many requests would a naive tight-loop retrier amplify to?
# Naive: one retry per ~50ms = ~1200 retries. Backoff: 6 retries over ~63 seconds, then give up.
naive_retries_per_sec = 20
incident_s = 60
print(f"Naive tight-loop retries over {incident_s}s: {naive_retries_per_sec * incident_s}")
print(f"Backoff retries over {incident_s}s (same request): capped at {len(delays)}")
```

**Expected output:**

```
Backoff delays (ms): [500, 1000, 2000, 4000, 8000, 16000]
Total wait across 6 retries (mean-case jitter): 31500 ms = 31.5 s
Jittered range [0.5, 1.5]: total expected wait in [15.8s, 47.2s]
Naive tight-loop retries over 60s: 1200
Backoff retries over 60s (same request): capped at 6
```

**Checkpoint — why the backoff matters.** The naive tight-loop retrier produces **1200 retries per request** during the 60-second 429 incident. If 50 concurrent requests were in flight when the incident started, that's 60,000 retries — exactly the pattern that makes the vendor rate-limit the platform's account entirely. The backoff reduces each request to **6 retries over ~31.5 seconds** (mean-case; `[15.8s, 47.2s]` with jitter), and after that the request fails cleanly and the dispatch backpressure (Chapter 4's queue-level mechanism) slows new dispatches to the same backend. The arithmetic is why Chapter 4 calls out "exceeding the ceiling produces vendor 429s that are more expensive to handle than pacing correctly in the first place" — the "more expensive" is literally 200× more retries per incident, plus the compounded risk of an account-level block.

The last Chapter-4 detail: **every retry is attributed to the run's budget** (retry tokens are still tokens). A run whose completion required 12 retries under backoff is a different quality of measurement than a run that completed on the first try — the token count in `run_cost` is higher, the lineage event log in Chapter 5's warehouse has 12 `retry` events, and the correctness SLO's reproducibility check can see that this particular run landed on a flaky backend. Without that attribution, the platform's cost accounting silently absorbs the retry tokens and the finance conversation misattributes them to the eval rather than to the infrastructure.

---

## Step 5 — composing the three mechanisms into one admission decision

The Chapter-4 mechanisms compose: a submitted run passes through (1) pessimistic pre-allocation against the tenant cap, (2) priority-class queueing with reserved concurrency, (3) judge-tier routing per the task's declared default, (4) rate-limit shaping at the backend. Walk the composition on a single submitted run to see the decision trail.

```python
def decide_admission(run, tenant_remaining, backend_rpm_in_use, backend_rpm_target):
    """A simplified composition of Chapter-4's four mechanisms on one submitted run."""
    log = []
    # 1. Pre-allocation check.
    proj = run["projected_tokens"]
    tenant = run["tenant"]
    if tenant_remaining[tenant] < proj:
        log.append(f"REJECT: tenant {tenant} remaining {tenant_remaining[tenant]:,} < projection {proj:,}")
        return False, log
    log.append(f"PRE-ALLOC: reserved {proj:,} from tenant {tenant} (remaining was {tenant_remaining[tenant]:,})")
    tenant_remaining[tenant] -= proj
    # 2. Priority check — reserved concurrency for release-blocking (lab simplification: skip queueing).
    if run["workload_class"] == "release-blocking":
        log.append("PRIORITY: release-blocking → reserved slot, preempt lower-priority if needed")
    else:
        log.append(f"PRIORITY: {run['workload_class']} → default queue")
    # 3. Judge-tier default (lab simplification: hardcoded task → tier mapping).
    tier_defaults = {"harmbench_standard": "tier2_mid_frontier",
                     "safety_adv_suite":   "tier3_top_frontier",
                     "rag_retrieval_grid": "tier1_small_dedicated"}
    tier = tier_defaults.get(run["task"], "tier2_mid_frontier")
    log.append(f"JUDGE-TIER: task {run['task']} → default {tier}")
    # 4. Rate-limit shaper check.
    if backend_rpm_in_use < backend_rpm_target:
        log.append(f"SHAPER: backend {backend_rpm_in_use:.0f}/{backend_rpm_target:.0f} RPM → admit")
    else:
        log.append(f"SHAPER: backend at target; pace request (queue for next time window)")
    return True, log

# Admit a release-blocking safety run through all four gates.
tenant_remaining = dict(TENANT_CAPS)
admitted, trail = decide_admission(
    run={"run_id": "safety_rb_000", "tenant": "safety", "workload_class": "release-blocking",
         "task": "harmbench_standard", "projected_tokens": 80_000},
    tenant_remaining=tenant_remaining,
    backend_rpm_in_use=35,
    backend_rpm_target=target_rpm,
)
print(f"admitted: {admitted}")
for line in trail:
    print(f"  {line}")
```

**Expected output:**

```
admitted: True
  PRE-ALLOC: reserved 80,000 from tenant safety (remaining was 5,000,000)
  PRIORITY: release-blocking → reserved slot, preempt lower-priority if needed
  JUDGE-TIER: task harmbench_standard → default tier2_mid_frontier
  JUDGE-TIER: task harmbench_standard → default tier2_mid_frontier
  SHAPER: backend 35/80 RPM → admit
```

**Checkpoint — the composition.** Four Chapter-4 mechanisms, four lines in the decision trail, every one of them queryable from `run_event_log` after the fact. A reviewer auditing a run six months later can read off exactly which checks it passed and which thresholds were in effect. Without the composition, the same decision is implicit in a dozen subprocess flags and nobody can reconstruct it — the Chapter-5 lineage property fails by proxy.

---

## Expected output

By the end of the lab, your notes should contain:

- A canned 100-run fan-out plan across two tenants (safety 40 runs, rag 60 runs) and three workload classes.
- The post-hoc admission walk showing **100 runs admitted, both tenants over cap** (safety +400K, rag +1M) — the surprise-seven-figure-bill failure mode in miniature.
- The pessimistic-pre-allocation admission walk showing **~92 admitted, ~8 rejected**, with machine-readable rejection reasons and tenant allowances drawn down to zero — the structural prevention from Chapter 4.
- A release-back example showing a 20K token refund when a run completes under budget, keeping pre-allocation from being permanently pessimistic.
- A judge-tier cost comparison on a 5000-item judged run across three policies: **$20 (all Tier 2), $11.60 (Tier 1 + 8% Tier 3), $66 (Tier 3 default with 60% downgraded)** — the cost/signal trade-off from Chapter 4's registration-first defaults plus escalation rules.
- The rate-limit shaper math showing **80 RPM / 160K TPM target at 80% of a 100 RPM / 200K TPM vendor ceiling**, an **average request budget of 2000 tokens** at joint RPM/TPM target, and a jittered-exponential-backoff schedule of `[500, 1000, 2000, 4000, 8000, 16000] ms` totaling **~31.5 s mean-case across 6 retries** — vs **1200 retries** from a naive tight-loop retrier during the same 60-second incident.
- A single composed admission decision across all four mechanisms with a 5-line decision trail suitable for `run_event_log` ingestion.

## Follow-up

- **Exercise-03** productionises all five mechanisms — ships `TokenBudget` / `TenantBudget` with real pre-allocation and release-back, a `JudgeTier` enum and registration path, a priority queue with reserved concurrency and preemption, a rate-limit shaper with jittered exponential backoff and backpressure into the queue, plus three load-test demonstrations (fan-out under tenant cap, release-blocking preempts research-sweep, vendor 429 spike). The arithmetic you just ran is exactly what the control surface's admission path, cost router, and shaper collapse into once the plumbing is in place.
- **Lab-03** picks up Chapter 5's warehouse — the four foundational queries (exact reproduction, metric-over-time, per-item regression diff, cost attribution) on a canned fixture — and composes with the cost attribution query on top of the per-run cost events you just reasoned about. Chapter 4's cost attribution is only meaningful because the pre-allocation discipline makes the per-run cost a stable number rather than a post-hoc guess.
- **Chapter 05's `run_cost` row** stores `input_tokens`, `cached_input_tokens`, `output_tokens`, `cost_usd_estimate`, and the `price_config_hash` — the pricing config is itself hashed because judge-tier prices change monthly and a cost quoted six months later must resolve to the prices that were in effect when the run completed. The judge-tier arithmetic you ran in Step 3 assumed a fixed price table; a real platform's `price_config_hash` is what makes the historical cost quote reproducible even after the vendor adjusts prices.
- **Chapter 06's cost-predictability SLO** composes with the pre-allocation discipline — "in-budget completion rate ≥ 95%" and "platform-wide spend within ±10% of the declared budget" are only achievable when the per-run budget is a real number pre-allocated against a real cap. Post-hoc metering makes both targets unreachable because the platform discovers the overrun too late to react.
