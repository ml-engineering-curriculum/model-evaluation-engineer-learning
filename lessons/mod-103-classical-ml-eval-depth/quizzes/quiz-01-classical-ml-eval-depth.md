# Quiz 01 — Classical ML Evaluation Depth: Calibration, Slicing, and Fairness

**Module:** mod-103-classical-ml-eval-depth
**Format:** 12 multiple-choice questions, one correct answer each.
**Estimated effort:** 25 minutes.
**Covers:** chapters 01–07 of this module.
**How to use:** work through the questions without referring back to the chapters; then compare with the answer key at the bottom. Each explanation cites the chapter you should re-read if you missed the question.

---

## 1. A classifier scores 0.92 accuracy on the aggregate test set. Per-slice numbers show 0.98 on the 90%-of-traffic majority slice and 0.55 on a 2%-of-traffic enterprise slice. Which of the following is the chapter-01 reading?

A. The aggregate is the right summary; the enterprise slice is small enough to be sampling noise.
B. "Averaged over traffic" is the wrong average when the per-unit cost of failure is uneven — rare-slice failure is masked by the majority slice, and the per-slice report exists specifically to surface it.
C. The aggregate is fine; drop the 2% slice as an outlier and re-report.
D. Aggregate accuracy must be weighted by slice precision, not slice size.

---

## 2. Model A beats Model B on every language slice but loses on the aggregate "accuracy averaged across all items." What does chapter 01 tell you to do?

A. Nothing — the aggregate is the shipping number; per-slice results are noise.
B. Drop slices with small `n` until the aggregate agrees with the slice-level story, then re-report.
C. Stop and explain before shipping the aggregate as the headline — report the paradox, show per-slice metric plus a slice-weight column, and let the decision-maker pick the population they care about.
D. Switch the comparison to F1 and re-run; Simpson's paradox never survives a metric switch.

---

## 3. A reliability diagram shows all bin points on the identity line and a score histogram that concentrates 92% of items in the `[0.95, 1.0]` bin with only a handful in each other bin. What is chapter 02's warning about the ECE this plot produces?

A. The ECE will overstate miscalibration because the fixed-width bins compress fine-grained error.
B. The ECE will understate miscalibration because the one dense bin dominates the weighted average and the thin bins — whose per-bin averages are dominated by sampling noise — barely contribute. Report the score histogram alongside, and prefer adaptive (quantile) binning.
C. The histogram is irrelevant once the reliability points are on the diagonal.
D. The ECE will be exactly correct because every bin hits the identity line.

---

## 4. Chapter 02 argues classifier families are miscalibrated in shape-specific ways by default. Which of the following is NOT one of the shapes it names?

A. Naive Bayes — overconfident because the independence assumption compounds evidence.
B. Random forests — sigmoid-miscalibrated, scores pushed toward the middle.
C. Modern deep nets with cross-entropy — overconfident at the extremes (Guo et al. 2017).
D. Logistic regression — biased toward the majority class even on the training distribution.

---

## 5. You have a deep neural net trained with cross-entropy and ~800 items in a fresh calibration split. Which recalibrator is chapter 03's first-pass default, and why?

A. Isotonic regression — nonparametric and handles any shape.
B. Platt scaling — two parameters, cheap, won't overfit.
C. Temperature scaling — one scalar fit on the logits, preserves the argmax (so accuracy is invariant by construction), and captures the uniform overconfidence typical of deep nets.
D. No calibrator is needed; the argmax is what matters.

---

## 6. A teammate fits an isotonic calibrator on a small calibration set of 300 items. Chapter 03's warning?

A. Fine — isotonic is nonparametric and has no overfit concerns.
B. Fit a second isotonic on the test set and average the two for stability.
C. Isotonic's nonparametric flexibility is a liability at small `n` — below ~1000 items the staircase overfits, and the mapping often collapses to a small number of distinct output values that cause problems downstream. Prefer Platt in this regime.
D. Isotonic is forbidden on non-SVM models.

