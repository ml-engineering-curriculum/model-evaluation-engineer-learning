# Lab 03 — Bradley-Terry Fit on a Toy Match Log

**Estimated duration:** 60 minutes.
**Covers:** chapter 06 (arena-style rating with Bradley-Terry and ELO) end-to-end on a 24-match toy over 4 systems, with a side pass through chapter 04 (swap-and-average is upstream of the fit and its inconsistency rate is the judge-quality ceiling).
**Format:** guided calculator-level session. You are given a canned 24-match log over 4 anonymised systems and 6 prompts, already swap-and-averaged. You raw-tally the per-system win share, fit Bradley-Terry via scikit-learn's logistic regression, rescale ratings to the ELO 400-per-ln(10) convention, compute cluster-bootstrap 95% CIs by prompt, compare against an online ELO update, and read which per-system pairs are statistically distinguishable. No judge calls, no response generation — just Python, `numpy`, and `scikit-learn`. The point is to feel how the mechanics Chapter 06 compiles into `fit_bradley_terry` and `elo_update` behave on a log small enough to reason about.

## Prerequisites

- Chapter 06 read and understood; Chapter 04's swap-and-average snippet skimmed (so the "already swap-and-averaged" setup below is not a leap).
- Python 3.10+ with `numpy`, `scikit-learn` installed (`pip install numpy scikit-learn`). No judge model, no subject models, no vLLM required.
- A plain-text scratch space (a notebook or a Python REPL).

## Objective

By the end of the lab you will:

1. Have raw-tallied per-system half-wins from a 24-match / 4-system / 6-prompt log.
2. Have fit Bradley-Terry via `sklearn.linear_model.LogisticRegression` with the `(winner=+1, loser=-1)` feature encoding and the `tie → two rows` expansion from Chapter 06.
3. Have rescaled the fitted logits to the ELO-compatible `400 / ln(10)` scale and anchored one system to rating 1500.
4. Have computed 95% cluster-bootstrap CIs by *prompt* (not by match) on each system's rating, with 1,000 resamples.
5. Have run an online ELO update over the same match sequence with `K = 32` for the first 20 matches and `K = 16` thereafter, and read the Spearman rank correlation between the Bradley-Terry and ELO rankings.
6. Have named which per-system pairs have overlapping CIs ("not statistically distinguishable at current match volume") and explained one of them in Chapter-06 vocabulary.

This lab deliberately does *not* ask you to generate real responses, run a real judge, build a rating-proximal sampler (exercise-04 Part A), or run the Davidson tie model (exercise-04 Experiment 4 stretch). It is a tight drill on the per-system rating and CI arithmetic every arena leaderboard rests on.

---

## The toy log

Four anonymised systems (`sys_01`, `sys_02`, `sys_03`, `sys_04`) were evaluated with a pairwise rubric. Twenty-four matches were played across 6 prompts; every unordered system pair appears 4 times across the 6 prompts. Every match was swap-and-averaged (Chapter 04 upstream): the verdict here is the collapsed verdict, and the swap-inconsistency rate on this log is 12.5% (3 of 24 pairs were order-inconsistent and are included as `tie` in the collapsed log — that is where the three ties came from). Copy the full block into your REPL.

