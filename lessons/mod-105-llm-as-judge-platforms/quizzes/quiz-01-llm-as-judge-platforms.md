# Quiz 01 — LLM-as-Judge Platforms: Rubrics, Bias Controls, and Calibration to Humans

**Module:** mod-105-llm-as-judge-platforms
**Format:** 12 multiple-choice questions, one correct answer each.
**Estimated effort:** 25 minutes.
**Covers:** chapters 01–07 of this module.
**How to use:** work through the questions without referring back to the chapters; then compare with the answer key at the bottom. Each explanation cites the chapter you should re-read if you missed the question.

---

## 1. Chapter 01 frames LLM-as-judge as filling a gap the harnesses from mod-104 cannot. Which of the following best characterises that gap, and the two measurement modes the chapter uses to fill it?

A. Harness-scored benchmarks measure log-likelihood or reference-string match; absolute (per-item rubric score) and pairwise (per-pair winner, aggregated by a rating model) are the two modes a judge operates in.
B. Harness-scored benchmarks cannot run on chat-tuned models; absolute mode fixes that by applying the chat template, and pairwise mode fixes it by comparing two chat-tuned models directly.
C. Harness-scored benchmarks lack confidence intervals; absolute mode adds a bootstrap and pairwise mode adds a Bradley-Terry fit to produce them.
D. Harness-scored benchmarks measure only accuracy; absolute mode adds a continuous 1–10 scale and pairwise mode adds a tie option so the metric is more fine-grained.

---

## 2. Chapter 01 lays out an absolute-vs-pairwise trade-off. Which pair of claims is consistent with the chapter?

A. Absolute mode is more robust to rubric ambiguity; pairwise mode is better at per-item alerting.
B. Pairwise mode is more sensitive to rubric drift; absolute mode is better at ranking many systems.
C. Absolute mode is more sensitive to rubric drift and the judge's internal calibration but produces per-item numbers you can slice and alert on; pairwise mode is more robust to rubric ambiguity but gives up per-item interpretability and inherits position bias.
D. Pairwise mode is strictly better than absolute mode for all production stacks because small biases cancel across many comparisons.

---

## 3. You are writing an absolute rubric for a customer-support task. Which of the following best follows Chapter 02's six rules?

A. "Rate this reply from 1 to 10 for how impressive it is. Think through the answer and then output a single integer."
B. A 4-point anchored scale where each anchor describes *properties of the response* (e.g., "4 — covers the reference's key points, adds no unsupported claims"), the three criteria are stated explicitly, the reference is included in the prompt, the judge is asked to reason in 1–3 sentences first, and the verdict is emitted on a bounded `Final score: <1-4>` line.
C. The same 4-point scale, but with the reference withheld so the judge is not biased by it, and with the verdict asked for on the *first* line so it is easy to parse before the chain-of-thought runs long.
D. A 10-point scale where every point gets a one-word label ("good," "great," "bad," "terrible," ...) so there is enough resolution to detect small quality differences, and the parser falls back to a middle score when the judge refuses to output a number.

---

## 4. Chapter 02 argues against unanchored numeric scales wider than about 5 points. The specific failure mode the chapter attributes to them is:

A. Parsing — wider scales produce more parse failures because the judge is more likely to output a decimal.
B. Latency — the judge spends more tokens hedging on wider scales.
C. Inter-rater reliability — judges (and humans) use wider unanchored scales inconsistently, so κ against humans will be low for a reason that has nothing to do with judge quality; the small-ordinal sweet spot buys resolution without exceeding the raters' discriminating capacity.
D. Legal — wider scales are harder to defend in compliance review because the anchors are vaguer.

---

## 5. Chapter 03 names two pairwise-only failure modes that do not appear in absolute rubrics. Which pair are they, and what are the rubric-side mitigations?

A. Position bias and length bias — fixed respectively by swap-and-average aggregation and by length-normalised scoring.
B. Superficial tie-breaking (the judge falls back on style or length when responses are close) and comparison drift (the judge evaluates style rather than content when A and B differ dramatically in format) — mitigated respectively by offering a real tie option with priority-ordered criteria and an anti-length line, and by stating in the rubric that format is not a criterion unless it is explicitly listed.
C. Self-preference and refusal bias — fixed by swapping to a judge from a different model family.
D. Parse failure and verbosity — fixed by forcing the judge to emit the verdict on the first line, before any reasoning.

---

## 6. A teammate's pairwise rubric labels the two responses as "Reference response" and "Candidate response" and names the models in the prompt ("Compare GPT-4's response to Llama-3's response"). Chapter 03's reading of this setup is that:

