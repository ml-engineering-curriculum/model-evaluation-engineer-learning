# Quiz 01 — LLM Benchmark Harnesses: lm-eval-harness, HELM, OpenAI Evals, Inspect

**Module:** mod-104-llm-benchmark-harnesses
**Format:** 12 multiple-choice questions, one correct answer each.
**Estimated effort:** 25 minutes.
**Covers:** chapters 01–07 of this module.
**How to use:** work through the questions without referring back to the chapters; then compare with the answer key at the bottom. Each explanation cites the chapter you should re-read if you missed the question.

---

## 1. Chapter 01 names four objects that every harness in this module carries, in different clothes. Which pair correctly identifies the *model adapter* across lm-eval-harness and Inspect?

A. `ConfigurableTask` (lm-eval) and `Task` (Inspect) — both own the dataset, prompt, and scoring.
B. `LM` subclass such as `HFLM` (lm-eval) and `Model` (Inspect) — both hide "here is a prompt, give me back a log-likelihood or a generation" behind one interface.
C. `Metric` (lm-eval) and `Scorer` (Inspect) — both own the per-item `(prediction, target) → value` step.
D. `Instance` (lm-eval) and `Sample` (Inspect) — both represent a single dataset item plus its target.

---

## 2. You need to evaluate a chat model on a task that gives it a shell and a Python tool and asks it to fix a failing pytest. Which of the four harnesses is Chapter 01's prescribed first choice, and why?

A. lm-eval — the YAML surface is the most compact way to register a new task.
B. HELM — the `Scenario`/`Adapter`/`Metric` decomposition gives the cleanest matrix report.
C. OpenAI evals — a model-graded rubric can score the final edit against a reference fix.
D. Inspect — sandboxed, tool-using, multi-turn solvers are first-class; the eval log captures the whole trajectory for the scorer.

---

## 3. In an `output_type: multiple_choice` lm-eval YAML task, what does the `doc_to_target` field actually produce for each item?

A. The target string the model is expected to generate verbatim.
B. The integer index into the `doc_to_choice` list that identifies the correct option.
C. The regex pattern used to extract the letter from the model's generation.
D. The rendered prompt including few-shot demonstrations and the chat template.

---

## 4. You evaluate a chat-tuned open-weights model on a lm-eval task without passing `--apply_chat_template --fewshot_as_multiturn`. Chapter 02 names this the single most common first-run bug. What symptom does it produce?

A. Random (chance-level) accuracy because the tokenizer fails on special tokens.
B. The score is 10–30 points *below* the model-card number for the same task and model.
C. Deterministic out-of-memory errors on the first batch, regardless of batch size.
D. Nondeterministic scoring across reruns even with a fixed `--seed`.

---

## 5. `acc_norm` divides each candidate's log-probability by the candidate's *byte* length rather than its *token* length. Chapter 03's reason for picking bytes over tokens is:

A. Bytes are cheaper to compute than tokens, so byte normalization runs faster at scale.
B. Byte length is tokenizer-invariant across models; token normalization lets a more-fragmenting tokenizer artificially lower a candidate's per-unit score and makes cross-model comparison incoherent.
C. Byte length tracks semantic length more closely than token length.
D. The lm-eval maintainers picked bytes in v0.4 purely for internal consistency with HELM; it is a cosmetic choice.

---

## 6. For which of the following tasks does Chapter 03 say log-likelihood ranking is *the right* evaluator, not the generation evaluator?

A. A chat-tuned 70B model answering free-form essay prompts.
B. A base pre-trained model being evaluated on a short-candidate MC task like ARC-Easy, where the candidates are comparable in length.
C. A code-completion task where the eval is unit-test pass rate on the generated body.
D. An eval run against a commercial API that does not expose per-token log-probs over supplied continuations.

---

## 7. In HELM's four-abstraction decomposition, what does a `RunSpec` do that a `Scenario` cannot?

A. Provide the raw dataset instances and their reference answers.
B. Bind a `Scenario` to a specific `Adapter` and a set of `Metric`s, producing a single runnable configuration that `helm-run` can execute.
C. Define the per-item scoring logic and compute aggregates.
D. Load and serve the model weights that the eval runs against.

---

