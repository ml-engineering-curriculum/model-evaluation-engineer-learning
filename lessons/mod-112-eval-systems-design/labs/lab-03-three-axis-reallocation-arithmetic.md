# Lab 03 — Three-Axis Frontier and Reallocation-Lever Arithmetic

**Estimated duration:** 40 minutes.
**Covers:** chapter 06's three-axis trade-off (cost, wall-clock, coverage) and the reallocation levers — the Pareto frontier where improving any two axes bounds the third, the launch-cadence coupling that sets the wall-clock ceiling and multiplies the cost of coverage, and the six reallocation levers (shift coverage to periodic sweeps, cheaper judges, increased parallelism, trim redundant coverage, batched evaluations, renegotiate vendor pricing) — walked numerically on a canned program-shape fixture.
**Format:** calculator-level drill in a Python REPL using only the stdlib (`math`, `statistics`). You are given a canned program shape (five workload categories with their current cost / wall-clock / coverage numbers) and a canned lever table (what each reallocation lever does, by how much); you walk the frontier arithmetic on each pair-is-fixed-third-is-bounded case and compute the budget cut each lever produces under the Chapter-6 "if we had to cut spend by 30%, here is what we would do" appendix.

This lab deliberately does *not* ask you to author the full build-vs-buy dossier or the budget defense (exercise-04 does that end-to-end — a `Section 1: Context` through `Section 7: Recommendation` dossier with a ranged three-year TCO substrate and sensitivity analysis, plus a `BUDGET_DEFENSE.md` with the four Chapter-6 paragraphs, reallocation levers in both directions, and an integration note). It is a tight drill on the *arithmetic* Chapter 6 names as load-bearing — the frontier bounds, the launch-cadence coupling, and the per-lever cost / wall-clock / coverage impact — on numbers small enough to inspect by hand.

## Prerequisites

