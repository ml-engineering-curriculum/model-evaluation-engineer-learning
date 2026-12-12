# Quiz 01 — Benchmark Engineering: Sourcing, Labelling, Decontamination, Versioning, Holdouts

**Module:** mod-102-benchmark-engineering
**Format:** 12 multiple-choice questions, one correct answer each.
**Estimated effort:** 25 minutes.
**Covers:** chapters 01–07 of this module.
**How to use:** work through the questions without referring back to the chapters; then compare with the answer key at the bottom. Each explanation cites the chapter you should re-read if you missed the question.

---

## 1. You are building an eval and want to pull Stack Overflow questions posted in 2019 as items. The model under evaluation has a 2022 pretraining cutoff. Which stance does chapter 01 tell you to default to?

A. The items are fine to use for scoring; the CC-BY-SA license permits redistribution, so the eval is valid.
B. Treat the items as memorized-until-proven-otherwise for that model; a 2019 Stack Overflow post is overwhelmingly likely to have been in the pretraining corpus.
C. Treat the items as uncontaminated unless a surface n-gram detector fires later.
D. Treat the items as contaminated only if the model's model card lists Stack Overflow by name.

---

## 2. A junior engineer's ingestion script leaves the `license` field empty for items whose license page was unreadable. Chapter 01 flags this as wrong. Why?

A. Blank fields break the downstream Parquet writer.
B. Empty strings sort differently than `null` and will corrupt the content hash.
C. A blank license is a silent claim of public domain; use the explicit `NOASSERTION` identifier when the license is unknown, so the gap is queryable.
D. Chapter 01 requires a `CC0-1.0` fallback whenever a license cannot be determined.

---

## 3. Someone proposes adding `prompt_prefix` and `prompt_suffix` columns to every row of `data/public_test.jsonl` so prompt templates can be swapped per item. Chapter 02's position?

A. Fine — per-item prompts allow domain-specific tuning that a single template cannot.
B. Fine, but only on the `dev` split, so `public_test` stays canonical.
C. Wrong: the prompt template belongs in `task.yaml`. If every row carries the template, a template edit requires rewriting every row and you can no longer tell whether a score change came from the model or from a template edit.
D. Wrong only because the `item_id` scheme changes when the suffix changes.

---

## 4. A dataset has natural groupings (multiple items per source URL). You use a row-level random split, with a logged seed, between `dev` and `public_test`. What does chapter 02 say happens?

A. Nothing — row-level random splits with a seed are the chapter's recommended default.
B. The split is reproducible but leaks the URL across splits: same-URL rows in both splits mean the "test" items share hidden structure with "dev." Assign at the group level, not the row level.
C. The split is fine as long as `splits.yaml` records the strategy name.
D. The split under-represents rare slices and should be stratified; grouping is irrelevant.

---

## 5. A pilot's IAA is below target. A second pilot with revised instructions is still below target, and the disagreement log shows annotators genuinely differ on whether borderline cases are "harm" or not because their notions of harm differ. What does chapter 03 recommend?

A. Run a third pilot with a fresh annotator pool and tighter rules; IAA failures are always instruction-design failures.
B. Switch to majority voting across more annotators to drive agreement up mechanically.
C. Stop and rethink the construct — this is a construct-definition problem, not an instructions problem. Fix it upstream or split the label into sub-constructs.
D. Lower the IAA target and ship.

---

## 6. Two annotators both label every item of a highly imbalanced binary dataset (95% positive) as "positive." Raw agreement is 100%. What does chapter 04 say about reporting that number as a quality claim?

A. 100% agreement is 100% agreement — there is nothing to add.
B. Raw agreement is inflated by the base rate; a chance-corrected statistic like Cohen's κ reveals that the annotators measured nothing. Report both raw agreement and κ.
C. Raw agreement is wrong because the design needed three annotators; add one and re-measure.
D. The dataset is too small for any agreement statistic at this prevalence.

---

## 7. A benchmark's gold set has been in production for 18 months and has never been re-annotated. What does chapter 04 call out as the risk, and what's the operational response?

A. No risk — kappa measured at release is a permanent property of the gold.
B. Risk is annotator fatigue only; rotate annotators but keep the gold frozen.
C. Instruction drift, annotator drift, and construct drift can all move what the gold is actually measuring; the response is scheduled gold rotation — re-annotate a stratified sample on a cadence and reconcile differences.
D. Risk is purely legal (license expiry); re-verify the license and move on.

---

## 8. A benchmark item asks "What is the capital of France?"; a corpus document says "The capital city of France is Paris." Why does chapter 05 argue a serious contamination report runs *both* n-gram and embedding detectors rather than only one?

A. The pair catches different failure modes: n-gram misses paraphrases and translations (zero n-gram overlap, high embedding similarity), while embedding over-flags on independent items about the same topic. Each covers the other's blind spot.
B. Embedding is strictly more accurate; n-gram is included only for backwards compatibility.
C. N-gram is strictly cheaper; embedding is a backup if the n-gram detector is unavailable.
D. Running both lets you compute a weighted ensemble score, which chapter 05 names as the headline metric.

---

## 9. A contamination report flags 15% of items for a frontier model. What option does chapter 05 tell you to *reach for first*, and what option does it explicitly warn against?

