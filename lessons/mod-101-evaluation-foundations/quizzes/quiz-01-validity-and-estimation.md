# Quiz 01 — Validity, Estimation, and Paired Comparison

**Module:** mod-101-evaluation-foundations
**Format:** 11 multiple-choice questions, one correct answer each.
**Estimated effort:** 25 minutes.
**Covers:** chapters 01–07 of this module.
**How to use:** work through the questions without referring back to the chapters; then compare with the answer key at the bottom. Each explanation cites the chapter you should re-read if you missed the question.

---

## 1. What two questions does every eval report implicitly claim to answer?

A. Precision and recall.
B. Validity (does the number mean what we say) and estimation (how sure are we of the number).
C. Reproducibility and interpretability.
D. Bias and variance of the scorer.

---

## 2. A frontier-model release reports a new state-of-the-art on MMLU with no decontamination discussion. According to the dominant-threat heuristic in chapter 02, which validity concern is most likely load-bearing?

A. Internal validity via decoding-parameter drift.
B. External validity via population narrowness.
C. Construct validity via contamination.
D. Statistical conclusion validity via insufficient power.

---

## 3. A team runs model A at `temperature=0` and model B at `temperature=0.7` on the same 500 prompts, then reports that B wins. Which validity frame is most directly threatened?

A. Construct validity — the metric does not match the construct.
B. Internal validity — the comparison confounds the model with the decoding regime.
C. External validity — the eval does not generalize to deployment traffic.
D. Statistical conclusion validity — the sample size is too small.

---

## 4. A new safety classifier correctly refuses on all 100 of 100 adversarial prompts. What does the textbook Wald 95% interval report, and why is that wrong?

A. `[0.95, 1.00]`; this is tight but acceptable at `n = 100`.
B. `[1.00, 1.00]` — a zero-width interval that claims perfect certainty, because the Wald normal approximation collapses at the boundary.
C. `[0.84, 1.00]` — the correct non-asymptotic interval.
D. The Wald interval is undefined for `X = n`.

---

## 5. Chapter 03 lists things the Wilson interval does **not** do. Which of the following is NOT one of them?

A. Correct for clustered sampling (same annotator rating all items).
B. Correct for stochastic-scorer noise.
C. Provide a CI on a difference of two paired proportions.
D. Stay inside `[0, 1]` even when `X = 0` or `X = n`.

---

## 6. You have paired per-item outcomes for models A and B on 500 prompts and want a CI on the win-rate margin `B − A`. Which procedure is correct?

A. Resample A and B independently with replacement; subtract the two bootstrap means.
B. Compute a Wilson CI on each marginal rate and check whether they overlap.
C. Draw a single resample of item indices and compute `T(B) − T(A)` on the paired outcomes at those indices; repeat and take percentiles.
D. Use the Wald interval on `p̂_B − p̂_A` directly.

---

## 7. A multi-turn-dialogue eval has 100 dialogues of 5 turns each. If you bootstrap by resampling individual turns instead of dialogues, what happens to the reported CI?

A. It is too wide, because within-dialogue correlation inflates variance.
B. It is correctly sized; turns are the atomic observation.
C. It is too narrow, because the effective sample size is closer to the number of dialogues, not the number of turns.
D. It is unbiased in width but biased in location.

---

## 8. Two classifiers are compared on a 500-item benchmark. They agree on 480 items and disagree on 20 (A-right/B-wrong on 4, B-right/A-wrong on 16). Which claim about McNemar's test on this data is correct?

A. The effective sample size for the test is 500.
B. The effective sample size for the test is 20; `b + c = 20` is small enough that the exact McNemar (binomial) p-value should be preferred over the `χ²` approximation.
C. McNemar is inappropriate; use a two-sample z-test on the marginal accuracies.
D. McNemar is inappropriate; use an unpaired bootstrap on A and B separately.

---

## 9. An LLM-judge preference study on 500 prompts returns "tie" on 350 of them. Using the sign test, what is the effective sample size and what does it imply?

A. `n_eff = 500`; the design is fully powered for most reasonable effects.
B. `n_eff = 150`; power to detect a 55/45 preference at 80% is well short of what a 55/45 claim would need (chapter 05 lists ~780 non-ties).
C. `n_eff = 350`; ties count as half-wins for both sides.
D. `n_eff = 0`; the sign test is undefined when ties are present.

---

## 10. An internal report on a model upgrade shows per-language results across 10 languages. Which of the following should be subjected to Benjamini–Hochberg correction?

A. The 10 per-language paired p-values, as a single family.
B. The pre-registered primary test on overall accuracy.
C. The reported median latency across the eval.
D. The 95% confidence interval on overall accuracy.

---

## 11. You have 60 seconds to review a model-card eval section. Chapter 07 recommends three questions. Which triple does it name?

A. What is the training data? What is the model size? What is the license?
B. What is the CI on the headline number? What is the family and was it corrected? What is the contamination story?
C. What is the loss function? What is the random seed? What is the hardware?
D. What is the inter-annotator agreement? What is the judge model? What is the deployment surface?

---

## Answer key

| Q | Answer | Why |
|---|---|---|
| 1 | B | Chapter 01 frames every eval around the validity question ("does the number mean what we say") and the estimation question ("how sure are we of the number"); everything else in the module is machinery for answering those two. |
| 2 | C | Chapter 02's heuristic table marks "public LLM benchmark on a frontier model" as dominated by construct validity via contamination — assume leakage until proven otherwise. |
| 3 | B | Chapter 02 lists decoding-parameter drift as a canonical internal-validity threat: the difference now measures the decoding regime as much as the model. |
| 4 | B | Chapter 03 shows Wald collapses to `[1.0, 1.0]` on `X = n` — a structural failure of the normal approximation at the boundary, not a rounding artifact. Wilson, by contrast, returns a proper interval such as `[0.963, 1.000]`. |
| 5 | D | Staying inside `[0, 1]` is in fact one of Wilson's key properties (chapter 03). The other three — clustering, scorer noise, paired differences — are the things chapter 03 explicitly says Wilson does *not* handle. |
| 6 | C | Chapter 04 states the paired bootstrap rule: draw one set of item indices and apply it to both A and B, keeping the pairing intact. Independent resampling destroys the pairing; marginal-CI overlap is a known wrong heuristic. |
| 7 | C | Chapter 04 lists this as the classic clustering gotcha: ignoring clusters inflates the effective N and shrinks the CI. Resampling at the cluster level (dialogues) widens the CI, correctly. |
| 8 | B | Chapter 05 is explicit: McNemar's effective N is the discordant count `b + c`, and the `χ²` approximation is unreliable when `b + c < 25` — prefer the exact (binomial) McNemar test. |
| 9 | B | Chapter 05 says the sign-test effective N is the non-tie count. Chapter 05 also lists the ~780 non-ties needed to power a true 55/45 preference at 80% power; 150 is far short. |
| 10 | A | Chapter 06: per-slice p-values across a pre-registered slice family are exactly the case BH is for. The pre-registered primary test is a separate hypothesis; latency is descriptive; a CI is not a test. |
| 11 | B | Chapter 07's "60-second review" names exactly those three questions and says they get you 80% of the value of a longer review. |

---

## Scoring guide

- **10–11 correct.** You have internalized the module. Move on to the exercises and start drafting reviews of real reports.
- **7–9 correct.** Re-read the chapters flagged by your wrong answers before starting exercise-05.
- **≤ 6 correct.** Work through the chapters again linearly; the material compounds and gaps in chapters 03–05 make chapters 06–07 hard to apply.
