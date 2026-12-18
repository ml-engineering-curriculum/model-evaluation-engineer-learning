# Quiz 01 — Human Evaluation: Annotator Workflows, Agreement, and Gold Sets

**Module:** mod-106-human-evaluation
**Format:** 12 multiple-choice questions, one correct answer each.
**Estimated effort:** 25 minutes.
**Covers:** chapters 01–07 of this module.
**How to use:** work through the questions without referring back to the chapters; then compare with the answer key at the bottom. Each explanation cites the chapter you should re-read if you missed the question.

---

## 1. Chapter 01 introduces gold / silver / pilot as three distinct kinds of label set. Which pairing of "label set" and "primary purpose" is consistent with the chapter?

A. Gold is for scale, silver is for diagnosis, pilot is for ground-truth labels in production.
B. Gold is a quality-control instrument whose correct labels come from careful adjudication; silver is pipeline-produced labels treated as ground truth for downstream use despite not clearing gold adjudication; pilot is a small iterated batch whose labels are typically not used, used instead to shake ambiguity out of the v0 guideline.
C. Pilot and gold are interchangeable — both are "high-confidence" sets differing only in size; silver is the throwaway training-only subset.
D. Gold, silver, and pilot are the same artifact at three points in time: pilot is week 1, silver is week 4, gold is week 12.

---

## 2. Chapter 02's "writing rules" include "no compound criteria in a single label." The specific failure mode the chapter attributes to compound criteria is:

A. Parsing — compound-criteria labels produce longer label strings that break the CSV exporter.
B. Latency — annotators spend more time per item on compound labels because they have to re-read the item.
C. Label distribution — when a label is defined as "A OR B OR C," annotators pick whichever criterion jumps out first for a given item, so the aggregate label rate reflects the ordering of criteria in the definition rather than the actual rate of any single failure; the fix is to split into separate questions and count each independently.
D. Legal — compound labels are harder to defend in compliance review.

---

## 3. You wrote a v0 guideline and ran a 50-item pilot with two annotators. You find 22 items where they disagree. Which of Chapter 03's prescribed moves is correct, and which is a named *non-goal* of the pilot-revision session?

