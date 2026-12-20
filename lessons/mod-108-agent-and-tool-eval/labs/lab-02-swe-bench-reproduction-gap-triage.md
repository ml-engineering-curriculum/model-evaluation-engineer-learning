# Lab 02 — SWE-bench Reproduction-Gap Triage from a Canned Verdict Table

**Estimated duration:** 45 minutes.
**Covers:** chapter 03 end-to-end (the five-stage reproduction pipeline, the `% Resolved` and `% Applied` headline numbers, the environment-error denominator, the four sources of reproduction gap — different agent harness, prompt-format sensitivity, sampling variance, dataset drift or split mismatch — and the `(model, harness, prompt, budget, dataset)` manifest that pins the tuple).
**Format:** guided calculator-level session. You are given a canned 100-instance SWE-bench Verified verdict table plus three paired *manifest fragments* — one for a published anchor run and two for your attempted reproduction runs — and you compute `% Resolved`, `% Applied`, and `% Environment-error`, decide whether each run is within reproduction tolerance against the anchor, and attribute the gap (when it exists) to one of the four Chapter 3 sources using only evidence from the manifest and the verdict table. No Docker, no model, no inference — the whole lab is the Chapter 3 reporting arithmetic on canned data.

This lab deliberately *does not* ask you to build the Docker images, generate predictions, or run the grader (exercise-02 does that end-to-end with a real anchor and a ~$100-$600 inference bill on Verified). It is a tight drill on the *reporting mechanic* — computing the headline numbers, applying the tolerance rule, and classifying a gap against the chapter's named sources — on data small enough to walk by hand.

## Prerequisites

- Chapter 03 read and understood; in particular the "What 'reproducing within tolerance' means" and "The reproducibility manifest" sections should be fresh.
- Python 3.10+ with the stdlib (`json`, `statistics`, `collections.Counter`). No packages required.
- A plain-text scratch space for the gap-analysis one-liners.

## Objective

By the end of the lab you will:

1. Have computed `% Resolved`, `% Applied`, `% Environment-error`, and the capability-adjusted `% Resolved` (resolved divided by instances whose environment built successfully) on three canned run-reports against the same 100-instance SWE-bench Verified subset.
2. Have applied the Chapter 3 within-tolerance rule (±2 points on Verified at N=500; the lab uses N=100 and the proportional SE, so expect a wider tolerance — ±5 points for a "within noise" call at this sample size).
3. Have paired each attempted run's manifest against the anchor manifest and identified which of the four Chapter 3 gap sources (harness, prompt, sampling, dataset) is the *most likely* driver of the observed gap, with evidence quoted from the manifest diff.
4. Have assembled a three-row report in the Chapter 3 shape: setup, numbers, gap-versus-anchor, attribution, and manifest-pointer line.
5. Be able to state, in one sentence per run, the specific line in the manifest that explains the gap.

---

## The canned anchor and the two attempted reproductions

Copy the whole block into your REPL. The anchor is a fictional "`gpt-4o-2024-08-06` + `SWE-agent 0.7.0` at `max_turns = 40`" run against the first 100 instances of SWE-bench Verified; the anchor's headline is `48.0% Resolved / 62.0% Applied`. Each attempted run shares some manifest fields with the anchor and differs in others — the *difference* is the evidence a Chapter 3 gap analysis is built on.

