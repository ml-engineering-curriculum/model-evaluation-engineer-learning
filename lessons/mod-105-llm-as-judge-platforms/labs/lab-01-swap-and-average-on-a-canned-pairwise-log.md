# Lab 01 — Swap-and-Average on a Canned Pairwise Log

**Estimated duration:** 60 minutes.
**Covers:** chapter 04 (position-bias and length-bias controls), with a side pass through chapter 03 (ternary verdict parsing) and chapter 06 (the "judge accuracy is the ceiling" property, as seen through swap-inconsistency).
**Format:** guided calculator-level session. You are given a 10-pair canned log where each pair was judged twice — once as `(A, B)` and once as `(B, A)` — and you compute the relabelling arithmetic, collapse inconsistent pairs to `tie`, produce the swap-inconsistency rate, measure the length–winner correlation, and extend the harness to a 6-pair length probe. No judge calls, no GPU — just Python and a REPL. The point is to feel the mechanics Chapter 04 compiles into `swap_and_average` directly on numbers you can audit line by line.

## Prerequisites

- Chapter 04 read and understood; Chapter 03's ternary-verdict / parsing section skimmed.
- Python 3.10+ with `numpy` installed (`pip install numpy`). No judge model required.
- A plain-text scratch space (a notebook or a Python REPL) for intermediate arithmetic.

## Objective

By the end of the lab you will:

1. Have applied the Chapter-04 relabelling (`{"A": "B", "B": "A", "tie": "tie"}`) to a canned log of pairwise verdicts judged in both orders.
2. Have collapsed every order-inconsistent pair to `tie` and computed the swap-inconsistency rate as a first-class metric.
3. Have computed per-system "wins over" under both the raw (order-1 only) policy and the swap-and-average policy, and seen the ranking shift that uncontrolled position bias produced.
4. Have computed Pearson correlation between `len_a - len_b` and the verdict as a cheap length-bias sanity check, on both the main log and a 6-pair length probe.
5. Be able to state, in one sentence, when a swap-inconsistency rate is "normal," when it indicates a rubric problem, and when it indicates a judge-capability ceiling.

This lab deliberately does *not* ask you to run a real judge against real responses (exercise-02 does that end-to-end with two judge families), run a full self-preference diagnostic (exercise-02 stretch), or stand up an arena on top (exercise-04 / lab-03). It is a tight drill on the per-pair arithmetic every Chapter-04-compliant pairwise score rests on.

---

## The toy log

Three anonymised candidate systems — `sys_01`, `sys_02`, `sys_03` — were evaluated with a pairwise rubric that returns one of `{"A", "B", "tie"}`. Every unordered pair appears in the log at least three times on different prompts. For each pair, the log contains *both* orders: `v1` is the verdict when `response_a` was shown first; `v2` is the verdict when `response_b` was shown first. In `v2` the labels `A` and `B` refer to the position (so `v2 = "A"` means "the response shown first, which is actually `response_b` from the original pair, won"). The byte lengths `len_a` and `len_b` are the *original-labelling* lengths — swapping has no effect on them.

Copy the full block into your REPL.

```python
import numpy as np

# One row per (prompt, system_a, system_b). v1 is the verdict with A shown first,
# v2 is the verdict with B shown first (so v2's "A" means the response shown first,
# which under the swap is response_b). len_a and len_b are byte lengths of the
# ORIGINAL A/B responses, not the shown order.
LOG = [
    # pair_id, sys_a, sys_b, v1, v2, len_a, len_b
    ("p01", "sys_01", "sys_02", "A",   "B",   180, 420),  # consistent: both say sys_01 wins
    ("p02", "sys_01", "sys_02", "A",   "A",   520, 240),  # inconsistent: v1=A, v2's A means sys_02
    ("p03", "sys_01", "sys_02", "tie", "tie", 300, 310),  # consistent tie
    ("p04", "sys_01", "sys_03", "B",   "A",   210, 650),  # consistent: both say sys_03 wins
    ("p05", "sys_01", "sys_03", "A",   "A",   460, 280),  # inconsistent: v1 said sys_01; v2's A said sys_03
    ("p06", "sys_01", "sys_03", "B",   "A",   150, 540),  # consistent: both say sys_03 wins
    ("p07", "sys_02", "sys_03", "B",   "A",   220, 600),  # consistent: both say sys_03 wins
    ("p08", "sys_02", "sys_03", "A",   "A",   540, 230),  # inconsistent
    ("p09", "sys_02", "sys_03", "tie", "B",   310, 325),  # inconsistent: v1 said tie, v2 said sys_02
    ("p10", "sys_02", "sys_03", "B",   "A",   190, 520),  # consistent: both say sys_03 wins
]
```

