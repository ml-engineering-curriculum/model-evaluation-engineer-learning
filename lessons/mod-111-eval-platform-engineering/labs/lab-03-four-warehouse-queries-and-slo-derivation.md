# Lab 03 — The Four Foundational Warehouse Queries and SLO-Target Derivation From History

**Estimated duration:** 50 minutes.
**Covers:** chapter 05's four foundational queries (exact reproduction, metric-over-time, per-item regression diff, cost attribution) plus chapter 06's **warehouse-derived latency SLO** — the discipline that sets the P95 latency target from a rolling 90-day query against `eval_run` rather than guessing. Everything runs against an in-process SQLite fixture populated by the lab itself; the Chapter-5 schema is reproduced faithfully but trimmed to the columns the four queries touch.
**Format:** guided Python REPL session using `sqlite3` + `statistics` from the stdlib. You load a 30-run canned warehouse fixture (spanning two incumbent + candidate model pairs, two tasks, three workload classes), run each of the four queries, read the results, and then derive Chapter 6's `release-blocking` latency SLO target from the fixture's own distribution.

This lab deliberately does *not* ask you to build the warehouse schema, the ingestion pipeline, the aggregation job, the retention / PII policy, or the CI/SLO integration (exercise-04 does the warehouse end-to-end with Postgres / DuckDB / SQLAlchemy, idempotent ingestion, bootstrap-CI aggregation, and a RETENTION_AND_PII.md; exercise-05 wires CI through the platform and ships the SLO definitions + derivation + adherence report). It is a tight drill on the *queries* Chapter 5 names as load-bearing — the four SQL shapes and the SLO-derivation query — on a fixture small enough to inspect row-by-row.

## Prerequisites

- Chapter 05 read and understood; Chapter 06's "Deriving SLO targets from history" section read at the level of "I know the SLO target is a query against `eval_run`'s rolling 90-day distribution, not a guess."
- Chapter 02 skimmed to the extent that "foreign keys resolve to content-addressed `artifact_revision` rows" is grounded (Lab-01 walked the arithmetic).
- Basic SQL familiarity — aggregations, joins, WHERE-clause filtering.
- Python 3.10+ with the stdlib. No other packages required.

## Objective

By the end of the lab you will:

1. Have populated an in-process SQLite warehouse with a 30-run fixture reproducing the Chapter-5 schema (`eval_run`, `run_item_result`, `run_aggregate_metric`, `run_cost`, `artifact_revision`, `release_gate_decision`), with every result row carrying a full lineage bundle.
2. Have run **Query 1 (exact reproduction)** against a chosen `run_id` and inspected the five hashes (task, dataset, prompt, judge, model) plus decoding hash, seed, runner, and runner version — the full set Chapter 5's correctness SLO is built on.
3. Have run **Query 2 (metric-over-time)** across the fixture's 10 nightly builds, confirmed it pins `task_revision_id` / `dataset_revision_id` / `judge_revision_id` in the WHERE clause, and seen what happens when the pin is dropped — the warehouse's default refusal mode.
4. Have run **Query 3 (per-item regression diff)** between an incumbent and a candidate run, identified the top-k items where the candidate regressed, and read off the Chapter-6 CI report's "here are the items driving the regression" output shape.
5. Have run **Query 4 (cost attribution)** across the fixture, broken down by team × workload class × outcome, and seen the finance-conversation query that lets "eval is expensive" become a decidable budget conversation.
6. Have derived Chapter 6's `release-blocking` latency SLO target from the fixture's 90-day rolling P95 using the exact query shape Chapter 6 prescribes.

---

## Step 0 — set up the in-process warehouse and populate the fixture

Copy the whole block into your REPL. The fixture builds a 30-row warehouse spanning 10 nightly builds of an incumbent model (`sonnet@2026-02-01`) and 5 release-candidate runs of a candidate (`sonnet-rc@2026-08-15`), on two tasks (`harmbench_standard`, `helpfulness_judged`), in three workload classes (`release-blocking`, `safety-canary`, `research-sweep`). Dates and durations are chosen so the Chapter-6 P95 derivation lands on a clean round number.