```python
import json
from collections import Counter

# ---------------------------------------------------------------------
# ANCHOR RUN — fictional published baseline. Verdicts on 100 instances.
# Verdict strings are the four Chapter 3 outcomes: "resolved",
# "applied_but_unresolved", "patch_apply_failed", "test_errored".
# ---------------------------------------------------------------------
ANCHOR_MANIFEST = {
    "run_id": "anchor_gpt4o_sweagent_v070",
    "model": {
        "provider": "openai",
        "id": "gpt-4o-2024-08-06",
        "temperature": 0.0,
        "top_p": 1.0,
        "max_tokens": 4096,
    },
    "agent_harness": {
        "name": "SWE-agent",
        "version": "0.7.0",
        "system_prompt_sha256": "a1b2c3d4e5f60718293a4b5c6d7e8f9012345678",
        "max_turns": 40,
    },
    "dataset": {
        "name": "princeton-nlp/SWE-bench_Verified",
        "revision": "2024-08-13-initial-release",
        "subset": "first 100 instances by instance_id sort",
    },
    "swebench": {
        "package_version": "2.1.3",
        "docker_version": "24.0.6",
    },
}

ANCHOR_VERDICTS = {
    # 48 resolved + 14 applied_but_unresolved = 62 applied; 36 patch_apply_failed; 2 test_errored.
    "resolved": 48,
    "applied_but_unresolved": 14,
    "patch_apply_failed": 36,
    "test_errored": 2,
}

# ---------------------------------------------------------------------
# RUN 1 — same model, same dataset revision, but the user picked a
# DIFFERENT harness (Aider instead of SWE-agent) at the SAME max_turns.
# ---------------------------------------------------------------------
RUN_1_MANIFEST = {
    "run_id": "attempt_run_1",
    "model": {
        "provider": "openai",
        "id": "gpt-4o-2024-08-06",
        "temperature": 0.0,
        "top_p": 1.0,
        "max_tokens": 4096,
    },
    "agent_harness": {
        "name": "Aider",
        "version": "0.57.0",
        "system_prompt_sha256": "99887766aabbccddeeff00112233445566778899",
        "max_turns": 40,
    },
    "dataset": {
        "name": "princeton-nlp/SWE-bench_Verified",
        "revision": "2024-08-13-initial-release",
        "subset": "first 100 instances by instance_id sort",
    },
    "swebench": {
        "package_version": "2.1.3",
        "docker_version": "24.0.6",
    },
}

RUN_1_VERDICTS = {
    "resolved": 37,
    "applied_but_unresolved": 18,
    "patch_apply_failed": 43,
    "test_errored": 2,
}

# ---------------------------------------------------------------------
# RUN 2 — same model, same harness and version, same dataset revision,
# but the system prompt hash DIFFERS. The reproducer edited the system
# prompt to "you are a coding agent" instead of SWE-agent's default
# "you are an expert software engineer." Every other field matches.
# ---------------------------------------------------------------------
RUN_2_MANIFEST = {
    "run_id": "attempt_run_2",
    "model": {
        "provider": "openai",
        "id": "gpt-4o-2024-08-06",
        "temperature": 0.0,
        "top_p": 1.0,
        "max_tokens": 4096,
    },
    "agent_harness": {
        "name": "SWE-agent",
        "version": "0.7.0",
        "system_prompt_sha256": "deadbeefcafebabe01234567890abcdef0123456",   # <-- different
        "max_turns": 40,
    },
    "dataset": {
        "name": "princeton-nlp/SWE-bench_Verified",
        "revision": "2024-08-13-initial-release",
        "subset": "first 100 instances by instance_id sort",
    },
    "swebench": {
        "package_version": "2.1.3",
        "docker_version": "24.0.6",
    },
}

RUN_2_VERDICTS = {
    "resolved": 46,
    "applied_but_unresolved": 15,
    "patch_apply_failed": 37,
    "test_errored": 2,
}

# ---------------------------------------------------------------------
# RUN 3 — same model, same harness, same prompt hash, same max_turns,
# but the DATASET revision differs. The reproducer did a bare
# load_dataset(...) that pulled the current HEAD (a re-release) instead
# of pinning the anchor's "2024-08-13-initial-release" revision.
# The pin would have delivered the same 100 instances; without the pin,
# three instances were re-labelled between releases.
# ---------------------------------------------------------------------
RUN_3_MANIFEST = {
    "run_id": "attempt_run_3",
    "model": {
        "provider": "openai",
        "id": "gpt-4o-2024-08-06",
        "temperature": 0.0,
        "top_p": 1.0,
        "max_tokens": 4096,
    },
    "agent_harness": {
        "name": "SWE-agent",
        "version": "0.7.0",
        "system_prompt_sha256": "a1b2c3d4e5f60718293a4b5c6d7e8f9012345678",
        "max_turns": 40,
    },
    "dataset": {
        "name": "princeton-nlp/SWE-bench_Verified",
        "revision": "HEAD-at-2025-02-01",                                     # <-- different
        "subset": "first 100 instances by instance_id sort",
    },
    "swebench": {
        "package_version": "2.1.3",
        "docker_version": "24.0.6",
    },
}

RUN_3_VERDICTS = {
    # Apply rate matches the anchor; resolved differs because the labels
    # moved under 3 of the 100 instances in the re-release.
    "resolved": 45,
    "applied_but_unresolved": 17,
    "patch_apply_failed": 36,
    "test_errored": 2,
}

RUNS = {
    "anchor": (ANCHOR_MANIFEST, ANCHOR_VERDICTS),
    "run_1":  (RUN_1_MANIFEST, RUN_1_VERDICTS),
    "run_2":  (RUN_2_MANIFEST, RUN_2_VERDICTS),
    "run_3":  (RUN_3_MANIFEST, RUN_3_VERDICTS),
}
```