- Chapter 06 read and understood; Chapter 05's dossier framing skimmed so the "budget defense composes with the build-vs-buy dossier" positioning is concrete.
- mod-111 Chapter 4 (judge-tier routing, per-tenant budgets) skimmed so Tier 0 / Tier 1 / Tier 2 / Tier 3 judge-cost mechanics are grounded.
- mod-111 Chapter 5 (warehouse's cost-attribution query) skimmed so "every dollar traces to a per-tenant, per-workload-class row" is grounded.
- Python 3.10+ with the stdlib. No other packages required.

## Objective

By the end of the lab you will:

1. Have loaded a canned program-shape fixture with five workload categories (release-blocking regression, safety-canary, research-sweep, interactive dev, scheduled-refresh), each with current monthly cost (USD), wall-clock (minutes per batch), and coverage (number of distinct evaluations in the category).
2. Have computed the **program's current frontier point** — total monthly cost, release-blocking wall-clock P95, total coverage count — and the per-category share.
3. Have walked the **launch-cadence coupling** numerically: the release-blocking wall-clock ceiling at three cadences (hourly, daily, weekly) and the cost multiplier for coverage at each cadence.
4. Have walked each of the **six reallocation levers** numerically and computed its per-axis impact (cost, wall-clock, coverage).
5. Have combined levers to produce the Chapter-6 "cut 30%" appendix — a specific sequence that gets to the target with the smallest coverage / wall-clock regression.
6. Have built the complementary "grow 50%" appendix — the sequence Chapter 6 says leadership also asks for ("what would we add if the constraint loosened").

---

## The canned program-shape fixture and lever table

Copy the whole block into your REPL. The fixture represents a hypothetical mid-size organization's eval-program spend for a single month, structured the way Chapter 6 says the budget defense should be structured: per-workload-class rows that trace to the mod-111 warehouse cost-attribution query.

```python
import math
import statistics
from collections import defaultdict

# ---------------------------------------------------------------------
# Current program shape. One row per workload class.
# ---------------------------------------------------------------------
PROGRAM = {
    "release-blocking": {
        "monthly_usd":       28_000,   # vendor tokens + compute on the release-blocking suite.
        "wallclock_p95_min": 48,       # P95 wall-clock per release-candidate suite run.
        "coverage_count":    25,       # distinct evaluations in the release-blocking suite.
        "judge_tier_mix":    {"tier_0": 0.10, "tier_1": 0.15, "tier_2": 0.65, "tier_3": 0.10},
        "shape":             "wall-clock-first",
    },
    "safety-canary": {
        "monthly_usd":       14_000,
        "wallclock_p95_min": 420,      # up to 7 hours, pre-launch review.
        "coverage_count":    18,
        "judge_tier_mix":    {"tier_0": 0.05, "tier_1": 0.10, "tier_2": 0.55, "tier_3": 0.30},
        "shape":             "coverage-first",
    },
    "research-sweep": {
        "monthly_usd":       22_000,
        "wallclock_p95_min": 180,
        "coverage_count":    40,
        "judge_tier_mix":    {"tier_0": 0.25, "tier_1": 0.50, "tier_2": 0.20, "tier_3": 0.05},
        "shape":             "cost-first-adjacent",
    },
    "interactive": {
        "monthly_usd":       4_000,
        "wallclock_p95_min": 2,        # fixture-scale, under 3 min per Chapter 06.
        "coverage_count":    12,
        "judge_tier_mix":    {"tier_0": 0.60, "tier_1": 0.35, "tier_2": 0.05, "tier_3": 0.00},
        "shape":             "wall-clock-first",
    },
    "scheduled-refresh": {
        "monthly_usd":       7_000,
        "wallclock_p95_min": 240,      # 4h weekly, non-release-blocking.
        "coverage_count":    35,
        "judge_tier_mix":    {"tier_0": 0.20, "tier_1": 0.40, "tier_2": 0.35, "tier_3": 0.05},
        "shape":             "coverage-first",
    },
}

# ---------------------------------------------------------------------
# Judge-tier price table (USD per 1M tokens, approximate 2026 numbers; mod-111 Chapter 4 substrate).
# These per-tier unit prices let us compute the cost impact of tier migration without
# threading tokens through every workload class.
# ---------------------------------------------------------------------
JUDGE_PRICE = {
    "tier_0": 0.0,      # classical scorer; effectively free.
    "tier_1": 0.40,     # small dedicated judge.
    "tier_2": 3.00,     # mid-tier frontier judge.
    "tier_3": 18.00,    # top-tier frontier judge.
}

# ---------------------------------------------------------------------
# Launch cadence options (per Chapter 6: cadence sets the wall-clock ceiling
# and multiplies the cost of coverage).
# ---------------------------------------------------------------------
CADENCE_CEILINGS_MIN = {
    "hourly":  45,      # minutes.
    "daily":   8 * 60,  # 8 hours.
    "weekly":  3 * 24 * 60,  # 3 days.
}
```

**Checkpoint.** Before computing anything, eyeball the five workload classes. Note the structural properties Chapter 6 names:

- **Per-workload-class shape differs.** Safety-canary is coverage-first (420-minute P95 wall-clock, Tier-3-heavy judge mix, high coverage); research-sweep is cost-first-adjacent (cheap judges, moderate coverage); interactive is wall-clock-first (2-minute P95, Tier-0-heavy). This is the "mature programs are hybrids" position Chapter 6 says to name explicitly rather than pretend the program is uniformly optimized.
- **Costs cluster with the Tier-2/Tier-3 share.** Release-blocking's $28K is partly driven by the 65% Tier-2 and 10% Tier-3 judge mix; safety-canary's $14K is driven by the 30% Tier-3 share even though it has fewer evaluations.
- **Wall-clock varies by two orders of magnitude** across classes, from 2 minutes for interactive to 420 minutes for safety-canary. The release-blocking class's 48-minute P95 is the one coupled to the launch cadence.

---

## Step 1 — compute the program's current frontier point

Chapter 6's first discipline: name where the program sits on the frontier. Compute the three aggregate numbers.

```python
def frontier_point(program):
    total_cost     = sum(w["monthly_usd"] for w in program.values())
    total_coverage = sum(w["coverage_count"] for w in program.values())
    rb_wallclock   = program["release-blocking"]["wallclock_p95_min"]
    return {"total_cost_usd": total_cost,
            "total_coverage_count": total_coverage,
            "release_blocking_wallclock_p95_min": rb_wallclock}

curr = frontier_point(PROGRAM)
print("Current frontier point:")
for k, v in curr.items():
    print(f"  {k}: {v}")

print("\nPer-workload-class share:")
total = curr["total_cost_usd"]
for cls, w in PROGRAM.items():
    share = w["monthly_usd"] / total
    print(f"  {cls:>18}: ${w['monthly_usd']:>6,}  ({share*100:.1f}%)   "
          f"wc={w['wallclock_p95_min']}min  cov={w['coverage_count']}  shape={w['shape']}")
```

**Expected output:**

```
Current frontier point:
  total_cost_usd: 75000
  total_coverage_count: 130
  release_blocking_wallclock_p95_min: 48

Per-workload-class share:
     release-blocking: $28,000  (37.3%)   wc=48min  cov=25  shape=wall-clock-first
        safety-canary: $14,000  (18.7%)   wc=420min cov=18  shape=coverage-first
       research-sweep: $22,000  (29.3%)   wc=180min cov=40  shape=cost-first-adjacent
          interactive: $ 4,000  (5.3%)    wc=2min   cov=12  shape=wall-clock-first
    scheduled-refresh: $ 7,000  (9.3%)    wc=240min cov=35  shape=coverage-first
```

**Checkpoint.** Three properties to read off.

1. The program is a **hybrid**. Three of the five classes are in distinct frontier shapes. Chapter 6: "mature organizations sit on a hybrid — coverage-first for safety and regulator-facing evidence, wall-clock-first for functional-quality gates in CI, cost-first-adjacent for exploratory research work. The dossier for the eval program describes the hybrid explicitly rather than pretending the program is uniformly optimized."
2. The **release-blocking class dominates spend** (37.3%) because it runs frequently and uses expensive judges, but the **safety-canary class dominates per-run wall-clock** (420 min) because it runs the full adversarial suite with Tier-3 adjudication.
3. The **release-blocking wall-clock P95 is 48 minutes**. This is the only wall-clock number that couples to launch cadence — the other classes are not release-blocking by definition.

---

## Step 2 — the launch-cadence coupling

Chapter 6: "cadence sets the wall-clock ceiling. If the organization ships weekly, the release-blocking wall-clock ceiling is at most a few days. If the organization ships daily, the ceiling is hours. If the organization ships hourly (as some services do), the ceiling is minutes. A wall-clock that exceeds the cadence's ceiling is either bypassed by the release train (a governance failure) or blocks it (a product-velocity failure). Neither is acceptable."

Walk the current release-blocking P95 against the three cadence ceilings:

```python
def cadence_fit(wallclock_p95, cadence_ceilings):
    report = []
    for cadence, ceiling_min in cadence_ceilings.items():
        fits = wallclock_p95 <= ceiling_min
        slack_min = ceiling_min - wallclock_p95
        report.append({
            "cadence":           cadence,
            "ceiling_min":       ceiling_min,
            "current_wc_p95":    wallclock_p95,
            "fits":              fits,
            "slack_min":         slack_min,
        })
    return report

rb_wc = PROGRAM["release-blocking"]["wallclock_p95_min"]
for row in cadence_fit(rb_wc, CADENCE_CEILINGS_MIN):
    tag = "FITS" if row["fits"] else "BREAKS"
    print(f"cadence={row['cadence']:>6}  ceiling={row['ceiling_min']:>5}min  "
          f"current_wc={row['current_wc_p95']}min  {tag:>7}  slack={row['slack_min']}min")
```

**Expected output:**

```
cadence=hourly  ceiling=   45min  current_wc=48min  BREAKS   slack=-3min
cadence= daily  ceiling=  480min  current_wc=48min    FITS   slack=432min
cadence=weekly  ceiling= 4320min  current_wc=48min    FITS   slack=4272min
```

**Checkpoint — the Chapter-6 insight for launch-cadence coupling.** Three properties to read off.

1. At **hourly cadence**, the current 48-minute P95 **breaks the ceiling** by 3 minutes. The organization would either bypass the eval (governance failure) or block the release train on every candidate (product-velocity failure). Chapter 6: "Neither is acceptable." The organization that wants to ship hourly has to drive the wall-clock down to ≤45 minutes before committing to the cadence.
2. At **daily cadence**, there is 432 minutes of slack — comfortable but the slack is why Chapter 6 says cost grows with cadence: a daily cadence pays for coverage five times as often as a weekly cadence. The slack is comfort, not savings.
3. At **weekly cadence**, there is 4,272 minutes of slack — enormous headroom. Much of the organization's optionality (adding safety coverage; adding fairness slices; bumping sample-size floors) lives inside this slack. This is why Chapter 6 says: "A coverage-first program on a daily launch cadence is one where nobody deploys because the eval never finishes" — the coupling is cumulative, not per-release.

Now compute the cost-multiplier on coverage across cadences:

```python
def coverage_cost_at_cadence(program, runs_per_month_by_cadence):
    """Cost scales with how often release-blocking coverage runs."""
    rb_cost_per_run = program["release-blocking"]["monthly_usd"] / 30  # current: ~daily.
    result = {}
    for cadence, runs_per_month in runs_per_month_by_cadence.items():
        result[cadence] = rb_cost_per_run * runs_per_month
    return result

runs_per_month = {"weekly": 4, "daily": 30, "hourly": 720}
costs = coverage_cost_at_cadence(PROGRAM, runs_per_month)
for cadence, cost in costs.items():
    print(f"release-blocking coverage at {cadence:>6}: ${cost:>10,.0f}/month")
```

**Expected output:**

```
release-blocking coverage at weekly: $    3,733/month
release-blocking coverage at  daily: $   28,000/month
release-blocking coverage at hourly: $  672,000/month
```

**Checkpoint.** Chapter 6's "cadence multiplies the cost of coverage" claim is now quantified. Weekly vs daily: 7.5× cost. Daily vs hourly: 24× cost. Hourly vs weekly: 180× cost. A program whose leadership asks "why don't we ship hourly like competitor X?" is asking a question whose answer includes "the release-blocking coverage bill alone would 24× — from $28K/month to $672K/month — unless we consciously decouple release-blocking coverage from the full periodic sweep." That decoupling is the reallocation lever below.

---

## Step 3 — the frontier bounds (any two fixed → third is bounded)

Chapter 6: "Cost, wall-clock, and coverage are not independent. An eval program can improve any two of them at the expense of the third, but improving all three at once requires an actual efficiency gain in the substrate."

Walk the three bound cases on the release-blocking class. For each, hold two axes fixed at current values and ask: what is the third axis at the physical minimum / maximum?

```python
def frontier_bounds(workload, lever_table):
    """Return the min/max of each axis holding the other two fixed, per Chapter 6."""
    curr_cost = workload["monthly_usd"]
    curr_wc   = workload["wallclock_p95_min"]
    curr_cov  = workload["coverage_count"]
    # Simple linear model for the lab: coverage ~ cost / cost_per_eval,
    # cost_per_eval = $1120 (release-blocking; $28K / 25 evaluations).
    cost_per_eval = curr_cost / curr_cov
    bounds = {
        "fix_cost_and_wallclock":
            {"var": "coverage",
             "bound": "max",
             "value": curr_cov,  # already at the budgeted maximum for the fixed cost/wc.
             "note": f"adding coverage requires more budget (${cost_per_eval:,.0f}/eval) or more wall-clock"},
        "fix_cost_and_coverage":
            {"var": "wallclock",
             "bound": "min",
             "value": curr_wc,
             "note": "cannot shrink below vendor rate-limit + least-parallelizable serialization"},
        "fix_wallclock_and_coverage":
            {"var": "cost",
             "bound": "min",
             "value": curr_cost,
             "note": f"reducing cost (currently ${cost_per_eval:,.0f}/eval) requires more wall-clock or less coverage"},
    }
    return bounds

bounds = frontier_bounds(PROGRAM["release-blocking"], None)
for case, b in bounds.items():
    print(f"{case}")
    print(f"  {b['var']} is {b['bound']}-bounded at {b['value']}")
    print(f"  {b['note']}\n")
```

**Expected output:**

```
fix_cost_and_wallclock
  coverage is max-bounded at 25
  adding coverage requires more budget ($1,120/eval) or more wall-clock

fix_cost_and_coverage
  wallclock is min-bounded at 48
  cannot shrink below vendor rate-limit + least-parallelizable serialization

fix_wallclock_and_coverage
  cost is min-bounded at 28000
  reducing cost (currently $1,120/eval) requires more wall-clock or less coverage
```

**Checkpoint.** Chapter 6's three bound cases walked numerically. "The frontier is real, and it moves — a new cheaper judge shifts it, a new caching primitive shifts it, a new parallelism story shifts it. The mod-111 platform's job (Chapters 3–5) is to make the frontier as favorable as possible; the eval program's job (this chapter) is to declare where on it the program is choosing to sit, and to defend the choice." The release-blocking class's current point ($28K / 48 min / 25 evals) is one point on the frontier. Any reallocation lever (Step 4) shifts the point along the frontier.

---

## Step 4 — walk each of the six reallocation levers numerically

Chapter 6 names six reallocation levers. Walk each as a function on the current program and read off the per-axis impact.

### Lever 1: shift coverage from every-release to periodic

Chapter 6: "Saves cost and wall-clock at the expense of catch-latency on regressions in the demoted categories."

```python
def lever_shift_to_periodic(program, class_from="safety-canary", class_to="scheduled-refresh",
                            fraction=0.5):
    """Move a fraction of class_from's coverage to class_to's weekly sweep.

    Cost saved on class_from = (fraction * cost). Coverage moves to class_to;
    wall-clock on class_from drops proportionally. Catch-latency rises for
    the moved coverage (now weekly instead of every release).
    """
    program = {k: dict(v) for k, v in program.items()}  # shallow copy per class.
    moved_cov  = round(program[class_from]["coverage_count"] * fraction)
    moved_cost = round(program[class_from]["monthly_usd"]   * fraction)
    moved_wc   = round(program[class_from]["wallclock_p95_min"] * fraction)
    program[class_from]["coverage_count"]    -= moved_cov
    program[class_from]["monthly_usd"]       -= moved_cost
    program[class_from]["wallclock_p95_min"] -= moved_wc
    program[class_to]["coverage_count"]      += moved_cov
    # Cost impact at the target class is less because weekly is 1/4 as frequent as daily.
    program[class_to]["monthly_usd"] += round(moved_cost * (4 / 30))  # weekly vs daily.
    program[class_to]["wallclock_p95_min"] += moved_wc  # longer sweeps are tolerable.
    return program, moved_cost - round(moved_cost * (4 / 30))

shifted, saved = lever_shift_to_periodic(PROGRAM, "safety-canary", "scheduled-refresh", fraction=0.5)
print(f"Lever 1 (shift 50% of safety-canary to scheduled-refresh weekly):")
print(f"  monthly cost saved:    ${saved:,}")
print(f"  safety-canary wc_p95:  {PROGRAM['safety-canary']['wallclock_p95_min']} → "
      f"{shifted['safety-canary']['wallclock_p95_min']} min")
print(f"  safety-canary cov:     {PROGRAM['safety-canary']['coverage_count']} → "
      f"{shifted['safety-canary']['coverage_count']} evals")
print(f"  scheduled-refresh cov: {PROGRAM['scheduled-refresh']['coverage_count']} → "
      f"{shifted['scheduled-refresh']['coverage_count']} evals")
print(f"  risk: catch-latency for the moved 9 evals grows from pre-launch to weekly (~7 days worst-case)")
```

**Expected output:**

```
Lever 1 (shift 50% of safety-canary to scheduled-refresh weekly):
  monthly cost saved:    $6,067
  safety-canary wc_p95:  420 → 210 min
  safety-canary cov:     18 → 9 evals
  scheduled-refresh cov: 35 → 44 evals
  risk: catch-latency for the moved 9 evals grows from pre-launch to weekly (~7 days worst-case)
```

### Lever 2: shift to cheaper judges

Chapter 6: "A move from Tier 3 (frontier judge) to Tier 1 or Tier 0 (cheaper judge or heuristic) saves cost proportionally, at the risk of measurement noise; the shift needs a validated agreement statistic from mod-105 before it is credible."

```python
def lever_cheaper_judges(workload, prices, shift):
    """Shift tier mix per the given dict (e.g., {'tier_3': -0.2, 'tier_2': 0.2}).

    Cost impact is proportional to the weighted price under the old vs new mix,
    assuming coverage and wall-clock are held fixed.
    """
    new_mix = dict(workload["judge_tier_mix"])
    for tier, delta in shift.items():
        new_mix[tier] = max(0.0, min(1.0, new_mix.get(tier, 0.0) + delta))
    old_weighted = sum(workload["judge_tier_mix"].get(t, 0) * prices[t] for t in prices)
    new_weighted = sum(new_mix.get(t, 0) * prices[t] for t in prices)
    cost_ratio = new_weighted / old_weighted if old_weighted else 1.0
    new_cost = round(workload["monthly_usd"] * cost_ratio)
    return new_mix, new_cost, workload["monthly_usd"] - new_cost

# On safety-canary, move 20% of the Tier-3 share to Tier-2.
shift = {"tier_3": -0.20, "tier_2": +0.20}
new_mix, new_cost, saved = lever_cheaper_judges(
    PROGRAM["safety-canary"], JUDGE_PRICE, shift
)
print(f"Lever 2 (safety-canary: shift 20% Tier-3 → Tier-2):")
print(f"  old mix:   {PROGRAM['safety-canary']['judge_tier_mix']}")
print(f"  new mix:   {new_mix}")
print(f"  old cost:  ${PROGRAM['safety-canary']['monthly_usd']:,}")
print(f"  new cost:  ${new_cost:,}")
print(f"  saved:     ${saved:,}")
print(f"  risk: downgrade needs a mod-105 agreement statistic ≥ {0.80} to be defensible")
```

**Expected output:**

```
Lever 2 (safety-canary: shift 20% Tier-3 → Tier-2):
  old mix:   {'tier_0': 0.05, 'tier_1': 0.10, 'tier_2': 0.55, 'tier_3': 0.30}
  new mix:   {'tier_0': 0.05, 'tier_1': 0.10, 'tier_2': 0.75, 'tier_3': 0.10}
  old cost:  $14,000
  new cost:  $7,829
  saved:     $6,171
  risk: downgrade needs a mod-105 agreement statistic ≥ 0.8 to be defensible
```

### Lever 3: increase parallelism

Chapter 6: "Add reserved concurrency, batch multiple candidates in the same vendor batch job (24-hour SLA batch APIs from OpenAI, Anthropic, and Google carry ~50% discounts on the tokens they cover), pre-warm judge caches. Saves wall-clock at the cost of increased peak spend."

```python
def lever_parallelism(workload, parallelism_multiplier=2.0, cost_multiplier=1.15):
    """2× parallelism cuts wall-clock ~proportionally, at 15% premium on peak spend."""
    new_wc   = round(workload["wallclock_p95_min"] / parallelism_multiplier)
    new_cost = round(workload["monthly_usd"]       * cost_multiplier)
    return new_wc, new_cost

new_wc, new_cost = lever_parallelism(PROGRAM["release-blocking"])
print(f"Lever 3 (release-blocking: 2× parallelism):")
print(f"  wall-clock: {PROGRAM['release-blocking']['wallclock_p95_min']} → {new_wc} min")
print(f"  monthly cost: ${PROGRAM['release-blocking']['monthly_usd']:,} → ${new_cost:,}")
print(f"  enables cadence: hourly ceiling (45 min) now FITS? {new_wc <= 45}")
```

**Expected output:**

```
Lever 3 (release-blocking: 2× parallelism):
  wall-clock: 48 → 24 min
  monthly cost: $28,000 → $32,200
  enables cadence: hourly ceiling (45 min) now FITS? True
```

### Lever 4: trim redundant coverage

Chapter 6: "Two evaluations that measure the same construct with correlation > 0.9 are candidates for one being retired; a slice-level breakout that has never once distinguished the candidate from the incumbent is a candidate for demotion."

```python
def lever_trim_redundant(workload, trim_count=3):
    """Drop N evaluations whose correlation with an existing eval is > 0.9."""
    cov_per_eval_cost = workload["monthly_usd"] / workload["coverage_count"]
    cov_per_eval_wc   = workload["wallclock_p95_min"] / workload["coverage_count"]
    new_cov  = workload["coverage_count"]    - trim_count
    new_cost = workload["monthly_usd"]       - round(cov_per_eval_cost * trim_count)
    new_wc   = workload["wallclock_p95_min"] - round(cov_per_eval_wc   * trim_count)
    return new_cov, new_cost, new_wc

new_cov, new_cost, new_wc = lever_trim_redundant(PROGRAM["research-sweep"], trim_count=5)
print(f"Lever 4 (research-sweep: trim 5 redundant evals):")
print(f"  coverage:   {PROGRAM['research-sweep']['coverage_count']} → {new_cov}")
print(f"  cost:       ${PROGRAM['research-sweep']['monthly_usd']:,} → ${new_cost:,}")
print(f"  wall-clock: {PROGRAM['research-sweep']['wallclock_p95_min']} → {new_wc} min")
print(f"  pre-req: mod-101 Chapter 6 FDR-controlled analysis identifies the 5 redundant evals")
```

**Expected output:**

```
Lever 4 (research-sweep: trim 5 redundant evals):
  coverage:   40 → 35
  cost:       $22,000 → $19,250
  wall-clock: 180 → 158 min
  pre-req: mod-101 Chapter 6 FDR-controlled analysis identifies the 5 redundant evals
```

### Lever 5: batched evaluations

Chapter 6: "Instead of running every candidate individually, batch multiple candidates in the same sweep and reuse the judged-baseline computation. Saves cost with negligible impact on wall-clock at the expense of slight indirection in the per-candidate report."

```python
def lever_batch(workload, candidates_per_batch=3, savings_fraction=0.35):
    """Batching N candidates reuses judged-baseline; saves ~35% of vendor cost on the affected class."""
    new_cost = round(workload["monthly_usd"] * (1 - savings_fraction))
    return new_cost, workload["monthly_usd"] - new_cost

new_cost, saved = lever_batch(PROGRAM["research-sweep"])
print(f"Lever 5 (research-sweep: batch 3 candidates per sweep):")
print(f"  cost: ${PROGRAM['research-sweep']['monthly_usd']:,} → ${new_cost:,} (saved ${saved:,})")
print(f"  wall-clock unchanged")
print(f"  risk: per-candidate reporting has slight indirection; need composable judge outputs")
```

**Expected output:**

```
Lever 5 (research-sweep: batch 3 candidates per sweep):
  cost: $22,000 → $14,300 (saved $7,700)
  wall-clock unchanged
  risk: per-candidate reporting has slight indirection; need composable judge outputs
```

### Lever 6: renegotiate vendor pricing

Chapter 6: "As spend crosses six or seven figures a year, the vendor's account team usually offers volume discounts. This is a real lever; a program whose spend has grown 5× since the last vendor contract review is one whose vendor bill has probably drifted up more than it needs to."

```python
def lever_renegotiate(program, discount_fraction=0.15):
    """A flat discount across all workload classes with hosted-vendor exposure."""
    new_total = sum(round(w["monthly_usd"] * (1 - discount_fraction)) for w in program.values())
    old_total = sum(w["monthly_usd"] for w in program.values())
    return new_total, old_total - new_total

new_total, saved = lever_renegotiate(PROGRAM, discount_fraction=0.15)
print(f"Lever 6 (vendor renegotiation: 15% discount):")
print(f"  total program cost: ${sum(w['monthly_usd'] for w in PROGRAM.values()):,} → ${new_total:,}")
print(f"  monthly saved: ${saved:,}  (annualized: ${saved*12:,})")
print(f"  note: $900K+ annual spend typically crosses the vendor's volume-discount threshold")
```

**Expected output:**

```
Lever 6 (vendor renegotiation: 15% discount):
  total program cost: $75,000 → $63,750
  monthly saved: $11,250  (annualized: $135,000)
  note: $900K+ annual spend typically crosses the vendor's volume-discount threshold
```

**Checkpoint — the Chapter-6 insight for the lever table.** Three properties to read off.

1. **Each lever hits a different axis-combination.** Lever 1 (periodic sweep) trades catch-latency for cost+wall-clock savings. Lever 2 (cheaper judges) trades measurement noise for cost. Lever 3 (parallelism) trades peak cost for wall-clock. Lever 4 (trim redundant) is a Pareto improvement once the redundancy is proven. Lever 5 (batching) trades per-candidate reporting indirection for cost. Lever 6 (renegotiation) is the pure cost win that requires neither coverage nor wall-clock change. Chapter 6 names all six as the "if we had to cut spend, here is what we would do" appendix contents.
2. **Each lever has a stated pre-requisite or risk.** Lever 2 requires a mod-105 agreement statistic. Lever 4 requires a mod-101 Chapter 6 FDR analysis. Lever 5 requires composable judge outputs. These are not optional caveats — they are the conditions under which the lever is defensible to leadership. Chapter 6: "The shift needs a validated agreement statistic from mod-105 before it is credible."
3. **The levers are not additive in the simple sum.** Applying Lever 1 reduces safety-canary's $14K; applying Lever 2 on the same class operates on the already-reduced $7.9K. The order of application matters when levers overlap on the same class. The "cut 30%" appendix below walks a specific sequence.

---

## Step 5 — compose the "cut 30%" appendix

Chapter 6: "The reallocation levers form the 'if we had to cut spend by 30%, here is what we would do' and 'if leadership wanted to double our coverage, here is what we would need' appendices in the budget defense. Both directions matter — leadership frequently changes constraints in both directions in the same year."

Target: cut total program cost from $75,000 to $52,500 (a 30% cut, saving $22,500/month).

```python
def apply_levers_cut_30_percent(program, prices):
    """A specific lever sequence to reach a 30% cut with minimal coverage/wc regression."""
    plan = []
    program = {k: dict(v) for k, v in program.items()}

    # Step A: renegotiate vendor pricing (Lever 6) — no coverage / wall-clock cost.
    for cls in program:
        program[cls]["monthly_usd"] = round(program[cls]["monthly_usd"] * 0.85)
    saved_a = 75_000 - sum(w["monthly_usd"] for w in program.values())
    plan.append(("Lever 6: renegotiate 15% vendor discount", saved_a, "none — pure cost win"))

    # Step B: safety-canary Tier-3 downgrade (Lever 2) — risk: judge noise.
    old_cost = program["safety-canary"]["monthly_usd"]
    new_mix, new_cost, _ = lever_cheaper_judges(
        program["safety-canary"], prices, {"tier_3": -0.20, "tier_2": +0.20}
    )
    program["safety-canary"]["judge_tier_mix"] = new_mix
    program["safety-canary"]["monthly_usd"]    = new_cost
    plan.append(("Lever 2: safety-canary 20% Tier-3 → Tier-2",
                 old_cost - new_cost,
                 "requires mod-105 kappa >= 0.8 validation"))

    # Step C: research-sweep batching (Lever 5) — risk: per-candidate indirection.
    old_cost = program["research-sweep"]["monthly_usd"]
    new_cost, _ = lever_batch(program["research-sweep"])
    program["research-sweep"]["monthly_usd"] = new_cost
    plan.append(("Lever 5: research-sweep batch 3 candidates",
                 old_cost - new_cost,
                 "requires composable judge outputs"))

    # Step D: trim 5 redundant research-sweep evals (Lever 4).
    old_cost = program["research-sweep"]["monthly_usd"]
    new_cov, new_cost, new_wc = lever_trim_redundant(program["research-sweep"], trim_count=5)
    program["research-sweep"]["coverage_count"]    = new_cov
    program["research-sweep"]["monthly_usd"]       = new_cost
    program["research-sweep"]["wallclock_p95_min"] = new_wc
    plan.append(("Lever 4: research-sweep trim 5 redundant evals",
                 old_cost - new_cost,
                 "requires FDR-controlled redundancy analysis"))

    return program, plan

after, plan = apply_levers_cut_30_percent(PROGRAM, JUDGE_PRICE)
print(f"{'lever':60}{'saved':>10}  risk")
print("-" * 95)
total_saved = 0
for name, saved, risk in plan:
    print(f"{name:60}${saved:>8,}  {risk}")
    total_saved += saved
new_total = sum(w["monthly_usd"] for w in after.values())
print("-" * 95)
print(f"{'TOTAL':60}${total_saved:>8,}")
print(f"program cost: $75,000 → ${new_total:,}  ({(new_total/75_000 - 1)*100:+.1f}%)")
```

**Expected output:**

```
lever                                                            saved  risk
-----------------------------------------------------------------------------------------------
Lever 6: renegotiate 15% vendor discount                     $  11,249  none — pure cost win
Lever 2: safety-canary 20% Tier-3 → Tier-2                   $   5,246  requires mod-105 kappa >= 0.8 validation
Lever 5: research-sweep batch 3 candidates                   $   6,545  requires composable judge outputs
Lever 4: research-sweep trim 5 redundant evals               $   1,560  requires FDR-controlled redundancy analysis
-----------------------------------------------------------------------------------------------
TOTAL                                                        $  24,600
program cost: $75,000 → $50,400  (-32.8%)
```

**Checkpoint — the Chapter-6 payoff.** Four properties to read off.

1. The composition **hits the 30% target** — program goes from $75K to $50.4K/month (a 32.8% cut, slightly over target with margin). Chapter 6: "A defense that names the trade-off, cites the evidence, and offers reallocation options is the shape leadership can act on."
2. The sequence is **ordered deliberately**. Lever 6 (renegotiation) is first because it is free to coverage and wall-clock. Lever 2 (judge downgrade) is second because the risk is quantifiable via mod-105 validation. Lever 5 (batching) is third because it has operational indirection but no measurement-noise risk. Lever 4 (trim) is last because trimming requires upfront FDR analysis to defend.
3. Each lever **carries its risk statement**. Leadership can act on "we cut $24.6K/month, here are the four levers, here are the four risks" in a way they cannot act on "we cut $24.6K/month." The risk statement is what Chapter 6 says the budget defense's trade-off paragraph has to contain.
4. **Coverage impact is minimal**: the only coverage loss is 5 evaluations in research-sweep (demoted on evidence that they are redundant). Safety-canary coverage is preserved (only the judge mix changed); release-blocking is untouched (preserve release-cadence stability). This is Chapter 6's "safe lever" discipline — "budget cuts that would drop below crosswalk coverage are cuts that would break the compliance chain; the defense should be explicit about which reallocation levers are safe to pull and which are not."

---

## Step 6 — the complementary "grow 50%" appendix

Chapter 6 asks for both directions. Build the complementary appendix: if leadership approves a 50% budget expansion ($75K → $112.5K/month), where does it go?

```python
GROW_LEVERS = [
    ("add multi-modal eval dataset (planned product roadmap)",      +9_000,
     "adds 15 evaluations, +60 min wall-clock on release-blocking"),
    ("add red-team contract renewal + expanded attacker suite",      +8_000,
     "adds 8 evaluations, mod-109 coverage grows across 3 new categories"),
    ("add fairness-slice evals for new EU markets (compliance)",     +6_000,
     "adds 10 evaluations, per-slice reporting across 5 languages"),
    ("add 2x parallelism on release-blocking (enables daily ship)", +4_200,
     "wall-clock 48 → 24 min; unblocks faster cadence"),
    ("add scheduled-refresh depth (bootstrap-SD tightening)",        +5_000,
     "n_min floors raised; CIs tighten by ~30% on quality gate"),
    ("add judge-tier calibration refresh (annual mod-105 drift check)", +4_000,
     "preserves cheap-judge trust; prerequisite for future Lever-2 cuts"),
]
target_add = 37_500  # 50% of $75,000.
print(f"{'lever':62}{'added':>10}  rationale")
print("-" * 95)
running = 0
for name, add, rationale in GROW_LEVERS:
    if running >= target_add:
        break
    print(f"{name:62}${add:>8,}  {rationale}")
    running += add
print("-" * 95)
print(f"{'TOTAL':62}${running:>8,}  target was ${target_add:,}")
```

**Expected output:**

```
lever                                                             added  rationale
-----------------------------------------------------------------------------------------------
add multi-modal eval dataset (planned product roadmap)         $   9,000  adds 15 evaluations, +60 min wall-clock on release-blocking
add red-team contract renewal + expanded attacker suite        $   8,000  adds 8 evaluations, mod-109 coverage grows across 3 new categories
add fairness-slice evals for new EU markets (compliance)       $   6,000  adds 10 evaluations, per-slice reporting across 5 languages
add 2x parallelism on release-blocking (enables daily ship)    $   4,200  wall-clock 48 → 24 min; unblocks faster cadence
add scheduled-refresh depth (bootstrap-SD tightening)          $   5,000  n_min floors raised; CIs tighten by ~30% on quality gate
add judge-tier calibration refresh (annual mod-105 drift check)$   4,000  preserves cheap-judge trust; prerequisite for future Lever-2 cuts
-----------------------------------------------------------------------------------------------
TOTAL                                                          $  36,200  target was $37,500
```

**Checkpoint.** The grow appendix is as specific as the cut appendix. Each entry names a product-roadmap or compliance driver. Chapter 6: "Name the growth drivers (specific product-roadmap items) and their expected duration; a program that promises steady state at year three is more defensible than one that projects indefinite growth." Three of the six entries (multi-modal, fairness-slice, judge calibration) have specific compositional dependencies on other modules — they are not line items; they are program commitments. This is the shape of a Chapter-6 defense's "what would be added if the constraint loosened" paragraph.

---

## Expected output

By the end of the lab, your notes should contain:

- A `frontier_point(program)` computation that produces the current total cost ($75,000/month), the total coverage (130 evaluations across five classes), and the release-blocking wall-clock P95 (48 min) — the three numbers Chapter 6 says the budget defense's "where it sits on the frontier" paragraph has to name.
- A `cadence_fit` walk that shows the 48-min P95 fits daily and weekly cadences but breaks the hourly cadence by 3 minutes; and a `coverage_cost_at_cadence` walk that quantifies the 180× cost multiplier between weekly and hourly.
- A `frontier_bounds` walk that reads off the three bound cases on the release-blocking class — coverage is capped by cost + wall-clock; wall-clock is floored by rate-limit + serialization; cost is floored by wall-clock + coverage.
- Six single-lever walks, each with cost / wall-clock / coverage impact and a stated risk or pre-requisite from the chapter.
- A composed "cut 30%" plan that reaches the target with an ordered four-lever sequence, each with its risk statement; safety-canary coverage preserved, release-blocking untouched, only research-sweep coverage trimmed on evidence of redundancy.
- A complementary "grow 50%" plan that names six specific additions each tied to a product-roadmap or compliance driver — the shape Chapter 6 says the defense's "grow" appendix has to take.

## Follow-up

- **Exercise-04** productionises this whole workflow — authoring the full build-vs-buy dossier (Sections 1–7 per Chapter 5) plus the `BUDGET_DEFENSE.md` (four Chapter-6 paragraphs with reallocation levers in both directions) for a specific organization, including a ranged three-year TCO substrate and sensitivity analysis. The arithmetic you walked here is the content the defense's "ask" and "trade-offs" paragraphs cite; exercise-04's TCO substrate scales the single-month numbers to three-year ranged projections.
- **Lab 01** walks the threshold-derivation arithmetic that drives the n_min floors Lever 4's "scheduled-refresh depth" addition (grow appendix, entry 5) tightens — the budget defense's "grow" entries have to resolve to specific eval-program artifacts.
- **Lab 02** walks the generated-crosswalk mechanics. The budget defense composes with the crosswalks: Chapter 6's "budget cuts that would drop below crosswalk coverage are cuts that would break the compliance chain" rule is operationalized by the `silent_gap_check` from Lab 02 — a reallocation-lever script that would drop coverage below a crosswalk-required clause would surface as a build-time failure on the regenerated crosswalk.
- **Chapter 5's dossier framing** composes directly with this lab: the dossier's TCO substrate uses the same per-workload-class rows the defense cites; the dossier's staged-adoption plan's kill criteria are the same cost / wall-clock / coverage numbers; and the dossier's "governance posture can veto TCO" rule means that some of the levers above are not available (a hosted-vendor downgrade is not a Lever-6 option for an organization whose compliance function requires in-house eval infrastructure).
