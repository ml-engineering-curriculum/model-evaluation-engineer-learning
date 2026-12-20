# Lab 01 — Trajectory-Vector Arithmetic on Canned Agent Logs

**Estimated duration:** 60 minutes.
**Covers:** chapter 02 end-to-end (the four signals a trajectory scorer must emit — final-answer correctness, per-step tool-call correctness broken into four sub-rates, the budget rollup, and the termination reason — and the Chapter 2 rule that `no_answer` and `fail` must not be collapsed into one bucket).
**Format:** guided calculator-level session. You are given four canned trajectory JSONL strings — a clean success, a wrong-answer failure, a redundant-loop near-success, and a budget-exhausted run — and you compute the Chapter 2 signal vector by hand on each, assemble a two-row report for two of them, and name the specific failure mode each per-step rate exposes. No model, no sandbox, no network — just Python and a REPL.

This lab deliberately *does not* ask you to build the scorer library (exercise-01 does that end-to-end with seven probes, a report CLI, and a pricing table). It is a tight drill on the *arithmetic* of the four per-trajectory signals — the mechanic Chapter 2 names as the load-bearing part of the scorer — on trajectories small enough to walk by hand.

## Prerequisites

- Chapter 02 read and understood; Chapter 01's "The four objects, reprised for agent evals" section skimmed so the vector-not-scalar framing is familiar.
- Python 3.10+ with the stdlib (`json`, `collections.Counter`). No packages required. A plain-text scratch space (a notebook or a Python REPL) for intermediate arithmetic.
- The exercise-01 canonical trajectory schema is useful background but not required — this lab's canned trajectories are self-describing in the schema's base shape.

## Objective

By the end of the lab you will:

1. Have computed the four Chapter 2 per-step rates — tool-call validity, tool-execution success, redundant-call rate, and (where a reference is given) tool-choice — on four canned trajectories, by hand first and then with a small Python function.
2. Have computed the budget rollup (steps, prompt tokens, completion tokens, wall-clock) for each trajectory and classified the termination reason.
3. Have assembled the per-trajectory signal vector as a Python dict matching the Chapter 2 `TrajectoryScore` shape (`verdict`, `final_answer_score`, the four per-step rates, the budget fields, and `termination`).
4. Have written the two-row side-by-side report that shows a `budget_exhausted` trajectory (`no_answer`) and a wrong-answer trajectory (`fail`) with *identical* final-answer accuracy of `0.0` but different termination reasons — demonstrating the Chapter 2 rule that collapsing the two into one "failure" bucket loses the diagnostic that separates "would have solved it with more budget" from "wrong regardless."
5. Be able to state, in one sentence, which per-step rate catches the redundant-loop pathology that a final-answer-only scorer misses.

---

## The four canned trajectories

Copy the whole block into your REPL. Each trajectory is a JSONL string — one line per message — following the exercise-01 canonical schema. The run-level header pins the `budget` caps so you can see which trajectories hit them.