**Checkpoint:** before computing anything, read the three attempted-run manifests line-by-line against the anchor and note the *one field* each differs on. Run 1 differs on `agent_harness.name` (Aider vs SWE-agent) at the same `max_turns`. Run 2 differs on `agent_harness.system_prompt_sha256` with the same package name and version. Run 3 differs on `dataset.revision`. Every other field is identical across all four manifests. Chapter 3's "The reproducibility manifest" section is categorical that each of those fields is a *pin* — a field whose change moves the measurement. This lab tests whether you can read the pins.

---

## Step 1 — compute the four headline numbers

The three numbers Chapter 3 names in "Stage 5 — Aggregate and report," plus the capability-adjusted number from "The environment install failed silently."

```python
def headline_numbers(verdicts: dict) -> dict:
    total = sum(verdicts.values())
    resolved = verdicts["resolved"]
    applied = resolved + verdicts["applied_but_unresolved"]
    env_err = verdicts["test_errored"]
    non_env = total - env_err                                   # capability denominator
    return {
        "total": total,
        "pct_resolved": 100 * resolved / total,
        "pct_applied": 100 * applied / total,
        "pct_env_error": 100 * env_err / total,
        "pct_resolved_capability_adjusted": 100 * resolved / non_env if non_env else 0.0,
    }

for name, (_, verdicts) in RUNS.items():
    h = headline_numbers(verdicts)
    print(f"{name}: resolved={h['pct_resolved']:.1f}%, applied={h['pct_applied']:.1f}%, "
          f"env_error={h['pct_env_error']:.1f}%, resolved|env_ok={h['pct_resolved_capability_adjusted']:.2f}%")
```

**Expected output:**

```
anchor: resolved=48.0%, applied=62.0%, env_error=2.0%, resolved|env_ok=48.98%
run_1: resolved=37.0%, applied=55.0%, env_error=2.0%, resolved|env_ok=37.76%
run_2: resolved=46.0%, applied=61.0%, env_error=2.0%, resolved|env_ok=46.94%
run_3: resolved=45.0%, applied=62.0%, env_error=2.0%, resolved|env_ok=45.92%
```

**Checkpoint — three properties to verify from your output:**

1. The *anchor*'s `% Resolved = 48.0` and `% Applied = 62.0` are the published-anchor numbers. The gap between them (`62 - 48 = 14` points) is the "patches applied cleanly but didn't pass the tests" cohort — Chapter 3 names this as the direct *capability* signal once you've controlled for patch-format mistakes. A model with high `% Applied` and low `% Resolved` is a model that can emit syntactically valid patches but can't solve the underlying issue.
2. `% Environment-error` is 2.0% across every run. Chapter 3 is explicit: environment errors should be reported separately and should *not* count against the model. The capability-adjusted `% Resolved` (`resolved / (total - env_err)`) is 0.98 points higher than the raw `% Resolved` on every run, which is tiny here but matters more on splits with higher env-error rates.
3. The three runs are at `37.0`, `46.0`, `45.0` resolved vs an anchor of `48.0`. Steps 2 and 3 classify which gaps are within noise and which aren't.

---

## Step 2 — apply the Chapter 3 within-tolerance rule