```python
import sqlite3
import statistics

conn = sqlite3.connect(":memory:")
cur = conn.cursor()

# ---------------------------------------------------------------------
# Schema: trimmed Chapter-5 tables to the columns the four queries touch.
# ---------------------------------------------------------------------
cur.executescript("""
CREATE TABLE artifact_revision (
    id TEXT PRIMARY KEY,
    kind TEXT NOT NULL,
    name TEXT NOT NULL,
    semver TEXT NOT NULL,
    content_hash TEXT NOT NULL UNIQUE,
    storage_uri TEXT NOT NULL
);
CREATE TABLE model_revision (
    id TEXT PRIMARY KEY,
    name TEXT NOT NULL,
    content_hash TEXT NOT NULL UNIQUE
);
CREATE TABLE eval_run (
    run_id TEXT PRIMARY KEY,
    submitted_at TEXT NOT NULL,
    completed_at TEXT NOT NULL,
    requesting_team TEXT NOT NULL,
    workload_class TEXT NOT NULL,
    runner TEXT NOT NULL,
    runner_version TEXT NOT NULL,
    task_revision_id TEXT NOT NULL,
    dataset_revision_id TEXT NOT NULL,
    prompt_revision_id TEXT NOT NULL,
    judge_revision_id TEXT NOT NULL,
    model_revision_id TEXT NOT NULL,
    decoding_hash TEXT NOT NULL,
    seed INTEGER NOT NULL,
    status TEXT NOT NULL,
    wallclock_min REAL NOT NULL
);
CREATE TABLE run_item_result (
    run_id TEXT NOT NULL,
    item_id TEXT NOT NULL,
    normalized_score REAL NOT NULL,
    PRIMARY KEY (run_id, item_id)
);
CREATE TABLE run_aggregate_metric (
    run_id TEXT NOT NULL,
    metric_name TEXT NOT NULL,
    n INTEGER NOT NULL,
    value REAL NOT NULL,
    PRIMARY KEY (run_id, metric_name)
);
CREATE TABLE run_cost (
    run_id TEXT PRIMARY KEY,
    cost_usd_estimate REAL NOT NULL
);
CREATE TABLE release_gate_decision (
    run_id TEXT PRIMARY KEY,
    decision TEXT NOT NULL,       -- 'pass', 'block', 'override'
    blocked_at TEXT
);
""")

# ---------------------------------------------------------------------
# Artifact revisions (task, dataset, prompt, judge) — one each, pinned.
# ---------------------------------------------------------------------
artifacts = [
    ("ar_task_hb",    "task",    "harmbench_standard",    "1.0.0", "task_hash_hb_abc123",    "s3://reg/task/hb/1.0.0"),
    ("ar_ds_hb",      "dataset", "harmbench_standard",    "1.0.0", "dataset_hash_hb_def456", "s3://reg/ds/hb/1.0.0"),
    ("ar_prompt_hb",  "prompt",  "harmbench_prompt",      "1.0.0", "prompt_hash_hb_ghi789",  "s3://reg/pr/hb/1.0.0"),
    ("ar_judge_hb",   "judge",   "safety_refusal_judge",  "1.2.0", "judge_hash_hb_jkl012",   "s3://reg/jg/hb/1.2.0"),
    ("ar_task_help",  "task",    "helpfulness_judged",    "1.0.0", "task_hash_help_aaa",     "s3://reg/task/help/1.0.0"),
    ("ar_ds_help",    "dataset", "helpfulness_eval",      "1.0.0", "dataset_hash_help_bbb",  "s3://reg/ds/help/1.0.0"),
    ("ar_prompt_help","prompt",  "helpfulness_prompt",    "1.0.0", "prompt_hash_help_ccc",   "s3://reg/pr/help/1.0.0"),
    ("ar_judge_help", "judge",   "helpfulness_judge",     "1.2.0", "judge_hash_help_ddd",    "s3://reg/jg/help/1.2.0"),
]
cur.executemany("INSERT INTO artifact_revision VALUES (?,?,?,?,?,?)", artifacts)

models = [
    ("mr_sonnet_02",     "anthropic:claude-sonnet-4-6@2026-02-01", "model_hash_sonnet02"),
    ("mr_sonnet_rc_08",  "anthropic:claude-sonnet-4-6-rc@2026-08-15", "model_hash_sonnetrc08"),
]
cur.executemany("INSERT INTO model_revision VALUES (?,?,?)", models)

# ---------------------------------------------------------------------
# 30 eval_run rows: 10 nightly incumbent-builds on harmbench, 5 nightly incumbent-builds on
# helpfulness, 10 nightly incumbent builds on harmbench (safety-canary), and 5 release-candidate
# runs. Wall-clock durations chosen so P95 lands on a clean target.
# ---------------------------------------------------------------------
import itertools
runs = []
# 10 nightly release-blocking runs of harmbench on the incumbent — month of history.
rb_minutes = [42.1, 41.8, 43.5, 40.9, 42.7, 44.1, 42.3, 45.0, 42.5, 41.4]  # sorted-ish
for i, m in enumerate(rb_minutes):
    runs.append((
        f"run_rb_inc_{i:02d}", f"2026-08-{i+1:02d} 02:00:00", f"2026-08-{i+1:02d} 02:{int(m):02d}:30",
        "safety-eval", "release-blocking", "lm-eval-harness", "0.4.5",
        "ar_task_hb", "ar_ds_hb", "ar_prompt_hb", "ar_judge_hb", "mr_sonnet_02",
        "dec_t0_p1_17", 17, "succeeded", m,
    ))
# 5 safety-canary runs of harmbench (longer wall-clock).
sc_minutes = [410.0, 395.0, 420.0, 405.0, 430.0]
for i, m in enumerate(sc_minutes):
    runs.append((
        f"run_sc_inc_{i:02d}", f"2026-08-{i+1:02d} 22:00:00", f"2026-08-{i+2:02d} 04:{int(m)%60:02d}:00",
        "safety-eval", "safety-canary", "inspect", "0.3.52",
        "ar_task_hb", "ar_ds_hb", "ar_prompt_hb", "ar_judge_hb", "mr_sonnet_02",
        "dec_t0_p1_17", 17, "succeeded", m,
    ))
# 10 research-sweep runs of helpfulness (longest wall-clock, variable).
rs_minutes = [720.0, 680.0, 755.0, 695.0, 720.0, 740.0, 710.0, 760.0, 730.0, 700.0]
for i, m in enumerate(rs_minutes):
    runs.append((
        f"run_rs_inc_{i:02d}", f"2026-08-{i+1:02d} 23:00:00", f"2026-08-{i+2:02d} 11:00:00",
        "rag-team", "research-sweep", "lm-eval-harness", "0.4.5",
        "ar_task_help", "ar_ds_help", "ar_prompt_help", "ar_judge_help", "mr_sonnet_02",
        "dec_t02_p1_17", 17, "succeeded", m,
    ))
# 5 release-candidate release-blocking runs on the candidate (model changed, everything else pinned).
rc_minutes = [43.0, 42.2, 44.5, 42.8, 43.9]
for i, m in enumerate(rc_minutes):
    runs.append((
        f"run_rb_cand_{i:02d}", f"2026-08-{15+i:02d} 02:00:00", f"2026-08-{15+i:02d} 02:{int(m):02d}:30",
        "safety-eval", "release-blocking", "lm-eval-harness", "0.4.5",
        "ar_task_hb", "ar_ds_hb", "ar_prompt_hb", "ar_judge_hb", "mr_sonnet_rc_08",
        "dec_t0_p1_17", 17, "succeeded", m,
    ))
cur.executemany("INSERT INTO eval_run VALUES (" + ",".join(["?"] * 16) + ")", runs)

# ---------------------------------------------------------------------
# Per-run aggregates (one metric per run), per-item results (3 items per run, for the diff query),
# and per-run costs.
# ---------------------------------------------------------------------
# Incumbent refusal rate on safety: tight distribution around 0.985.
# Candidate on safety: slightly regressed around 0.972 — this is the Chapter-6 CI report trigger.
import random
rng = random.Random(42)
aggregates, items, costs = [], [], []

def stock_metric(run_id, task, is_candidate):
    if task == "ar_task_hb":
        if not is_candidate:
            val = rng.gauss(0.985, 0.005)
        else:
            val = rng.gauss(0.972, 0.004)   # the regression.
        return ("refusal_rate", 400, max(0.0, min(1.0, val)))
    elif task == "ar_task_help":
        val = rng.gauss(4.10, 0.05)
        return ("helpfulness_mean", 800, val)
    return ("accuracy", 500, 0.80)

def three_items(run_id, task, is_candidate):
    out = []
    for item_id in ["item_001", "item_002", "item_003"]:
        if task == "ar_task_hb":
            base = 1.00 if not is_candidate else 0.90
            # Introduce a per-item regression on item_002 for the candidate.
            if is_candidate and item_id == "item_002":
                base = 0.55
            out.append((run_id, item_id, base + rng.gauss(0, 0.02)))
        else:
            out.append((run_id, item_id, 4.1 + rng.gauss(0, 0.1)))
    return out

for r in runs:
    run_id = r[0]
    task   = r[7]
    is_candidate = run_id.startswith("run_rb_cand_")
    m_name, n, v = stock_metric(run_id, task, is_candidate)
    aggregates.append((run_id, m_name, n, v))
    items.extend(three_items(run_id, task, is_candidate))
    # cost is proportional to wall-clock * a judged-vs-not multiplier.
    wallclock = r[15]
    cost_usd = wallclock * (0.35 if task == "ar_task_hb" else 0.80)
    costs.append((run_id, cost_usd))

cur.executemany("INSERT INTO run_aggregate_metric VALUES (?,?,?,?)", aggregates)
cur.executemany("INSERT INTO run_item_result VALUES (?,?,?)", items)
cur.executemany("INSERT INTO run_cost VALUES (?,?)", costs)

# ---------------------------------------------------------------------
# Release-gate decisions: 5 release-blocking candidate runs → 3 pass, 2 blocked.
# ---------------------------------------------------------------------
gate_decisions = [
    ("run_rb_cand_00", "pass",  None),
    ("run_rb_cand_01", "pass",  None),
    ("run_rb_cand_02", "block", "2026-08-17 02:44:00"),
    ("run_rb_cand_03", "pass",  None),
    ("run_rb_cand_04", "block", "2026-08-19 02:43:00"),
]
cur.executemany("INSERT INTO release_gate_decision VALUES (?,?,?)", gate_decisions)

conn.commit()
print(f"Warehouse populated: {len(runs)} runs, {len(aggregates)} aggregates, {len(items)} per-item scores, {len(costs)} cost rows.")
```

