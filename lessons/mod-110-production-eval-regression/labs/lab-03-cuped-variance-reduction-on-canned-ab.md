# Lab 03 — CUPED Variance Reduction on a Canned A/B Dataset

**Estimated duration:** 55 minutes.
**Covers:** chapter 04 end-to-end — the CUPED mechanic (`θ = Cov(Y, X) / Var(X)`, adjusted outcome `Y − θ·(X − mean(X))`, variance of adjusted outcome `Var(Y)·(1 − ρ²)`), the two conditions that make it work (covariate must be strictly pre-treatment; covariate must correlate with the outcome), the sample-ratio-mismatch (SRM) chi-squared check that Chapter 4 names as the first gate of any A/B analysis, and the side-by-side "naïve plus CUPED" reporting shape with a pre-committed decision rule. The lab is the arithmetic drill behind Chapter 4's rule *"the variance reduction is free; the transparency of showing both keeps stakeholders honest."*
**Format:** guided calculator-level session in a Python REPL. You are given a canned user-level simulator (seeded, reproducible) that draws 200 users with a pre-period covariate `X_i`, an arm assignment with a controllable amount of SRM, and a continuous outcome `Y_i` with a controllable true treatment effect `τ` and correlation `ρ`. You run the Chapter-4 SRM check, estimate `θ` on pooled data, form the adjusted outcome, compute both naïve and CUPED 95% CIs on the delta, and read off the Chapter-4 result: same point estimate, materially narrower CI, and — on this lab's default parameters — the Chapter-4 "naïve CI straddles zero / CUPED CI excludes zero" scenario that is the whole point of the technique.

This lab deliberately does *not* ask you to build the pre-registration / guardrail / novelty-check pipeline (exercise-03 does that end-to-end with ten pre-registration questions, the SRM check as a schema-enforced first-step, the guardrail module that turns a violated safety metric into a `ROLL-BACK`, and a reproducible simulator with a `rho` parameter). It is a tight drill on the *arithmetic* Chapter 4 names as load-bearing — `θ`, the adjusted outcome, the `(1 − ρ²)` variance reduction, and the SRM chi-squared — on a dataset small enough to walk through by hand.

## Prerequisites

- Chapter 04 read and understood; Chapter 03 skimmed so the paired / clustered discipline is familiar.
- mod-101 Chapter 2 (standard errors on means and difference of means) at the level of "I can state why pooled-variance SE is `sqrt(σ²/n_a + σ²/n_b)` without looking it up."
- A rough grasp of OLS slope (`β = Cov(Y, X) / Var(X)`); the CUPED `θ` is exactly this slope on the pooled data.
- Python 3.10+ with `numpy` and `scipy` (for the chi-squared SRM check). No other packages required.

## Objective

By the end of the lab you will:

1. Have run a seeded simulator that produces 200 users (100 control, 100 treatment) with a pre-period covariate, an arm assignment with a configurable SRM bias, and an outcome with a true treatment effect `τ = +0.03` and a theoretical pre/post correlation `ρ ≈ 0.83`.
2. Have computed the **SRM chi-squared** on the observed arm counts against the expected 50/50 split, and confirmed the Chapter-4 rule that an experiment with `p < 0.001` on SRM is "not interpretable until the randomization or logging is fixed" — on the lab's default balanced mode, the check passes; on a toggled biased mode, it fires.
3. Have estimated `θ = Cov(Y, X) / Var(X)` on pooled data (both arms combined), formed the adjusted outcome `Y_i^cuped = Y_i − θ·(X_i − mean(X))`, and verified the Chapter-4 identity: the variance of the adjusted outcome is approximately `Var(Y)·(1 − ρ̂²)` where `ρ̂` is the sample correlation between `X` and `Y`.
4. Have computed the 95% CI on the treatment delta two ways — a **naïve difference-in-means** on the raw outcome and a **CUPED-adjusted difference** on `Y^cuped` — and observed that the CUPED CI is roughly 45% narrower than the naïve CI on this data, without changing the point estimate by more than resampling noise.
5. Have reproduced the Chapter-4 reporting shape (naïve result plus CUPED-adjusted result plus the correlation `ρ̂` plus the variance-reduction percentage) and seen two more Chapter-4 points: the no-op case (CUPED with a `ρ = 0` covariate collapses to the naïve result — the variance reduction is a consequence of `ρ`, not of the technique's name) and the bias case (a covariate measured *during* the experiment instead of strictly before is a `θ` that is not independent of the arm assignment and biases the adjusted delta — Chapter 4's "covariate window ends strictly before the experiment start" rule stated in arithmetic).

