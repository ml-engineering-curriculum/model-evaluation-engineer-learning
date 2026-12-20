# Quiz 01 — Agent and Tool-Use Evaluation: Trajectories, Sandboxes, and Partial Credit

**Module:** mod-108-agent-and-tool-eval
**Format:** 10 multiple-choice questions, one correct answer each.
**Estimated effort:** 25 minutes.
**Covers:** chapters 01–06 of this module.
**How to use:** work through the questions without referring back to the chapters; then compare with the answer key at the bottom. Each explanation cites the chapter you should re-read if you missed the question.

---

## 1. Chapter 01 argues that four things change simultaneously the moment the model is allowed to call tools and observe results before answering. Which combination matches the chapter?

A. The output object stays a single string but is longer; correctness is still a single scalar; the environment remains stateless; determinism is unchanged from mod-107.
B. The output object grows into a trajectory (an ordered log of assistant messages, tool calls, and tool results); correctness is multi-axis (final answer, per-step tool-call correctness, cost / latency / step-count); the environment is stateful across steps so sandbox isolation per sample is required; determinism becomes a design goal rather than a default and needs an explicit replay strategy.
C. Only two things change — tool-call parsing and scorer-side exact-match tolerance; the rest of the eval shape is mod-107's.
D. The output is still a single terminal string and the four changes are all cosmetic; the module exists for completeness, not because the measurement shape differs.

---

## 2. Chapter 02 insists that a trajectory scorer emit a *vector*, not a scalar, and names four coordinates. Which description is consistent with the chapter?

A. A single composite "trajectory quality" score produced by averaging final-answer correctness, mean tool-call success, and inverse step count; reporting any component separately is redundant once the composite exists.
B. Four separate coordinates: final-answer correctness (from an injected `correctness_check` — exact-match, executable predicate, or judge rubric); per-step tool-call correctness broken into four sub-rates (tool-call validity, tool-execution success, redundant-call rate, and a tool-choice signal where a reference exists); a budget rollup (steps, tokens, dollars, wall-clock, all with distribution statistics); and an explicit termination reason (`submitted`, `budget_exhausted`, `harness_error`, `abort_by_scorer`). The vector is not aggregated into one number because each coordinate catches a different failure mode.
C. Only the final-answer correctness is load-bearing; per-step signals are optional debug output that need not be shipped.
D. Final-answer correctness plus wall-clock latency is sufficient; token counts and termination reason are internal plumbing not worth surfacing to the report.

---

## 3. Chapter 02 is explicit that the step / token / time budget is *part of the task definition*, not a scorer-side knob. Which statement captures the chapter's prescription and rationale?

A. Two runs of the same benchmark at different budgets are directly comparable because the budget only affects wall-clock, not model capability.
B. The budget cap should be chosen to minimize your inference bill; a tight cap is always defensible because any model that cannot solve within a tight budget is a worse model.
C. Two runs of the same benchmark at different budgets are not comparable — a 40-step SWE-bench run and a 100-step SWE-bench run are measuring different tasks even under the same benchmark name. Set the budget from a reference-solver profile (not from the inference bill), log the fraction of trajectories that hit the cap, and publish `max_turns / max_tokens / max_wall_clock_s` in the reproducibility manifest alongside model and dataset. If more than a small fraction of trajectories hit the cap, the budget is doing scoring work and must be surfaced explicitly.
D. The budget is a scorer-side knob — the task definition is only the prompt and the success criterion; budget comparisons between runs are purely a reporting-side decision.

---

## 4. Chapter 02 names three concrete scenarios where per-step signals catch a bug that a final-answer-only scorer would miss. Which pairing of scenario and per-step diagnostic is one the chapter actually gives?

A. "The sandbox is silently broken" → the per-step diagnostic is a simultaneously-low tool-execution success rate (e.g. 60%) and a non-trivial `harness_error` rate in the termination-reason distribution (e.g. 15%) despite a reported final-answer accuracy around 35%; a final-answer-only scorer buries the sandbox bug in the noise and reports the broken instrument as the model's capability.
B. "The model is right for the wrong reason" → the diagnostic is a *higher* tool-call validity rate than final-answer accuracy; this proves pattern-matching rather than tool use.
C. "The model brute-forces" → the diagnostic is a low redundant-call rate combined with a low p95 step count; both numbers go down when the agent thrashes.
D. "The sandbox is silently broken" → the diagnostic is pass@1 above 50% with a termination-reason distribution that is uniformly `submitted`; sandbox breakage is only visible as a crash in the harness logs, not in the scorer vector.

