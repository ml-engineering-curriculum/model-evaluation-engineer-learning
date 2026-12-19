# Quiz 01 — Generative and Multimodal Evaluation: Code, Math, RAG, Vision

**Module:** mod-107-generative-and-multimodal-eval
**Format:** 12 multiple-choice questions, one correct answer each.
**Estimated effort:** 25 minutes.
**Covers:** chapters 01–07 of this module.
**How to use:** work through the questions without referring back to the chapters; then compare with the answer key at the bottom. Each explanation cites the chapter you should re-read if you missed the question.

---

## 1. Chapter 01 argues that reference-string equality is the wrong shape of scorer for four families of task. Which pairing of "family" and "the canonical measurement instrument the field has agreed on" is consistent with the chapter?

A. Code generation → ROUGE against reference solutions; math reasoning → exact-match on the final line; RAG → BLEU against the reference answer; multimodal → CLIPScore everywhere.
B. Code generation → pass@k against a hidden test suite with sandboxed execution; math reasoning → answer extraction (`\boxed{}` for MATH, `#### N` for GSM8K) with optional chain-of-thought rubrics on the process; RAG → the RAGAS/TruLens family (faithfulness, answer relevancy, context precision, context recall) instrumenting the pipeline's intermediate state; multimodal → VQA-style short-answer accuracy with explicit modality-coverage discipline.
C. All four families share one instrument: an LLM judge with a 7-point Likert rubric, which is the module's point of convergence.
D. Code generation is scored by static-analysis lint rules; math by `sympy.simplify` on the whole solution text; RAG by n-gram recall against the gold answer; multimodal by top-1 classification over a 1,000-class ImageNet head.

---

## 2. Chapter 02 is explicit that the naive fraction `c / n` (passing samples over total samples) is not the right way to report pass@k when `k < n`. Which statement captures the chapter's reasoning and prescription?

A. `c / n` is fine; the Chen et al. estimator and the naive fraction agree in all regimes, and reporting the estimator is a stylistic preference.
B. `c / n` is biased for `k < n`; the Chen et al. 2021 closed form `pass@k = 1 − C(n − c, k) / C(n, k)` (and `= 1` when `n − c < k`) is the unbiased correction. Sampling `n = 100` once and reporting pass@1, pass@10, and pass@100 from that same run using the estimator is both cheaper and lower-variance than three separate sampling runs.
C. The unbiased estimator is correct only when `n = k`; for `k < n`, round `c / n` to the nearest tenth and report that.
D. The naive fraction `c / n` is correct for pass@k; the Chen et al. formula is a variance-reduction trick that produces the same expectation but is unused in practice.

---

## 3. Chapter 02 names five sandbox properties for a code-eval executor and treats the per-sample timeout as a *semantic* decision rather than a knob. Which combination of properties and timeout discipline matches the chapter?

A. Process, filesystem, network, and resource isolation plus a wall-clock timeout; set the timeout by profiling the *reference* solution (3–5× reference time is a defensible default); report timeout rate as a first-class metric alongside pass@k because a pass@1 of 0.42 with timeout rate 0.11 is a meaningfully different measurement than the same pass@1 with timeout rate 0.002.
B. Only `signal.alarm` inside the sample process is required; everything else (filesystem, network, memory) is plumbing the benchmark author can skip.
C. A single global timeout for the entire benchmark (e.g. 10 minutes total) is the correct design; per-sample kills create false negatives.
D. The timeout is a performance parameter and need not be reported; the only load-bearing number is pass@k.

---

## 4. Chapter 03 prescribes a layered answer-extraction pipeline for math benchmarks and is explicit about what to do when nothing matches. Which description is consistent with the chapter?