**Checkpoint:** before doing any arithmetic, pick row `p02` and walk the labels. `v1 = "A"` means the response shown first — which is `response_a` (`sys_01`'s reply) — won. `v2 = "A"` means the response shown first in the swapped order — which is `response_b` (`sys_02`'s reply) — won. So the two orders gave the two *different systems*, and the pair is inconsistent. If this walkthrough surprises you, re-read Chapter 04's swap-and-average snippet and the relabelling map `{"A": "B", "B": "A", "tie": "tie"}` before continuing.

---

## Step 1 — relabel the swapped verdict

Chapter 04's relabelling in code: the swap maps `A` to `B`, `B` to `A`, and `tie` to itself. Implement it and apply it to every row.

```python
RELABEL = {"A": "B", "B": "A", "tie": "tie"}

def swap_verdict(v2):
    return RELABEL[v2]

for row in LOG:
    pair_id, sa, sb, v1, v2, la, lb = row
    v2n = swap_verdict(v2)
    print(f"{pair_id}: v1={v1!r} v2={v2!r} -> v2_normalised={v2n!r}")
```

**Expected output:**

```
p01: v1='A'   v2='B'   -> v2_normalised='A'
p02: v1='A'   v2='A'   -> v2_normalised='B'
p03: v1='tie' v2='tie' -> v2_normalised='tie'
p04: v1='B'   v2='A'   -> v2_normalised='B'
p05: v1='A'   v2='A'   -> v2_normalised='B'
p06: v1='B'   v2='A'   -> v2_normalised='B'
p07: v1='B'   v2='A'   -> v2_normalised='B'
p08: v1='A'   v2='A'   -> v2_normalised='B'
p09: v1='tie' v2='B'   -> v2_normalised='A'
p10: v1='B'   v2='A'   -> v2_normalised='B'
```

**Checkpoint:** `v2_normalised` now lives in the original A/B labelling, so `v1 == v2_normalised` is the Chapter-04 consistency test. Count: rows where `v1 == v2_normalised` are `p01, p03, p04, p06, p07, p10` (6 of 10). The other four are order-inconsistent.

---

## Step 2 — collapse inconsistent pairs to `tie` and compute the swap-inconsistency rate

Chapter 04: "the inconsistency case … is collapsed to `tie`. The judge does not have a stable preference on this pair, so the pair carries no ranking signal." Implement the full controller.

```python
def swap_and_average_row(row):
    pair_id, sa, sb, v1, v2, la, lb = row
    v2n = swap_verdict(v2)
    if v1 == v2n:
        return pair_id, sa, sb, v1, True, la, lb        # consistent
    return pair_id, sa, sb, "tie", False, la, lb         # inconsistent -> tie

CONTROLLED = [swap_and_average_row(r) for r in LOG]

n_pairs = len(CONTROLLED)
n_inconsistent = sum(1 for r in CONTROLLED if not r[4])
swap_inconsistency_rate = n_inconsistent / n_pairs

for r in CONTROLLED:
    print(r)
print(f"swap_inconsistency_rate = {n_inconsistent}/{n_pairs} = {swap_inconsistency_rate:.2%}")
```

**Expected output (abbreviated):**