A. Named labels help the judge produce a more informed verdict and are good practice for any rubric that compares a baseline to a candidate.
B. Model identity gives the judge useful calibration information and should be preserved; the asymmetric labels do not matter because swap-and-average will undo them.
C. The asymmetric labels ("Reference" / "Candidate") push the judge toward the reference through anchor-word priming, and naming the models invites the judge's priors on each model to contaminate the verdict (a path self-preference bias takes); use neutral symmetric labels ("Response A" / "Response B") and strip model identity from what the judge sees. Swap-and-average does not fully undo asymmetric labels.
D. Only the model naming is a problem; the "Reference / Candidate" labels are fine because they describe the item's role in the comparison.

---

## 7. Chapter 04 specifies swap-and-average with ternary verdicts. What does the chapter prescribe when the judge returns `A` for `(A, B)` and `A` for `(B, A)` (i.e., both orders prefer whichever response is shown first)?

A. Treat it as a confirmed win for A, since the judge "preferred A twice."
B. Treat it as a confirmed win for B, since the judge's second verdict (when B was shown first) was actually for B in the original labelling.
C. Collapse to `tie` and count the pair in the swap-inconsistency rate; after relabelling the second verdict back to the original A/B labels, the two verdicts disagree, which means the judge does not have a stable preference on this pair.
D. Drop the pair from the aggregate entirely without logging it.

---

## 8. You run an absolute rubric over a 500-item eval set and find Pearson correlation `r = 0.45` between response length and the judge's score. Chapter 04's prescribed response is:

A. Report the raw score; `r = 0.45` is below the 0.6 threshold the chapter sets for a "problem."
B. Treat it as a length-bias problem (the chapter flags |r| > ~0.3 as a bias indicator) and both mitigate at the rubric side (an explicit "do not prefer a longer response merely because it is longer" line) and report length-conditional / length-adjusted scores; publishing the raw and the length-controlled numbers alongside each other makes the gap measurable.
C. Swap the judge to one from a different model family; length bias is a family-level trait and the fix is upstream of the aggregator.
D. Drop all responses outside the median length bucket and re-score only the length-uniform subset.

---

## 9. Chapter 05 is specific about the order of work in a judge-vs-human calibration study. Which of the following is the chapter's prescription?

A. Judge labels are produced first, then shown to each annotator as a "reference" to speed up labelling; final human labels are the annotator's pick after seeing the judge.
B. Both are collected in parallel to save calendar time; a human-first discipline is optional on low-stakes studies.
C. Human labels are collected first, by at least two independent annotators following the same written rubric the judge will use, with a pre-registered adjudication rule; judge labels are produced with the same configuration that will run in production and are *not* rerun to "improve" agreement after the human labels are seen.
D. One annotator plus the judge is sufficient if the annotator is a domain expert, and the adjudication rule can be decided after disagreements are known so it fits the data.

---

## 10. You calibrate a judge on an ordinal 1–4 rubric. Inter-annotator weighted κ is 0.58. Judge-vs-adjudicated-human weighted κ is 0.55, 95% bootstrap CI `[0.47, 0.62]`. The metric will be used for weekly regression alerting, not launch gating. Which of Chapter 05's five-check reading is correct?

A. Rework — 0.55 is below the 0.7 shipping threshold and below the "substantial agreement" band from Landis–Koch.
B. Ship as-is, because 0.55 is substantially above 0.4 and the CI does not cross zero.
C. Judge κ is within 0.1 of human-human κ (0.58), so the judge is near the human ceiling on this rubric. Combined with a regression-alerting threshold around κ ≥ 0.5 and the confusion matrix read / bias-control / re-measurement plan, this is "ship" (for alerting) under the five-check list — but it would not be "ship" for launch gating, where the threshold is κ ≥ 0.7.
D. Rework, because judge κ should always exceed human-human κ by at least 0.1 to justify replacing a human rater.

---

## 11. Chapter 06 discusses confidence intervals on Bradley-Terry ratings. Why does the chapter require a *cluster bootstrap* (resample by prompt or by judge) rather than a resample-matches-independently bootstrap?

A. Resampling matches independently is faster but numerically unstable at large scale; cluster-bootstrap converges more reliably.
B. Cluster bootstrap is a scikit-learn default and matches the published Chatbot Arena pipeline for compatibility reasons.
C. Match outcomes are not independent — the same judge grades many pairs, and the same prompt appears in many pairs — so a per-match bootstrap assumes independence that is not there and produces optimistically narrow CIs; a per-prompt (or per-judge) cluster bootstrap respects the clustering and gives honest CIs.
D. Cluster bootstrap is required by the Bradley-Terry likelihood; a per-match bootstrap is not a valid resampling scheme for logistic regression.

---

## 12. Chapter 06 names the ceiling on an arena's ranking quality. Which of the following is the chapter's framing, and what does it imply for a team whose leaderboard ranking disagrees with their intuition on a specific system pair?