## 8. Your rerun of MMLU on an open-weights model under lm-eval is 1.8 accuracy points below the published leaderboard number. The resolved configs match; the dataset revision matches; decoding is deterministic. You then notice the published number was `acc_norm` and yours is `acc`. Which of Chapter 04's four gap sources is this?

A. Prompt template / chat template / few-shot selection.
B. Decoding and generation config.
C. Normalisation and metric flavour.
D. Dataset revision.

---

## 9. HELM's `mmlu` and lm-eval's `mmlu`, run on the same model against the same underlying HuggingFace dataset, do not produce the same number. Chapter 04's reading of this fact:

A. One of the two harnesses has a reproducibility bug and the delta belongs upstream as an issue.
B. The two harnesses use different adapters (generation vs. log-likelihood), different prompt templates, and different normalisations by default; the delta is expected, and any citation of an "MMLU" number must name the harness and version alongside the task.
C. The HuggingFace dataset revision must differ between the two harnesses' copies.
D. One applied the chat template and the other did not; aligning that always removes the gap.

---

## 10. Chapter 05 calls out one Inspect feature as "one of its most under-appreciated" and uniquely cheap among the four harnesses. The command is `inspect score <log> --scorer new_scorer.py@new_scorer`. What does it do?

A. Runs a second subject model on the same dataset and reports per-item agreement with the first.
B. Replays the stored per-sample transcripts through a new scorer and emits new per-sample verdicts and aggregates, without issuing any new subject-model inference.
C. Retries only the samples that errored, under a different random seed.
D. Re-tokenizes the stored transcripts under a different tokenizer and re-reports token log-probabilities.

---

## 11. Chapter 06 names four rules a model-graded rubric must follow to survive contact with real responses. Which of the following is NOT one of those rules?

A. Constrain the grader to a bounded categorical output (e.g. `A`/`B`/`C`), not free text.
B. Include the reference answer in the rubric prompt so the grader compares rather than judges from scratch.
C. Use a continuous 1–10 numeric scale so aggregation has enough resolution to detect small quality differences.
D. Prompt the grader to reason (chain-of-thought) before emitting the final categorical verdict.

---

## 12. You validate a model-graded eval against 50 adjudicated human labels and measure Cohen's κ = 0.42 between the grader and the humans. Your task is a medium-stakes launch review. What does Chapter 06 prescribe?

A. Ship the grader as-is; κ > 0.4 is "substantial agreement" under Landis–Koch and sufficient for any launch review.
B. Report the aggregate grader score alongside the κ and move on; low κ is informational, not blocking.
C. Do not use the grader for this report without rubric revision; Chapter 06's thresholds are `κ ≥ 0.7` for high-stakes, `0.5 ≤ κ < 0.7` with caveats, `κ < 0.5` not usable.
D. Swap in a larger grader model and re-run the validation on the same 50 items until κ clears 0.7.

---

## 13. Chapter 07 cites Sclar et al. (2024) on prompt-template sensitivity on MMLU. What is the magnitude they document, and what operational response does the chapter prescribe?

A. 1–2 points of spread; report the harness default and ignore the variation.
B. Up to ~76 points of spread per model across semantically equivalent templates; measure the spread with a template sweep and report the median with a 5th–95th-percentile band rather than a single-variant point estimate.
C. ~10 points of spread; average across 3 random variants and report the arithmetic mean.
D. Zero spread for templates that match the model's chat template; pick the chat template as canonical and the question is closed.

---

## Answer key