A. Reach first: silently drop the flagged items so the headline number stays clean. Warn against: deprecating the benchmark prematurely.
B. Reach first: report the contaminated subset separately alongside the clean subset's number, so consumers can decide. Warn against: silently dropping flagged items without logging the drop.
C. Reach first: immediately deprecate the benchmark. Warn against: continuing to use it under any circumstances.
D. Reach first: suppress the report until a successor exists. Warn against: publishing the report before a legal review.

---

## 10. You fix a small bug in `evaluator.py` — a missing whitespace strip — that changes any reported score on the benchmark. What is the minimum appropriate version bump under chapter 06, and what artifact does it require?

A. PATCH — it is a bug fix in code, not in data; no delta report needed.
B. MINOR — the evaluator hash moves and scores shift; the release must ship a delta report against a reference model that shows the per-slice pre/post change.
C. MAJOR — any score-changing edit breaks comparability by definition and retires the headline number.
D. No bump — a bug fix is backwards-compatible with past scores.

---

## 11. A benchmark ships both `public_test` and a stratified `private_test` of the same size, drawn from the same distribution. A specific model scores noticeably higher on `public_test` than on `private_test`; the gap survives a re-run. What signal does chapter 07 say this is?

A. Nothing in particular — public-vs-private variance within a few points is normal.
B. A sampling design bug; regenerate the two splits.
C. An adaptation signal for that specific model — contamination, targeted fine-tuning, or prompt-engineering against the public leaderboard. The private number is the more trustworthy one for that model, and the gap belongs in the model card alongside the primary numbers.
D. A labelling error in the private set; re-adjudicate the private items.

---

## 12. Your benchmark ships 50 *public* canaries with a documented filter regex in the README, and no private canaries. Chapter 07's position?

A. Sufficient — a documented public canary with a filter regex is the chapter's recommended complete design.
B. Insufficient — public canaries detect only careless inclusion (good-faith operators filter them out), while private canaries are the actual detector against operators who don't filter or who filter only the published list. Ship both.
C. Insufficient only if the benchmark is shipped to a leaderboard.
D. Insufficient because the canary batch size should be larger than 50.

---

## Answer key

| Q | Answer | Why |
|---|---|---|
| 1 | B | Chapter 01's contamination-story section is explicit: "An eval item scraped from a Stack Overflow question posted in 2019 has to be treated as memorized-until-proven-otherwise for any model whose pretraining cutoff is 2020 or later." License permits redistribution but says nothing about pretraining inclusion. |
| 2 | C | Chapter 01's per-item provenance schema: "Use `NOASSERTION` explicitly when you do not know — never leave the field blank; a blank license is a silent claim of public domain." `unknown` is queryable; a missing column is not. |
| 3 | C | Chapter 02's schema commandment: "Do not put the prompt template in the item." Template-in-row conflates model-score change with template edits and forces a rewrite of every row to change the prompt. The template belongs in `task.yaml`, versioned separately. |
| 4 | B | Chapter 02 on split design: "If your data has natural groupings — dialogues, users, source URLs, question templates — assign at the group level, not the row level. Same-user rows in both dev and test leak the user; same-template rows leak the template." A logged seed makes the leak reproducible, not acceptable. |
| 5 | C | Chapter 03's "When to run more than one pilot": stop and rethink the construct if the second pilot's IAA is still below target *and the residual disagreements are about the phenomenon, not the rule* — a construct-definition problem that no amount of rewording fixes. |
| 6 | B | Chapter 04 opens with exactly this example: raw agreement is inflated by the base rate; chance-corrected statistics ask how much agreement exceeds what random labelling with the same marginals would produce. Report both so a reader can see which regime they are in. |
| 7 | C | Chapter 04's gold-rotation section names three drifts — instruction, annotator, construct — and says a never-rotated gold on a year-plus benchmark is a construct-validity risk. The operational response is scheduled re-annotation of a stratified sample with reconciliation. |
| 8 | A | Chapter 05 is explicit that embedding catches what n-gram misses (paraphrases, translations, reformatting) and n-gram catches topically-similar false positives that embedding cannot distinguish. "Use it alongside n-gram, not instead of." |
| 9 | B | Chapter 05's "What to do when the detector fires" lists the options in order and names (1) reporting the contaminated subset separately as the first-reach. It also explicitly warns: "Do not silently drop flagged items" — drops must be logged in the release notes and reflected in the manifest. |
| 10 | B | Chapter 06: "Evaluator bug fix. MINOR. The delta report must show the pre/post score change per slice for the reference model." And "A change to any of the three hashes is at least a MINOR bump." PATCH is for score-neutral changes only. |
| 11 | C | Chapter 07's "What the public/private gap tells you": a model-specific gap that survives a rerun is an adaptation signal — contamination, targeted fine-tuning, or prompt-engineered leaderboard optimization. The private number is more trustworthy for that model and the gap goes in the model card. |
| 12 | B | Chapter 07's "Two canary variants worth knowing": public canaries detect "careless, not adversarial, inclusion" because good-faith operators filter them out; private canaries are what prove inclusion against operators that filter the public list or ignore it entirely. "Ship both. Public canaries are a courtesy; private canaries are the actual detector." |

---

## Scoring guide

- **11–12 correct.** You have internalized the module. Move on to the exercises and start building the artifacts.
- **8–10 correct.** Re-read the chapters flagged by your wrong answers before starting the paired exercise.
- **≤ 7 correct.** Work through the chapters again linearly; chapters 05–07 are hard to apply if 01–04 are shaky.