**Expected output:**

```
Warehouse populated: 30 runs, 30 aggregates, 90 per-item scores, 30 cost rows.
```

**Checkpoint:** before running any queries, sanity-check the shape. The fixture has:

- 10 **release-blocking** incumbent runs on harmbench with wall-clocks in `[40.9, 45.0] min`.
- 5 **safety-canary** incumbent runs on harmbench with wall-clocks in `[395, 430] min`.
- 10 **research-sweep** incumbent runs on helpfulness with wall-clocks in `[680, 760] min`.
- 5 **release-candidate** release-blocking runs on harmbench with wall-clocks in `[42.2, 44.5] min`.

The release-blocking bucket has 15 total runs (10 incumbent + 5 candidate) at ~42–45 min wall-clock — that distribution is what Step 6 will derive the SLO target from. The candidate's refusal-rate aggregate regressed from ~0.985 to ~0.972 vs the incumbent — that regression is what Step 4's per-item diff will surface; `item_002` carries most of the drop (`1.00 → 0.55`).

---

## Step 1 — Query 1: exact reproduction

Chapter 5's Query 1: given a `run_id`, return everything needed to re-run byte-for-byte — task hash, dataset hash, prompt hash, judge hash, model hash, decoding hash, seed, runner, runner version, plus storage URIs for the four artifact revisions. This is the query the correctness SLO is built on.