---

## 7. For a well-calibrated binary classifier with `c_TP = c_TN = 0`, chapter 04's Bayes-optimal threshold under cost ratio `c_FN / c_FP = 4` is:

A. 0.5 — always, regardless of cost ratio.
B. 0.8 — larger costs on false negatives push the threshold up.
C. 0.2 — `t* = c_FP / (c_FP + c_FN) = 1 / (1 + 4)`.
D. Undefined — Bayes-optimal thresholds require full joint cost matrices including TP and TN costs.

---

## 8. A model-card review shows an operating point reported as "we picked the threshold that maximized AUC." What's the chapter-04 verdict?

A. Acceptable — maximizing AUC is a reasonable discrimination-driven choice.
B. AUC is threshold-free (invariant to `t`). "Picking the threshold that maximized AUC" is picking no threshold at all; the operating point was never actually chosen.
C. Acceptable only if the model is calibrated.
D. Acceptable only if Precision-Recall AUC was meant.

---

## 9. Chapter 05 organizes the standard fairness definitions by what each one fixes and what it compares across groups. Which of the following pairings is correct?

A. Equalized odds fixes `Ŷ = 1` and compares `P(Y = 1 | Ŷ = 1)` across groups.
B. Equalized odds fixes `Y` (both values) and compares `P(Ŷ = 1 | Y = y)` across groups — equal TPR and equal FPR by group.
C. Demographic parity fixes `Y = 1` and compares TPR across groups.
D. Equal opportunity fixes nothing and compares selection rates.

---

## 10. A classifier satisfies predictive parity across race (equal PPV) but has materially different FPR across race. A reviewer asks why the two cannot both be satisfied. What does chapter 06 say?

A. The model is bugged; retrain with a per-group loss.
B. Chouldechova (2017) proved that when base rates differ across groups, a classifier cannot simultaneously satisfy predictive parity, equal FPR, and equal FNR except in the trivial cases (perfect classifier or identical base rates). The trade-off is a theorem about joint conditional probabilities, not a modelling failure — name the primary metric, report the others as evidence, and document the policy choice.
C. Fairlearn's `ThresholdOptimizer` resolves this automatically.
D. Mitigation on the training data always removes the trade-off.

---

## 11. You compare two ranking models on a search benchmark with graded relevance labels 0–4, 2000 queries, ~50 candidates per query. Chapter 07 says the bootstrap unit for the CI on NDCG@10 is:

A. Items — each `(query, candidate)` row is exchangeable.
B. Queries — resample queries with replacement; items within a query are not exchangeable, so item-level bootstrap reports the wrong CI.
C. The top-10 items only, since NDCG@10 ignores the tail.
D. Candidate-pool items, stratified by relevance grade.

---

## 12. A regression model's test-set MAPE is 12%. A colleague wants to use it as the shipping headline. Which chapter-07 concern is the most load-bearing before you agree?

A. MAPE on the aggregate is always misleading; always ship RMSE instead.
B. MAPE systematically prefers models that under-predict on right-skewed targets, and it blows up for items with `y` near zero — a single small-`y` item can dominate the metric. Check the `y` distribution, filter or switch to sMAPE for near-zero items, and pair MAPE with RMSE or MAE so the error-distribution shape is visible.
C. 12% MAPE is below any production threshold; no further checks needed.
D. R² must always replace MAPE in production reports.

---

## Answer key

