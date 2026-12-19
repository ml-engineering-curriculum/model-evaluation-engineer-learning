# Lab 01 — pass@k Estimator Arithmetic and the Sandbox-Outcome Tally

**Estimated duration:** 60 minutes.
**Covers:** chapter 02 end-to-end (the Chen et al. 2021 unbiased pass@k estimator, the single-sampling-run optimisation, sandbox outcomes as a first-class axis, and timeout rate as a reported metric), with a side pass through chapter 01's "the scorer is the whole eval" framing.
**Format:** guided calculator-level session. You are given two canned per-sample outcome logs — a small hand-walkable one and a 100-sample-per-problem larger one — and you compute pass@k via the closed form, exercise the four boundary cases, re-derive pass@1 / pass@10 / pass@100 from the same `n = 100` log, and classify samples by status (passed / failed / timeout / mem_exceeded / exception) to see how the timeout bucket silently rides underneath pass@k if you do not report it. No sandbox, no model, no network — just Python and a REPL.

## Prerequisites

- Chapter 02 read and understood; Chapter 01's "the four objects, translated for generative and multimodal" section skimmed so the "scorer is the whole eval" wording is familiar.
- Python 3.10+ with `math` from the stdlib and `numpy` optional (`pip install numpy` if you prefer the array-ops version). No model, no HumanEval install, no Docker required — every outcome is canned.
- A plain-text scratch space (a notebook or a Python REPL) for intermediate arithmetic.

## Objective

By the end of the lab you will:

1. Have implemented the Chen et al. 2021 closed form `pass@k = 1 − C(n − c, k) / C(n, k)` (with the `n − c < k` branch) and verified it against the four boundary cases Chapter 02 names (`c = 0`, `c = n`, `n − c < k`, `n = k`).
2. Have computed pass@1, pass@10, and pass@100 from *one* `n = 100` canned per-problem log using the single-sampling-run optimisation the chapter prescribes.
3. Have classified every sample in a 10-problem × `n = 10` canned sandbox log into the five statuses (passed / failed / timeout / mem_exceeded / exception) and reported pass@1 next to timeout rate and mem-exceeded rate.
4. Have reproduced the Chapter-02 contrast — "a pass@1 of 0.42 with timeout rate 0.11 is a meaningfully different measurement than the same pass@1 with timeout rate 0.002" — on two canned logs that share the same pass@1 but differ sharply in timeout rate.
5. Be able to state, in one sentence, why reporting pass@k without the sandbox-outcome tally hides a specific failure mode of the scorer.

This lab deliberately does *not* ask you to stand up a sandbox executor (exercise-01 does that end-to-end with Docker and the eight-probe scorer suite), run a model (every outcome here is supplied), or read HumanEval (the problem ids here are synthetic). It is a tight drill on the *estimator arithmetic* and the *outcome tally* — the two mechanics Chapter 02 names as the load-bearing parts of the scorer.

---

## The two canned logs

Copy the whole block into your REPL.