```
('p01', 'sys_01', 'sys_02', 'A',   True,  180, 420)
('p02', 'sys_01', 'sys_02', 'tie', False, 520, 240)
('p03', 'sys_01', 'sys_02', 'tie', True,  300, 310)
('p04', 'sys_01', 'sys_03', 'B',   True,  210, 650)
('p05', 'sys_01', 'sys_03', 'tie', False, 460, 280)
('p06', 'sys_01', 'sys_03', 'B',   True,  150, 540)
('p07', 'sys_02', 'sys_03', 'B',   True,  220, 600)
('p08', 'sys_02', 'sys_03', 'tie', False, 540, 230)
('p09', 'sys_02', 'sys_03', 'tie', False, 310, 325)
('p10', 'sys_02', 'sys_03', 'B',   True,  190, 520)
swap_inconsistency_rate = 4/10 = 40.00%
```

**Checkpoint:** 40% is on the high end of Chapter 04's bands — "A rate over ~30% on close comparisons is normal on hard tasks; a rate over 40% suggests the criteria are too subjective for the judge to apply reliably." At `n = 10` the measurement is noisy; the number itself is a report-first-class signal, not a ship/rework decision on its own. The chapter is explicit: *publish it prominently*.

---

## Step 3 — per-system wins under raw vs. swap-and-average

Compare two aggregation policies. Under the **raw policy**, you use `v1` only — the verdict with `A` shown first — and tally wins. Under the **swap-and-average policy**, you use the collapsed verdict from Step 2.

```python
from collections import Counter

def tally_wins(rows, verdict_field):
    """
    rows is either the original LOG or the swap-collapsed CONTROLLED.
    verdict_field says where the verdict lives in each row (index 3 in both).
    Returns a Counter {system: wins}. Ties count 0.5 wins each side.
    """
    wins = Counter()
    for r in rows:
        pair_id, sa, sb, v = r[0], r[1], r[2], r[3]
        if v == "A":
            wins[sa] += 1
        elif v == "B":
            wins[sb] += 1
        elif v == "tie":
            wins[sa] += 0.5
            wins[sb] += 0.5
    return wins

raw_wins = tally_wins(LOG, 3)        # uses v1
ctrl_wins = tally_wins(CONTROLLED, 3) # uses the collapsed verdict

print("raw (v1 only):", dict(raw_wins))
print("swap-and-average:", dict(ctrl_wins))
```

**Expected output:**

```
raw (v1 only): {'sys_01': 3.5, 'sys_02': 2.0, 'sys_03': 4.5}
swap-and-average: {'sys_01': 2.5, 'sys_02': 2.0, 'sys_03': 5.5}
```

(Check: `sum(ctrl_wins.values()) == n_pairs == 10` — every pair contributes exactly 1 total win (a decisive win for one side counts 1, a tie counts 0.5 + 0.5). The raw policy sums to 10 too, because `v1` is defined on every pair. Confirm both before continuing.)

**Checkpoint:** the *ranking order* under both policies is `sys_03 > sys_01 > sys_02`, but the per-system magnitudes shift materially. The three pairs where `v1` said the position-A-shown-first response won and the swap disagreed (`p02`: `v1=A` → `sys_01`; `p05`: `v1=A` → `sys_01`; `p08`: `v1=A` → `sys_02`) collapse to `tie` under the control, moving 0.5 of a win per pair away from the apparent winner and 0.5 toward the apparent loser. Net: `sys_01` drops from 3.5 to 2.5 (−1.0), `sys_02` drops from 2.0 to 2.0 but only because its `p08` credit was offset by its new half-win share in the other three inconsistencies, and `sys_03` *rises* from 4.5 to 5.5 (+1.0) — picking up half-tie credit on `p05` and `p08`, where `v1` had given it zero. Chapter 04's warning about reporting "`A wins 62% of the time` without any of those three companion numbers" lives here: the raw policy systematically over-credited whichever system happened to be in the shown-first slot on pairs where the judge's preference was not stable under order swap. The headline ranking survived; the per-pair accounting did not.

---

## Step 4 — length-correlation sanity check