```python
import numpy as np
from sklearn.linear_model import LogisticRegression

# One row per match: (prompt_id, sys_a, sys_b, winner).
# winner ∈ {sys_a, sys_b, "tie"}. Half-wins convention for ties (Chapter 06 default).
MATCHES = [
    # prompt_id, sys_a, sys_b, winner
    ("p01", "sys_01", "sys_03", "sys_01"),
    ("p01", "sys_01", "sys_04", "sys_01"),
    ("p01", "sys_02", "sys_03", "sys_02"),
    ("p01", "sys_02", "sys_04", "sys_02"),
    ("p02", "sys_01", "sys_02", "sys_01"),
    ("p02", "sys_01", "sys_04", "sys_01"),
    ("p02", "sys_02", "sys_03", "sys_02"),
    ("p02", "sys_03", "sys_04", "sys_03"),
    ("p03", "sys_01", "sys_02", "sys_01"),
    ("p03", "sys_01", "sys_03", "sys_01"),
    ("p03", "sys_02", "sys_04", "sys_02"),
    ("p03", "sys_03", "sys_04", "sys_03"),
    ("p04", "sys_01", "sys_03", "sys_01"),
    ("p04", "sys_01", "sys_04", "sys_01"),
    ("p04", "sys_02", "sys_03", "sys_02"),
    ("p04", "sys_02", "sys_04", "sys_02"),
    ("p05", "sys_01", "sys_02", "sys_01"),
    ("p05", "sys_01", "sys_04", "sys_01"),
    ("p05", "sys_02", "sys_03", "tie"),
    ("p05", "sys_03", "sys_04", "tie"),
    ("p06", "sys_01", "sys_02", "sys_02"),
    ("p06", "sys_01", "sys_03", "sys_01"),
    ("p06", "sys_02", "sys_04", "sys_04"),
    ("p06", "sys_03", "sys_04", "sys_04"),
]

SYSTEMS = ["sys_01", "sys_02", "sys_03", "sys_04"]
```

**Checkpoint:** before fitting anything, pick row `("p05", "sys_02", "sys_03", "tie")` and walk the half-wins convention. Chapter 06: "A tie counts as 0.5 wins for each side. Simple; consistent with the way ELO updates ties." For Bradley-Terry fitting, the Chapter 06 encoding is the *two-row expansion*: the tie `(sys_02, sys_03)` contributes one row with `y = 1` (treat sys_02 as the winner for this row) and one row with `y = 0` (treat sys_02 as the loser for this row, equivalently sys_03 as the winner). Over the entire fit these two rows average to the half-win credit per side.

---

## Step 1 — raw per-system half-wins

Before any model, tally the raw half-wins. This is the "un-fit" baseline — informative about coverage, not a ranking.

```python
from collections import Counter

half_wins = Counter({s: 0.0 for s in SYSTEMS})
matches_played = Counter({s: 0 for s in SYSTEMS})
for _, sa, sb, w in MATCHES:
    matches_played[sa] += 1
    matches_played[sb] += 1
    if w == "tie":
        half_wins[sa] += 0.5
        half_wins[sb] += 0.5
    elif w == sa:
        half_wins[sa] += 1.0
    elif w == sb:
        half_wins[sb] += 1.0

for s in SYSTEMS:
    print(f"{s}: half_wins={half_wins[s]:.1f}  matches={matches_played[s]}  "
          f"win_rate={half_wins[s] / matches_played[s]:.2%}")
```

**Expected output:**

```
sys_01: half_wins=11.0  matches=12  win_rate=91.67%
sys_02: half_wins=7.5   matches=12  win_rate=62.50%
sys_03: half_wins=3.0   matches=12  win_rate=25.00%
sys_04: half_wins=2.5   matches=12  win_rate=20.83%
```

**Checkpoint:** each system played 12 matches (the 6 unordered pairs each × 4 prompts = 24 matches × 2 systems / 4 systems = 12 per system). Total half-wins sum to 11 + 7.5 + 3 + 2.5 = 24 = total matches, as expected (one total "win" per match, ties split half-and-half). The raw ranking is `sys_01 > sys_02 > sys_03 > sys_04`, with the `sys_03` / `sys_04` gap small enough to doubt at this volume. Chapter 06: "Raw per-system win rate has three problems" — opponent-strength bias, coverage sparsity, no uncertainty. Our coverage is uniform (every system played every other system equally often), which rules out problem 1. The rating model exists to handle problem 3; Step 3's cluster bootstrap is where that comes from.

---

## Step 2 — fit Bradley-Terry via sklearn logistic regression

Chapter 06's encoding: one feature per system; for each match, `x[winner] = +1`, `x[loser] = -1`, `y = 1`. Ties are expanded into two rows (y=1 and y=0 on the same `+1/-1` features). Fit with a weak L2 penalty (`C = 1e6`) so ratings are identified but not meaningfully shrunk.