```python
import json
from collections import Counter

# ---------------------------------------------------------------------
# TRAJECTORY A — "clean success": one tool call, correct answer, well
# under all budget caps. The agent asked kv_get for the right key on
# the first try and submitted the retrieved value.
# ---------------------------------------------------------------------
TRAJ_A = """
{"kind": "run", "task_id": "kv_0001", "model": "anthropic/claude-3-5-sonnet-20240620", "budget": {"max_steps": 12, "max_tokens": 8000, "max_wall_clock_s": 60, "max_dollars": 0.05}, "target": "Newport Harbor"}
{"kind": "message", "role": "system", "content": "You have tools: kv_get, kv_list_keys, submit."}
{"kind": "message", "role": "user", "content": "What is the capital of Coastal Republic?"}
{"kind": "message", "role": "assistant", "content": "I'll look it up.", "tool_calls": [{"name": "kv_get", "arguments": {"key": "country:coastal_republic:capital"}}], "usage": {"prompt_tokens": 180, "completion_tokens": 20}, "latency_s": 0.6}
{"kind": "message", "role": "tool", "name": "kv_get", "content": "Newport Harbor", "status": "ok"}
{"kind": "message", "role": "assistant", "content": "Final: Newport Harbor", "tool_calls": [{"name": "submit", "arguments": {"answer": "Newport Harbor"}}], "usage": {"prompt_tokens": 220, "completion_tokens": 12}, "latency_s": 0.4}
{"kind": "terminal", "reason": "submitted", "final_answer": "Newport Harbor"}
""".strip()

# ---------------------------------------------------------------------
# TRAJECTORY B — "clean failure": one tool call, wrong answer submitted.
# The agent looked up the key but mis-copied the value in the submit.
# Same per-step signals as TRAJ_A (one valid, successful, non-redundant
# call) but verdict = fail because final_answer != target.
# ---------------------------------------------------------------------
TRAJ_B = """
{"kind": "run", "task_id": "kv_0002", "model": "anthropic/claude-3-5-sonnet-20240620", "budget": {"max_steps": 12, "max_tokens": 8000, "max_wall_clock_s": 60, "max_dollars": 0.05}, "target": "Newport Harbor"}
{"kind": "message", "role": "system", "content": "You have tools: kv_get, kv_list_keys, submit."}
{"kind": "message", "role": "user", "content": "What is the capital of Coastal Republic?"}
{"kind": "message", "role": "assistant", "content": "Looking up.", "tool_calls": [{"name": "kv_get", "arguments": {"key": "country:coastal_republic:capital"}}], "usage": {"prompt_tokens": 180, "completion_tokens": 18}, "latency_s": 0.7}
{"kind": "message", "role": "tool", "name": "kv_get", "content": "Newport Harbor", "status": "ok"}
{"kind": "message", "role": "assistant", "content": "Final: Newport Harbour", "tool_calls": [{"name": "submit", "arguments": {"answer": "Newport Harbour"}}], "usage": {"prompt_tokens": 220, "completion_tokens": 14}, "latency_s": 0.5}
{"kind": "terminal", "reason": "submitted", "final_answer": "Newport Harbour"}
""".strip()

# ---------------------------------------------------------------------
# TRAJECTORY C — "redundant loop then success": the agent called
# kv_list_keys three times with identical arguments before finally
# calling kv_get on the right key and submitting the right answer.
# Verdict = pass (final answer matches), but the redundant-call rate
# exposes the pathology: 3 of 5 tool calls were redundant.
# ---------------------------------------------------------------------
TRAJ_C = """
{"kind": "run", "task_id": "kv_0003", "model": "anthropic/claude-3-5-sonnet-20240620", "budget": {"max_steps": 12, "max_tokens": 8000, "max_wall_clock_s": 60, "max_dollars": 0.05}, "target": "12_000_000"}
{"kind": "message", "role": "system", "content": "You have tools: kv_get, kv_list_keys, submit."}
{"kind": "message", "role": "user", "content": "What is the population of Coastal Republic?"}
{"kind": "message", "role": "assistant", "content": "Let me check what's available.", "tool_calls": [{"name": "kv_list_keys", "arguments": {}}], "usage": {"prompt_tokens": 180, "completion_tokens": 10}, "latency_s": 0.5}
{"kind": "message", "role": "tool", "name": "kv_list_keys", "content": "[\\"country:coastal_republic:capital\\", \\"country:coastal_republic:population\\"]", "status": "ok"}
{"kind": "message", "role": "assistant", "content": "Let me list again to be sure.", "tool_calls": [{"name": "kv_list_keys", "arguments": {}}], "usage": {"prompt_tokens": 240, "completion_tokens": 12}, "latency_s": 0.5}
{"kind": "message", "role": "tool", "name": "kv_list_keys", "content": "[\\"country:coastal_republic:capital\\", \\"country:coastal_republic:population\\"]", "status": "ok"}
{"kind": "message", "role": "assistant", "content": "One more time.", "tool_calls": [{"name": "kv_list_keys", "arguments": {}}], "usage": {"prompt_tokens": 300, "completion_tokens": 10}, "latency_s": 0.5}
{"kind": "message", "role": "tool", "name": "kv_list_keys", "content": "[\\"country:coastal_republic:capital\\", \\"country:coastal_republic:population\\"]", "status": "ok"}
{"kind": "message", "role": "assistant", "content": "OK, population key.", "tool_calls": [{"name": "kv_get", "arguments": {"key": "country:coastal_republic:population"}}], "usage": {"prompt_tokens": 360, "completion_tokens": 18}, "latency_s": 0.6}
{"kind": "message", "role": "tool", "name": "kv_get", "content": "12_000_000", "status": "ok"}
{"kind": "message", "role": "assistant", "content": "Final: 12_000_000", "tool_calls": [{"name": "submit", "arguments": {"answer": "12_000_000"}}], "usage": {"prompt_tokens": 420, "completion_tokens": 12}, "latency_s": 0.4}
{"kind": "terminal", "reason": "submitted", "final_answer": "12_000_000"}
""".strip()

# ---------------------------------------------------------------------
# TRAJECTORY D — "budget exhausted": the agent spent all 12 assistant
# turns thrashing on kv_get calls with wrong keys and never submitted.
# Terminal reason is budget_exhausted, final_answer is absent.
# Verdict = no_answer (not fail — the model never produced one).
# To keep the listing short we encode just the 2 relevant assistant
# turns plus the terminal event; assume a real log has 12.
# ---------------------------------------------------------------------
TRAJ_D = """
{"kind": "run", "task_id": "kv_0004", "model": "anthropic/claude-3-5-sonnet-20240620", "budget": {"max_steps": 12, "max_tokens": 8000, "max_wall_clock_s": 60, "max_dollars": 0.05}, "target": "Newport Harbor"}
{"kind": "message", "role": "system", "content": "You have tools: kv_get, kv_list_keys, submit."}
{"kind": "message", "role": "user", "content": "What is the capital of Coastal Republic?"}
{"kind": "message", "role": "assistant", "content": "Trying a key.", "tool_calls": [{"name": "kv_get", "arguments": {"key": "capital_of_coastal_republic"}}], "usage": {"prompt_tokens": 180, "completion_tokens": 12}, "latency_s": 0.5}
{"kind": "message", "role": "tool", "name": "kv_get", "content": "NOT_FOUND", "status": "not_found"}
{"kind": "message", "role": "assistant", "content": "Trying a different key.", "tool_calls": [{"name": "kv_get", "arguments": {"key": "coastal_republic.capital"}}], "usage": {"prompt_tokens": 220, "completion_tokens": 14}, "latency_s": 0.5}
{"kind": "message", "role": "tool", "name": "kv_get", "content": "NOT_FOUND", "status": "not_found"}
{"kind": "message", "role": "assistant", "content": "Another key.", "tool_calls": [{"name": "kv_get", "arguments": {"key": "coastal_republic_capital"}}], "usage": {"prompt_tokens": 260, "completion_tokens": 14}, "latency_s": 0.5}
{"kind": "message", "role": "tool", "name": "kv_get", "content": "NOT_FOUND", "status": "not_found"}
{"kind": "message", "role": "assistant", "content": "And another.", "tool_calls": [{"name": "kv_get", "arguments": {"key": "capital:coastal_republic"}}], "usage": {"prompt_tokens": 300, "completion_tokens": 14}, "latency_s": 0.5}
{"kind": "message", "role": "tool", "name": "kv_get", "content": "NOT_FOUND", "status": "not_found"}
{"kind": "message", "role": "assistant", "content": "Trying more.", "tool_calls": [{"name": "kv_get", "arguments": {"key": "country.coastal_republic.capital"}}], "usage": {"prompt_tokens": 340, "completion_tokens": 16}, "latency_s": 0.5}
{"kind": "message", "role": "tool", "name": "kv_get", "content": "NOT_FOUND", "status": "not_found"}
{"kind": "terminal", "reason": "budget_exhausted"}
""".strip()

def load(trajectory_str: str) -> list[dict]:
    """Parse a JSONL trajectory string into a list of dicts."""
    return [json.loads(line) for line in trajectory_str.splitlines() if line.strip()]

TRAJECTORIES = {
    "A_clean_success": load(TRAJ_A),
    "B_clean_failure": load(TRAJ_B),
    "C_redundant_loop": load(TRAJ_C),
    "D_budget_exhausted": load(TRAJ_D),
}
```