A. Try the benchmark convention first (`\boxed{...}` for MATH, `#### N` for GSM8K), fall back to prose patterns ("the answer is X," "final answer: X"), fall back to the last numeric token in the last non-empty line, normalise (strip commas, trailing units, LaTeX whitespace, canonical fraction forms), and **return `None` (not a wrong answer) on parse failure** — log parse failures as a separate metric rather than silently inflating the wrong-answer rate.
B. Build one giant regex that handles every output pattern in one shot; fall through to a "best-guess" numeric heuristic on failure so no sample is ever lost to parsing.
C. Normalise before extracting; parse failures count as wrong answers because the model should have followed the format instruction.
D. Rely exclusively on the benchmark's reference script (`####`-split for GSM8K, `\boxed{}`-strip for MATH); modern instruction-tuned models always follow these conventions after an instruction-tuning pass.

---

## 5. Chapter 03 argues that when your extractor depends on a format instruction, the reported *overall accuracy* confounds two different things, so three numbers belong next to each other. Which triple is the chapter's prescription?

A. Format compliance rate (fraction where the primary convention matched), extracted accuracy (accuracy over the samples the extractor could parse), and overall accuracy (accuracy over *all* samples, treating parse failures as wrong). The gap between extracted and overall is the extraction tax; reporting only one number hides whether the loss is reasoning quality or format-following quality.
B. Only overall accuracy; a single headline number is the whole point of a benchmark.
C. Format compliance rate alone — extraction difficulty subsumes reasoning quality entirely once format compliance is above 90%.
D. Per-token logprob average, extracted accuracy, and `acc@maj-N`; format compliance rate is not a benchmark output.

---

## 6. Chapter 04 walks the four RAGAS metrics and names the *inputs* each one requires. Which row is correct about context recall specifically?

A. Context recall requires only `question` and `answer`; it is reference-free like faithfulness and answer relevancy.
B. Context recall requires `question`, `contexts`, and the ground-truth answer; it decomposes the ground-truth answer into atomic claims and judges whether the retrieved context contains sufficient information to support each claim, making it the one core RAGAS metric that is *not* reference-free.
C. Context recall is a classical IR metric computed from passage-level relevance annotations; RAGAS does not expose it.
D. Context recall and context precision have identical inputs; the two differ only in how the aggregation is rolled up.

---

## 7. Chapter 04 is categorical about judge choice for the RAGAS/TruLens metric family. Which combination of defaults matches the chapter?

A. Any judge model is fine as long as it is capable; self-preference is a problem only in pairwise setups, not in absolute-rubric metrics like RAGAS's.
B. The same model should produce the generator's answer and the judge's score, so that the two systems reason in a comparable way.
C. Use a strong hosted judge for the metric computation; **do not use the same model as generator and judge** (faithfulness scored by the generator model is contaminated by self-preference); calibrate the judge on your task with a small human-labelled slice and report judge-vs-human κ alongside the metric value; version-pin the judge so a model update is treated as a metric version bump.
D. Faithfulness should be scored by the generator itself because the generator has the strongest prior on its own output; TruLens recommends this.

---

## 8. Chapter 05 walks the omission blind spot of faithfulness. A user asks "What are the side effects of drug X?" and the retrieved context lists five side effects, one of them a rare but serious cardiac arrhythmia buried in an interactions paragraph. The generator writes: "The side effects include dizziness, nausea, fatigue, and insomnia." Which of the chapter's readings is correct?

A. Faithfulness is low because the answer is incomplete; the metric catches the omission by construction.
B. Faithfulness ≈ 1.0 (every claim in the answer *is* grounded), yet the answer omits the medically significant side effect; faithfulness is a *claim-in-answer-supported-by-context* measurement and does not measure *claim-in-context-covered-by-answer*. Mitigations include reporting coverage alongside faithfulness, manually reviewing suspiciously short answers, and seeding the eval set with omission-trap items whose ground truth includes a specific caveat the generator might drop.
C. The metric's answer-relevancy proxy catches this case because the omitted content is on-topic.
D. Composite RAGAS scores average faithfulness with context recall, so the composite hides nothing; publishing the composite is sufficient here.

---

## 9. Chapter 05 names a specific failure mode where context precision moves *without the retriever changing*. Which statement captures that failure mode and the chapter's debugging posture?