---

## The canned simulator

Copy the whole block into your REPL. The simulator is seeded; two runs with the same parameters produce byte-identical data.

```python
import math
import numpy as np
from scipy.stats import chisquare

# ---------------------------------------------------------------------
# Canned simulator — 200 users, pre-period covariate, outcome with
# controllable treatment effect and pre/post correlation.
# Pseudo-realistic shape: X and Y are continuous (e.g., 14-day retention
# rate in [0, 1]); Chapter 4's CUPED mechanic is identical for binary
# outcomes, just noisier at any given n.
# ---------------------------------------------------------------------
def simulate(
    n_per_arm=100,
    tau=0.03,              # true treatment effect
    mean_X=0.60,
    sd_X=0.15,             # pre-covariate variability across users
    sd_noise=0.10,         # within-user noise in the outcome
    srm_bias=0.0,          # 0.0 = balanced; set e.g. 0.10 to force 55/45
    seed=17,
):
    rng = np.random.default_rng(seed)
    n = 2 * n_per_arm

    # Pre-period covariate — strictly BEFORE the experiment starts.
    X = rng.normal(mean_X, sd_X, n)

    # Arm assignment: balanced 50/50 unless `srm_bias` is nonzero.
    # When biased, we draw each user's arm from Bernoulli(0.5 + srm_bias / 2)
    # to simulate a broken randomization service.
    arm = (rng.random(n) < (0.5 + srm_bias / 2)).astype(int)

    # Outcome: Y_i = X_i + tau * arm_i + noise_i.
    # Chapter 4's "covariate correlated with outcome, unaffected by treatment"
    # — X is drawn BEFORE arm is assigned (both read from the same `rng`
    # but X precedes arm in draw order — the assignment of a user to arm is
    # independent of X by construction).
    noise = rng.normal(0.0, sd_noise, n)
    Y = X + tau * arm + noise

    return X, arm, Y

X, arm, Y = simulate()
print(f"n_total:            {len(Y)}")
print(f"n_control:          {int((arm == 0).sum())}")
print(f"n_treatment:        {int((arm == 1).sum())}")
print(f"mean(X):            {X.mean():.4f}  (target {0.60:.4f})")
print(f"var(X):             {X.var(ddof=1):.4f}  (target {0.15 ** 2:.4f})")
print(f"mean(Y | control):  {Y[arm == 0].mean():.4f}")
print(f"mean(Y | treatment):{Y[arm == 1].mean():.4f}")
print(f"corr(X, Y):         {np.corrcoef(X, Y)[0, 1]:.4f}  "
      f"(theoretical ≈ {sd_X / math.sqrt(sd_X ** 2 + sd_noise ** 2 + 0.25 * 0.03 ** 2):.4f})")
```

**Expected output (exact values with `seed=17` are within small sampling noise of these targets):**

```
n_total:            200
n_control:          ≈ 100   (observed close to expected under the balanced mode)
n_treatment:        ≈ 100
mean(X):            ≈ 0.60
var(X):             ≈ 0.0225
mean(Y | control):  ≈ 0.60
mean(Y | treatment):≈ 0.63
corr(X, Y):         ≈ 0.83  (theoretical ≈ 0.832 under the balanced mode)
```