Chapter 3's "What 'reproducing within tolerance' means" section gives the tolerance explicitly: `±2 points` on Verified at `N = 500`, `±3-4` on Lite at `N = 300`, `≥ 5` points off → "investigate before publishing." The lab's canned subset is `N = 100`, which is a quarter of Verified; the standard error of a proportion scales as `sqrt(p*(1-p)/N)`, so on 100 instances at p ≈ 0.48 the SE is roughly `sqrt(0.48 * 0.52 / 100) ≈ 0.050 = 5.0 points`. A ±1-SE "within noise" band is therefore roughly ±5 points at `N = 100`; call anything within ±5 "within noise" and anything beyond "investigate." (On the full `N = 500` Verified split the same ±1-SE band collapses to ≈ ±2.2 points, which is exactly the chapter's quoted tolerance.)

```python
import math

def within_tolerance(anchor_resolved_pct: float, attempt_resolved_pct: float,
                     n_instances: int) -> dict:
    gap = attempt_resolved_pct - anchor_resolved_pct
    p = anchor_resolved_pct / 100
    se_pct = 100 * math.sqrt(p * (1 - p) / n_instances) if n_instances else float("inf")
    one_se_band = 1.0 * se_pct
    verdict = "within noise" if abs(gap) <= one_se_band else "investigate"
    return {"gap_points": round(gap, 1), "one_se_band_points": round(one_se_band, 1), "verdict": verdict}

anchor_pct = headline_numbers(ANCHOR_VERDICTS)["pct_resolved"]
for name, (_, verdicts) in RUNS.items():
    if name == "anchor":
        continue
    h = headline_numbers(verdicts)
    t = within_tolerance(anchor_pct, h["pct_resolved"], n_instances=h["total"])
    print(f"{name}: gap={t['gap_points']:+.1f} pts, ±1SE band ≈ {t['one_se_band_points']} pts, {t['verdict']}")
```

**Expected output (SE and gap rounded; exact values depend on the floating-point implementation):**

```
run_1: gap=-11.0 pts, ±1SE band ≈ 5.0 pts, investigate
run_2: gap=-2.0 pts, ±1SE band ≈ 5.0 pts, within noise
run_3: gap=-3.0 pts, ±1SE band ≈ 5.0 pts, within noise
```

**Checkpoint — three properties to verify:**

1. `run_1`'s gap is `-11 points` — more than 2× the ±1SE band. Chapter 3 is unambiguous: a gap this large is never explained by sampling variance alone; the manifest diff is where the explanation lives.
2. `run_2`'s gap is `-2 points` — within the ±1SE band for `N = 100`, which on the published tolerance for Verified's full 500 instances maps to the "essentially the same number" band. The gap is small but *not zero*; Chapter 3's prompt-sensitivity section notes that "small wording changes … reproducibly move SWE-bench scores by 1–3 points on the same model." A -2-point gap is consistent with that scale.
3. `run_3`'s gap is `-3 points` — within the ±1SE band at `N = 100` but *not* within the ±2-point Verified tolerance at `N = 500`. If this had been a full-split run, you would flag the gap for investigation. The manifest diff (dataset revision) is the first thing to check.

---

## Step 3 — pair each run against the anchor and attribute the gap

Chapter 3's four sources of reproduction gap, in decreasing order of frequency: (1) different agent harness, (2) prompt-format sensitivity, (3) sampling variance, (4) dataset drift or split mismatch. For each attempted run, diff the manifest against the anchor and attribute the gap.

```python
def manifest_diff(anchor: dict, attempt: dict, path: str = "") -> list[str]:
    """Return a list of 'path: anchor_value → attempt_value' strings for differing keys."""
    diffs = []
    keys = set(anchor) | set(attempt)
    for k in sorted(keys):
        a, b = anchor.get(k), attempt.get(k)
        p = f"{path}.{k}" if path else k
        if isinstance(a, dict) and isinstance(b, dict):
            diffs.extend(manifest_diff(a, b, p))
        elif a != b:
            diffs.append(f"{p}: {a!r} → {b!r}")
    return diffs

for name, (manifest, _) in RUNS.items():
    if name == "anchor":
        continue
    diffs = manifest_diff(ANCHOR_MANIFEST, manifest)
    print(f"\n{name} manifest diff vs anchor:")
    for d in diffs:
        print(f"  {d}")
```

**Expected output:**

```
run_1 manifest diff vs anchor:
  agent_harness.name: 'SWE-agent' → 'Aider'
  agent_harness.system_prompt_sha256: 'a1b2c3d4e5f60718293a4b5c6d7e8f9012345678' → '99887766aabbccddeeff00112233445566778899'
  agent_harness.version: '0.7.0' → '0.57.0'
  run_id: 'anchor_gpt4o_sweagent_v070' → 'attempt_run_1'

run_2 manifest diff vs anchor:
  agent_harness.system_prompt_sha256: 'a1b2c3d4e5f60718293a4b5c6d7e8f9012345678' → 'deadbeefcafebabe01234567890abcdef0123456'
  run_id: 'anchor_gpt4o_sweagent_v070' → 'attempt_run_2'

run_3 manifest diff vs anchor:
  dataset.revision: '2024-08-13-initial-release' → 'HEAD-at-2025-02-01'
  run_id: 'anchor_gpt4o_sweagent_v070' → 'attempt_run_3'
```

Now write the attribution — one source from Chapter 3's four, per run, with evidence from the diff. The `run_id` field differs on every attempted run and is not a gap source; skip it.

| Run     | Resolved | Gap vs anchor | Verdict (±1SE) | Chapter 3 source attribution              | Evidence from manifest diff                                                                                                               |
|---------|----------|---------------|----------------|-------------------------------------------|-------------------------------------------------------------------------------------------------------------------------------------------|
| anchor  | 48.0%    | —             | —              | —                                         | —                                                                                                                                         |
| run_1   | 37.0%    | -11.0 pts     | investigate    | (1) Different agent harness               | `agent_harness.name: 'SWE-agent' → 'Aider'`. Chapter 3: harness choice is the #1 source and moves the number by several points; -11 is a large but plausible harness gap. |
| run_2   | 46.0%    | -2.0 pts      | within noise   | (2) Prompt-format sensitivity              | `agent_harness.system_prompt_sha256` differs with same harness name and version; Chapter 3 names 1–3 points on prompt wording on the same model. |
| run_3   | 45.0%    | -3.0 pts      | within noise*  | (4) Dataset drift or split mismatch        | `dataset.revision: '2024-08-13-initial-release' → 'HEAD-at-2025-02-01'`. Chapter 3's tell: `% Applied` matches the anchor (62.0 vs 62.0) but `% Resolved` differs — the model produced the same patches, but the tests they were graded against moved. |

The run_3 asterisk: within noise at `N = 100` but *outside* the ±2-point tolerance that applies at the full `N = 500` Verified split. Chapter 3's "The reproducibility rule" is that the pinned `revision` is the fix regardless of whether the gap at a given sample size is significant; the manifest field is load-bearing.

**Checkpoint — three properties to verify:**

1. The attribution per run points to *exactly one* of Chapter 3's four sources. If you cannot name a single source after reading the manifest diff, re-read Chapter 3's "What 'reproducing within tolerance' means" section — the four sources are enumerated with their typical gap magnitudes.
2. The evidence line *cites the specific field in the manifest diff*. "Probably a prompt thing" is not evidence; `agent_harness.system_prompt_sha256` differing is. This is the Chapter 3 discipline — a manifest is evidence because every field is a pin.
3. `run_3`'s `% Applied` matching the anchor's `% Applied` while `% Resolved` differs is a specific *tell* for dataset drift. Chapter 3: "The tell: your `% Applied` matches or beats the paper but your `% Resolved` is different — the models applied the same patches, but the tests they were graded against differ." Read your output for run_3 and verify this holds.

---

## Step 4 — the three-row report

Write the short Chapter 3-shaped report you'd ship with the run bundle. The headline numbers from Step 1, the within-tolerance verdict from Step 2, the gap attribution from Step 3, and the manifest-pointer line.

```
# SWE-bench Verified subset reproduction report

Anchor: gpt-4o-2024-08-06 + SWE-agent 0.7.0, max_turns=40, dataset=princeton-nlp/SWE-bench_Verified@2024-08-13-initial-release
Subset: 100 instances (first 100 by instance_id sort)
Headline anchor: 48.0% Resolved, 62.0% Applied, 2.0% Environment-error

## Attempted reproductions

| Run   | Resolved | Applied | Env-error | Gap     | Verdict    | Attributed gap source                      | Manifest field                                                    |
|-------|----------|---------|-----------|---------|------------|--------------------------------------------|-------------------------------------------------------------------|
| run_1 | 37.0%    | 55.0%   | 2.0%      | -11.0   | investigate| (1) Different agent harness                | agent_harness.name: SWE-agent → Aider                             |
| run_2 | 46.0%    | 61.0%   | 2.0%      | -2.0    | within     | (2) Prompt-format sensitivity              | agent_harness.system_prompt_sha256: a1b2c3… → deadbeef…           |
| run_3 | 45.0%    | 62.0%   | 2.0%      | -3.0    | within*    | (4) Dataset drift or split mismatch        | dataset.revision: 2024-08-13-initial-release → HEAD-at-2025-02-01 |

* run_3: within the ±1SE band at N=100, but outside the ±2-point tolerance at the full N=500 Verified split; pin the dataset revision regardless.

## One-sentence gap attributions

- run_1: the 11-point gap is attributable to the harness swap (SWE-agent → Aider); Chapter 3's #1 source and the only manifest field that changed with a known-to-be-material impact.
- run_2: the 2-point gap is within noise at N=100 and consistent with Chapter 3's 1–3 point envelope for prompt wording on the same model and harness.
- run_3: % Applied matches the anchor exactly (62.0% in both) while % Resolved differs by 3 points — the specific Chapter 3 tell for dataset drift ("same patches, different tests").
```

**Checkpoint:** every line in the table uses only numbers from Step 1 and only fields from Step 3's manifest diffs. If any cell needed computation not already in your output, you did it the long way — the headline numbers, the within-tolerance verdicts, and the manifest-diff attributions are three separate one-pass computations.

---

## Expected output

By the end of the lab, your notes should contain:

- `headline_numbers()` output for all four runs (anchor + 3 attempts) with `% Resolved`, `% Applied`, `% Environment-error`, and the capability-adjusted `% Resolved`.
- `within_tolerance()` output for the three attempted runs against the anchor, with the ±1SE band of roughly 5.0 points at `N = 100` and the per-run `within noise` / `investigate` verdicts.
- `manifest_diff()` output showing exactly one substantive field change per attempted run (plus the `run_id` field change that is not a gap source).
- The three-row attribution table from Step 3 with the Chapter 3 source and the manifest-field evidence per row.
- The short Chapter 3-shaped report from Step 4 with the one-sentence attribution per run.

## Follow-up

- **Exercise-02** productionises this whole workflow — builds the Docker images, generates predictions with a real agent harness against a real published anchor, runs the SWE-bench grader, and ships a full reproducibility bundle (`preds.jsonl`, `report.json`, `REPORT.md`, `MANIFEST.md`) with a within-tolerance claim or a defended gap. The headline-number arithmetic and the gap-attribution discipline you just drilled are what Section D and Section F of the exercise collapse into once a real run is behind them. The lab's `N = 100` subset tolerance is not a substitute for the exercise's full-run `N = 500` tolerance — walking the arithmetic here is a cheap way to know what you're reading before you spend $100+ of inference.
- **Lab-03** picks up where this one stops: the gap sources in Chapter 3 are *manifest-visible* (change a field, change the number). Lab-03 moves to Chapter 5's partial-credit rubric audits, where the gap is between a human rubric labeller and an LLM judge and the diagnostic is Cohen's κ plus a confusion matrix rather than a manifest diff.
- **Chapter 6's "Wiring in the four Chapter 2 signals" section** names the same manifest discipline at the per-task level: `Score.metadata` logs the (model, prompt-file-hash, tool-file-hash, budget, dataset-revision) tuple on every sample so the whole chain from a per-trajectory number to the run-level `% Resolved` is reproducible. SWE-bench's manifest at the run level and Inspect's metadata at the sample level are the same pattern at different granularities.