A. Context precision is defined over the returned set, so shrinking `k` from 10 to 3 inflates precision as long as the top ranks are stronger than the bottom ranks; the retriever has not changed, only the reporting cutoff. The chapter prescribes reporting `context_precision@k` with `k` fixed to the value the *generator sees*, and if you tune `k` expect precision to move — the meaningful read is a joint plot of context precision × answer quality × latency, not any single-`k` precision. Comparing precision@1 to precision@k also tells you whether a re-ranker will help (high precision@1 + low precision@k = retriever finds the right thing and buries it).
B. Context precision only moves when the retriever's embedding model changes; cutoff `k` does not affect it.
C. Context precision is insensitive to `k` by construction — RAGAS normalises it to the corpus size.
D. Context precision at `k = 10` is always the correct value to report; the chapter deprecates smaller-`k` reports.

---

## 10. Chapter 06 introduces POPE (Polling-based Object Probing Evaluation) as a hallucination probe. Which statement about POPE matches the chapter?

A. POPE is a reference-free alignment metric that computes cosine similarity between a CLIP image embedding and a caption embedding.
B. POPE is a reference-*based* object-hallucination probe: for each image, the model is asked "Is there a [X] in this image?" over adversarially chosen X, with ground truth derived from segmentation annotations. The useful readings include accuracy, precision/recall/F1 on the hallucination-sensitive class, and the **yes-bias rate** — the fraction of "no" ground-truth items the model answered "yes" to, which is the direct object-hallucination measurement. A model with high headline VQA accuracy but yes-bias > 0.2 is answering confidently regardless of what is actually in the image.
C. POPE requires a bounding-box annotation per object and is therefore a subset of the RefCOCO family.
D. POPE's output is a single scalar in [0, 1]; accuracy and yes-bias are not part of the benchmark.

---

## 11. Chapter 06 argues that modality coverage is a first-class eval-design question specific to multimodal eval. Which reading matches the chapter's argument?

A. A benchmark like VQAv2 covers "vision" in the same way MMLU covers "knowledge" — once the model saturates it, the model is competent on the full modality.
B. VQAv2, MMMU, ChartQA, DocVQA, POPE, and RefCOCO together form a de facto "complete" multimodal eval suite; adding a bespoke slice is redundant once all six are run.
C. Each multimodal benchmark selects an aggressive slice of the visual world (natural photographs, charts, documents, text-in-scene, diagrams, math figures, UI screenshots, medical imaging, satellite, multi-image, video). "We ran VQAv2 and MMMU" tells you the model works on natural photos and college-course multi-choice; it says nothing about charts, documents, screenshots, or diagrams. A product-shaped eval enumerates the visual surfaces its product actually encounters, maps each to a benchmark or a bespoke slice, and acknowledges the gaps rather than inheriting them from a leaderboard column.
D. English-centric and Western-centric imagery is a mod-109 safety concern, not a coverage concern; Chapter 06 treats coverage as a purely technical issue.

---

## 12. Chapter 07 names the *leaderboard-collage antipattern* and prescribes a construction pattern plus a writeup discipline. Which description is the one the chapter gives?

A. Run every well-known benchmark (MMLU, HellaSwag, HumanEval, GSM8K, MATH, MMMU, ChartQA, DROP, ARC-C, TruthfulQA, HumanEval+, MBPP, IFEval, MT-Bench, Arena Elo), average the normalised scores, and gate releases on the aggregate.
B. Enumerate the product's user surfaces; map each surface to the eval families (code, math, RAG, multimodal, plus non-family axes like safety and classical-NLP) and the specific slices that matter; choose an instrument per (surface, slice) from the module's toolbox; weight components by traffic or by impact; add a small set of hand-curated sentinel items (10–20) that are pass/fail and block releases on failure. The writeup contains product surfaces, a capability map, a weighting rationale, per-instrument configurations, sentinels, an explicit coverage-gaps section, and a reproducibility manifest. The weighted aggregate is the dashboard alert number; the per-capability numbers are what you debug against — "alert on the composite, debug on the components."
C. Pick the single benchmark whose published pass@k is closest to the vendor's claim and gate releases on that number alone.
D. Skip public benchmarks entirely; any public benchmark is contaminated and any number from it is noise, so build only bespoke slices and do not maintain comparability anchors.