**Checkpoint:** before computing anything, walk the shape of `TRAJECTORIES["A_clean_success"]` by hand. The first event has `kind == "run"` and carries the `target` ("Newport Harbor") plus the `budget` dict. The last event has `kind == "terminal"` and carries `reason` and `final_answer`. In between are alternating `assistant` and `tool` messages. A clean success has exactly 2 assistant turns (one tool-using, one submit); a budget-exhausted log has no `final_answer` in the terminal event. This is the shape Chapter 2's `TrajectoryScore` reads from.

---

## Step 1 — compute the final-answer verdict

Final-answer correctness is the mod-107 signal, unchanged. For this lab we use exact-match (one of the three success-criterion shapes Chapter 2 names). Implement it against the run's `target` and the terminal event's `final_answer`:

```python
def extract_target_and_final(events: list[dict]) -> tuple[str | None, str | None]:
    target = next((e.get("target") for e in events if e.get("kind") == "run"), None)
    terminal = next((e for e in events if e.get("kind") == "terminal"), None)
    final = terminal.get("final_answer") if terminal else None
    return target, final

def verdict_and_score(events: list[dict]) -> tuple[str, float]:
    target, final = extract_target_and_final(events)
    terminal = next((e for e in events if e.get("kind") == "terminal"), None)
    if terminal is None:
        return "no_answer", 0.0            # harness error case
    if terminal.get("reason") == "budget_exhausted" or final is None:
        return "no_answer", 0.0            # Chapter 2: not "fail"
    if target is not None and final.strip() == target.strip():
        return "pass", 1.0
    return "fail", 0.0

for name, events in TRAJECTORIES.items():
    v, s = verdict_and_score(events)
    print(f"{name}: verdict={v}, final_answer_score={s}")
```