```python
X_rows = []
y_rows = []
idx = {s: i for i, s in enumerate(SYSTEMS)}

def one_row(winner, loser):
    x = np.zeros(len(SYSTEMS))
    x[idx[winner]] = 1
    x[idx[loser]] = -1
    return x

for _, sa, sb, w in MATCHES:
    if w == "tie":
        X_rows.append(one_row(sa, sb)); y_rows.append(1)   # tie expansion
        X_rows.append(one_row(sa, sb)); y_rows.append(0)
    else:
        loser = sb if w == sa else sa
        X_rows.append(one_row(w, loser)); y_rows.append(1)

X = np.array(X_rows)
y = np.array(y_rows)

model = LogisticRegression(penalty="l2", C=1e6, fit_intercept=False,
                           solver="lbfgs", max_iter=10000)
model.fit(X, y)

theta = {s: float(model.coef_[0, idx[s]]) for s in SYSTEMS}
print("Bradley-Terry θ (logit space):")
for s in SYSTEMS:
    print(f"  {s}: θ = {theta[s]:+.3f}")
```

**Expected output** (specific decimals depend on the solver's convergence; the *ordering* and *rough magnitudes* should match):

```
Bradley-Terry θ (logit space):
  sys_01: θ ≈ +2.6
  sys_02: θ ≈ +0.6
  sys_03: θ ≈ -1.1
  sys_04: θ ≈ -2.1
```

(sklearn's weak-L2 penalty keeps the mean of θ near zero; the sum should be approximately 0 or close.)

**Checkpoint:** Chapter 06: "The θs are only identified up to an additive constant (adding 10 to every θ leaves all match probabilities unchanged), so one system is pinned to θ = 0 as a reference, or a small L2 penalty is added to keep the fit stable." The `C = 1e6` setup does the latter: weak penalty, means roughly near zero. Logit *differences* are what matter — `θ(sys_01) - θ(sys_02) ≈ 2.0` corresponds to a predicted win probability of `σ(2.0) ≈ 88%` for sys_01 over sys_02, which is close to the raw observed 3/4 = 75% on the 4 matches that pair played (BT pulls the rate slightly, because `sys_01`'s win share across *all* opponents further inflates its θ). This is the "opponent-strength bias correction" the model buys you.

---

## Step 3 — rescale to ELO and anchor to 1500

Chapter 06: "Rescale ratings to an ELO-like scale where a 100-point gap ≈ 64% win rate (multiply logits by `400 / ln(10)`)." Then anchor by offset.

```python
SCALE = 400.0 / np.log(10.0)   # ≈ 173.72
ANCHOR_SYSTEM, ANCHOR_RATING = "sys_01", 1700.0

elo_scaled = {s: theta[s] * SCALE for s in SYSTEMS}
offset = ANCHOR_RATING - elo_scaled[ANCHOR_SYSTEM]
ratings_bt = {s: elo_scaled[s] + offset for s in SYSTEMS}

print("Bradley-Terry ratings (ELO scale, sys_01 pinned at 1700):")
for s in SYSTEMS:
    print(f"  {s}: {ratings_bt[s]:7.1f}")
```

**Expected output** (approximately):

```
Bradley-Terry ratings (ELO scale, sys_01 pinned at 1700):
  sys_01:  1700.0
  sys_02: ≈ 1350
  sys_03: ≈ 1050
  sys_04: ≈  880
```

**Checkpoint:** compute `sigmoid(θ_1 - θ_2)` for each pair from the raw logit differences to check the predicted win probabilities against the observed:

- `sys_01` over `sys_02`: predicted ~88%, observed 3/4 = 75%.
- `sys_02` over `sys_03`: predicted ~85%, observed 3.5/4 = 87.5%.
- `sys_03` over `sys_04`: predicted ~72%, observed 2.5/4 = 62.5%.

The BT prediction for `sys_01 vs sys_02` is *higher* than the directly observed pair rate because sys_01 also dominates sys_03 and sys_04 — BT's global fit uses that to infer that sys_02 is further below sys_01 than the 4 `sys_01` vs `sys_02` matches alone would suggest. This is the "opponent-strength correction" Chapter 06 names as the first reason to use a rating model instead of raw per-pair rates.

---

## Step 4 — cluster-bootstrap CIs by prompt

Chapter 06: "Resample by prompt (not by match) with replacement, refit, and take the empirical 2.5 / 97.5 percentiles of each system's rating." Prompts (not matches) are the cluster because the same prompt induces correlation across pairs (all pairs on the same prompt share the prompt's difficulty and any judge quirk on that prompt).

```python
rng = np.random.default_rng(seed=20261215)
PROMPTS = sorted({p for p, _, _, _ in MATCHES})

def fit_on(matches_subset):
    X_rows, y_rows = [], []
    for _, sa, sb, w in matches_subset:
        if w == "tie":
            X_rows.append(one_row(sa, sb)); y_rows.append(1)
            X_rows.append(one_row(sa, sb)); y_rows.append(0)
        else:
            loser = sb if w == sa else sa
            X_rows.append(one_row(w, loser)); y_rows.append(1)
    X, y = np.array(X_rows), np.array(y_rows)
    m = LogisticRegression(penalty="l2", C=1e6, fit_intercept=False,
                           solver="lbfgs", max_iter=10000).fit(X, y)
    theta_boot = {s: float(m.coef_[0, idx[s]]) for s in SYSTEMS}
    elo_boot = {s: theta_boot[s] * SCALE for s in SYSTEMS}
    offs = ANCHOR_RATING - elo_boot[ANCHOR_SYSTEM]
    return {s: elo_boot[s] + offs for s in SYSTEMS}

B = 1000
boot_ratings = {s: np.empty(B) for s in SYSTEMS}
for b in range(B):
    sampled_prompts = rng.choice(PROMPTS, size=len(PROMPTS), replace=True)
    subset = [m for p in sampled_prompts for m in MATCHES if m[0] == p]
    try:
        r = fit_on(subset)
    except Exception:
        for s in SYSTEMS:
            boot_ratings[s][b] = np.nan
        continue
    for s in SYSTEMS:
        boot_ratings[s][b] = r[s]

print("Bradley-Terry ratings with 95% cluster-bootstrap CI (prompt-clustered):")
for s in SYSTEMS:
    lo = float(np.nanpercentile(boot_ratings[s], 2.5))
    hi = float(np.nanpercentile(boot_ratings[s], 97.5))
    print(f"  {s}: {ratings_bt[s]:7.1f}   (95% CI {lo:7.1f} – {hi:7.1f})")
```

**Expected output** (CIs are seed- and solver-dependent; the *order of magnitude* and *overlap pattern* should match):

```
Bradley-Terry ratings with 95% cluster-bootstrap CI (prompt-clustered):
  sys_01:  1700.0   (95% CI  1700.0 – 1700.0)   # anchored
  sys_02: ≈ 1350    (95% CI ≈ 1150 – ≈ 1550)
  sys_03: ≈ 1050    (95% CI ≈  800 – ≈ 1250)
  sys_04: ≈  880    (95% CI ≈  600 – ≈ 1100)
```

**Checkpoint:** Chapter 06: "Two systems have 'statistically distinguishable' ratings when their CIs do not overlap." Read the overlaps:

- `sys_01` vs `sys_02`: CIs do *not* overlap (sys_01 is anchored at 1700; sys_02's CI top is ~1550). Distinguishable.
- `sys_02` vs `sys_03`: CIs *do overlap* (sys_02's low is ~1150, sys_03's high is ~1250). Not clearly distinguishable at `n = 24`.
- `sys_03` vs `sys_04`: CIs *do overlap* (sys_03's low is ~800, sys_04's high is ~1100). Not distinguishable.

On a 24-match toy with 6 prompts (the cluster unit), the CIs are wide enough that only the top system is clearly separable. Chapter 06: "Leaderboards that show ranks without CIs are trading precision for false confidence." Exercise-04's Experiment 1 (CI shrinkage with match volume: 100 / 200 / 400 / 800 matches) is where you see these CIs close. The toy is consistent: `n ≈ 1/√N` scaling says moving from 24 to 400 matches shrinks the CI by roughly `√(400/24) ≈ 4×`, which is where the bottom two systems would become distinguishable.

Also notable: why cluster by prompt instead of by match? Try swapping `sampled_prompts = rng.choice(PROMPTS, ...)` for `sampled_matches = rng.choice(len(MATCHES), ...)` and refitting. The CIs will be *narrower* — but Chapter 06: "Resampling by match assumes independence and gives you optimistic CIs. This alone can be a 2× effect on CI width." On this toy, per-match bootstrap CIs are in the ±150 range rather than ±200; the honest CI is the wider one.

---

## Step 5 — online ELO over the same match sequence

Chapter 06's ELO update:

```
Rᵢ ← Rᵢ + K * (Sᵢ - Pᵢ)
```

with `K = 32` for the first N_bootstrap matches, `K = 16` thereafter. The convention here: initial rating 1000 for every system, K = 32 for the first 20 matches, K = 16 afterwards.

```python
INIT_RATING = 1000.0
K_HIGH, K_LOW, K_BOOTSTRAP = 32.0, 16.0, 20

elo = {s: INIT_RATING for s in SYSTEMS}
for n, (prompt, sa, sb, w) in enumerate(MATCHES):
    K = K_HIGH if n < K_BOOTSTRAP else K_LOW
    Ra, Rb = elo[sa], elo[sb]
    Pa = 1.0 / (1.0 + 10.0 ** ((Rb - Ra) / 400.0))
    if w == "tie":
        Sa, Sb = 0.5, 0.5
    elif w == sa:
        Sa, Sb = 1.0, 0.0
    else:
        Sa, Sb = 0.0, 1.0
    elo[sa] = Ra + K * (Sa - Pa)
    elo[sb] = Rb + K * (Sb - (1.0 - Pa))

print("ELO ratings after the 24-match sequence:")
for s in SYSTEMS:
    print(f"  {s}: {elo[s]:7.1f}")
```

**Expected output** (specific values are deterministic given the match order and K schedule; the ordering should match the BT ordering from Step 3):

```
ELO ratings after the 24-match sequence:
  sys_01: ≈ 1100
  sys_02: ≈ 1030
  sys_03: ≈  960
  sys_04: ≈  910
```

(Approximate — small per-match drift from the K = 32 / K = 16 schedule, your exact decimals will vary.)

**Checkpoint:** the ELO point estimates compress harder toward the 1000 starting point than BT's ratings do, because 24 matches with K = 32/16 is not enough to open the full logit gap. Chapter 06: "If you fit Bradley-Terry to steady-state match data, then run ELO with a small K on the *same* matches, they will converge to nearly the same ranking." They do: the Spearman rank correlation between BT and ELO on this log is `1.00` (sys_01 > sys_02 > sys_03 > sys_04 in both), but the point-estimate gaps differ. Chapter 06: "Use Bradley-Terry for publishable leaderboards. Use ELO for live displays." You just felt why: the batch estimator has stable spreads; the online estimator has short memory.

```python
from scipy.stats import spearmanr
bt_order = [ratings_bt[s] for s in SYSTEMS]
elo_order = [elo[s] for s in SYSTEMS]
rho, _ = spearmanr(bt_order, elo_order)
print(f"Spearman ρ (BT rating, ELO rating) = {rho:.2f}")
```

**Expected output:**

```
Spearman ρ (BT rating, ELO rating) = 1.00
```

---

## Step 6 — write the per-pair distinguishability note

For each pair of systems, using the CIs from Step 4, name whether they are statistically distinguishable at `n = 24`. Chapter 06: a per-pair distinguishability flag is what turns a leaderboard from "false confidence" into a defensible artifact.

A minimal distinguishability table for this toy:

| Pair                 | BT ratings     | CIs overlap? | Distinguishable? |
|----------------------|----------------|--------------|------------------|
| sys_01 vs sys_02    | 1700 vs ≈1350  | No           | Yes              |
| sys_01 vs sys_03    | 1700 vs ≈1050  | No           | Yes              |
| sys_01 vs sys_04    | 1700 vs ≈ 880  | No           | Yes              |
| sys_02 vs sys_03    | ≈1350 vs ≈1050 | Yes          | No               |
| sys_02 vs sys_04    | ≈1350 vs ≈ 880 | Marginal     | Borderline       |
| sys_03 vs sys_04    | ≈1050 vs ≈ 880 | Yes          | No               |

Chapter 06's framing on the `sys_03` vs `sys_04` row: the BT point estimate has sys_03 above sys_04 by ~170 rating points, but the 95% CI on each spans ~500 points. The per-pair observed win rate on this pair was 2.5/4 = 62.5% for sys_03 — closer to 50% than the point-estimate gap suggests. Report the leaderboard with an asterisk on this pair, and either collect more matches or caveat the ordering.

Also note from Step 4's cluster vs. match bootstrap experiment: the honest CI is the *wider* one (cluster-bootstrap by prompt), not the narrower per-match version. Two CI widths that both claim 95% coverage but differ by 2× are both "technically correct" bootstrap outputs; only the one that respects the clustering is a defensible CI.

---

## Expected output

By the end of the lab, your notes should contain:

- Per-system raw half-wins and win rates: `sys_01` 11/12 ≈ 91.7%, `sys_02` 7.5/12 ≈ 62.5%, `sys_03` 3/12 = 25%, `sys_04` 2.5/12 ≈ 20.8%.
- Bradley-Terry θ in logit space, ordering `sys_01 > sys_02 > sys_03 > sys_04` with θ differences of approximately 2.0, 1.7, 1.0.
- ELO-rescaled ratings with `sys_01` pinned at 1700 and the other three systems roughly at 1350 / 1050 / 880 (±a few tens of points depending on solver).
- A cluster-bootstrap 95% CI per system, with the upper and lower edges written down and the pattern "sys_01 distinguishable from everyone; sys_02 vs sys_03 and sys_03 vs sys_04 CIs overlap at this match volume" named explicitly.
- A deterministic ELO rating sequence, with Spearman ρ against the BT ranking equal to 1.00.
- The per-pair distinguishability table from Step 6, with at least one pair annotated in Chapter-06 vocabulary ("not statistically distinguishable at n = 24; the per-pair observed rate is 62.5%, closer to 50% than the point-estimate suggests, so the ordering has an asterisk").

## Follow-up

- **Exercise-04** productionises this whole workflow — real judge, real responses from 5+ real subject systems, the Chapter-04 swap-and-average harness upstream, cluster-bootstrap CIs by prompt, a rating-proximal match sampler, and four experiments (CI shrinkage, uniform vs. rating-proximal sampling, BT vs. ELO, tie-convention sensitivity). The arithmetic you just ran is what `arena/bt.py` and `arena/elo.py` compute at scale; seeing it on a 24-match toy with 6 prompts makes the per-system CIs and the per-pair distinguishability table debuggable.
- **Lab 01** sits upstream: before you fit Bradley-Terry you need bias-controlled pairwise verdicts (swap-and-average). The 12.5% swap-inconsistency rate on this canned log was quoted but not derived here; lab-01 is where that number comes from.
- **Chapter 06's "judge accuracy is the ceiling" property** is the next lens on this toy: if the judge had (say) 80% per-pair accuracy on a simulated noise model, the "true" BT ratings would be tighter than what you fit here. Exercise-04's judge-noise ablation stretch adds a controlled ε fraction of flipped verdicts and plots the CI expansion as a function of ε. The property is why debugging the leaderboard almost always points back to Chapter 05's calibration slice, not to the fitter.