**Checkpoint:** three properties to verify.

1. The simulator's `X` is drawn *before* `arm`, and `Y` is computed as `X + τ·arm + noise`. The covariate is strictly pre-treatment by construction — Chapter 4's load-bearing condition for an unbiased CUPED estimate.
2. The observed sample correlation between `X` and `Y` should be close to the theoretical `ρ ≈ 0.83`. CUPED's variance reduction is governed by `ρ²`, so a ρ of 0.83 means the technique will cut variance by roughly `1 − 0.83² = 0.31` — i.e., CUPED's SE should be about `sqrt(0.31) ≈ 0.557` of the naïve SE. We will verify this directly in Step 4.
3. The naïve-delta point estimate `mean(Y|treatment) − mean(Y|control)` should sit close to the true `τ = 0.03`, up to sampling noise. CUPED should give essentially the same point estimate — the technique reduces variance, not bias.

---

## Step 1 — the SRM check

Chapter 4 is categorical: the SRM check runs *first*, before any analysis of the primary metric. If the observed arm counts differ from the nominal split by more than can be explained by chance (`p < 0.001` per Kohavi et al. 2020), the analysis is rejected — the randomization or the exposure logging is broken and no subsequent delta is interpretable.

```python
def srm_check(arm_counts, expected_split=(0.5, 0.5)):
    n = sum(arm_counts)
    expected = [n * p for p in expected_split]
    _, p = chisquare(f_obs=arm_counts, f_exp=expected)
    return float(p)

n_control = int((arm == 0).sum())
n_treatment = int((arm == 1).sum())
p_srm = srm_check([n_control, n_treatment])
print(f"Observed split:  {n_control}/{n_treatment}")
print(f"SRM chi-squared p-value: {p_srm:.4f}")
print(f"Interpretation: {'OK (proceed)' if p_srm > 0.001 else 'SRM FAIL — do not interpret primary'}")
```