---

## 5. Chapter 03 names four sources of the SWE-bench reproduction gap (your-number vs published-number). Which description of the ordering and content matches the chapter?

A. In decreasing order of frequency: different agent harness (prompt, tools, retry policy, max-step budget all move the number by several points); prompt-format sensitivity (small system-prompt wording changes reproducibly move Verified scores by 1–3 points at the same model); sampling variance (temperature > 0 and even temperature 0 trajectories are stochastic due to tool side effects, timing-dependent tests, and network flake — two runs can differ by 1–2 points on Verified); dataset drift or split mismatch (Verified has been re-released; a bare load without `revision=` pin may score against a slightly different set). The tolerance for "within reproduction" on Verified is roughly ±2 points (500 instances → SE ≈ 2.2 at the reported rate); ≥5 points off is "investigate before publishing."
B. The ordering is reversed — dataset drift is the dominant source and harness choice is the smallest. The tolerance is ±5 points on Verified.
C. The published number is a property of the model alone; any gap is either sampling noise or a bug in your harness; dataset drift and prompt sensitivity are not meaningful sources in practice.
D. There is one source only — compute. A gap is explained by inference hardware or quantization, not by harness, prompt, sampling, or dataset.

---

## 6. Chapter 03 prescribes a reproducibility manifest that pins the tuple `(model, harness, prompt, budget, dataset)` plus environment details. Which statement captures the correct discipline and why it matters?

A. The budget caps (`max_turns`, `max_tokens`, `max_wall_clock_s`) are operational knobs and need not be pinned; only model + dataset matter for reproducibility.
B. Paraphrasing the system prompt in the manifest is sufficient; a reviewer can reconstruct the exact tool descriptions from the paraphrase.
C. The dataset should be loaded with a bare `load_dataset(...)` call — pinning a `revision=<sha>` is over-engineering because the Hugging Face dataset is stable.
D. The manifest pins model (provider, ID, version, temperature, top-p, seed, `max_tokens`), harness (framework name and version with git SHA, plus any local patches), prompt (the system prompt and tool descriptions *verbatim as files in the run bundle*, not summarized), budget (`max_turns`, `max_tokens`, `max_wall_clock_s`, `max_dollars`), dataset (`princeton-nlp/SWE-bench_Verified` at commit `<sha>`), plus `swebench` package version, Docker version, and base-image digests. A reviewer with the manifest and the predictions file should re-run the grader and get bit-for-bit identical verdicts; a reviewer with the manifest and the prompts should re-run predictions and get within-noise numbers. The published SWE-bench score is a property of the tuple, not of the model.

---

## 7. Chapter 04 catalogues four deterministic-replay strategies in decreasing order of fidelity. Which description of the strategies and when each applies is correct?