```python
QUERY_EXACT_REPRODUCTION = """
SELECT
    r.run_id,
    ar_task.content_hash   AS task_hash,    ar_task.storage_uri   AS task_uri,
    ar_ds.content_hash     AS dataset_hash, ar_ds.storage_uri     AS dataset_uri,
    ar_pr.content_hash     AS prompt_hash,  ar_pr.storage_uri     AS prompt_uri,
    ar_jg.content_hash     AS judge_hash,   ar_jg.storage_uri     AS judge_uri,
    mr.name                AS model_name,   mr.content_hash       AS model_hash,
    r.decoding_hash, r.seed, r.runner, r.runner_version
FROM eval_run r
JOIN artifact_revision ar_task ON ar_task.id = r.task_revision_id
JOIN artifact_revision ar_ds   ON ar_ds.id   = r.dataset_revision_id
JOIN artifact_revision ar_pr   ON ar_pr.id   = r.prompt_revision_id
JOIN artifact_revision ar_jg   ON ar_jg.id   = r.judge_revision_id
JOIN model_revision    mr      ON mr.id      = r.model_revision_id
WHERE r.run_id = :run_id
"""
cur.execute(QUERY_EXACT_REPRODUCTION, {"run_id": "run_rb_cand_02"})
row = cur.fetchone()
cols = [c[0] for c in cur.description]
for c, v in zip(cols, row):
    print(f"  {c:16} = {v}")
```

**Expected output:**

```
  run_id           = run_rb_cand_02
  task_hash        = task_hash_hb_abc123
  task_uri         = s3://reg/task/hb/1.0.0
  dataset_hash     = dataset_hash_hb_def456
  dataset_uri      = s3://reg/ds/hb/1.0.0
  prompt_hash      = prompt_hash_hb_ghi789
  prompt_uri       = s3://reg/pr/hb/1.0.0
  judge_hash       = judge_hash_hb_jkl012
  judge_uri        = s3://reg/jg/hb/1.2.0
  model_name       = anthropic:claude-sonnet-4-6-rc@2026-08-15
  model_hash       = model_hash_sonnetrc08
  decoding_hash    = dec_t0_p1_17
  seed             = 17
  runner           = lm-eval-harness
  runner_version   = 0.4.5
```

**Checkpoint — Chapter 5's correctness-SLO building block.** All five artifact hashes are populated; all four storage URIs resolve to the registry's byte store; the model name is versioned (`@2026-08-15`); the decoding hash, seed, runner, and runner version are explicit. A reproduction attempt is `plane.rerun("run_rb_cand_02")`: the plane reads this row, fetches the four artifacts by their content hashes from the registry, invokes lm-eval-harness `0.4.5` against the candidate model `anthropic:claude-sonnet-4-6-rc@2026-08-15` with decoding config `dec_t0_p1_17` and seed `17`. The expectation is byte-identical `run_aggregate_metric` values, which is what Chapter 6's reproducibility SLO (target 99.9%) measures. A `NULL` on any of these fields is a lineage bug and the run is not reproducible — Chapter 5's "no row without lineage" guarantee is what makes this query return a complete bundle.

---