A. Prescribed: sort items by per-item agreement and walk the top-disagreement items one at a time with the authors (and if possible, the annotators), deciding per item whether the current guideline unambiguously supports the correct label and either revising the guideline or treating the disagreement as a training issue; log every revision in a changelog. Non-goal: deciding "the task is intrinsically hard, so κ = 0.4 is fine" — the chapter names this as an escape-hatch way to skip the work.
B. Prescribed: average the two annotators' labels per item to produce a soft label, then move straight to a representative calibration round. Non-goal: changing the guideline between pilot and calibration.
C. Prescribed: drop the pilot labels, re-sample a fully representative set, and recompute agreement before touching the guideline. Non-goal: computing per-item agreement at all (the chapter deprecates per-item agreement in favor of an aggregate Fleiss' κ).
D. Prescribed: expand the guideline until every disagreement has a bespoke rule; do not retrain annotators (it biases them). Non-goal: pruning the taxonomy, since that would make per-item resolution worse.

---

## 4. Chapter 03 draws a sharp line between the pilot sample and the calibration sample. Which statement captures that distinction correctly?

A. Pilot and calibration both target a representative sample; the only difference is item count (pilot ~50, calibration ~300).
B. Pilot is drawn uniformly at random so the agreement number generalizes; calibration is edge-weighted so that the ship threshold is a worst-case guarantee.
C. Pilot is edge-weighted — drawn from tails, suspected-hard items, subgroups, with some easy anchors — because the purpose is to *find* failure modes; calibration is representative of the production distribution because the κ it reports is the number you will defend as "the agreement on this task" and that must reflect actual future work.
D. Pilot and calibration are the same sample reused in two rounds — the chapter frames them as the same 100 items labelled twice, with the second pass constituting the calibration.

---

## 5. Chapter 04 is categorical that reporting percent agreement without a chance-corrected statistic is misleading. The chapter's canonical illustration is a binary task with a 90/10 class skew where two random annotators would agree 82% of the time. In that scenario, κ would come out at approximately:

A. 0.82 — the chance-corrected statistic tracks the percent agreement linearly.
B. 0 — because observed agreement equals chance agreement on that skew, and κ = (p_o − p_e)/(1 − p_e) is 0 when p_o = p_e.
C. 0.5 — the midpoint between agreement and pure chance.
D. Negative — any skewed distribution produces negative κ by construction.

---

## 6. Your task has four raters per item on a 1–5 ordinal rubric, some raters skip items, and the label space is ordinal (adjacent-category disagreements should count less than two-step disagreements). Per Chapter 04's picker, which statistic and configuration is the correct default?

A. Fleiss' κ, since there are ≥3 raters and the labels are categorical; weighting is unnecessary at this rater count.
B. Cohen's κ with quadratic weights computed pairwise across every rater pair, then averaged — this gives you the ordinal weighting and handles multiple raters.
C. Krippendorff's α at the `ordinal` level of measurement — α handles varying raters per item and missing labels cleanly and encodes an ordinal distance function on the label space, where Fleiss' κ cannot do either.
D. Spearman's ρ, since the labels are ordinal and ρ is the only statistic in the picker that treats labels as ordered.

---

## 7. A teammate reports a two-annotator 1–5 ordinal rubric with an *unweighted* Cohen's κ only, no confusion matrix, no bootstrap CI. Per Chapter 04, which critique is the one the chapter raises?

A. Unweighted κ is the correct default on ordinal scales — the critique should be about the CI only.
B. Unweighted κ counts a (1, 5) disagreement and a (2, 3) disagreement as equally bad, which is wrong on an ordinal scale where "off by one" is near-agreeing and "off by four" is essentially disagreeing; weighted κ (quadratic by default) fixes this, and the chapter requires reporting both — alongside a bootstrap 95% CI — because the gap plus the confusion matrix is what tells a downstream reader whether disagreements are near-misses or far-misses.
C. On ordinal scales you should report Spearman's ρ in place of κ; weighted κ is a legacy artifact.
D. Weighted κ with quadratic weights is *always* lower than unweighted κ on the same data because it penalises distant disagreements more heavily, so weighted should be the sole reported statistic.

---

## 8. Chapter 05 frames the adjudication rate (the fraction of items that required adjudication) as a first-class health signal. Which triple of "signal → remediation" matches the chapter?

A. Any rising adjudication rate → always retrain the annotators; any falling rate → the guideline is improving.
B. Rising rate overall → likely annotator drift or a new item distribution (triggers a pool / distribution review); high rate on one *slice* → a guideline gap for that slice (triggers guideline revision for the slice); high rate isolated to one *annotator pair* → one annotator drifting relative to the pool (triggers individual review). A rate below ~5% often indicates annotators can see each other's labels — a tool-config bug to turn off.
C. The adjudication rate is a workload metric only; remediation is based on κ alone.
D. A high adjudication rate is always good — it means the system is catching disagreements; no remediation is needed above 40%.

---

## 9. Chapter 05 prescribes a specific gold-set rotation policy because gold items degrade in two ways. Which pair of degradation modes and matching remediations does the chapter name?

A. Memorization (annotators infer or remember the gold labels) → retire gold items after N impressions per annotator; and guideline drift (a gold item's "correct" label becomes ambiguous under a revised guideline) → force a full re-adjudication of the pool at each guideline major-version bump. A periodic fraction-rotated-per-period is the third component that keeps the pool fresh.
B. Attention fatigue and attention-check leakage; fix with a stricter time-per-item lower bound.
C. Label-space skew and judge contamination; fix with a weighted-κ reweighting of the gold accuracy metric.
D. Over-adjudication and under-adjudication; fix by raising / lowering the disagreement threshold at which items go to a third annotator.

---

## 10. Chapter 06 names four load-bearing UX decisions for a pairwise side-by-side comparison. Which of the following matches the chapter's prescription?

A. Fixed presentation order (A always left) so the data is consistent; binary verdict (no tie option) to force a decision; model names visible so annotators can calibrate against their priors; allow post-submit revision so annotators can correct mistakes.
B. Per-item randomized presentation (log the per-item assignment); ternary verdict (A / tie / B) as the default; blinded system identity (model names hidden); and no post-submit revision (flagging is a separate mechanism, not a re-vote).
C. Per-item randomized presentation, graded 5-point verdict for all tasks, model names visible only to the reviewer, and unrestricted revision.
D. The four decisions are equivalent to the four aggregation choices in mod-105 Chapter 4; the UX layer is not load-bearing.

---

## 11. Chapter 06 distinguishes attention checks from bot detection, noting that bot detection is "the harder cousin" and that an active arms race exists with LLM-mediated labelling (citing a documented prevalence on Prolific summarization tasks). Which statement is consistent with the chapter?

A. Attention-check accuracy failures should trigger an automated ban; routing to review only delays the fix.
B. Bot detection is a solved problem as of the chapter — platform-reputation filters alone are sufficient on every task type.
C. Attention checks target *inattentive humans*; bot detection targets scripted or LLM-mediated labelling. Detection primitives — time-per-item, response entropy on required free-text reasons, behavioral consistency, platform reputation — should route to a review queue, not to automated bans; the false-positive cost of a wrong ban is high in both platform reputation and pool retention.
D. Bot detection requires per-item biometric data and should therefore be skipped on any task subject to GDPR.

---

## 12. Chapter 07 presents the build-vs-buy decision as a weighting across nine axes and names data residency as "the failure mode that hurts the most." A team is scoping a HIPAA-covered labelling project on PHI-adjacent chat transcripts, expects 25k labels per week, needs κ ≥ 0.7 on a three-way categorical task, and must reach a first batch within two weeks. Which of the chapter's moves fits the decision procedure?

A. Pick the lowest per-label-sticker-price crowd platform; HIPAA concerns are a legal matter that does not affect the eval design.
B. Write the task requirements against the nine axes; eliminate modes that cannot meet hard constraints (a general crowd platform without a signed BAA is out on HIPAA grounds before any cost discussion); for the remaining modes estimate total cost of ownership including adjudication and management overhead, not just the per-label sticker price; pilot the top choice on actual task data (200 items) before committing. HIPAA-capable options typically require an enterprise tier whose price is real — factor it into the cost model before signing.
C. Default to in-house because HIPAA always requires it, and skip the cost model since there is no comparison to run.
D. Sign with the vendor whose marketing claims HIPAA compliance, then negotiate the BAA after launch; the chapter treats compliance verification as a post-launch step.

---

## Answer key

| Q | Answer | Why |
|---|---|---|
| 1 | B | Chapter 01's "The gold / silver / pilot vocabulary" section: gold is "a fixed, high-confidence set … used to measure ongoing annotator quality, detect drift, and estimate accuracy"; silver is "labels produced by the pipeline itself … treated as ground truth for downstream use even though they were not adjudicated to gold-set standards"; pilot is "a small (50–200 item) preliminary batch used to shake out ambiguity in the guidelines … Its purpose is to surface disagreements … and produce the first version of the guideline document that survives contact with real data." A, C, D invert these purposes. |
| 2 | C | Chapter 02's Rule 5 ("No compound criteria in a single label"): "When you compound criteria, the annotator picks the criterion that jumps out first and the label distribution reflects that ordering, not the actual rate of any single failure. Split, count each separately, aggregate downstream." A, B, D are not failure modes the chapter attributes to compound criteria. |
| 3 | A | Chapter 03's "pilot-revision session" prescribes the item-by-item walkthrough of the ranked-disagreement list with authors and (if possible) the annotators, the five numbered decision steps per item, and a changelog entry. Its "Non-goals of the session" are explicit: "Do not decide that 'the annotators need to try harder.' Do not decide that 'the task is intrinsically hard, so κ = 0.4 is fine.' Both are common escape hatches; both are ways to skip the work." B, C, D are not the chapter's procedure. |
| 4 | C | Chapter 03's "pilot round" section: "Draw the pilot items to *maximize your chance of finding edge cases*, not to be representative." "Pilot samples that are drawn uniformly at random miss edge cases in inverse proportion to how rare they are, which is exactly the wrong direction. You are trying to *find* the failure modes." And the calibration section: "The calibration set should be *representative of the production distribution*, not oversampled for edge cases. This is because the κ you report from it is the number you will defend to reviewers as 'the agreement on this task'; that number needs to reflect actual future work, not a stress test." A, B, D invert or collapse this distinction. |
| 5 | B | Chapter 04's opening on percent agreement vs. chance-corrected κ: a 90/10 binary distribution gives `p_e = 0.9 * 0.9 + 0.1 * 0.1 = 0.82`, and the chapter's κ formula `κ = (p_o - p_e) / (1 - p_e)` evaluates to 0 when p_o = p_e. The chapter's exact words: "which is why 82% observed agreement on a 90/10 skewed task produces κ = 0: you got exactly what chance would give you." A, C, D invert or misread the formula. |
| 6 | C | Chapter 04's picker table: for "≥ 3 raters, varying N per item OR missing labels, categorical" the chapter prescribes Krippendorff's α (nominal); for "≥ 3 raters, ordinal, possibly missing data" it prescribes Krippendorff's α (ordinal). The chapter is explicit that "Fleiss' κ has the *same* prevalence sensitivity as Cohen's κ and does *not* have a weighted variant"; α at the ordinal level is the right tool for this shape. A drops the ordinal distance and the missing-data handling; B is not the chapter's prescribed shape; D confuses rank correlation with inter-rater agreement. |
| 7 | B | Chapter 04's two complaints about unweighted κ on ordinal scales: "κ treats *all* disagreements as equally bad. On an ordinal scale where the labels are 1, 2, 3, 4, 5, a (1, 5) disagreement is much worse than a (2, 3) disagreement, but unweighted κ counts them the same. That is what weighted κ fixes." And the chapter's reporting discipline: "Reporting both is useful," plus "Bootstrap the CI on any reported κ." A, C, D contradict the chapter — specifically, D inverts the direction: "Weighted κ with quadratic weights is *always* at least as high as unweighted κ for the same data — the weighting is being generous to near-misses." |
| 8 | B | Chapter 05's "Adjudication rate as a health signal" section: "Overall — a rate rising over time on a stable guideline usually indicates annotator drift or new item distribution. Per slice — a high rate on one topic or one response format usually indicates a guideline gap for that slice. Per annotator pair — a high rate isolated to one pair suggests one annotator is drifting relative to the pool." And on the low end: "a rate below 5% either indicates a very well-specified task or annotators copying each other (which happens on some tools where labels are visible cross-annotator by default — a bad configuration; disable it)." A, C, D do not match the chapter's triple. |
| 9 | A | Chapter 05's "Sizing and rotating the gold set": "Gold items degrade in two ways: 1. Memorization. … 2. Guideline drift." The three rotation components are "Retire gold items after N impressions per annotator," "Rotate a fixed fraction of the pool per period," and "Force a full re-adjudication of the pool at each guideline major version bump." B, C, D name failure modes the chapter does not attribute to gold-set rotation. |
| 10 | B | Chapter 06's "four decisions in a pairwise UX" section: per-item randomization (logged), ternary verdict as the default, model identity hidden, and no post-submit revision (flagging is a separate mechanism). The chapter is explicit that "post-submission revision creates a systematic bias where later, more-tired sessions overwrite earlier, fresher judgments — and it interacts badly with attention checks." A, C, D contradict one or more of the four. |
| 11 | C | Chapter 06's "Bot detection" section distinguishes attention checks (inattentive humans) from bot detection (scripted or LLM-mediated labelling) and lists the four primitives (time-per-item bounds, response entropy on free-text, behavioral consistency, platform reputation). The "Common failure modes" section is explicit: "Every bot-detection or attention-check-failure signal should route to a review queue, not to an automated ban. The false-positive cost of a wrong ban is high in both platform reputation and pool retention." A inverts the routing; B overstates what the chapter claims; D fabricates a GDPR constraint the chapter does not state. |
| 12 | B | Chapter 07's decision procedure: "Write down the task requirements against the nine axes. Eliminate modes that cannot meet the hard constraints. For the remaining modes, estimate cost and latency to hit the required throughput … A total cost of ownership, not a per-label sticker price. Include tooling, review-queue time, and adjudication cost. … Pilot the top choice on the task's actual data." And "Data residency: the failure mode that hurts the most" names HIPAA explicitly: "Requires a signed Business Associate Agreement, not just a marketing claim," and warns that "the vendor's *default configuration* usually cannot [meet the constraint]; the vendor's *enterprise tier* can, at a price. Assume the price is real and factor it into the cost model before signing." A, C, D violate the chapter's decision procedure in different directions. |

---

## Scoring guide

- **11–12 correct.** You have internalised the module. Move on to the exercises and labs and start building the artifacts.
- **8–10 correct.** Re-read the chapters flagged by your wrong answers before starting the paired exercises. The most common weak spots after a first reading are Chapter 04's picker (statistic per labelling shape) and Chapter 05's three-signal → three-remediation mapping on adjudication rate; both pay back a second pass.
- **≤ 7 correct.** Work through the chapters again linearly. Chapters 05–07 are hard to apply if the gold / silver / pilot vocabulary from Chapter 01 and the five-section / seven-rule discipline from Chapter 02 are shaky.