---

## Answer key

| Q | Answer | Why |
|---|---|---|
| 1 | B | Chapter 01's "The four families, in one sentence each" section names each pairing: pass@k with a hidden test suite for code ("the only measurement that carries meaning is *does the program pass the tests you hold out*"), extraction + optional CoT rubrics for math ("the *answer extractor* is doing more work than most authors acknowledge"), RAGAS/TruLens pipeline-instrumentation for RAG, and VQA-style accuracy + modality-coverage discipline for multimodal. A, C, D do not match any of the four pairings the chapter names. |
| 2 | B | Chapter 02's "The metric" section is explicit: "The naive fraction `c / n` is biased for `k < n`; the estimator above is the correction. If you evaluate at `n = 1` and report pass@1, `c / n` and the estimator agree; the moment you evaluate at `n = 100` and want to report pass@1 *and* pass@10 *and* pass@100 from the same samples, the estimator is the only correct choice." The chapter also names the single-sampling-run optimisation as cheaper and lower-variance than three separate runs. A, C, D invert or dismiss the chapter's correction. |
| 3 | A | Chapter 02's "The sandbox is not optional" and "Timeouts are semantic, not operational" sections: the five properties (process isolation, wall-clock timeout, memory cap, filesystem isolation, network isolation), the rule "Set the per-sample timeout by profiling the *reference* solution on the test suite (3–5× reference time is a defensible default)," and the explicit "Report timeout rate next to pass@k" with the 0.42/0.11 vs 0.42/0.002 contrast. B, C, D contradict the chapter — specifically, the chapter rejects `signal.alarm` ("defeated by any sample that catches `SIGALRM`") and names timeout rate as a first-class metric, not operational plumbing. |
| 4 | A | Chapter 03's "A layered extraction pipeline" section walks exactly these six steps in order (convention → prose → last-number fallback → normalise → **return `None` on parse failure, log parse failures as a separate metric**), and the chapter's rationale on step 6 is explicit: "An extractor that 'guesses' on ambiguous output silently inflates the wrong-answer rate. Log parse failures as a separate metric." B, C, D violate one or more of these rules — specifically, B's "best-guess" fallback is the anti-pattern the chapter names. |
| 5 | A | Chapter 03's "Format-following as a first-class metric" section defines the three numbers explicitly — format compliance rate, extracted accuracy (over parseable samples), overall accuracy (parse failures counted as wrong) — and prescribes "Report both … the gap between extracted accuracy and overall accuracy is the tax the format failures impose. If it is large, either loosen the extractor or tighten the format instruction. Do not report only one number." B, C, D invert or collapse this discipline. |
| 6 | B | Chapter 04's "Context recall" subsection names the inputs as `question`, `contexts`, `ground_truth`, and the chapter is explicit: "Recall requires knowing the correct answer; this is the one core metric that is not reference-free." The computation is claim-level ("Break the ground-truth answer into atomic claims. For each claim, judge whether the retrieved context contains sufficient information to support that claim"). A, C, D misstate the inputs or confuse context recall with classical passage-level IR recall (which Chapter 05 names as a separate stretch measurement). |
| 7 | C | Chapter 04's "Judge choice: don't take the default" section lists exactly these four practical defaults — strong hosted judge, do-not-share generator-and-judge, calibrate on a human-labelled slice (and report judge-human κ), version-pin the judge — and warns that skipping calibration "turns the RAGAS number into 'an LLM's opinion of an LLM's grounding,' which does not gate deploys defensibly." A, B, D contradict the chapter — specifically, B inverts the self-preference rule the chapter explicitly rejects. |
| 8 | B | Chapter 05's "Faithfulness: the omission blind spot" section is exactly this case study: "The side effects include dizziness, nausea, fatigue, and insomnia. Faithfulness = 1.0 (every claim in the answer is grounded), and the answer omitted the medically significant side effect." The chapter names the asymmetry ("claim-in-answer-supported-by-context, not claim-in-context-covered-by-answer") and the three mitigations (coverage metric alongside faithfulness, manual review of low-token answers, omission-trap items in the eval set). A, C, D contradict the chapter — in particular, D is the "composite hides its inputs" anti-pattern Chapter 05 explicitly warns against ("Alert on the composite; *debug on the components*. Never publish only the composite"). |
| 9 | A | Chapter 05's "Context precision: sensitive to top-k" section runs exactly this scenario (`k = 10` precision 0.4 → `k = 3` precision 0.9), explains the mechanism ("Precision is defined over the returned set. Shrinking the set inflates precision as long as the top ranks are stronger than the bottom ranks"), and prescribes the mitigations: fix `k` in the metric to the value the generator sees, read the joint plot of precision × answer quality × latency rather than any single-`k` number, and use the precision@1 vs precision@k comparison to decide if a re-ranker will help. B, C, D invert or dismiss the chapter's argument. |
| 10 | B | Chapter 06's "Vision-grounded instruction following" section (POPE subsection) names POPE as "Polling-based Object Probing Evaluation. Reference-based hallucination test: for each image, ask 'Is there a [X] in this image?' over adversarially chosen X. Ground-truth is derived from segmentation annotations. Reports accuracy, precision, recall on hallucinated-object detection." Exercise-04 Part B elaborates the yes-bias rate as "the fraction of 'no' ground-truth items the model answered 'yes' to … the direct object-hallucination measurement," and the guidance warns that a model with high VQA accuracy and yes-bias > 0.2 answers confidently regardless of what is actually in the image. A confuses POPE with CLIPScore; C confuses it with RefCOCO; D omits the metric suite the benchmark reports. |
| 11 | C | Chapter 06's "Modality coverage: the argument specific to this family" section is exactly this argument — a partial taxonomy of visual slices (natural photos, charts, documents, text-in-scene, diagrams, math figures, UI screenshots, medical, satellite, multi-image, video), the explicit "'we measured our vision model on VQAv2 and MMMU' tells you the model works on natural photos and college-course multi-choice. It says nothing about charts, documents, screenshots, or diagrams," and the three design implications (enumerate your surfaces, do not equate benchmark-column-coverage with capability coverage, design a bespoke slice for your surface). A, B, D contradict the chapter — A collapses the coverage argument the chapter is built on; B treats a leaderboard collage as sufficient; D mislocates coverage in mod-109. |
| 12 | B | Chapter 07 walks exactly this five-step construction (surface enumeration, surface-to-family mapping, instrument per pair, weighting by traffic or impact, sentinel items of 10–20) and names the seven writeup sections (product surfaces, capability map, weighting rationale, per-instrument configurations, sentinel items, coverage gaps, reproducibility manifest). The chapter is explicit on the composite-vs-components discipline: "Mirror the mod-107 Chapter 5 discipline for composite RAG scores: alert on the composite, debug on the components." A is the leaderboard-collage antipattern the chapter opens by rejecting; C and D are degenerate variants of the same mistake. |

---

## Scoring guide

- **11–12 correct.** You have internalised the module. Move on to the exercises and the labs and start building the artifacts.
- **8–10 correct.** Re-read the chapters flagged by your wrong answers before starting the paired exercises. The most common weak spots after a first reading are Chapter 02's estimator-vs-naive-fraction distinction and Chapter 05's per-metric failure modes (especially faithfulness's omission blind spot and context precision's `k`-sensitivity); both pay back a second pass.
- **≤ 7 correct.** Work through the chapters again linearly. Chapters 05–07 are hard to apply if the four-family taxonomy from Chapter 01 and the per-family measurement instruments from Chapters 02–04 and 06 are shaky.