| Q | Answer | Why |
|---|---|---|
| 1 | B | Chapter 01's rare-slice masking: a catastrophic failure on a 2% slice can hide in a 92% aggregate when the aggregate is traffic-weighted. "Averaged over traffic is the wrong average when the per-unit cost of failure is uneven." The per-slice report is the first defense. |
| 2 | C | Chapter 01's Simpson's-paradox section: when the aggregate direction contradicts the per-slice direction, stop and explain. Recompute the aggregate weighted by production traffic, report per-slice metric with a slice-weight column, and let the decision-maker pick the population. Dropping slices until the aggregate agrees is explicitly called out as dishonest. |
| 3 | B | Chapter 02's fixed-width-vs-adaptive discussion: with an overconfident model, 90%+ of scores pile into one bin; ECE is dominated by that bin (easy to hit) while thin bins' sampling noise gets small weights. The reliability diagram looks fine but masks bin-density imbalance. Always publish the score histogram; prefer adaptive (quantile) binning for the scalar. |
| 4 | D | Chapter 02's shape catalog names Naive Bayes (overconfident), random forests (sigmoid-miscalibrated), SVMs (margin, not probability), boosted trees (slightly under-confident at extremes), and modern deep nets (overconfident). Logistic regression with maximum likelihood is actually described as *well-calibrated on the training distribution*; it drifts out-of-distribution. "Biased toward the majority class" is not the named shape. |
| 5 | C | Chapter 03's defaults: "Deep neural net, cross-entropy loss → Temperature scaling, first try." The argmax-preservation property (accuracy invariant by construction) and the single-parameter fit matching the uniform overconfidence of deep nets are the specific reasons. |
| 6 | C | Chapter 03's "when isotonic fails": isotonic is nonparametric and overfits on small calibration sets — the rule of thumb is to prefer Platt below ~1000 items. The piecewise-constant mapping also collapses probabilities to a small number of distinct values, which causes downstream problems for threshold search. |
| 7 | C | Chapter 04's closed form: `t* = c_FP / (c_FP + c_FN)` when `c_TP = c_TN = 0`. With `c_FN = 4 · c_FP`, `t* = 1 / 5 = 0.2`. This holds only for well-calibrated classifiers — the chapter notes that without calibration the closed form is meaningless, which is why Chapters 2–3 come first. |
| 8 | B | Chapter 04's common-failures list calls this out explicitly: AUC is threshold-free. "If someone reports 'we picked the operating point that maximized AUC,' they picked no threshold at all — AUC is invariant to `t`." The operating point is a decision; AUC cannot make it. |
| 9 | B | Chapter 05's three-by-three table: demographic parity fixes nothing and compares `P(Ŷ = 1)`; equalized odds fixes `Y` and compares `P(Ŷ = 1 | Y = y)` for each `y` (equal TPR and FPR); equal opportunity fixes `Y = 1` and compares TPR; predictive parity fixes `Ŷ = 1` and compares `P(Y = 1 | Ŷ = 1)`. |
| 10 | B | Chapter 06's framing: Chouldechova's impossibility result is arithmetic — unequal base rates force a choice among predictive parity, equal FPR, and equal FNR. The eval engineer's job is to name the primary metric in writing, report the others as evidence, and have a policy owner accountable for the trade-off. Retraining, in-processing mitigation, or model swaps reduce the magnitude of the disparities but do not eliminate the trade-off. |
| 11 | B | Chapter 07's ranking-bootstrap note: "Query-level bootstrap (resample queries with replacement) is the correct resampling scheme. Item-level bootstrap is wrong; items within a query are not exchangeable." |
| 12 | B | Chapter 07's MAPE caveats: asymmetric (penalizes under-prediction less than over-prediction given the same absolute error, on right-skewed `y`), blows up as `y → 0`, and almost always should be paired with another metric. Switching to sMAPE helps with the near-zero problem but does not fix the asymmetry fully; RMSE/MAE pairing exposes the error-distribution shape. |

---

## Scoring guide

- **11–12 correct.** You have internalized the module. Move on to the exercises and start building the artifacts.
- **8–10 correct.** Re-read the chapters flagged by your wrong answers before starting the paired exercises.
- **≤ 7 correct.** Work through the chapters again linearly; chapters 05–06 are hard to apply if the per-slice discipline from Chapter 1 and the calibration machinery from Chapters 2–3 are shaky.