A. Rating-model fit quality is the ceiling; a misranked pair suggests Bradley-Terry failed to converge and should be refit with a tighter regulariser.
B. Judge accuracy is the ceiling — if the underlying judge has 75% per-pair accuracy, no rating model aggregates away the remaining 25% error; a misranked pair is more often "the judge is systematically wrong on this pair type" than "the aggregator is broken," and the fix is at the judge or rubric level (Chapters 02/03/05), not the fitter.
C. Match volume is the ceiling; a misranked pair means more matches are needed and the CIs will close the gap.
D. Tie convention is the ceiling; switching from half-wins to the Davidson tie model will fix the misranking.

---

## 13. Chapter 07 lays out a tiered judge decision. You have a daily 10,000-item regression eval, a rubric that calibrated to κ = 0.72 under a hosted frontier judge (tier 1) and κ = 0.68 under a dedicated trained judge (tier 3), and a difficulty signal that flags ~25% of items as "hard." The chapter's recommended configuration is approximately:

A. Stay on all-tier-1; a 0.04 κ gap is large enough that cost savings from tier 3 are not defensible.
B. Switch everything to tier 3 immediately; 0.68 is close enough to 0.72 that the per-run cost savings are the dominant consideration.
C. Tuned routing — tier 3 as the default, tier 1 as the escalation for the ~25% items the difficulty signal flags as hard — with a documented recalibration cadence against a fixed anchor set and a drift register per tier. The cost model should report all-tier-1, all-tier-3, and tuned-routing under the same bias controls, with κ (vs. humans) and cost per item for each; the routing scenario captures most of the κ while cutting cost materially.
D. Panel-of-three (two hosted frontier judges plus a human-review queue on disagreements) for every item; panel judging always dominates single-judge configurations on κ.

---

## Answer key