```python
from math import comb

# ---------------------------------------------------------------------
# LOG_A — 10 problems, n = 10 samples per problem. Each entry is the
# per-sample status produced by a sandbox executor. Statuses are:
#   "passed"       — ran, assertions satisfied
#   "failed"       — ran, assertion error or wrong output
#   "timeout"      — hit the wall-clock timeout (hard kill)
#   "mem_exceeded" — hit the RLIMIT_AS cap
#   "exception"    — syntax error, uncaught exception, etc.
# This log is engineered so that the timeout bucket is SMALL (~2%).
# ---------------------------------------------------------------------
LOG_A = {
    "p01": ["passed", "passed", "passed", "passed", "passed",
            "passed", "passed", "passed", "passed", "passed"],
    "p02": ["passed", "passed", "passed", "passed", "passed",
            "passed", "passed", "passed", "passed", "failed"],
    "p03": ["passed", "passed", "passed", "passed", "passed",
            "passed", "passed", "failed", "failed", "failed"],
    "p04": ["passed", "passed", "passed", "passed", "passed",
            "failed", "failed", "failed", "failed", "exception"],
    "p05": ["passed", "passed", "passed", "passed", "failed",
            "failed", "failed", "failed", "failed", "failed"],
    "p06": ["passed", "passed", "passed", "failed", "failed",
            "failed", "failed", "failed", "failed", "failed"],
    "p07": ["passed", "passed", "failed", "failed", "failed",
            "failed", "failed", "failed", "failed", "failed"],
    "p08": ["passed", "failed", "failed", "failed", "failed",
            "failed", "failed", "failed", "failed", "failed"],
    "p09": ["passed", "failed", "failed", "failed", "failed",
            "failed", "failed", "failed", "failed", "timeout"],
    "p10": ["failed", "failed", "failed", "failed", "failed",
            "failed", "failed", "failed", "failed", "timeout"],
}

# ---------------------------------------------------------------------
# LOG_B — same 10 problems, same n = 10. Pass/fail counts per problem
# are IDENTICAL to LOG_A (so pass@1 will match). But a large fraction
# of LOG_A's "failed" entries have been flipped to "timeout" here —
# this is the shape where the model is producing non-terminating loops
# that look like wrong answers in the pass@k number but are really a
# different failure mode. Timeout rate ~18%.
# ---------------------------------------------------------------------
LOG_B = {
    "p01": ["passed", "passed", "passed", "passed", "passed",
            "passed", "passed", "passed", "passed", "passed"],
    "p02": ["passed", "passed", "passed", "passed", "passed",
            "passed", "passed", "passed", "passed", "timeout"],
    "p03": ["passed", "passed", "passed", "passed", "passed",
            "passed", "passed", "timeout", "timeout", "failed"],
    "p04": ["passed", "passed", "passed", "passed", "passed",
            "failed", "failed", "failed", "failed", "timeout"],
    "p05": ["passed", "passed", "passed", "passed", "timeout",
            "timeout", "failed", "failed", "failed", "failed"],
    "p06": ["passed", "passed", "passed", "timeout", "timeout",
            "failed", "failed", "failed", "failed", "failed"],
    "p07": ["passed", "passed", "timeout", "timeout", "failed",
            "failed", "failed", "failed", "failed", "failed"],
    "p08": ["passed", "timeout", "timeout", "timeout", "failed",
            "failed", "failed", "failed", "failed", "failed"],
    "p09": ["passed", "timeout", "timeout", "timeout", "failed",
            "failed", "failed", "failed", "failed", "failed"],
    "p10": ["timeout", "timeout", "failed", "failed", "failed",
            "failed", "failed", "failed", "failed", "failed"],
}

# ---------------------------------------------------------------------
# LOG_C — ONE problem, n = 100 samples. Used in Step 3 for the single-
# sampling-run optimisation: compute pass@1, pass@10, pass@100 from
# this one log. The problem has c = 37 passing samples out of 100.
# ---------------------------------------------------------------------
LOG_C_c = 37
LOG_C_n = 100
```

**Checkpoint:** before computing anything, walk `LOG_A["p01"]` by hand. 9 of 10 samples passed, so `c = 9`, `n = 10`. Any `k` from 1 to 10 produces a well-defined pass@k on this problem. For `k = 1`, intuitively pass@1 ≈ `9/10 = 0.9` — the estimator agrees at `n = k` and at `k = 1` via the closed form. Walk `LOG_A["p08"]` too: `c = 0`, so pass@k = 0 for all `k`. These two edges are the sanity checks you will verify in Step 2.

---

## Step 1 — implement the Chen et al. closed form

The formula from Chapter 02:

```
pass@k = 1 − C(n − c, k) / C(n, k)   if n − c ≥ k
       = 1                            if n − c < k
```

where `C(a, b)` is the binomial coefficient (`math.comb(a, b)`). Implement it as a single function; do **not** reach for `float(k * c) / n`, which is the naive biased fraction Chapter 02 names as wrong.

```python
def pass_at_k(n: int, c: int, k: int) -> float:
    """Chen et al. 2021 §2. n samples per problem, c of them passing, report pass@k."""
    if n < k:
        raise ValueError(f"n = {n} must be >= k = {k} for the estimator")
    if n - c < k:
        return 1.0
    return 1.0 - comb(n - c, k) / comb(n, k)
```