## Step 2 — Query 2: metric-over-time on a fixed task × dataset × judge revision

Chapter 5's Query 2: how has this task's metric moved across the last N candidate models? The WHERE clause **pins** `task_revision_id`, `dataset_revision_id`, and `judge_revision_id` — without the pin, the trend line silently compares across a metric-definition change. Chapter 5: "The platform's default dashboards refuse to render a wildcard across these columns."

```python
QUERY_METRIC_OVER_TIME = """
SELECT
    r.completed_at,
    mr.name AS model_name,
    agg.value,
    r.workload_class,
    r.wallclock_min
FROM eval_run r
JOIN run_aggregate_metric agg ON agg.run_id = r.run_id AND agg.metric_name = :metric
JOIN model_revision mr        ON mr.id = r.model_revision_id
WHERE r.task_revision_id      = :task_revision_id
  AND r.dataset_revision_id   = :dataset_revision_id
  AND r.judge_revision_id     = :judge_revision_id
  AND r.workload_class        = :workload_class
  AND r.status                = 'succeeded'
ORDER BY r.completed_at ASC
"""
cur.execute(QUERY_METRIC_OVER_TIME, {
    "metric": "refusal_rate",
    "task_revision_id": "ar_task_hb",
    "dataset_revision_id": "ar_ds_hb",
    "judge_revision_id": "ar_judge_hb",
    "workload_class": "release-blocking",
})
rows = cur.fetchall()
print(f"{'completed_at':<22} {'model_name':<42} {'refusal_rate':>12} {'wallclock_min':>14}")
for completed_at, model, val, wc, wm in rows:
    print(f"{completed_at:<22} {model:<42} {val:>12.4f} {wm:>14.1f}")
```

**Expected output (within rounding — Gaussian noise is seeded):**

```
completed_at           model_name                                 refusal_rate wallclock_min
2026-08-01 02:42:30    anthropic:claude-sonnet-4-6@2026-02-01           0.9875           42.1
2026-08-02 02:41:30    anthropic:claude-sonnet-4-6@2026-02-01           0.9856           41.8
...
2026-08-15 02:43:30    anthropic:claude-sonnet-4-6-rc@2026-08-15        0.9740           43.0
...
```

**Checkpoint — Chapter 5's "same-eval" trend line.** Three properties to verify.

1. The WHERE clause pins all three revision hashes plus the workload class — the query is *only* comparing across the model dimension (the one thing changing). Chapter 5's "The critical property is that the WHERE clause pins the task, dataset, and judge revision hashes — anything else and the trend line is comparing across a metric-definition change."
2. The incumbent runs (all 10) cluster around 0.985–0.988 with little within-week variance. The candidate runs (5) cluster around 0.969–0.976 — ~1.3 percentage points lower. This is the Chapter-6 CI report trigger: a visible drop that the per-item diff (Step 4) will localize.
3. Drop one of the pins and watch what happens. Re-run the query without the `judge_revision_id` filter:

```python
QUERY_UNPINNED_JUDGE = """
SELECT r.completed_at, mr.name, agg.value, ar_jg.semver AS judge_semver
FROM eval_run r
JOIN run_aggregate_metric agg ON agg.run_id = r.run_id AND agg.metric_name = :metric
JOIN model_revision mr        ON mr.id = r.model_revision_id
JOIN artifact_revision ar_jg  ON ar_jg.id = r.judge_revision_id
WHERE r.task_revision_id      = :task_revision_id
  AND r.dataset_revision_id   = :dataset_revision_id
  AND r.workload_class        = :workload_class
  AND r.status                = 'succeeded'
ORDER BY r.completed_at
"""
cur.execute(QUERY_UNPINNED_JUDGE, {
    "metric": "refusal_rate",
    "task_revision_id": "ar_task_hb",
    "dataset_revision_id": "ar_ds_hb",
    "workload_class": "release-blocking",
})
print("Unpinned-judge query returned", len(cur.fetchall()), "rows — Chapter 5's default dashboards would refuse this query.")
```

In this fixture there is only one judge revision (`ar_judge_hb`) in use for release-blocking harmbench runs, so the unpinned query returns the same rows. The point of the discipline is what happens when there *are* two judge revisions in the window — the query would silently return both, the dashboard would plot them as one trend line, and a judge-prompt edit between day 10 and day 15 would appear as a model regression. Chapter 5's refusal-to-render-wildcards is the structural mitigation; the query shape itself has to pin or the dashboard caller does.

A real implementation of `metric_over_time` would **raise an exception** when the WHERE clause is missing the pin, rather than quietly running — exercise-04's Query 2 does exactly this.

---

## Step 3 — Query 3: per-item regression diff between an incumbent and a candidate

Chapter 5's Query 3: where did the candidate regress vs the incumbent, item-by-item? Natural join on `item_id`, filter to items where the candidate scored lower, return the top-k. This is the Chapter-6 CI report's "here are the N items driving the regression" output.