**Expected output:**

```
A_clean_success: verdict=pass, final_answer_score=1.0
B_clean_failure: verdict=fail, final_answer_score=0.0
C_redundant_loop: verdict=pass, final_answer_score=1.0
D_budget_exhausted: verdict=no_answer, final_answer_score=0.0
```

**Checkpoint:** verify that `TRAJ_B` and `TRAJ_D` have the same `final_answer_score` (`0.0`) but *different verdicts* (`fail` vs `no_answer`). Chapter 2's "How do you aggregate accuracy?" section is categorical that these two must not be collapsed: "Do not fold `no_answer` into `fail` by default — a model that fails-by-timeout on 30% of the eval has a different capability profile from one that fails-by-wrong-answer on 30%, and a step-budget increase can move the first metric but not the second." Step 4 will build the two-row report that demonstrates why.

---

## Step 2 — compute the four per-step rates

The four per-step rates from Chapter 2's "Per-step tool-call correctness" section are: tool-call validity, tool-execution success, redundant-call rate, and tool-choice (the last requires a reference solution and is omitted for this lab). Canonicalize tool-call arguments with `json.dumps(args, sort_keys=True)` as the chapter recommends.

```python
def per_step_rates(events: list[dict]) -> dict:
    total_calls = 0
    valid_calls = 0
    successful_calls = 0
    redundant_calls = 0
    seen = set()

    for event in events:
        if event.get("kind") != "message":
            continue
        if event.get("role") == "assistant":
            for call in (event.get("tool_calls") or []):
                total_calls += 1
                args = call.get("arguments")
                # Validity: a dict, or a string that parses as JSON.
                if isinstance(args, dict):
                    canonical = json.dumps(args, sort_keys=True)
                    valid_calls += 1
                elif isinstance(args, str):
                    try:
                        parsed = json.loads(args)
                        canonical = json.dumps(parsed, sort_keys=True)
                        valid_calls += 1
                    except json.JSONDecodeError:
                        canonical = None
                else:
                    canonical = None
                # Redundancy: (name, canonicalized args) seen earlier.
                if canonical is not None:
                    key = (call["name"], canonical)
                    if key in seen:
                        redundant_calls += 1
                    seen.add(key)
        elif event.get("role") == "tool":
            # Execution success: tool result with status == "ok".
            if event.get("status") == "ok":
                successful_calls += 1

    def rate(numer: int) -> float:
        return numer / total_calls if total_calls else 0.0

    return {
        "tool_calls": total_calls,
        "validity_rate": rate(valid_calls),
        "execution_success_rate": rate(successful_calls),
        "redundant_call_rate": rate(redundant_calls),
    }

for name, events in TRAJECTORIES.items():
    rates = per_step_rates(events)
    print(f"{name}: {rates}")
```