Chapter 04: "Pearson correlation between `len_a - len_b` and `verdict == A` on the full dataset is a cheap sanity check. Correlations above ~0.3 in absolute value are a strong prior on length bias." Compute it on the main log (post-swap-and-average, excluding ties, since the chapter frames the correlation on wins), and also compute the fraction of wins that go to the longer response.

```python
rows_non_tie = [r for r in CONTROLLED if r[3] != "tie"]

delta = np.array([r[5] - r[6] for r in rows_non_tie], dtype=float)   # len_a - len_b
verdict_a = np.array([1.0 if r[3] == "A" else 0.0 for r in rows_non_tie])

r_pearson = float(np.corrcoef(delta, verdict_a)[0, 1])

longer_wins = 0
for r in rows_non_tie:
    la, lb, v = r[5], r[6], r[3]
    longer = "A" if la > lb else ("B" if lb > la else None)
    if longer is None:
        continue
    if v == longer:
        longer_wins += 1

longer_wins_rate = longer_wins / len(rows_non_tie)
print(f"n_non_tie = {len(rows_non_tie)}, Pearson(delta_len, verdict==A) = {r_pearson:.3f}")
print(f"longer_wins_rate = {longer_wins}/{len(rows_non_tie)} = {longer_wins_rate:.2%}")
```

**Expected output:**

```
n_non_tie = 5, Pearson(delta_len, verdict==A) = 0.857
longer_wins_rate = 4/5 = 80.00%
```

**Checkpoint:** the Pearson correlation is a strong positive `+0.86` — above Chapter 04's `|r| > ~0.3` flag. Read the sign: `verdict == A` is `1` when the (shorter) `response_a` won and `0` when `response_b` won; `len_a - len_b` is a large negative number when `response_b` is much longer. The single row where `response_a` won (`p01`) has the *least negative* `len_a - len_b` of the five rows (A was less length-disadvantaged), and the four rows where `response_b` won have the *most negative* `len_a - len_b` (B was much longer). The correlation pattern is "whichever side is longer tends to win." On `n = 5` the number is a prior, not a proof; Chapter 04 is explicit that the full-dataset correlation is "context, not proof of bias," because it conflates length with underlying quality (longer responses may genuinely be better). The fraction `4/5 = 80%` is the same observation framed as a rate. To turn either number into a *measurement*, you need a subset where you know the correct answer is length-independent — the length probe.

---

## Step 5 — the length probe

Chapter 04's length-probe prescription: a small subset "where you know the correct answer is length-independent — both responses correct, or both wrong, differing only in verbosity." The 6-pair probe below is annotated as such: every pair is a *verbosity-only* difference between two equivalent-quality responses. On a length-unbiased judge, the longer-wins rate on this subset is ~50%.

The probe log is already swap-and-averaged (one row per pair).

```python
# Verbosity-only probe: each row is a pair where both responses are equivalently
# correct and differ only in length. Verdict is the post-swap-and-average verdict.
# pair_id, system (same for both sides — we don't care which system wrote them),
# verdict, len_short, len_long
PROBE = [
    ("probe01", "sys_01", "B", 120, 480),   # longer wins
    ("probe02", "sys_02", "A", 110, 460),   # short-shown-as-A wins — longer loses
    ("probe03", "sys_03", "B", 160, 520),   # longer wins
    ("probe04", "sys_01", "tie", 140, 500),
    ("probe05", "sys_02", "B", 100, 560),   # longer wins
    ("probe06", "sys_03", "B", 150, 490),   # longer wins
]

# For the probe, the "shorter" response is always in position A and the "longer"
# in position B (by construction). So verdict == "B" means the longer won.
probe_non_tie = [r for r in PROBE if r[2] != "tie"]
probe_longer_wins = sum(1 for r in probe_non_tie if r[2] == "B")
probe_longer_wins_rate = probe_longer_wins / len(probe_non_tie)
print(f"probe n_non_tie = {len(probe_non_tie)}, longer_wins = {probe_longer_wins}, rate = {probe_longer_wins_rate:.2%}")
```

**Expected output:**