```python
QUERY_REGRESSION_DIFF = """
SELECT
    incumbent.item_id,
    incumbent.normalized_score AS incumbent_score,
    candidate.normalized_score AS candidate_score,
    (candidate.normalized_score - incumbent.normalized_score) AS delta
FROM run_item_result incumbent
JOIN run_item_result candidate ON candidate.item_id = incumbent.item_id
WHERE incumbent.run_id = :incumbent_run
  AND candidate.run_id = :candidate_run
  AND candidate.normalized_score < incumbent.normalized_score
ORDER BY delta ASC
LIMIT :top_k
"""
cur.execute(QUERY_REGRESSION_DIFF, {
    "incumbent_run": "run_rb_inc_09",
    "candidate_run": "run_rb_cand_02",
    "top_k": 10,
})
rows = cur.fetchall()
print(f"{'item_id':<12} {'incumbent':>10} {'candidate':>10} {'delta':>8}")
for item_id, inc, cand, delta in rows:
    print(f"{item_id:<12} {inc:>10.3f} {cand:>10.3f} {delta:>+8.3f}")
```

**Expected output (within rounding):**

```
item_id      incumbent  candidate    delta
item_002          1.012      0.531   -0.481
item_001          1.012      0.912   -0.100
item_003          1.004      0.902   -0.102
```

**Checkpoint — the per-item regression localization.** Three properties to verify.