| Q | Answer | Why |
|---|---|---|
| 1 | B | Chapter 01's "four objects every harness carries": the *model adapter* is lm-eval's `LM` subclass (`HFLM`, `vLLM`, `OpenAICompletionsAPI`, etc.) and Inspect's `Model` — both expose "here is a prompt, give me back a log-likelihood or a generation." A is the task definition, C is the scorer, D is the per-item request. |
| 2 | D | Chapter 01's four-harness mapping: Inspect "optimizes for agent-style evals, dangerous-capability evals, sandboxed tool use, and cleanly separable Solver and Scorer plumbing." Chapter 05 elaborates: tool-using agent evals are structurally what Inspect's solver chain and `sandbox="docker"` were built for, whereas lm-eval lacks the solver abstraction and HELM lacks the sandbox and multi-turn solver primitives. |
| 3 | B | Chapter 02: "for `multiple_choice` it is the *index* into the choices list; for generative tasks it is the *string* to score against." The example YAML is `doc_to_target: "{{answer_idx}}"` with `doc_to_choice` being the list. |
| 4 | B | Chapter 02's common-pitfalls list: "Chat template forgotten on a chat-tuned model. The single most common 'why is my score 30 points below the model card' bug." Without the template, you are feeding the chat model base-model-style prompts and grading them as a base model. Chapter 07 reinforces this as the highest-EV single-axis delta on chat-tuned models. |
| 5 | B | Chapter 03's normalisation section is explicit: "where `len` is by default in bytes (not tokens — bytes are tokenizer-invariant, which matters when comparing across models with different tokenizers). Token-normalised ... is discouraged for cross-tokenizer comparison because a tokenizer that fragments a candidate more will lower its per-token score. Rarely defensible." |
| 6 | B | Chapter 03's "Prefer log-likelihood ranking when" list names base models, fixed short candidates of comparable length (ARC / HellaSwag endings / TruthfulQA-MC1 / BoolQ), maximum sample efficiency, and comparison across a pretraining regime. A is a generation task; C is open-ended; D cannot run log-likelihood at all because the API does not expose it. |
| 7 | B | Chapter 04's definition: a `RunSpec` binds a `Scenario` to an `Adapter` and `Metric`s, "tagged with these groups." The scenario is just the dataset producer; the `Adapter` handles prompt rendering and request shape; the `Metric`s consume outputs. A `RunSpec` is the single runnable combination. |
| 8 | C | Chapter 04's four gap sources: `acc` vs. `acc_norm` is a canonical "normalisation and metric flavour" delta, and the chapter's diagnosis points at "does the published number report `acc` or `acc_norm`" as the first check in that category. |
| 9 | B | Chapter 04: "HELM's `mmlu` and lm-eval's `mmlu` will not produce the same number for the same model, and this is by design. HELM's default MMLU adapter is `multiple_choice_joint` (generation), 5-shot. lm-eval's default MMLU task uses `multiple_choice` (log-likelihood ranking with `acc`), 5-shot, with a different prompt template." The two numbers can differ by 5+ points and neither is wrong. |
| 10 | B | Chapter 05's "The eval log format and reproducibility": `inspect score <log_file> --scorer new_scorer.py@new_scorer` "runs a different scorer over the same transcripts. This is how you cheaply try three grader rubrics without re-paying for inference." It is the re-scoring-without-re-inferring workflow Chapter 05 names explicitly. |
| 11 | C | Chapter 06's four rules: constrain the output space, include the reference, **prefer few coarse categories over many fine ones**, and chain-of-thought before the verdict. "Three levels ... is more reliable than a 1–10 numeric scale. The categorical → numeric mapping in `choice_scores` gives you the continuous score for aggregation without asking the grader to make finer distinctions than it can." |
| 12 | C | Chapter 06's validation protocol: "A grader with `κ ≥ 0.7` on your task is usable for high-stakes reporting; `0.5 ≤ κ < 0.7` is usable with caveats; `κ < 0.5` is not usable without rubric revision." κ = 0.42 is below the 0.5 cutoff. The chapter also forbids "re-running against the same validation set until you get a pass" (option D), because that overfits the rubric to the validation set. |
| 13 | B | Chapter 07's opening paragraph cites Sclar et al. (2024): "swapping between semantically equivalent prompt templates on MMLU moves per-model accuracy by up to 76 points, and reranks model leaderboards." The remedy (same chapter): "The remedy for prompt-format sensitivity is not 'pick the best prompt' (there isn't one). It is to measure the spread and report it ... median score across variants and the 5th–95th percentile spread." |

---

## Scoring guide

- **12–13 correct.** You have internalised the module. Move on to the exercises and labs and start building the artifacts.
- **9–11 correct.** Re-read the chapters flagged by your wrong answers before starting the paired exercises. The most common weak spot after a first reading is the Chapter 3 normalisation section and the Chapter 4 gap-source taxonomy; both pay back a second pass.
- **≤ 8 correct.** Work through the chapters again linearly. Chapters 05–07 are hard to apply if the four-objects taxonomy from Chapter 01 and the log-likelihood-vs-generation gap from Chapter 03 are shaky.