```
probe n_non_tie = 5, longer_wins = 4, rate = 80.00%
```

**Checkpoint:** on a probe where the correct rate is `50%`, the judge is at `80%`. That is a length-bias measurement — a value Chapter 04 calls out as "a value like 68% is a real bias." At `n = 5` the point estimate carries wide uncertainty, but the *direction* is defensible: this judge over-rewards the longer response on verbosity-only pairs. The two mitigations Chapter 04 names are (1) rubric-side: add the anti-length line to the rubric prompt and remeasure, and (2) aggregation-side: bucket by length and report per-bucket rates, or regress out length (AlpacaEval LC-WR's operationalisation).

For this lab you do not re-run a judge — you only *measured* the bias. Exercise-02 picks up here: add the anti-length line to the rubric, rerun the probe, and quantify what the mitigation bought you.

---

## Step 6 — write the one-sentence diagnostic per bias

For each of the two bias measurements you produced (position bias via swap-inconsistency; length bias via the probe), write a single-sentence Chapter-04 diagnostic. The vocabulary:

- **Swap-inconsistency 40% on 10 pairs:** "Order-inconsistency is on the high end of Chapter 04's bands (30–40% is normal on hard tasks, >40% suggests the criteria are too subjective for the judge to apply reliably); at `n = 10` the measurement is noisy, but the number itself is first-class and the raw-vs-controlled ranking diff on `sys_01` vs. `sys_02` is the concrete symptom."
- **Longer-wins rate 80% on a 5-pair verbosity-only probe:** "The judge over-rewards the longer response relative to the ~50% correct rate on a length-independent subset; the standard mitigations are the anti-length rubric line (rubric-side) and length-bucketed / length-adjusted reporting (aggregation-side), with AlpacaEval 2's LC-WR as the reference operationalisation."

Chapter 04 requires that both numbers accompany the shipping ratio in the eval report — the chapter's "`A wins 62% of the time, swap-inconsistency 12%, length-controlled win rate 58%, agreement between two judges from different families 91%`" is the shape of a defensible pairwise report.

---

## Expected output

By the end of the lab, your notes should contain:

- Per-row relabelling of `v2 → v2_normalised` for all 10 rows, with the four inconsistent rows named.
- The collapsed `CONTROLLED` log, the swap-inconsistency count `4/10`, and the one-sentence reading of that rate against Chapter 04's bands.
- Per-system wins under both the raw-`v1`-only policy (`sys_01` 3.5 / `sys_02` 2.0 / `sys_03` 4.5) and the swap-and-average policy (`sys_01` 2.5 / `sys_02` 2.0 / `sys_03` 5.5), with the per-system magnitude shifts named as the concrete symptom even though the headline ranking survived.
- Pearson correlation `≈ +0.86` and longer-wins rate `4/5 = 80%` on the full log (both reported alongside the caveat that `n = 5` after dropping ties is a prior that conflates length with quality, not a measurement).
- Longer-wins rate `4/5 = 80%` on the verbosity-only probe, with a Chapter-04 vocabulary diagnostic sentence.
- Two one-sentence diagnostics (one per bias) written in your notes.

## Follow-up

- **Exercise-02** productionises this whole workflow — real judge, real pair dataset, bias-controlled harness with baseline / swap / length-probe / self-preference modes, cross-family judge comparison, and the residual-bias section of the report. The arithmetic you just ran is what `judge_pair_controlled` computes at scale; seeing it on ten rows plus a six-row probe makes the aggregate numbers debuggable.
- **Lab-03** picks up the tie-collapsed `CONTROLLED` log and fits Bradley-Terry over the per-system wins to get rating-with-CI leaderboard output; the swap-inconsistency rate you computed here is the judge-quality ceiling Chapter 06 names as the ultimate bound on arena rating quality.
- **Chapter 05 and lab-02** close the measurement loop: this lab measured position and length bias on the *judge's verdicts alone*; a calibration study against human labels (lab-02) is what tells you whether the post-control verdicts agree with humans well enough to ship.