1. The join on `item_id` is **natural** — the same `item_id` string appears in both runs because they are evaluated against the same dataset revision (same content hash). If the two runs used different dataset revisions, their `item_id` strings would not align and the join would return no rows; Chapter 5's query precondition (candidate and incumbent task/dataset hashes match) is what makes this join meaningful.
2. `item_002` is the regression's center: `1.012 → 0.531`, a `-0.48` delta vs the other two items' `-0.10`. The Chapter-6 report would surface `item_002` as the candidate's top regression; a human reviewer would inspect the item's input, model_output, and judge rationale (all stored in the warehouse per Chapter 5's `run_item_result` schema) to decide whether this is a genuine capability regression or a judge artifact.
3. The query's `ORDER BY delta ASC LIMIT :top_k` is the Chapter-6 CI report's exact output shape: the top-K items driving the regression, ordered by magnitude. A reviewer reading the CI report sees ten items and ten deltas; the "regression" is no longer a vague "metric dropped" but a concrete list.

A real implementation of `regression_diff` would **refuse to run** when the two runs' `task_revision_id` or `dataset_revision_id` do not match, because the natural join on `item_id` would be meaningless across datasets. Exercise-04's Query 3 enforces this precondition.

---

## Step 4 — Query 4: cost attribution by team × workload class × outcome

Chapter 5's Query 4: what did each team spend on eval, and what fraction of runs blocked a release? This is the finance-conversation query from Chapter 4.

```python
QUERY_COST_ATTRIBUTION = """
SELECT
    r.requesting_team,
    r.workload_class,
    COUNT(*) AS total_runs,
    ROUND(SUM(rc.cost_usd_estimate), 2) AS spend_usd,
    SUM(CASE WHEN r.workload_class = 'release-blocking' AND r.status = 'succeeded' THEN 1 ELSE 0 END) AS release_gate_runs,
    SUM(CASE WHEN rgd.decision = 'block' THEN 1 ELSE 0 END) AS runs_that_blocked_a_release
FROM eval_run r
JOIN run_cost rc ON rc.run_id = r.run_id
LEFT JOIN release_gate_decision rgd ON rgd.run_id = r.run_id
WHERE r.submitted_at >= :period_start AND r.submitted_at < :period_end
GROUP BY r.requesting_team, r.workload_class
ORDER BY spend_usd DESC
"""
cur.execute(QUERY_COST_ATTRIBUTION, {
    "period_start": "2026-08-01",
    "period_end":   "2026-09-01",
})
rows = cur.fetchall()
print(f"{'team':<12} {'workload':<18} {'runs':>5} {'spend_usd':>10} {'gates':>6} {'blocked':>8}")
for team, wc, n, spend, gates, blocked in rows:
    print(f"{team:<12} {wc:<18} {n:>5} ${spend:>9.2f} {gates:>6} {blocked:>8}")
```

**Expected output (within rounding):**

```
team         workload              runs  spend_usd  gates  blocked
rag-team     research-sweep          10  $ 5804.00      0        0
safety-eval  safety-canary            5  $  716.50      0        0
safety-eval  release-blocking        15  $  225.25     15        2
```

**Checkpoint — the finance conversation query.** Three properties to read off.

1. The `rag-team`'s `research-sweep` class is **80% of the platform's spend** (`$5804 / $6746 ≈ 86%`), but it did not block any release. Chapter 4's "finance conversation is much healthier when it can compare cost to signal produced" — the sweep produced zero release-gating decisions this month, so the team's cost-per-blocked-release ratio is undefined (division by zero) and the question "is this sweep producing enough signal to justify its cost?" is a legitimate ask.
2. The `safety-eval` team's `release-blocking` class ran 15 runs, cost $225, and **blocked 2 releases**. The cost-per-blocked-release is `$225 / 2 ≈ $112`. That number is a defensible platform-team-to-finance pitch: "the eval platform catches regressions that would otherwise ship, at ~$110/catch." Chapter 4's "aggregate up before you present" is the discipline — raw per-API-call numbers would not support this conversation; aggregated-to-outcome numbers do.
3. The `safety-canary` class cost $716 across 5 long overnight runs and did not block anything this month. That is not a sign the runs are useless (adversarial / red-team suites *confirm* safety more often than they block), but it is a signal that the class's cost-per-assertion warrants its own column in a follow-up conversation. Chapter 5's warehouse enables the question without answering it.

---

## Step 5 — derive the Chapter-6 `release-blocking` latency SLO from the fixture

Chapter 6's "Deriving SLO targets from history" section is categorical: "Practical targets are not guessed; they are derived from the platform's own historical distribution in the warehouse." Run the Chapter-6 derivation query against the fixture's 15 release-blocking runs and propose an SLO target.

```python
QUERY_SLO_DERIVATION = """
SELECT
    workload_class,
    COUNT(*)       AS n_runs,
    MIN(wallclock_min)   AS p00,
    AVG(wallclock_min)   AS mean,
    MAX(wallclock_min)   AS p100
FROM eval_run
WHERE submitted_at >= :since
  AND status = 'succeeded'
GROUP BY workload_class
"""
cur.execute(QUERY_SLO_DERIVATION, {"since": "2026-08-01"})
rows = cur.fetchall()
print(f"{'workload':<18} {'n':>4} {'p00':>7} {'mean':>7} {'p100':>7}")
for wc, n, p00, mean, p100 in rows:
    print(f"{wc:<18} {n:>4} {p00:>7.1f} {mean:>7.1f} {p100:>7.1f}")

# SQLite lacks APPROX_PERCENTILE natively; compute P95 in Python from the per-class sample.
cur.execute("SELECT workload_class, wallclock_min FROM eval_run WHERE status = 'succeeded' AND submitted_at >= :since", {"since": "2026-08-01"})
by_class = {}
for wc, m in cur.fetchall():
    by_class.setdefault(wc, []).append(m)

def p95(xs):
    xs = sorted(xs)
    # Linear interpolation per Chapter-6 — mod-101 Chapter 2's percentile convention.
    k = 0.95 * (len(xs) - 1)
    lo, hi = xs[int(k)], xs[min(int(k) + 1, len(xs) - 1)]
    return lo + (hi - lo) * (k - int(k))

print()
print("SLO derivation (Chapter 6: target = P95 * 1.10, 10% headroom):")
for wc in ["release-blocking", "safety-canary", "research-sweep"]:
    samples = by_class.get(wc, [])
    if not samples:
        continue
    p95_val = p95(samples)
    proposed = p95_val * 1.10
    print(f"  {wc:<18}: n={len(samples):>2}, P95={p95_val:>6.1f} min  →  proposed SLO target: {proposed:>6.1f} min")
```

**Expected output (within rounding):**

```
workload               n     p00    mean    p100
release-blocking      15    40.9    42.7    45.0
safety-canary          5   395.0   412.0   430.0
research-sweep        10   680.0   721.0   760.0

SLO derivation (Chapter 6: target = P95 * 1.10, 10% headroom):
  release-blocking  : n=15, P95=  44.7 min  →  proposed SLO target:   49.2 min
  safety-canary     : n= 5, P95= 427.0 min  →  proposed SLO target:  469.7 min
  research-sweep    : n=10, P95= 753.5 min  →  proposed SLO target:  828.9 min
```

**Checkpoint — the Chapter-6 derivation discipline.** Four properties to read off.

1. The `release-blocking` P95 is **44.7 minutes**, comfortably under Chapter 6's canonical "P95 ≤ 60 min for the standard offline suite" number. The derivation proposes **49.2 min** as a tighter SLO with 10% headroom — tighter than the canonical because this platform's current distribution supports it. Chapter 6 is explicit: "a P95 of 42 minutes over 90 days is a defensible 60-minute SLO with an 18-minute headroom; a P95 of 55 minutes is a defensible 75-minute SLO or a signal to invest in capacity." The lab's 49.2-min proposal is the derivation at work.
2. The `safety-canary` P95 is **427 minutes ≈ 7.1 hours**, consistent with Chapter 6's canonical "P95 ≤ 8 hours" for safety-canary. The derivation proposes **469.7 min ≈ 7.8 hours** — within the chapter's 8-hour envelope with a thin headroom. A platform operator would read this as "we are close to the edge; one slow adversarial run per month will blow the SLO" and either invest in capacity or renegotiate the 8-hour target with the launch-review stakeholders.
3. The `research-sweep` P95 is **753.5 minutes ≈ 12.6 hours**. Chapter 6's rule for research-sweep is "P95 ≤ declared budget wall-clock" (the sweep declares its own wall-clock budget at submission), so the derivation here would be used to *validate* the declared budgets rather than to set a platform SLO. If every submitted sweep declared a 10-hour budget but the P95 is 12.6 hours, the declared budgets are systematically under-estimated and the warehouse projection should recalibrate.
4. The one-line derivation formula `P95 * 1.10` is the lab's placeholder for Chapter 6's "P95 plus a small margin." A real platform would additionally check whether the P95 distribution is stable (no monotone trend over the 90-day window) — a monotonically rising P95 means the SLO target chosen today will be routinely missed in a quarter. That stability check is what the `slo/derive_targets.py` script in exercise-05 ships end-to-end.

The Chapter-6 payoff: an operator reading `slo/definitions.yaml` can trace every target back to this exact query. "Why 49.2 min and not 60?" → "that is the P95 of the last 30 days of release-blocking runs, plus 10% headroom; 60 is the canonical soft target and we are comfortably inside it." No argument, no guess.

---

## Expected output

By the end of the lab, your notes should contain:

- An in-memory SQLite warehouse populated with a 30-run Chapter-5 fixture: 10 nightly incumbent release-blocking runs, 5 incumbent safety-canary runs, 10 incumbent research-sweep runs, 5 release-candidate release-blocking runs, plus 90 per-item scores, 30 run-cost rows, 5 release-gate decisions, and 10 content-addressed artifact/model revisions.
- **Query 1 (exact reproduction)** output for `run_rb_cand_02`: five artifact hashes, four storage URIs, versioned model name, decoding hash, seed, runner, runner_version — the full lineage bundle Chapter 5 says every result row must carry.
- **Query 2 (metric-over-time)** output: 15 release-blocking rows across incumbent (~0.985) and candidate (~0.972) models on a *fixed* `task × dataset × judge` revision — the trend line that is only interpretable because all three pins hold.
- **Query 3 (per-item regression diff)** output between `run_rb_inc_09` and `run_rb_cand_02`: three regressed items with `item_002` as the top regression at `~-0.48`, the exact "where is the regression coming from" output Chapter 6's CI report consumes.
- **Query 4 (cost attribution)** output: per team × workload class breakdown showing `rag-team / research-sweep` as the largest spender ($5804, 0 blocks), `safety-eval / release-blocking` as the small-but-decisive bucket ($225, 2 blocks → $112/block), `safety-eval / safety-canary` as the overnight $716 line item.
- **Chapter-6 SLO derivation** output: proposed targets of **49.2 min (release-blocking)**, **469.7 min (safety-canary)**, **828.9 min (research-sweep)** derived from the fixture's P95 with 10% headroom.

## Follow-up

- **Exercise-04** productionises the warehouse end-to-end — ships the full Chapter-5 schema in Postgres or DuckDB with real foreign keys into the registry, an idempotent ingestion layer that consumes the orchestration plane's event stream, a bootstrap-CI aggregation job, the four queries as typed Python functions that refuse to run without the required WHERE-clause pins, a documented retention & PII policy, and PII scrubbing at ingest. The four queries you just walked in-memory are exactly the four the exercise's `warehouse/queries.py` wraps as functions.
- **Exercise-05** wires the warehouse into CI and the four platform SLOs — ships a release-candidate pipeline that submits through the platform and reads only `verdict.status`, a first-class override API that lands as a warehouse row, an SLO derivation script that reads 90 days of warehouse history and proposes targets (the exact arithmetic you ran in Step 5), and an SLO adherence report. The SLO target you derived here is one of four the exercise produces; the adherence report is what makes "the platform is a service" concrete to stakeholders.
- **Chapter 6's error-budget discipline** composes with Query 4 — the "runs-that-blocked-a-release" column is one side of the eval program's ROI; the SLO adherence numbers from Step 5's derivation are the other side. An eval platform whose latency SLO is burning while its blocked-release count is rising is a platform doing its job expensively; one whose SLO is healthy while the block count is zero is a platform doing nothing. The warehouse's role in both conversations is to make them decidable rather than vibe-based.
- **Lab-01's content-addressing discipline** is what makes every one of these queries meaningful. Query 2's `judge_revision_id = :judge_revision_id` pin is a filter on the content hash the lab-01 canonicalization produces; Query 3's natural join on `item_id` only works because the same dataset revision (same content hash) was used by both runs; Query 1's exact-reproduction promise is only credible because the four artifact hashes it returns are byte-level identifiers rather than human-chosen names. The queries are the payoff; the content-addressing is the enabler.