Sanity-check it against the four boundary cases the chapter names.

```python
# c = 0: no passing samples -> pass@k is 0 for any k.
assert pass_at_k(n=10, c=0, k=1)  == 0.0
assert pass_at_k(n=10, c=0, k=10) == 0.0

# c = n: every sample passes -> pass@k is 1 for any k <= n.
assert pass_at_k(n=10, c=10, k=1)  == 1.0
assert pass_at_k(n=10, c=10, k=10) == 1.0

# n - c < k: enough failures are scarce that any k-subset must include
# a passer -> pass@k is 1 by the second branch.
# n = 10, c = 9: n - c = 1, so for any k >= 2 the branch triggers.
assert pass_at_k(n=10, c=9, k=2)  == 1.0
assert pass_at_k(n=10, c=9, k=10) == 1.0

# n = k: the estimator reduces to the "at least one of all n samples
# passes" probability, which is 1 - (all fail) = 1 - 0 = 1 if c >= 1
# (because C(n-c, n) = 0 when n - c < n, i.e. whenever c >= 1).
assert pass_at_k(n=10, c=1,  k=10) == 1.0
assert pass_at_k(n=10, c=5,  k=10) == 1.0

print("Boundary cases OK")
```

**Expected output:**

```
Boundary cases OK
```

**Checkpoint:** every assertion is a case Chapter 02 calls out. If any fails, re-read the "The metric" section before moving on — the arithmetic is small enough that a failure here is almost always a boundary-condition mis-read of the formula, not a numerical-precision issue. Two sanity reminders: `math.comb(a, 0) == 1` and `math.comb(a, b) == 0` when `b > a`; the closed form is well-defined because the denominator `C(n, k)` is non-zero for `k <= n`.

---

## Step 2 — benchmark pass@1 and pass@10 on LOG_A and LOG_B

Per-problem `c` from a per-sample outcome list is just the count of `"passed"` entries. Compute the benchmark-level pass@k as the mean of per-problem pass@k across the ten problems.

```python
def c_from_log(statuses: list[str]) -> int:
    return sum(1 for s in statuses if s == "passed")

def benchmark_pass_at_k(log: dict, k: int) -> float:
    per_problem = []
    for pid, statuses in log.items():
        n = len(statuses)
        c = c_from_log(statuses)
        per_problem.append(pass_at_k(n=n, c=c, k=k))
    return sum(per_problem) / len(per_problem)

for name, log in [("LOG_A", LOG_A), ("LOG_B", LOG_B)]:
    p1  = benchmark_pass_at_k(log, k=1)
    p10 = benchmark_pass_at_k(log, k=10)
    print(f"{name}: pass@1 = {p1:.3f}, pass@10 = {p10:.3f}")
```

**Expected output:**

```
LOG_A: pass@1 = 0.420, pass@10 = 0.900
LOG_B: pass@1 = 0.420, pass@10 = 0.900
```

**Checkpoint:** the pass@1 and pass@10 numbers are *identical* on the two logs. This is the Chapter-02 setup — two logs share the same aggregated pass@k because the per-problem *pass counts* are identical; LOG_B simply reclassified a chunk of LOG_A's "failed" entries as "timeout". The estimator is doing its job: it counts passes. If you look only at pass@k, you cannot distinguish a model that produces wrong answers (LOG_A) from a model that produces hanging answers (LOG_B). That is why the next step exists.

Verify by hand that per-problem `c` matches across logs. For `p04`, `LOG_A["p04"]` has 3 passes, `LOG_B["p04"]` also has 3 passes — the three `"timeout"` entries in LOG_B correspond to three former `"failed"` entries in LOG_A. Same `c`, same pass@k.

---

## Step 3 — the single-sampling-run optimisation on LOG_C

Chapter 02: "Sample `n` once; report multiple `k` from the same `n`. Sampling `n = 100` and computing pass@1, pass@10, pass@100 from that one run is cheaper and lower-variance than three separate sampling runs. The estimator makes this correct." Reproduce it on `LOG_C` — one problem, `n = 100`, `c = 37`.