A. All four strategies are interchangeable; pick the cheapest regardless of the benchmark.
B. (1) *Contain the environment* — the environment is a local bundle of Docker containers (WebArena's five web apps), network-isolated, reset per sample. Strongest determinism; the trade-off is that you can only evaluate on the specific applications in the bundle. (2) *Snapshot and replay* — a HTTP proxy (mitmproxy / WARC) records request/response during a live record run and serves recorded responses during replay; works for GET-heavy workflows but breaks on POST workflows that mutate remote state. (3) *Freeze a snapshot of the source* — re-anchor tasks on `web.archive.org/web/<timestamp>/<url>` so reproducibility is a property of "Wayback returned the same bytes"; weaker than a local record because Wayback is intermittent and does not archive every asset. (4) *Accept and report non-determinism* — pass the determinism cost to the reader via a documented run window, multiple epochs, and `pass^k` alongside `pass@k`; this is GAIA's shape and is defensible because any other strategy sacrifices the benchmark's open-domain point. The operational rule: pick the strategy that matches the benchmark's design and pin it in the manifest.
C. The only legitimate strategy is "contain the environment"; any strategy that admits non-determinism is not a reproducible eval and should not be reported.
D. GAIA's open-web design means it is *more* reproducible than WebArena because the live internet is a single ground truth; no explicit strategy is needed.

---

## 8. Chapter 04 is explicit that the success-criterion function on an interactive sandbox grades *environment state*, not text — and it names two failure modes of the evaluator itself. Which pairing is the one the chapter gives?

A. Over-specified evaluator → the task says "add the red shirt to your cart" but the evaluator checks a specific SKU; the agent adds a differently-SKU'd red shirt and the evaluator returns False even though the task-as-stated was solved; shows up as a *systematic under-report* of capability. Under-specified evaluator → the task says "delete the top-voted comment on post X" but the evaluator checks only that *any* comment was deleted on post X; the agent deletes a random comment and the evaluator returns True; shows up as *over-report* — the agent looks capable but is not solving the task. Neither is fixable inside the harness (both are benchmark-authorship bugs); the pragmatic posture is to log the evaluator's reasoning (which DB row, which DOM element, which regex) so a reviewer can audit systematic evaluator failures.
B. Only one failure mode exists — evaluators are deterministic and either pass or fail; disagreement with task intent is always a model problem.
C. Over-specified evaluator → the evaluator is too permissive and accepts any state; under-specified → the evaluator is too strict and accepts nothing. The fix is to tune the evaluator's thresholds per task.
D. Evaluator failures are a scorer-level concern — harnesses should silently rewrite evaluator outputs to match intent, no logging required.

---

## 9. Chapter 05 walks three rubric shapes for partial credit on trajectories, and names bias controls transferred from mod-105. Which statement about the shapes and the discipline is correct?

A. Only one shape is defensible — a 0-10 Likert scale without anchors, run as a free-form judge. Anchoring is optional.
B. Three shapes: (1) *Milestone checklist* — 2–5 ordered boolean predicates per task (e.g. "logged in," "navigated to product," "product in cart"); cheap to author and grade, best for structured tasks, and milestones should be *state-based* not sequence-based to avoid penalizing legitimate alternate orderings. (2) *Multi-dimensional anchored rubric* — 3–5 dimensions on a 0–4 scale, each with a concrete anchor per score point; the mod-105 anchored-rubric pattern applied to trajectories. (3) *Free-form judge critique* — ask the judge for a short critique with structured post-processing into a controlled failure-mode vocabulary; richest error taxonomy, costliest to run. The mod-105 discipline still applies: anchor every scale point, control for position / length / self-preference / verbosity bias (e.g. a judge that is the same model as the agent will systematically over-rate; length bias inflates "thoroughness" and deflates "efficiency"), audit judge-vs-human κ on a stratified sample, and re-audit when the judge model changes.
C. Milestone checklists are the only shape worth authoring; the other two over-complicate scoring and should be avoided.
D. Rubric choice is purely stylistic; none of the shapes interacts with bias controls, which are only relevant to pairwise-preference judges.

---

## 10. Chapter 06 explains what `inspect score` buys you and why `Score.metadata` should carry the Chapter 2 vector. Which statement captures the chapter's point?

A. `inspect score` re-issues inference against the model and recomputes verdicts; it is essentially a convenience wrapper over `inspect eval`.
B. `Score.metadata` is for internal debugging and should not be used to transport eval-level metrics; the `value` field is the only thing the report should consume.
C. Given an existing eval log, `inspect score <log> --scorer <new>` runs a *different* scorer against the recorded trajectories *without* re-issuing inference calls. This makes rubric iteration cheap (tighten the redundancy detector, add a milestone scorer, swap in a judge-based rubric — all without re-paying the agent-inference bill) and makes judge-drift audits cheap (re-run last quarter's rubric against this quarter's judge model on the same recorded trajectories). The corollary is "log everything to `Score.metadata`" — trajectory-level features you *might* want later belong there now; the Chapter 2 signal vector (tool-call validity rate, execution success rate, redundant-call rate, termination reason, step count, token count, latency) goes in `metadata` even when the current report only prints `Score.value`, because a future re-scoring pass can pull them out without re-running the agent. Custom `@metric` aggregators then promote metadata fields into the headline report alongside `accuracy`.
D. Inspect's eval logs are opaque binary artifacts; `inspect score` is deprecated and should not be relied on for iteration.

---

## Answer key

| Q | Answer | Why |
|---|---|---|
| 1 | B | Chapter 01's "What changes when an agent is in the loop" section names exactly four simultaneous changes: *the output object grows* into a trajectory (an ordered log of `(assistant_message, tool_call?, tool_result?)` triples), *correctness is multi-axis* (final answer plus per-step tool-call correctness plus a cost profile), *the environment is stateful* (tool calls change the world, so sandbox isolation per sample is required), and *determinism becomes a design goal, not a default* (without an explicit replay strategy you cannot A/B two models on the same task). A, C, D contradict the chapter — in particular A and D collapse the chapter's central claim that the measurement *shape* differs. |
| 2 | B | Chapter 02's "The four signals a trajectory scorer must emit" section enumerates exactly these four coordinates — final-answer correctness (with the three success-criterion shapes: exact-match, executable predicate, rubric), per-step tool-call correctness broken into the four named sub-rates (validity, execution success, redundancy, tool-choice-where-reference-exists), budget consumption (steps, tokens, dollars, wall-clock with medians and p95 because distributions are heavy-tailed), and termination reason (`submitted`, `budget_exhausted`, `harness_error`, `abort_by_scorer`). The chapter is categorical on *not* aggregating: "Report all four as separate numbers, not one aggregate. Each is diagnostic of a different failure mode and shipping them as a single 'trajectory quality' score erases the signal." A, C, D collapse or dismiss the vector. |
| 3 | C | Chapter 02's "The budget policy is part of the task definition" section is explicit: "the step / token / time budget is not a scorer-side knob, it is part of the task. Two evaluations of the same benchmark at different budgets are not comparable." The rules of thumb given in the chapter — set the budget from the reference solution (not the inference bill), log the cap-hit fraction, publish the budget in the reproducibility manifest — map one-to-one onto option C. A, B, D invert or dismiss the chapter's point. |
| 4 | A | Chapter 02's "Where the four signals catch bugs the final answer misses" section gives exactly three scenarios: *the model is right for the wrong reason* (final-answer accuracy 60%, tool-call validity 45% — the model pattern-matches when it "knows" and only uses tools when it doesn't), *the model brute-forces* (final-answer 70%, median steps 6, p95 steps 45, redundant-call rate 0.30 — the chapter explicitly names *high* redundancy and *high* p95 as the diagnostic), and *the sandbox is silently broken* (final-answer 35%, tool-execution success 60%, `harness_error` termination 15% — reporting only 35% buries the broken instrument in the noise). A matches the sandbox-broken scenario. B inverts the "right for the wrong reason" diagnostic (validity is *lower* than accuracy, not higher). C inverts the brute-force diagnostic (the chapter names *high* redundancy and *high* p95). D erases the termination-reason distribution which is the actual signal. |
| 5 | A | Chapter 03's "What 'reproducing within tolerance' means" section names exactly this ordering ("decreasing order of frequency") and exactly these four sources (different agent harness, prompt-format sensitivity, sampling variance, dataset drift or split mismatch), with the numerical tolerances: ±2 points on Verified, ±3–4 on Lite, ≥5 points → investigate. The chapter's rationale for each gap source is quoted almost verbatim in option A. B reverses the ordering the chapter gives. C erases the harness / prompt / dataset sources the chapter names. D invents a compute-only story the chapter never makes. |
| 6 | D | Chapter 03's "The reproducibility manifest" section lists exactly these fields — model (provider, ID, version, temperature, top-p, seed, `max_tokens`); agent harness (framework + version, local patches); prompt (verbatim files, not summarized — "as a file in the run bundle, not summarized"); budget (`max_turns`, `max_tokens`, `max_wall_clock_s`, `max_dollars`); dataset (name + revision SHA); harness package version, Docker version, base-image digests; environment (test runner version, OS, kernel); reporting numbers — and makes the two-step reproducibility claim (verdicts bit-for-bit from the predictions + manifest; within-noise numbers from the prompts + manifest). The chapter's closing rule — "The published number is a `(model, harness, prompt, budget, dataset)` tuple, not a property of the model alone" — is the chapter's framing of why every field matters. A, B, C violate specific pins the chapter calls out (budget-not-pinned, prompt-paraphrased, bare dataset load). |
| 7 | B | Chapter 04's "Deterministic replay: the four strategies" section walks exactly these four strategies in exactly this order ("in decreasing order of fidelity"): contain the environment (WebArena), snapshot and replay (WARC / mitmproxy), freeze a snapshot of the source (Wayback / Common Crawl URLs), accept and report non-determinism (GAIA as run). The chapter's description of each — including the specific limitations cited in option B (POST-mutating workflows break replay, Wayback is intermittent, GAIA's design forces strategy 4) — matches verbatim. The operational conclusion in the chapter — "pick the strategy that matches the benchmark's design and pin it in the manifest" — is the closing rule. A, C, D collapse or dismiss the chapter's four-way distinction. |
| 8 | A | Chapter 04's "The success-criterion function" section names exactly these two failure modes with exactly these worked examples (red-shirt-SKU for over-specification → systematic under-report; delete-any-comment for under-specification → over-report), and prescribes exactly this pragmatic posture: "log the evaluator's decision reasoning per sample (which DB row it queried, which DOM element it looked for, which regex it applied) so a reviewer can audit systematic evaluator failure modes. A benchmark that ships evaluators as opaque functions and does not surface their reasoning is a benchmark whose numbers you should treat as approximate." The chapter also notes neither is fixable inside the harness — both are benchmark-authorship bugs (mod-102). B, C, D either deny the failure modes or invert the direction (over- vs under-). |
| 9 | B | Chapter 05's "Rubric design: three shapes" and "The judge, and its bias controls" sections together give exactly option B: the three shapes (milestone checklist with the state-based-not-sequence-based rule explicitly named; multi-dimensional anchored rubric on a 0–4 scale with concrete anchors; free-form judge critique with controlled failure-mode vocabulary), and the five transferred mod-105 bias controls (anchor the scale, position bias, length bias with the *specific* direction given — judges rate longer trajectories higher on "thoroughness" and lower on "efficiency" than humans — self-preference where a judge that is the same model as the agent systematically over-rates, and verbosity manipulation). The audit protocol κ thresholds (0.6 decision / 0.4 screening / below 0.4 do-not-use) are in the chapter's audit-protocol section and inform the use/re-anchor/do-not-use decision. A, C, D collapse the chapter's three-way design and the bias-control checklist. |
| 10 | C | Chapter 06's "Re-scoring without re-inferring" section is exactly this argument: "`inspect score` — given an existing eval log, run a *different* scorer against the same recorded trajectories without re-issuing inference calls. This is important for two reasons: Rubric iteration is free … Judge-drift audits are cheap." The corollary — "log everything. `Score.metadata` is where trajectory-level features you might want to re-analyze later live. Log the tool-call stats even if the current report does not use them; a future re-scoring pass can pull them out without re-running the agent" — is the chapter's rule. The "Wiring in the four Chapter 2 signals" section maps the vector onto `Score.value` + `Score.metadata` + Inspect's built-in usage logging, and the custom `@metric` aggregators promote metadata fields into the headline report alongside `accuracy`. A, B, D invert or dismiss the Inspect-specific plumbing the chapter is built around. |

---

## Scoring guide

- **9–10 correct.** You have internalised the module. Move on to the labs and exercises and start building the artifacts.
- **6–8 correct.** Re-read the chapters flagged by your wrong answers before starting the paired exercises. The most common weak spots after a first reading are Chapter 02's budget-is-part-of-the-task discipline (missed on question 3) and Chapter 04's four determinism strategies (missed on question 7); both pay back a second pass.
- **≤ 5 correct.** Work through the chapters again linearly. Chapters 03–06 are hard to apply if the trajectory-vector and budget framing from Chapter 02 is shaky, and Chapter 06 is hard to read without Chapter 01's "the four objects, reprised" section fresh.