| Q | Answer | Why |
|---|---|---|
| 1 | A | Chapter 01's opening: "most of what those harnesses score is a log-likelihood over a fixed continuation or a normalized string match against a reference. That works for MMLU and GSM8K. It stops working the moment the eval question is 'did the assistant write a good summary.'" The two modes are introduced as "Absolute (single-answer) scoring" (per-item score, mean/fraction aggregate) and "Pairwise (preference) scoring" (per-pair winner, Bradley-Terry / ELO aggregate). B/C/D misdescribe the gap or the modes. |
| 2 | C | Chapter 01's absolute-vs-pairwise bullets: "Absolute scoring gives you a per-item, per-system number that you can slice, alert on, and diff. It is more sensitive to *rubric drift* and to the judge's absolute calibration." "Pairwise scoring is more robust to rubric ambiguity … In exchange it gives up per-item interpretability … and inherits its own systematic bias — position bias — that absolute scoring does not have." The chapter also says "neither mode is universally better," ruling out D. |
| 3 | B | Chapter 02's six rules: distinct anchors describing *properties of the response*, explicit criteria, reference-in-prompt where available, CoT-before-verdict, bounded parseable output. The concrete rubric at the end of the chapter instantiates exactly the shape in B. A violates rules 1–4 (unanchored, reaction-based, no criteria, no reference). C violates rule 5 ("ask for reasoning before the verdict") and rule 4 (reference included). D violates rule 1 (indistinguishable one-word labels), the scoring-shape guidance ("Avoid: unanchored numeric scales wider than about 5 points"), and the parsing discipline ("fail loudly … do not silently coerce to a default"). |
| 4 | C | Chapter 02's shape-selection section: "Anything wider than about 5 categories starts to lose inter-rater reliability without buying you real resolution." And later: "The judge will use them inconsistently, humans will use them differently from the judge, and κ against humans will be low for a reason that has nothing to do with judge quality." The small-ordinal 3–5-category sweet spot is explicitly named. |
| 5 | B | Chapter 03's "Pairwise-only failure modes" section names exactly two: *superficial tie-breaking* (mitigated by explicit tie option, priority-ordered criteria, and the anti-length line) and *comparison drift on very different responses* (mitigated by stating that format is not a criterion unless explicitly listed). A names bias categories that apply to pairwise but are the subject of Chapter 04 (aggregation-side), not Chapter 03 (rubric-side). C and D are not what Chapter 03 names. |
| 6 | C | Chapter 03's "Position bias is a rubric-design concern, not just an aggregation concern" section: "'The reference response' and 'the candidate response' biases the judge toward the reference through the anchor word. Neutral is better." And: "If a rubric says 'Compare GPT-4's response to Llama-3's response,' the judge's priors on the two models will contaminate the verdict — this is one of the paths self-preference bias takes." The chapter is explicit that swap-and-average does not fully undo asymmetric labels. |
| 7 | C | Chapter 04's swap-and-average snippet: `v2` is the verdict in the swapped order, and `v2_normalised = {"A": "B", "B": "A", "tie": "tie"}[v2]` relabels it back to the original A/B identity. In the question, `(A, B)` returned `A` and `(B, A)` returned `A`; the second `A` relabels to `B`, so `v1 = "A"` and `v2_normalised = "B"` disagree. The chapter's prescription: "the inconsistency case … is collapsed to `tie`. This is the correct move: the judge does not have a stable preference on this pair, so the pair carries no ranking signal." The chapter also calls the inconsistency rate itself a first-class metric. |
| 8 | B | Chapter 04's length-bias section: "Compute the correlation between response length and judge score across your eval set. If the correlation is high (Pearson |r| > ~0.3), you have a length-bias problem." The two mitigations the chapter names are rubric-side (the anti-length line) and aggregation-side (bucketing by length or regressing out length, and reporting raw alongside length-controlled), and the chapter is explicit that "the gap between them is the measurement of how much length is doing the work." A misreads the threshold; C and D are not the chapter's prescribed response. |
| 9 | C | Chapter 05's "Human labels come first" section is categorical: "The order is not negotiable. Humans label the items *before* seeing judge scores. If humans see the judge's verdict first, their labels drift toward the judge's — this is the standard anchoring effect in annotation, and it silently inflates the agreement number." The chapter also specifies "at least two independent annotators … a pre-registered adjudication rule" and (in "The ship decision" discussion and the acceptance criteria of exercise-03) explicitly forbids rerunning the judge against the same validation set to improve κ. |
| 10 | C | Chapter 05's five-check list: (1) threshold depends on stakes — "Regression-alerting dashboards can ship at κ ≥ 0.5; launch-gating metrics need κ ≥ 0.7"; (2) "Is judge-human agreement within 0.1 of human-human agreement on the same rubric?" — here judge κ 0.55 vs. human-human κ 0.58 is within 0.1, meaning the judge is "measuring the ceiling" of what humans themselves achieve. The chapter explicitly says "asking for κ ≥ 0.7 makes no sense" when humans don't reach it. Assuming the remaining three checks (confusion-matrix read, Chapter 4 bias controls applied, re-measurement cadence documented) are also green, this is "ship" for the regression-alerting use case. A ignores both the stakes and the human-human ceiling. D is a fabricated rule the chapter does not state. |
| 11 | C | Chapter 06's "Statistical properties" section: "Parametric CIs from the Bradley-Terry likelihood are optimistic because match outcomes are not independent (same judge on many pairs, same prompt across many pairs). Use a cluster bootstrap — resample by judge, by prompt, or by day — and refit." The chapter also notes "this alone can be a 2× effect on CI width" (reinforced in the exercise-04 starter guidance). A, B, D are not reasons the chapter gives. |
| 12 | B | Chapter 06's "Judge quality upper-bounds arena quality": "If the underlying judge (human or LLM) has 75% accuracy on the pairwise task, no rating model can do better than the ranking implied by 75%-accurate outcomes. Chapter 5's judge-calibration exercise is the ceiling; the rating model just aggregates efficiently under that ceiling. This is why 'the arena's ranking is wrong on this pair' is often actually 'the judge is systematically wrong on this pair type,' and the fix is at the judge or rubric level, not the aggregator." A, C, D invert the attribution. |
| 13 | C | Chapter 07's routing section names three patterns — fixed-tier, difficulty-based escalation, panel — and its worked cost example routes "tier 3 by default, tier 1 as the escalation for the ~25% items the difficulty signal flags as hard." The chapter frames this as the pattern that "captures most of the cost savings while preserving frontier-tier accuracy on the hard items." The "What to actually pick" section adds: pin versions where possible, run a recalibration cadence on a fixed anchor set, maintain a drift register per tier. A over-weights the κ gap (0.04 is within the chapter's "add a dedicated trained judge as the *primary* judge … Route to tier 1 as the escalation" recipe). B drops frontier entirely on hard items. D ("panel judging always dominates") is explicitly contradicted by the chapter's "Panel judging is generally not worth it for low-stakes evals; it is generally required for evals that gate a launch or a compliance decision." |

---

## Scoring guide

- **12–13 correct.** You have internalised the module. Move on to the exercises and labs and start building the artifacts.
- **9–11 correct.** Re-read the chapters flagged by your wrong answers before starting the paired exercises. The most common weak spots after a first reading are Chapter 04's swap relabelling arithmetic and Chapter 05's "within 0.1 of human-human κ" framing; both pay back a second pass.
- **≤ 8 correct.** Work through the chapters again linearly. Chapters 05–07 are hard to apply if the absolute-vs-pairwise split from Chapter 01 and the six-rules rubric discipline from Chapters 02–03 are shaky.