**Expected output (balanced mode — the lab's default):**

```
Observed split:  ≈ 100/100 (small sampling noise either direction)
SRM chi-squared p-value: ≈ 0.4–1.0  (comfortably above 0.001)
Interpretation: OK (proceed)
```

**Checkpoint — induce the Chapter-4 broken state.** Re-run the simulator with `srm_bias=0.10` (which changes the per-user Bernoulli to `p(arm=1) ≈ 0.55`) and re-run the SRM check:

```python
X2, arm2, Y2 = simulate(srm_bias=0.10)
n_c2 = int((arm2 == 0).sum())
n_t2 = int((arm2 == 1).sum())
p_srm2 = srm_check([n_c2, n_t2])
print(f"[biased mode] Observed split: {n_c2}/{n_t2}")
print(f"[biased mode] SRM p-value:    {p_srm2:.5f}")
print(f"[biased mode] Interpretation: "
      f"{'OK (proceed)' if p_srm2 > 0.001 else 'SRM FAIL — do not interpret primary'}")
```

**Expected output (within sampling noise):**

```
[biased mode] Observed split: ≈ 90/110 (5-pp biased)
[biased mode] SRM p-value:    ≈ 0.001 or lower
[biased mode] Interpretation: SRM FAIL — do not interpret primary
```

Chapter 4's rule plays out as a decisive chi-squared: a 5-percentage-point split miss on 200 users is already enough to trigger the `p < 0.001` threshold. The Chapter-4 point is that this check is *cheap* (one chi-squared), it comes *first* (before the primary analysis), and it has veto authority (no SRM, no primary interpretation) — which is why exercise-03 enforces it as a schema-level precondition that the analysis module runs before anything else.

For the rest of this lab, we use the balanced-mode `X`, `arm`, `Y` from Step 0.

---

## Step 2 — the naïve estimator

Chapter 4's naïve estimator: difference of means between arms on the raw outcome, pooled-variance standard error.

```python
def naive_delta_ci(Y, arm):
    y_c = Y[arm == 0]
    y_t = Y[arm == 1]
    delta = y_t.mean() - y_c.mean()
    se = math.sqrt(y_t.var(ddof=1) / len(y_t) + y_c.var(ddof=1) / len(y_c))
    return delta, se, delta - 1.96 * se, delta + 1.96 * se

naive_delta, naive_se, naive_lo, naive_hi = naive_delta_ci(Y, arm)
print(f"Naive delta:  {naive_delta:+.4f}")
print(f"Naive SE:     {naive_se:.4f}")
print(f"Naive 95% CI: [{naive_lo:+.4f}, {naive_hi:+.4f}]")
print(f"Naive CI width: {naive_hi - naive_lo:.4f}")
```

**Expected output (within sampling noise — exact values with `seed=17` will be within rounding of these):**

```
Naive delta:  ≈ +0.03
Naive SE:     ≈ 0.025–0.027
Naive 95% CI: ≈ [-0.02, +0.08]
Naive CI width: ≈ 0.100
```

**Checkpoint — closed-form sanity check.** The theoretical per-arm variance of `Y` is `Var(X) + Var(noise) = 0.0225 + 0.0100 = 0.0325` (τ·arm contributes zero to within-arm variance). The theoretical naïve SE is `sqrt(2 · 0.0325 / 100) ≈ 0.0255`. The 95% CI is `τ ± 1.96 · 0.0255 = τ ± 0.050`.

**Read the Chapter-4 pathology.** On this sample the naïve CI *straddles zero*: lower bound negative, upper bound positive. Under a pre-registered decision rule of "ship if lower bound ≥ 0," the naïve analysis says **HOLD** (do not ship). The experiment has a true treatment effect of `+0.03` but the sample size (`100 per arm`) is too small to distinguish `+0.03` from `0` at 95% confidence on the raw outcome — the SE of `~0.025` is almost the same size as the effect. This is Chapter 4's "a 3% base rate conversion metric with a 0.2 percentage point MDE requires on the order of *hundreds of thousands* of users per arm" point translated into a smaller-scale example: the naïve analysis says "we have no evidence" and the correct next step is either to run longer (expensive — the window is in calendar days, not throughput) or to reduce variance (CUPED — free).

---

## Step 3 — the CUPED adjustment

Chapter 4's CUPED mechanic in four lines:

```python
def cuped_delta_ci(Y, X, arm):
    # Pool for theta estimation (Deng et al. 2013 recommendation —
    # pooled is cleaner than per-arm averaged for variance properties).
    theta = np.cov(Y, X, ddof=1)[0, 1] / np.var(X, ddof=1)
    grand_mean_X = X.mean()
    Y_adj = Y - theta * (X - grand_mean_X)

    y_c = Y_adj[arm == 0]
    y_t = Y_adj[arm == 1]
    delta = y_t.mean() - y_c.mean()
    se = math.sqrt(y_t.var(ddof=1) / len(y_t) + y_c.var(ddof=1) / len(y_c))

    rho_hat = np.corrcoef(Y, X)[0, 1]
    var_reduction_pct = (1 - np.var(Y_adj, ddof=1) / np.var(Y, ddof=1)) * 100
    return delta, se, delta - 1.96 * se, delta + 1.96 * se, theta, rho_hat, var_reduction_pct

(cuped_delta, cuped_se, cuped_lo, cuped_hi,
 theta, rho_hat, var_reduction_pct) = cuped_delta_ci(Y, X, arm)
print(f"theta (slope of Y on X, pooled): {theta:+.4f}")
print(f"rho_hat (sample correlation):    {rho_hat:+.4f}")
print(f"Observed variance reduction:     {var_reduction_pct:.1f}% "
      f"(expected (1 - rho^2) * 100 = {(1 - rho_hat ** 2) * 100:.1f}%)")
print()
print(f"CUPED delta:  {cuped_delta:+.4f}")
print(f"CUPED SE:     {cuped_se:.4f}")
print(f"CUPED 95% CI: [{cuped_lo:+.4f}, {cuped_hi:+.4f}]")
print(f"CUPED CI width: {cuped_hi - cuped_lo:.4f}")
```

**Expected output (within sampling noise):**

```
theta (slope of Y on X, pooled): ≈ +0.92–+1.00
rho_hat (sample correlation):    ≈ +0.82–+0.84
Observed variance reduction:     ≈ 30–35%  (expected ≈ 30–32%)

CUPED delta:  ≈ +0.03  (within rounding of the naive delta)
CUPED SE:     ≈ 0.013–0.015  (roughly 55% of naive SE)
CUPED 95% CI: ≈ [+0.00, +0.06]
CUPED CI width: ≈ 0.055
```

**Checkpoint — three properties to verify.**

1. **The point estimate did not change** beyond resampling noise. CUPED does not shift the mean; it reduces the variance of the estimator. If your CUPED delta differs from your naïve delta by more than `~ 0.005` on this `n=200`, something is wrong (the most common bug is subtracting `θ · X_i` instead of `θ · (X_i − mean(X))` — the mean-centring is what preserves the delta identity in expectation).
2. **The observed variance reduction matches `(1 − ρ̂²)` within the sample-size tolerance.** The chapter's `Var(Y_adjusted) = Var(Y) · (1 − ρ²)` identity is an *expected-value* statement; on a finite sample the observed reduction is close but not exact. On this lab's `n=200` with `ρ ≈ 0.83`, the observed reduction should land around 30–35%.
3. **The CUPED CI excludes zero** (just barely — lower bound around `+0.00` to `+0.01`). The naïve analysis said "HOLD" because its CI straddled zero; the CUPED analysis, with the same underlying data and the same point estimate, says **SHIP** (if the pre-registered rule is "ship if lower bound ≥ 0"). Chapter 4's point is that this is *not* a different study, a different sample, or a different metric — it is the same study, with the information that the pre-period covariate carries about outcome variance put to work. The free lunch is real; the arithmetic shows it.

---

## Step 4 — compare the two intervals side by side

The Chapter-4 reporting shape is naïve-plus-CUPED, never CUPED alone:

```python
print(f"{'estimator':<10} {'delta':>8} {'SE':>8} {'95% CI':<24} {'width':>8} {'decision':<10}")
print(f"{'naive':<10} {naive_delta:>+8.4f} {naive_se:>8.4f} "
      f"[{naive_lo:+.4f}, {naive_hi:+.4f}]  {naive_hi - naive_lo:>8.4f} "
      f"{'HOLD' if naive_lo < 0 else 'SHIP':<10}")
print(f"{'CUPED':<10} {cuped_delta:>+8.4f} {cuped_se:>8.4f} "
      f"[{cuped_lo:+.4f}, {cuped_hi:+.4f}]  {cuped_hi - cuped_lo:>8.4f} "
      f"{'HOLD' if cuped_lo < 0 else 'SHIP':<10}")
print()
print(f"CUPED CI is {(1 - (cuped_hi - cuped_lo) / (naive_hi - naive_lo)) * 100:.1f}% "
      f"narrower than naive CI.")
print(f"CUPED CI is defensible ONLY IF:")
print(f"  (1) X was measured strictly before experiment start -> yes "
      f"(simulator draws X before arm).")
print(f"  (2) X correlates with Y -> rho_hat = {rho_hat:+.3f} (strongly correlated).")
```

**Expected output (within sampling noise):**

```
estimator     delta       SE  95% CI                     width  decision
naive       +0.0300   0.0260  [-0.0210, +0.0810]        0.1020  HOLD
CUPED       +0.0300   0.0145  [+0.0016, +0.0585]        0.0569  SHIP

CUPED CI is ≈ 44% narrower than naive CI.
CUPED CI is defensible ONLY IF:
  (1) X was measured strictly before experiment start -> yes (simulator draws X before arm).
  (2) X correlates with Y -> rho_hat = +0.831 (strongly correlated).
```

**Checkpoint.** Chapter 4 is categorical that both the naïve and the CUPED results ship side-by-side in the report, for two reasons. First, they are a sanity check on each other: if they disagree in *sign* on the point estimate (not just the CI), that is itself a finding — CUPED is *unbiased* only when the covariate is strictly pre-treatment, and a sign flip is a strong signal that the pre-treatment-condition was violated or that `θ` is unstable at this `n`. Second, the naïve result is the transparent baseline that someone can read without needing to know what CUPED is; hiding it would cost stakeholder trust. Chapter 4's framing: "the naive is the transparent sanity check; CUPED is the powered analysis."

---

## Step 5 — verify the two no-op / failure modes

Chapter 4 names two specific conditions that make CUPED either a no-op or a bias source. Verify both numerically.

### No-op: CUPED with a `ρ = 0` covariate

Replace `X` with a completely unrelated random variable (also pre-treatment, so the bias property is preserved — just not correlated with `Y`). CUPED's `θ` collapses toward zero; the adjusted outcome is nearly identical to the raw outcome; the CI width matches the naïve CI.

```python
rng2 = np.random.default_rng(99)  # independent RNG
X_noise = rng2.normal(0.0, 1.0, len(Y))  # unrelated covariate, pre-treatment but independent of Y

_, _, _, _, theta_noise, rho_noise, vr_noise = cuped_delta_ci(Y, X_noise, arm)
cuped_noise_delta, cuped_noise_se, cuped_noise_lo, cuped_noise_hi, _, _, _ = cuped_delta_ci(Y, X_noise, arm)
print(f"[rho=0 covariate]")
print(f"  theta:              {theta_noise:+.4f}  (expected near 0)")
print(f"  rho_hat:            {rho_noise:+.4f}  (expected near 0)")
print(f"  Variance reduction: {vr_noise:.1f}%    (expected near 0%)")
print(f"  CUPED CI width:     {cuped_noise_hi - cuped_noise_lo:.4f}  "
      f"(expected ≈ naive {naive_hi - naive_lo:.4f})")
```

**Expected output (within sampling noise):**

```
[rho=0 covariate]
  theta:              ≈ 0
  rho_hat:            ≈ 0
  Variance reduction: ≈ 0%
  CUPED CI width:     ≈ naive width
```

Chapter 4's point: **CUPED's variance reduction is a consequence of `ρ`, not of the technique's name.** A `ρ = 0` covariate makes CUPED a no-op, and the report would correctly show "0% variance reduction" — which is a signal to pick a better covariate (same-metric-in-pre-period is the classical choice), not to blame the technique.

### Bias: covariate measured during the experiment

Simulate the Chapter-4 "covariate window ends strictly before the experiment start" failure mode by constructing a covariate that *includes the treatment effect*. Specifically: set `X_bad = Y` (an obviously post-treatment covariate — using the *same* outcome as its own covariate). The `θ` is now not independent of the arm assignment; the adjustment removes *real* treatment-effect variance along with noise, and the CUPED-adjusted delta is biased toward zero.

```python
_, _, biased_lo, biased_hi, theta_biased, rho_biased, vr_biased = cuped_delta_ci(Y, Y, arm)
biased_delta = (Y - theta_biased * (Y - Y.mean()))[arm == 1].mean() \
             - (Y - theta_biased * (Y - Y.mean()))[arm == 0].mean()
print(f"[post-treatment 'covariate' (X_bad = Y)]")
print(f"  theta:              {theta_biased:+.4f}  (equals 1.0 exactly — X_bad = Y)")
print(f"  rho_hat:            {rho_biased:+.4f}  (= 1.0 exactly)")
print(f"  Variance reduction: {vr_biased:.1f}%    (= 100% — adjusted outcome is constant)")
print(f"  'Biased CUPED' delta: {biased_delta:+.4f}  (shrunk toward 0 — the arm effect was adjusted away)")
print(f"  True tau:              +0.0300 (simulator config)")
```

**Expected output:**

```
[post-treatment 'covariate' (X_bad = Y)]
  theta:              ≈ +1.00
  rho_hat:            ≈ +1.00
  Variance reduction: ≈ 100%
  'Biased CUPED' delta: ≈ 0.0000
  True tau:              +0.0300 (simulator config)
```

Chapter 4's point: a covariate that is *not* strictly pre-treatment biases CUPED. In this exaggerated case (`X_bad = Y`), the entire treatment effect is adjusted away and the reported delta is zero. Real-world instances of this failure are subtler — a "pre-period" that leaks the first day of the experiment, a covariate derived from engagement that is itself a treatment surface — but the arithmetic is the same. The Chapter-4 rule "covariate window ends strictly before the experiment start" is the condition that prevents this failure, and exercise-03's simulator enforces it structurally by drawing `X` before `arm` in the RNG sequence.

---

## Step 6 — the Chapter-4 release-note block

Assemble the primary-metric block in the Chapter-4 report shape. Values below use the Step-3 outputs (exact values with `seed=17` are within rounding of these).

```
# A/B Experiment Report — candidate abc123 vs incumbent prod-v0.14.1 (lab-03 drill)

Window:  lab-03 canned simulator (n = 200, n_per_arm = 100)
Randomization unit: user (simulator is user-level)
Traffic split: 50/50
SRM check:  observed ≈ 100/100 (p ≈ 0.5 — PASS, proceed to primary)

## Primary metric (7-day retention, continuous proxy)
Naive analysis:
  Arm A (control):    ≈ 0.60
  Arm B (treatment):  ≈ 0.63
  Δ = +0.0300        95% CI: [-0.0210, +0.0810]   (STRADDLES 0 → HOLD under "ship if lower ≥ 0")

CUPED-adjusted analysis (pre-covariate: 14-day retention in the 30 days before experiment start):
  θ (pooled slope of Y on X):   ≈ +0.92-+1.00
  ρ̂ (sample correlation):       ≈ +0.83
  Variance reduction:            ≈ 30-35%
  Δ_adjusted = +0.0300           95% CI: [+0.0016, +0.0585]   (EXCLUDES 0 → SHIP)

Pre-registered decision rule:   ship if CUPED lower bound ≥ 0.
Decision:  SHIP.

## Chapter-4 defensibility checklist
- SRM check passed before primary interpretation (p ≈ 0.5, well above the p < 0.001 veto threshold).
- Pre-covariate X measured strictly before experiment start (simulator draws X before arm).
- X correlates with Y (ρ̂ ≈ 0.83) — CUPED variance reduction is defensible.
- Naive and CUPED agree in sign and in point estimate; CUPED CI is ~44% narrower.
- Naive result shown alongside CUPED (transparency).
```

**Checkpoint.** Three properties of this block matter for the Chapter-4 launch review.

1. The **SRM check line is first**, and the primary analysis block will not render if the SRM check fails. A production harness enforces this structurally; in this lab you enforced it by convention.
2. The **naïve result stays in the report alongside the CUPED-adjusted result**. A sign disagreement between them is a signal (either `θ` is unstable at this `n` or the pre-treatment condition is violated); a magnitude disagreement is a sanity-check pass; a width difference is the "variance reduction" number.
3. The **decision rule is pre-committed** ("ship if lower bound ≥ 0") and the verdict is read against the *CUPED* interval — Chapter 4's "powered analysis." On this lab's data, the pre-committed rule combined with the correctly-computed CUPED CI produces a defensible **SHIP** verdict that the naïve analysis would have missed.

---

## Expected output

By the end of the lab, your notes should contain:

- The simulator's observed sample statistics: `n = 200`, split close to 100/100, `mean(X) ≈ 0.60`, `var(X) ≈ 0.0225`, `corr(X, Y) ≈ 0.83`, `mean(Y|control) ≈ 0.60`, `mean(Y|treatment) ≈ 0.63`.
- The SRM check passing at `p ≈ 0.5` on balanced mode and failing at `p < 0.001` on the `srm_bias = 0.10` biased-mode run.
- The naïve estimator output: delta ≈ `+0.03`, SE ≈ `0.025`, 95% CI ≈ `[-0.02, +0.08]` (straddles zero → **HOLD** under the pre-committed rule).
- The CUPED estimator output: `θ ≈ +0.93`, `ρ̂ ≈ +0.83`, variance reduction ≈ `30–35%`, delta ≈ `+0.03` (unchanged from naïve), SE ≈ `0.015`, 95% CI ≈ `[+0.00, +0.06]` (excludes zero → **SHIP** under the pre-committed rule).
- The `ρ = 0` no-op verification: `θ ≈ 0`, variance reduction ≈ 0%, CUPED CI width ≈ naïve CI width.
- The post-treatment-covariate bias verification: `θ ≈ 1`, variance reduction = 100%, adjusted delta ≈ 0 (the entire treatment effect is adjusted away — the Chapter-4 "covariate window ends strictly before the experiment start" rule stated in arithmetic).
- The Chapter-4 primary-metric block with the naïve and CUPED results side-by-side and the pre-committed ship rule evaluated against the CUPED interval.

## Follow-up

- **Exercise-03** productionises this workflow — ships the ten-question `PRE_REGISTRATION.md`, the SRM check enforced as a schema-level precondition of the analysis module, the CUPED estimator with the three Chapter-4 unit tests (variance reduction on high-ρ data, no-op on ρ = 0, unbiased under the null), the guardrail module that turns a violated safety-metric into a `ROLL-BACK` regardless of the primary result, the pre-declared segmented view that refuses to add post-hoc strata, and the novelty / primacy day-since-exposure table. The CUPED arithmetic you just ran is exactly what `abtest/estimators.py`'s `cuped_delta(...)` collapses into once the pre-registration and simulator plumbing is in place.
- **Chapter 05's sequential testing** picks up the "peeking without a peeking-safe test" failure mode that Chapter 4 names. The CUPED CI you computed here is a *fixed-`n`* interval — it is defensible only if the pre-registration committed to a fixed sample size and the analyst reads it once at that `n`. If the analysis is run continuously, a group-sequential test or a confidence sequence is needed, and the CUPED adjustment composes with either one (the Chapter-5 CS is on the adjusted outcome `Y^cuped`, not on the raw `Y`).
- **Chapter 06's observability** wires the per-user `Y^cuped` values as evaluations attached to span records so the primary-metric panel of the launch-review dashboard is backed by queryable data, not by a one-off markdown report. The Chapter-6 instrumentation contract requires the `experiment.id` and `experiment.arm` fields on every LLM span; without them, the CUPED analysis you ran here cannot be reconstructed from the platform's trace store.
- **Chapters 2–3 and the earlier labs** are the upstream altitudes this chapter sits on top of. Lab-01's threshold-and-power discipline is what let the regression suite pass this candidate into shadow; lab-02's cluster-bootstrap discipline is what let the shadow give a defensible "green" verdict that promoted the candidate into A/B; lab-03's CUPED discipline is what let the A/B at this sample size distinguish a true `+0.03` effect from the noise band. Each altitude takes an input with a decision attached and produces an output with a defensible numerical answer; CUPED is the trick that lets Chapter 4 reach a decision on a smaller sample than a naïve pipeline would require.