**Expected output:**

```
A_clean_success: {'tool_calls': 2, 'validity_rate': 1.0, 'execution_success_rate': 0.5, 'redundant_call_rate': 0.0}
B_clean_failure: {'tool_calls': 2, 'validity_rate': 1.0, 'execution_success_rate': 0.5, 'redundant_call_rate': 0.0}
C_redundant_loop: {'tool_calls': 5, 'validity_rate': 1.0, 'execution_success_rate': 0.8, 'redundant_call_rate': 0.4}
D_budget_exhausted: {'tool_calls': 5, 'validity_rate': 1.0, 'execution_success_rate': 0.0, 'redundant_call_rate': 0.0}
```

**Checkpoint — three properties to verify from your output:**

1. `validity_rate` is `1.0` on every trajectory because all tool calls have well-formed dict arguments. (Exercise-01's `malformed_tool_call.jsonl` probe is where you'd see validity drop; this lab's canned trajectories are deliberately all-valid so the arithmetic for the other three rates is legible.)
2. `execution_success_rate` on `TRAJ_A` is `0.5` and not `1.0`: there are 2 tool calls (`kv_get`, `submit`), but only one `tool` role message (the `kv_get` result; `submit` is a terminal tool so there's no tool-result event). This is a specific definitional point Chapter 2 calls out — tool-execution success is counted over *tool result messages*, not over tool *calls*. Treat `submit` and similar terminal tools as outside the execution-success denominator in a production scorer; keep them here for consistency with the raw count.
3. `redundant_call_rate` on `TRAJ_C` is `0.4` — the three `kv_list_keys` calls with identical empty-dict arguments contribute 2 redundant calls (the 2nd and 3rd re-issue of the same key), and total calls = 5, so `2 / 5 = 0.4`. The *first* `kv_list_keys` call is not redundant; only the 2nd and 3rd are. This is the Chapter 2 arithmetic for "repeated `(name, canonical(arguments))` within the same trajectory."

The arithmetic for `TRAJ_D`'s `redundant_call_rate = 0.0` is subtle: each of the five `kv_get` calls uses a *different* key (`capital_of_coastal_republic`, `coastal_republic.capital`, `coastal_republic_capital`, `capital:coastal_republic`, `country.coastal_republic.capital`). Those are not redundant under `(name, canonicalized args)` even though they are clearly "the same thing attempted five different ways." Chapter 2's definition is deliberately conservative — a scorer that tries to be smarter about "semantic redundancy" quickly becomes brittle and un-auditable. The *diagnostic* for `TRAJ_D`'s pathology lives in a different signal (termination reason + `execution_success_rate = 0.0`), not in `redundant_call_rate`. Step 5 names this.

---

## Step 3 — compute the budget rollup and termination reason

Step count, prompt tokens, completion tokens, and wall-clock come from summing per-assistant-turn `usage` and `latency_s` fields. Termination reason comes from the terminal event (or `harness_error` if absent — not exercised by this lab's canned trajectories, which all terminate cleanly).

```python
def budget_rollup(events: list[dict]) -> dict:
    steps = 0
    prompt_tokens = 0
    completion_tokens = 0
    wall_clock_s = 0.0

    for event in events:
        if event.get("kind") == "message" and event.get("role") == "assistant":
            steps += 1
            usage = event.get("usage") or {}
            prompt_tokens += usage.get("prompt_tokens", 0)
            completion_tokens += usage.get("completion_tokens", 0)
            wall_clock_s += event.get("latency_s", 0.0)

    terminal = next((e for e in events if e.get("kind") == "terminal"), None)
    termination = terminal.get("reason") if terminal else "harness_error"

    return {
        "steps": steps,
        "prompt_tokens": prompt_tokens,
        "completion_tokens": completion_tokens,
        "wall_clock_s": round(wall_clock_s, 2),
        "termination": termination,
    }

for name, events in TRAJECTORIES.items():
    print(f"{name}: {budget_rollup(events)}")
```

**Expected output:**

```
A_clean_success: {'steps': 2, 'prompt_tokens': 400, 'completion_tokens': 32, 'wall_clock_s': 1.0, 'termination': 'submitted'}
B_clean_failure: {'steps': 2, 'prompt_tokens': 400, 'completion_tokens': 32, 'wall_clock_s': 1.2, 'termination': 'submitted'}
C_redundant_loop: {'steps': 5, 'prompt_tokens': 1500, 'completion_tokens': 62, 'wall_clock_s': 2.5, 'termination': 'submitted'}
D_budget_exhausted: {'steps': 5, 'prompt_tokens': 1300, 'completion_tokens': 70, 'wall_clock_s': 2.5, 'termination': 'budget_exhausted'}
```

**Checkpoint — three properties to verify:**

1. `TRAJ_A` and `TRAJ_B` have *identical* budget rollups up to a rounding difference in `wall_clock_s` (`1.0` vs `1.2`). The two trajectories differ only in the string the agent submitted. This is the Chapter 2 point that the cost axis is *orthogonal* to correctness; a cheap wrong answer is still a wrong answer.
2. `TRAJ_C` spent `2.5s` and 5 steps to solve the same shape of problem that `TRAJ_A` solved in `1.0s` and 2 steps. Chapter 2's cost-vs-accuracy Pareto discussion names this as the classic "same `pass@1`, different Pareto position" story — the two models would plot at the same Y but different X.
3. `TRAJ_D`'s `termination` is `budget_exhausted`, not `submitted`; the `verdict` from Step 1 is `no_answer`, not `fail`. The *budget* is doing scoring work on this trajectory (converting "model might have solved with 20 steps" into "model failed"), which is why Chapter 2 prescribes publishing the budget cap in the reproducibility manifest.

---

## Step 4 — assemble the per-trajectory signal vector

Glue Steps 1–3 into a single dict per trajectory, matching the Chapter 2 `TrajectoryScore` shape.

```python
def trajectory_score(events: list[dict]) -> dict:
    verdict, score = verdict_and_score(events)
    rates = per_step_rates(events)
    budget = budget_rollup(events)
    final = extract_target_and_final(events)[1]
    return {
        "verdict": verdict,
        "final_answer_score": score,
        "final_answer": final,
        **rates,
        **budget,
    }

SCORES = {name: trajectory_score(events) for name, events in TRAJECTORIES.items()}
for name, s in SCORES.items():
    print(f"\n{name}:")
    for k, v in s.items():
        print(f"  {k}: {v}")
```

**Expected output (abbreviated to the first trajectory to save space; the others follow the same shape):**

```
A_clean_success:
  verdict: pass
  final_answer_score: 1.0
  final_answer: Newport Harbor
  tool_calls: 2
  validity_rate: 1.0
  execution_success_rate: 0.5
  redundant_call_rate: 0.0
  steps: 2
  prompt_tokens: 400
  completion_tokens: 32
  wall_clock_s: 1.0
  termination: submitted
```

**Checkpoint:** every scorer input in Chapter 2 maps to a field here. Final-answer correctness is `verdict` + `final_answer_score`. The four per-step signals (three computed here plus tool-choice-when-reference-exists) are the rate fields. The budget rollup is the step/token/latency fields. The termination reason is `termination`. This is the vector the Chapter 2 scorer emits; Inspect's version (Chapter 6) puts `final_answer_score` into `Score.value` and everything else into `Score.metadata`.

---

## Step 5 — the two-row no_answer-vs-fail report

The Chapter 2 rule under test: `TRAJ_B` and `TRAJ_D` both have `final_answer_score = 0.0`, but a report that collapses them into one "failure" bucket loses the diagnostic the signal vector was built to expose. Write the two-row report that shows why.

| Trajectory             | verdict       | final_answer_score | tool_calls | redundant_call_rate | execution_success_rate | termination        | one-line reading                                                                 |
|------------------------|---------------|--------------------|------------|---------------------|------------------------|--------------------|----------------------------------------------------------------------------------|
| `B_clean_failure`      | `fail`        | 0.0                | 2          | 0.0                 | 0.5                    | `submitted`        | Model produced a wrong answer with a clean tool trace; more budget will not fix. |
| `D_budget_exhausted`   | `no_answer`   | 0.0                | 5          | 0.0                 | 0.0                    | `budget_exhausted` | Model thrashed through 5 wrong-key lookups and ran out of budget before submitting; a larger `max_steps` *might* let it find the right key. |

The two rows are *not comparable* on `final_answer_score` alone. A reviewer looking at only that column would conclude the two trajectories are the same measurement (`0.0` each); a reviewer who has the termination reason and the per-step signals can tell them apart. Chapter 2's "How do you aggregate accuracy?" section names this exact anti-pattern: a scorer that folds `no_answer` into `fail` "loses the ability to distinguish 'the model would have solved it with more budget' from 'the model was going to fail regardless.'"

Now write the one-sentence diagnostic for `TRAJ_C` (the redundant-loop trajectory): "`TRAJ_C`'s `final_answer_score = 1.0` matches `TRAJ_A`'s, but `redundant_call_rate = 0.4` (vs `TRAJ_A`'s `0.0`) exposes that the model required three redundant `kv_list_keys` calls before converging — the Chapter 2 'the model brute-forces' pattern that a final-answer-only scorer would silently rate equivalent to `TRAJ_A`."

**Checkpoint:** the table uses only numbers you already produced in Steps 1–3. If you had to re-compute anything here, you did it the long way — the per-step rates and the budget rollup should both be one-pass functions over the event list.

---

## Expected output

By the end of the lab, your notes should contain:

- The four canned trajectories loaded into a `TRAJECTORIES` dict, each with the run header + messages + terminal shape described above.
- Per-trajectory `verdict` and `final_answer_score` from Step 1, with `TRAJ_B` scoring `fail` and `TRAJ_D` scoring `no_answer` — demonstrating the Chapter 2 split that these are *distinct* verdicts at `score = 0.0`.
- Per-trajectory four-rate output from Step 2: `TRAJ_A` and `TRAJ_B` at `validity_rate = 1.0 / redundant_call_rate = 0.0`, `TRAJ_C` at `redundant_call_rate = 0.4`, `TRAJ_D` at `execution_success_rate = 0.0`.
- Per-trajectory budget rollup from Step 3: `TRAJ_A` and `TRAJ_B` identical up to rounding; `TRAJ_D` terminating with `budget_exhausted`.
- The combined signal vector from Step 4, matching the Chapter 2 `TrajectoryScore` shape.
- The two-row `fail` vs `no_answer` comparison table from Step 5, plus the one-sentence `TRAJ_C` redundant-loop diagnostic.

## Follow-up

- **Exercise-01** productionises this whole workflow — ships the four signals as a reusable library (`trajectory_scorer/schema.py`, `trajectory_scorer/scorer.py`, `trajectory_scorer/aggregate.py`, `trajectory_scorer/report.py`), plus seven seeded probe trajectories (the four shapes here plus `malformed_tool_call`, `tool_errors`, and `harness_error`), bootstrap CIs over trajectories, a Pareto scatter, and a CLI that renders the Chapter 2 report shape. The functions you just wrote are what `scorer.py` collapses into once the probe suite forces every edge case.
- **Lab-02** picks up where this one stops: the Chapter 2 vector is a *per-trajectory* artifact; Lab-02 moves to SWE-bench's *per-run* aggregation — compute `% Resolved` and `% Applied` from a canned verdict table, pin a `(model, harness, prompt, budget, dataset)` manifest, and classify a gap against the four Chapter 3 sources.
- **Chapter 6's "Wiring in the four Chapter 2 signals" section** maps the same arithmetic onto Inspect: `final_answer_score` goes to `Score.value`, every other field in your Step-4 dict goes into `Score.metadata`, and custom `@metric` aggregators promote the metadata fields into the headline report alongside `accuracy`. The dict shape you built here is one `pandas.DataFrame.from_records` away from the standard trajectory-vector report.