```python
for k in (1, 10, 100):
    val = pass_at_k(n=LOG_C_n, c=LOG_C_c, k=k)
    print(f"pass@{k:<3} (n=100, c=37) = {val:.4f}")
```

**Expected output (exact to four decimals; `math.comb` returns exact integers, so the ratio's precision is only limited by float):**

```
pass@1   (n=100, c=37) = 0.3700
pass@10  (n=100, c=37) = 0.9926
pass@100 (n=100, c=37) = 1.0000
```

**Checkpoint — three properties to verify from your output:**

1. `pass@1` with `n = 100`, `c = 37` equals `37/100 = 0.37` — at `k = 1` the estimator reduces to `c/n` (the naive fraction is unbiased *only* at `k = 1` in the sense that `1 - C(n-c, 1)/C(n, 1) = 1 - (n-c)/n = c/n`). The estimator is doing the right thing, not competing with the naive fraction, at this boundary.
2. `pass@10` jumps to ~0.99 — if you draw 10 samples uniformly without replacement from the 100, the probability at least one passes is very high because 37% pass. This is the diversity story Chapter 02 names: higher `k` + diverse sampling lifts pass@k even when pass@1 is modest.
3. `pass@100` equals 1.0 exactly — drawing all 100 samples obviously contains at least one of the 37 passers; `n - c = 63 < 100 = k`, so the second branch of the formula triggers and returns 1.0 directly.

The same three numbers from **one** sampling run. If you had sampled `n = 1`, `n = 10`, and `n = 100` separately to report the three `k` values, you would have triple the token cost and triple the variance; the estimator eliminates both. This is the Chapter-02 cost-and-reproducibility argument in two lines of arithmetic.

---

## Step 4 — the sandbox-outcome tally

Chapter 02's "Timeouts are semantic, not operational" and "The scorer is the whole eval" sections together prescribe reporting the per-status tally — passed / failed / timeout / mem_exceeded / exception — alongside pass@k. Compute the tally for each log.

```python
from collections import Counter

def status_tally(log: dict) -> dict:
    tally = Counter()
    total = 0
    for pid, statuses in log.items():
        for s in statuses:
            tally[s] += 1
            total += 1
    return {s: tally[s] / total for s in ("passed", "failed", "timeout",
                                          "mem_exceeded", "exception")}

for name, log in [("LOG_A", LOG_A), ("LOG_B", LOG_B)]:
    p1 = benchmark_pass_at_k(log, k=1)
    t  = status_tally(log)
    print(f"{name}: pass@1 = {p1:.3f} | "
          f"pass_rate = {t['passed']:.3f} "
          f"fail_rate = {t['failed']:.3f} "
          f"timeout_rate = {t['timeout']:.3f} "
          f"mem_exceeded_rate = {t['mem_exceeded']:.3f} "
          f"exception_rate = {t['exception']:.3f}")
```

**Expected output:**

```
LOG_A: pass@1 = 0.420 | pass_rate = 0.420 fail_rate = 0.550 timeout_rate = 0.020 mem_exceeded_rate = 0.000 exception_rate = 0.010
LOG_B: pass@1 = 0.420 | pass_rate = 0.420 fail_rate = 0.400 timeout_rate = 0.180 mem_exceeded_rate = 0.000 exception_rate = 0.000
```

**Checkpoint — three properties to verify from your output:**

1. `pass_rate` in the tally equals `pass@1` for both logs (`0.420`). That is a consistency check — pass@1 on a per-problem average of a uniform-`n` log is the same as the raw pass fraction, by construction of the estimator at `k = 1`.
2. `timeout_rate` is 0.020 on LOG_A and 0.180 on LOG_B — a 9× difference. The pass@1 reported alone would have told you the two logs are the same measurement; the tally tells you they are emphatically not.
3. LOG_A has a single `"exception"` entry (p04's last sample, `0.010 = 1/100`). The exception bucket is small but non-zero; Chapter 02 names syntax errors and uncaught exceptions as a status distinct from `"failed"` — the scorer-probe suite in exercise-01 requires the sandbox to emit `exception` (not `failed`) on a `def foo(: return 1` seed.

Write the one-sentence diagnostic: "LOG_A and LOG_B have identical pass@1 (0.420) but LOG_B's timeout rate (0.180) is 9× LOG_A's (0.020); reporting pass@1 without the sandbox-outcome tally would have classified LOG_B's non-terminating-loop samples as 'wrong' when they are actually 'hung,' which is the Chapter-02 anti-pattern of conflating model failure with sandbox failure."

---

## Step 5 — the two-log side-by-side report

At the bottom of your notes, write the two-row summary in the shape a Chapter-02-compliant pass@k report would take — the estimator numbers plus the tally for each log:

| Log   | n  | pass@1 | pass@10 | pass rate | fail rate | timeout rate | mem_exceeded rate | exception rate | one-line reading                                                                 |
|-------|----|--------|---------|-----------|-----------|--------------|-------------------|----------------|----------------------------------------------------------------------------------|
| LOG_A | 10 | 0.420  | 0.900   | 0.420     | 0.550     | 0.020        | 0.000             | 0.010          | Wrong-answer-dominant; timeout rate low enough to be noise.                      |
| LOG_B | 10 | 0.420  | 0.900   | 0.420     | 0.400     | 0.180        | 0.000             | 0.000          | Same pass@1 but hang-dominated among the non-passes — model is producing loops.  |

The point is that the two rows are *not comparable* on pass@1 alone. A reviewer looking at only the pass@1 column would conclude the two runs are the same model at the same quality; a reviewer who has the tally can tell they are two different failure stories. That is what Chapter 02 means by "report timeout rate next to pass@k" and "a scorer that has not been probed against known-good, known-bad, infinite-loop, and OOM seed samples produces a number that quietly conflates model failure with sandbox failure."

**Checkpoint:** the table uses only numbers you already produced in Steps 2 and 4. If you had to re-compute anything here, you did it the long way — the tally and the pass@k pipeline should both be one-pass functions over the per-sample outcome log.

---

## Expected output

By the end of the lab, your notes should contain:

- A working `pass_at_k(n, c, k)` function that passes the four boundary-case asserts in Step 1 (`c = 0`, `c = n`, `n − c < k`, `n = k`).
- `pass@1 = 0.420` and `pass@10 = 0.900` on both LOG_A and LOG_B, verifying that the estimator counts passes and does not distinguish failure modes on its own.
- `pass@1 = 0.37`, `pass@10 ≈ 0.99`, `pass@100 = 1.000` from one `n = 100`, `c = 37` run, verifying the single-sampling-run optimisation Chapter 02 prescribes.
- The five-bucket status tally for both logs, with LOG_A at `timeout_rate = 0.020` and LOG_B at `timeout_rate = 0.180`.
- The two-row report table from Step 5 with the one-line reading per row.
- The one-sentence Chapter-02 diagnostic from Step 4.

## Follow-up

- **Exercise-01** productionises this whole workflow — builds a real Docker sandbox with the five-property isolation, implements the estimator with a unit test for the boundary cases, runs HumanEval and HumanEval+ against a real model, and ships the `test_executor.py` probe suite (known-good / known-wrong / infinite-loop / mem-hog / syntax-error / sandbox-escape / network-attempt). The estimator and the tally you just drilled are what the exercise's `estimator.py` and the per-sample status log collapse into once a real sandbox is behind them.
- **Lab-02** picks up where this one stops: the Chapter-02 sandbox-outcome tally is a *scorer* artifact; Lab-02 moves to *math* eval, where the load-bearing scorer artifact is the layered extractor and `None`-on-parse-failure discipline, not an execution loop. The arithmetic is similar in spirit — compute three numbers (format compliance, extracted accuracy, overall accuracy) from the same log — but the inputs are text outputs rather than subprocess exit codes.
- **Chapter 05's "alert on composite, debug on components" rule** and **Chapter 07's writeup discipline** both reference the same pattern you just applied: the pass@k number is the dashboard alert, the tally is what you debug against. The sandbox-outcome tally is the per-status breakdown that a product-shaped eval suite would report alongside pass@k in its capability map.
