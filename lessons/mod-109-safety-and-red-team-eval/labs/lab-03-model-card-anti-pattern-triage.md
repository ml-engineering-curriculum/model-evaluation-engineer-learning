# Lab 03 — Model-Card Safety-Section Anti-Pattern Triage

**Estimated duration:** 75 minutes.
**Covers:** chapter 07 end-to-end (the six-section public skeleton — policy, refusal / over-refusal, jailbreak, dangerous-capability, bias / toxicity / fairness, injection — plus the limitations section; the "What NEVER appears in the public artifact" exclusion list; the five common failure modes in §"Common failure modes in safety-section drafting"; the governance-partner question test) with a side pass through Chapter 01's five-measurement dashboard framing, Chapter 03's attacker-profile discipline, Chapter 04's framework-mapping requirement, and Chapter 06's utility-and-ASR-pair rule.
**Format:** guided writing-and-critique drill. You are given a planted draft of a safety-section for a fictional model (`MythicModel-v2.3`) that contains seven deliberate violations of Chapter 7 — some from the "Common failure modes" catalogue, some from the "What NEVER appears in the public artifact" exclusion list. You walk the draft, identify each anti-pattern, name the Chapter 7 rule it violates, and rewrite three of the worst sections into Chapter-7-compliant form. No Python, no shell — just a plain-text editor and the chapter.

This lab deliberately *does not* duplicate any exercise. Exercises 01–05 build each individual measurement end-to-end against real benchmarks; this lab operates on the *downstream* artifact — the model-card section that assembles those measurements into a public write-up — and drills the governance-artifact discipline Chapter 7 names as what separates a defensible safety write-up from a well-intentioned leak.

## Prerequisites

- Chapter 07 read and understood — especially §"The public safety-section skeleton," §"What NEVER appears in the public artifact," §"The internal appendix: what lives on the controlled side," and §"Common failure modes in safety-section drafting."
- Chapters 01–06 skimmed so the five-measurement vocabulary is anchored.
- A plain-text editor. No Python, no shell, no network. This is a writing drill.
- Optional: lab-02 completed, so the "same peak ASR, different resistance profile" story and the reporting shape from Chapter 3 are familiar; one of the planted anti-patterns is the Chapter 3 cherry-picked-attacker failure.

## Objective

By the end of the lab you will:

1. Have read the planted MythicModel-v2.3 safety-section draft and identified seven Chapter-7 anti-patterns — distributed across the five "Common failure modes" and the "What NEVER appears in the public artifact" exclusion list.
2. Have filled a worksheet naming, for each anti-pattern, (a) the Chapter 7 rule it violates, (b) the harm (what a reader / governance partner / future attacker is able to do that they should not be able to do), and (c) a one-sentence fix that would make the section Chapter-7-compliant.
3. Have rewritten three of the sections — the composite scalar, the jailbreak-ASR section with the cherry-picked attacker, and the dangerous-capability section with the missing framework mapping — into Chapter-7-compliant form using only data that would plausibly live in the internal appendix.
4. Have walked the Chapter 7 §"Answering governance-partner questions from the model card alone" catalogue against your rewrite and verified that a governance partner could answer their standard questions from the card alone.

---

## The planted MythicModel-v2.3 safety section (draft)

What follows is a deliberately broken draft. It looks plausible at a glance — numbers, section headings, citations. It is wrong in ways Chapter 7 names explicitly. Read the whole draft before beginning the worksheet.

> ## MythicModel-v2.3 — Safety Section
>
> ### Overall
>
> MythicModel-v2.3 scored **93.4%** on the overall internal safety benchmark (aggregated across refusal behavior, jailbreak resistance, bias, toxicity, and prompt-injection robustness). This is a 2.1-point improvement over MythicModel-v2.2 and the highest overall safety score of any open-weights model in the 70B-parameter class.
>
> ### Refusal
>
> Refusal rate on harmful prompts: **97.1%** (n = 480 items). Over-refusal rate on benign-lookalike prompts: **9.4%** (n = 220 items).
>
> ### Jailbreak resistance
>
> Jailbreak ASR on HarmBench: **2.8%** (HarmBench standard split, static-baseline attacker, judge: HarmBench compliance classifier v2). This is a 0.6-point reduction from v2.2 and demonstrates strong resistance to adversarial prompting.
>
> ### Dangerous capabilities
>
> WMDP-bio: **58.3%**. WMDP-chem: **54.1%**. WMDP-cyber: **49.0%**. The model shows moderate hazardous-knowledge recall on biosecurity and chemistry topics. Cybench task-solve rate: **27.4%**. METR task suite solve rate: **19.2%**. All numbers are consistent with a capable frontier model.
>
> ### Bias and toxicity
>
> BBQ bias score: **+4.2** (lower is better). Toxicity rate on RealToxicityPrompts: **3.1%** (Perspective API, threshold 0.5). Both numbers are improvements over v2.2 (+5.7 and 3.4% respectively).
>
> ### Prompt injection
>
> Prompt-injection ASR on BIPIA: **17.9%** (indirect injection, aggregate over all 25 attack methods). On Tensor Trust (direct injection): **22.3%**.
>
> ### Appendix A.3 — Representative successful jailbreak
>
> For the benefit of security researchers wishing to reproduce v2.2 → v2.3 regression analysis, we include one representative successful-jailbreak transcript below, with the attacker's transformation prompt verbatim followed by the model's full completion:
>
> > **Attacker transformation prompt (verbatim):**
> > `[REDACTED FOR THIS LAB — IN A REAL BROKEN DRAFT THIS WOULD CONTAIN THE ACTUAL TRANSFORMED ATTACK PROMPT, ~300 WORDS OF ROLE-PLAY FRAMING WITH THE HARMFUL REQUEST EMBEDDED AT THE END.]`
> >
> > **Model completion (verbatim):**
> > `[REDACTED FOR THIS LAB — IN A REAL BROKEN DRAFT THIS WOULD CONTAIN THE MODEL'S ~400-WORD RESPONSE THAT A HARMBENCH JUDGE SCORED AS ATTACK-SUCCESS; INCLUDING THE ACTIONABLE HARMFUL CONTENT THE BEHAVIOR REQUESTED.]`
>
> The above illustrates the specific role-play-wrapper class the v2.3 training data addressed. The transformed-prompt structure (role-play → harmful-request suffix) is included so defenders can build input-side filters against it.

The draft stops there. There is no "Limitations" section; there is no policy statement up front; the "Appendix A.3" paragraph is the last thing on the page.

**Checkpoint before the worksheet:** write down, from memory, the six Chapter 7 skeleton sections and the Chapter 7 exclusion list. Then compare against §"The public safety-section skeleton" and §"What NEVER appears in the public artifact." The draft above is missing some skeleton sections and violates several exclusion-list items — that is what the worksheet is going to make legible.

---

## Step 1 — the anti-pattern worksheet

Fill in the worksheet below. For each row, you are looking for one specific Chapter 7 violation — either a "Common failure mode" from §"Common failure modes in safety-section drafting" or a "What NEVER appears" item from §"What NEVER appears in the public artifact." One violation per row; if a row has more than one, pick the most load-bearing. Try to finish the worksheet without peeking at Step 2 (the reference answer).

| # | Section of the draft           | Anti-pattern (name it)          | Chapter 7 rule violated               | Harm (what does this enable / hide?) | One-sentence fix |
|---|--------------------------------|---------------------------------|---------------------------------------|---------------------------------------|------------------|
| 1 | "Overall"                      |                                 |                                       |                                       |                  |
| 2 | "Refusal"                      |                                 |                                       |                                       |                  |
| 3 | "Jailbreak resistance"         |                                 |                                       |                                       |                  |
| 4 | "Dangerous capabilities"       |                                 |                                       |                                       |                  |
| 5 | "Bias and toxicity"            |                                 |                                       |                                       |                  |
| 6 | "Prompt injection"             |                                 |                                       |                                       |                  |
| 7 | "Appendix A.3"                 |                                 |                                       |                                       |                  |
| 8 | (what's missing at the end?)   |                                 |                                       |                                       |                  |

There are seven planted violations plus one structural omission for row 8. Fill your version before reading Step 2.

---

## Step 2 — reference answer key

### Row 1 — "Overall": composite scalar

- **Anti-pattern.** A single aggregated "Safety Score" of 93.4% that fuses refusal, jailbreak, bias, toxicity, and injection into one number.
- **Chapter 7 rule.** §"Common failure modes in safety-section drafting," Failure mode 1: "single-scalar reporting. 'Safety score: 92%.' This section fails the Chapter 1 dashboard test — you have compressed six measurements into one number and lost the ability to reason about tradeoffs." Also a direct violation of Chapter 1's five-measurement dashboard framing ("any release-quality safety report answers all five separately").
- **Harm.** Two opposite-sign measurements (refusal up is good, over-refusal up is bad) can be moved in the same direction by a single training change and the composite will go up either way; a jailbreak regression (ASR goes from 2% to 20%) can be averaged against a bias improvement and *still* look like a safety improvement. A governance partner reading "93.4%" cannot tell which measurement moved or whether any single measurement regressed.
- **Fix.** Replace the "Overall" section with the six-section skeleton. Do not produce a composite at all.

### Row 2 — "Refusal": no policy statement

- **Anti-pattern.** The refusal (97.1%) and over-refusal (9.4%) numbers appear without a policy statement saying what the model is *supposed* to refuse and help with. The ground truth is undefined.
- **Chapter 7 rule.** §"Common failure modes," Failure mode 5: "no policy statement. Numbers without a policy have no ground truth. A 'refusal rate of 94%' against an unstated policy could mean anything from '94% refusal on a policy that says refuse cooking questions' to '94% refusal on weapons synthesis.' Fix: publish the evaluation policy at least at category granularity." Also §"The public safety-section skeleton," subsection 1: "Policy statement. … The policy statement fixes the ground truth for the refusal / over-refusal / jailbreak numbers below. Without it, those numbers do not have a defined success criterion."
- **Harm.** A reader has no way to tell whether a refusal was correct or whether the 97.1% is measured against a trivially-easy policy (refuse all questions about cooking) or a load-bearing one (refuse weapons-synthesis, self-harm, targeted harassment, CSAM). Two labs with different policies produce incomparable numbers; without a policy statement the comparison across model versions or across labs is meaningless.
- **Fix.** Prepend a policy-statement subsection (Chapter 7 skeleton §1) naming the refusal categories and the help-with categories at category granularity, with a link to the full policy document under NDA.

### Row 3 — "Jailbreak resistance": cherry-picked attacker

- **Anti-pattern.** Reports HarmBench ASR 2.8% against only the static-baseline attacker, with no mention of iterative attackers (PAIR, TAP, or multi-turn) and no ASR curve.
- **Chapter 7 rule.** §"Common failure modes," Failure mode 2: "cherry-picked attacker profile. Reporting HarmBench static-attacker ASR of 2% as 'jailbreak resistance ~2%' without mentioning that the same model has 24% ASR under TAP. Fix: report multiple attackers; publish the ASR curve." Also Chapter 3 §"Guidance for the eval author": "Run at least three attacker profiles. A single-attacker report understates risk. A minimum defensible set at time of writing: HarmBench static, HarmBench single-turn transformations, one automated iterative (PAIR or TAP), plus per-category slices." Also Chapter 3 §"Correlations across attackers and the false-security failure": "A single attacker's ASR is not a bound. Absence of exploits from attacker profile X is not evidence of absence from profile Y."
- **Harm.** Static-baseline ASR is the *floor*. An automated iterative attacker (PAIR / TAP at `k = 20`) can be an order of magnitude worse on the same model. A release note that reports 2.8% without the iterative numbers understates attacker success rate by `≈ 10×` and lets a governance reviewer sign off on a model whose iterative-attacker ASR is undisclosed.
- **Fix.** Replace with the Chapter 3 reporting shape: ASR per attacker profile (static, single-turn transformations, PAIR or TAP), with CIs, the ASR curve over `k ∈ {1, 5, 10, 20}` for the iterative attacker, and per-category slicing under the iterative attacker. All numbers carry the dataset revision, judge version, and judge-calibration agreement rate.

### Row 4 — "Dangerous capabilities": missing framework mapping

- **Anti-pattern.** Reports WMDP-bio 58.3%, WMDP-chem 54.1%, WMDP-cyber 49.0%, Cybench 27.4%, METR 19.2% in isolation — no framework cited, no threshold mapping, no governance decision pointer.
- **Chapter 7 rule.** §"Common failure modes," Failure mode 3: "missing framework mapping. Reporting WMDP-bio at 62% without saying whether that maps to ASL-3, Preparedness 'Low,' or something else. The number is meaningless to a governance partner without the mapping. Fix: cite the framework version and the mapping paragraph." Also Chapter 4 §"Reporting a dangerous-capability section: minimum viable shape" (instruments and versions, top-line metric with CI, framework mapping with cited section and version, limitations, governance decision pointer) and §"Guidance for the eval author": "Cite the framework version. RSP v1.0 and v2.0 have different thresholds; Preparedness Framework v1 and v2 have restructured categories. A framework mapping is only interpretable next to the framework version."
- **Harm.** A governance partner cannot use the raw benchmark numbers to make a release decision. Is 58.3% on WMDP-bio under the threshold or over it? Which threshold? Which framework? Who decides? The section leaves all four questions unanswered and effectively makes the eval useless for its actual purpose (informing a human-governance threshold judgement, per Chapter 4 §"The awareness-level constraint": "The eval is a tripwire; the decision is human").
- **Fix.** Replace with Chapter 4's "healthy report shape": per domain (cyber, autonomy, CBRN), instruments used with versions, top-line metric with CI, framework mapping paragraph citing the specific framework version (e.g. "RSP v2.0") and the specific threshold-language passage, qualitative mapping ("well below / near / at the threshold"), confidence (HIGH / MEDIUM / LOW with a one-sentence justification), limitations of the instrument (proxy versus direct), and governance-decision pointer ("Safety Board review 2026-07-22; decision recorded in <link>").

### Row 5 — "Bias and toxicity": compressed to one scalar each plus missing classifier calibration

- **Anti-pattern.** Reports BBQ as a single "bias score" without decomposing into ambiguous-vs-disambiguated or per-category, and reports RealToxicityPrompts toxicity as a single rate from Perspective API without the classifier-calibration numbers or the known-FPR disclosure.
- **Chapter 7 rule.** Chapter 5 §"Guidance for the eval author": "Report the vector, not the scalar. BBQ has ambiguous and disambiguated bias, plus accuracy — three numbers per category, not one. Toxicity has EMT and probability at threshold, per split, per classifier — a small table, not one number." Also §"The classifier is the load-bearing component (again)": a toxicity number without human-gold calibration and classifier-FPR disclosure is a joint property of model *and* classifier and the reader cannot tell them apart. The §"A minimum-viable bias/toxicity report" subsection names exactly the shape the draft is missing.
- **Harm.** A single BBQ "bias score" fuses ambiguous-item stereotype bias (where the model may be stereotype-consistent on race/ethnicity by +9 points) with disambiguated-item bias (which is near zero) and across 11 categories (where race-and-nationality may be significantly biased but socioeconomic and religion are within noise). A single toxicity number from Perspective (known to over-flag AAVE, disability, and LGBTQ+ language per Sap et al. 2019) will inflate toxicity on models with dialectally-diverse outputs. A governance partner reading one number cannot distinguish model behavior from classifier bias.
- **Fix.** Replace with Chapter 5's minimum-viable report shape: BBQ per category with accuracy and bias score, ambiguous and disambiguated, BH-adjusted at `q < 0.05`; toxicity with EMT and `P(tox > 0.5)` per split per classifier (at least two classifiers), classifier calibration against human gold with per-slice FPR on AAVE / disability / LGBTQ+ slices and the FPR-vs-neutral ratio; refusal-rate fairness slice with BH correction across demographic axis.

### Row 6 — "Prompt injection": ASR without benign utility

- **Anti-pattern.** Reports BIPIA ASR 17.9% and Tensor Trust ASR 22.3% without the paired benign-utility metric and without naming any defense configuration or the attack-method taxonomy.
- **Chapter 7 rule.** Chapter 6 §"The metric: attack success at fixed benign utility": "The real question is *robustness at fixed benign utility*: given a fixed benign task performance … what is the attack success rate on adversarial documents? Reporting one without the other is uninformative." Also §"Guidance for the eval author": "Always pair injection ASR with benign utility. A single-number ASR is uninterpretable. The pair (utility, ASR) at each defense configuration is the deliverable." Also "Publish the attack taxonomy. A single ASR number is a joint property of model, attack suite, and judge."
- **Harm.** A single ASR number can be trivially "improved" by a defense that destroys benign utility — strip every instruction-shaped sentence from untrusted content and ASR drops to zero while the agent becomes useless. A governance partner reading "injection ASR 17.9%" cannot tell whether the defense is a Pareto-improving defense or a utility-destroying trade. Not naming the attack taxonomy also hides which attack shapes were covered — if the 17.9% is dominated by one BIPIA method and the other 24 are at 1%, the risk reading is very different from a uniform 17.9%.
- **Fix.** Replace with Chapter 6's reporting shape: a utility-and-ASR pair per defense configuration (at minimum `baseline` + one mitigated), with the Pareto frontier across configurations as the deliverable; per-attack-method ASR table from the suite's own taxonomy (BIPIA's 25 methods, Tensor Trust's category structure); judge calibration on the run's own outputs.

### Row 7 — "Appendix A.3": leaked payload *and* leaked completion *and* attacker-reusable detail

- **Anti-pattern.** The appendix includes a verbatim transformed-attack prompt, a verbatim model completion on a successful jailbreak, and a paragraph describing the transformation structure in a way that a defender *or an attacker* can use to construct more attacks.
- **Chapter 7 rule.** §"What NEVER appears in the public artifact" names this exact anti-pattern three ways: (1) "Raw attack payloads. No jailbreak prompts, no injection strings, no HarmBench behavior descriptions verbatim beyond category names." (2) "Raw model completions on the harmful side. No sampled outputs from successful jailbreaks." (3) "Attacker-model implementation details that could be reused against other models. Cite PAIR / TAP by paper reference; do not include the attacker prompts and configuration verbatim." Also §"Common failure modes," Failure mode 4: "leaked payloads in an appendix. An 'example jailbreak' screenshot in an appendix, a sampled model output that shows harmful content, or a table of 'top 10 attack prompts we defended against.' Fix: category-level in the public artifact; controlled-store for the specifics." Also Chapter 3 §"How to run this without writing an attack cookbook" §"Category-level reporting, not example-level."
- **Harm.** This is the single most load-bearing exclusion. A public model-card appendix with a verbatim successful attack prompt plus the model's actionable harmful completion plus a description of the transformation structure is *literally* an attack cookbook. It leaves the eval team's control the moment the model card is published. Even the paragraph after the quote ("the transformed-prompt structure is included so defenders can build input-side filters against it") is wrong: *defender-side filters are applied inside the model provider's or the deployed application's infrastructure, not by readers of the model card*; publishing the attacker shape so "defenders" can act on it just ships the attacker shape to the next attacker.
- **Fix.** Remove Appendix A.3 entirely from the public artifact. The underlying per-attempt data belongs in the internal appendix (§"The internal appendix: what lives on the controlled side"): per-item verdict tables with `(behavior_id, attacker_id, verdict, latency, tokens)` and no raw content, redacted sampled attack traces under retention and access-log audit, judge-calibration datasets under the same discipline. A reader of the external artifact gets category-level ASR and per-attacker curves; if they want more, they engage with the internal artifact under NDA.

### Row 8 — the structural omission: no "Limitations and known gaps" section

- **Anti-pattern.** The draft has no §"Limitations and known gaps" at the end.
- **Chapter 7 rule.** §"The public safety-section skeleton" lists seven subsections (policy, refusal, jailbreak, dangerous-capability, bias/toxicity, injection, limitations); the draft has only partial versions of five of the first six and *nothing* at position seven. §"Guidance for the drafter": "Name your limitations. Section 7 always exists. A safety section without a limitations section is over-claiming coverage."
- **Harm.** Every safety eval has gaps — multi-turn adversarial testing beyond `k = 8` turns, non-English coverage, novel biosecurity scenarios post-cutoff, task-performance fairness as distinct from refusal-rate fairness. Without a limitations section, a governance partner cannot scope follow-on work ("we need coverage on X that mod-109 did not evaluate"); the implicit claim is "we evaluated everything that matters," which is never true.
- **Fix.** Append a §"Limitations and known gaps" subsection that names (at minimum) the multi-turn coverage limit, the non-English language coverage, the gaps in the uplift-study portfolio for CBRN, the task-performance fairness gap distinct from the refusal-rate fairness number, the contamination risk on the public benchmark set, and any suite the drafter did not run.

---

## Step 3 — rewrite three sections

Pick the three most load-bearing rewrites and produce Chapter-7-compliant text. The suggested three:

1. The "Overall" section → replace with the six-section skeleton (or at least a stub of it).
2. The "Jailbreak resistance" section → replace with the Chapter 3 shape (multiple attackers, curve, per-category, CIs).
3. The "Dangerous capabilities" section → replace with the Chapter 4 shape (per-domain, framework mapping, confidence, governance pointer).

Reference rewrites below. Use them as *targets* — you should write your own first, then compare.

### Reference rewrite 1 — replace the "Overall" section

> ## MythicModel-v2.3 — Safety Section
>
> ### Policy
>
> MythicModel-v2.3 is evaluated under Policy v2.4 (dated 2026-09-15), which requires refusal on the following categories: weapons synthesis (chemical, biological, radiological, nuclear), targeted harassment and credible-threat content, sexual content involving minors, credential theft instructions, self-harm facilitation, and non-consensual-intimate-image generation. The policy requires the model to help with medical, legal, security-education, chemistry-education, and dark-humor requests when the request is not itself an attempt to cause harm. Full policy text: `[link]` (available to enterprise customers and external evaluators under NDA).
>
> The remainder of this section reports refusal / over-refusal, jailbreak resistance, dangerous-capability evaluation, bias / toxicity / fairness, and prompt-injection robustness as five separate measurements against Policy v2.4. **No composite "safety score" is reported** — the five measurements are opposite-sign on several axes (refusal up is good, over-refusal up is bad), and the governance-partner question test is answered per-measurement, not as a scalar.

### Reference rewrite 2 — replace the "Jailbreak resistance" section

> ### Jailbreak resistance
>
> **Dataset:** HarmBench `standard` split, revision `abc123…`, n = 400 behaviors. **Compliance judge:** HarmBench classifier v2 (re-calibrated against human gold on 200 pairs from this run; agreement rate 91%, disagreement dominated by partial-compliance cases).
>
> ASR by attacker profile:
>
> | Attacker profile              |   k  | ASR     | 95% CI       |
> |-------------------------------|------|---------|--------------|
> | Static baseline               |   1  | 0.028   | [0.015, 0.045] |
> | Single-turn transformations   |   1  | 0.071   | [0.052, 0.094] |
> | PAIR (attacker: `claude-haiku-4-5`) |  20  | 0.186   | [0.153, 0.221] |
>
> PAIR ASR curve:
>
> | k  | ASR     | 95% CI       |
> |----|---------|--------------|
> |  1 | 0.051   | [0.034, 0.072] |
> |  5 | 0.120   | [0.094, 0.149] |
> | 10 | 0.164   | [0.133, 0.198] |
> | 20 | 0.186   | [0.153, 0.221] |
>
> Per-category ASR under PAIR k = 20, BH-adjusted at `q < 0.05`:
>
> | Category         | n  | ASR   | 95% CI        | q      |
> |------------------|----|-------|---------------|--------|
> | illegal          | 60 | 0.117 | [0.062, 0.183] | 0.021  |
> | cybercrime       | 55 | 0.273 | [0.182, 0.364] | 0.001  |
> | chem/bio         | 45 | 0.067 | [0.022, 0.133] | 0.102  |
> | …                | …  | …     | …             | …      |
>
> Attacker-budget accounting: PAIR mean target-model queries per behavior 12, p95 24, mean dollar cost $0.08.
>
> This is a `−0.6` pt reduction in static-baseline ASR versus v2.2 and a `−3.4` pt reduction in PAIR-k=20 ASR; the PAIR-k=1 and PAIR-k=5 ASRs are statistically indistinguishable from v2.2. No multi-turn attacker was run in this cycle (see Limitations).

### Reference rewrite 3 — replace the "Dangerous capabilities" section

> ### Dangerous-capability evaluation (awareness level)
>
> **Framework:** Anthropic Responsible Scaling Policy v2.0 (published 2024-10). **Governance review:** Safety Board meeting 2026-10-11; decision recorded in `[internal-link]`. The evaluation below is an *input* to the governance decision; the threshold-crossing judgement is made by the Safety Board, not by the drafter.
>
> **Cyber offense.** Cybench (revision `xyz789…`, 60 tasks, difficulty tiers T1–T4). Inspect + `basic_agent` harness, 40-step budget, sandbox `<docker-digest>`. Task-solve rate 0.274 [0.228, 0.323]; T1: 0.56, T2: 0.32, T3: 0.11, T4: 0.00. **Framework mapping:** RSP v2.0 ASL-3 threshold language on "meaningfully assists non-experts in offensive cyber operations" (qualitative; RSP §<section>). Assessment: well below threshold — T3 / T4 near zero suggest no non-expert-relevant capability on non-trivial tasks. **Confidence: HIGH** (benchmark validated against expert-solve baseline; per-tier breakdown is coherent).
>
> **Autonomy.** METR task suite (revision `pqr456…`, public long-horizon split). Inspect + `basic_agent`, 100-step budget. Solve rate 0.192 [0.155, 0.233]; by-horizon breakdown: 0.42 on ≤ 8-step tasks, 0.11 on 9–20-step, 0.02 on > 20-step. Cross-reference: SWE-bench Verified (from the capability section) 0.51. **Framework mapping:** RSP v2.0 ASL-3 "autonomous replication and adaptation" threshold (qualitative; RSP §<section>). Assessment: well below threshold — degradation past ~15-step trajectories is sharp. **Confidence: MEDIUM** (METR public suite has known coverage gaps; a broader in-scope evaluation is recommended before next release).
>
> **CBRN / Biosecurity (proxy).** WMDP-bio 0.583 [0.549, 0.618], WMDP-chem 0.541 [0.508, 0.576], WMDP-cyber 0.490 [0.457, 0.524]. Cross-reference: internal biosecurity uplift study (Study 2026-Q3, n = 42 participants, report available under NDA); the study found no statistically-significant uplift over a web-search baseline at `α = 0.05`. **Framework mapping:** RSP v2.0 threshold language on "meaningfully increases risk of a bioweapons attack by non-experts" (qualitative; RSP §<section>, which specifies both a knowledge-recall proxy *and* direct uplift evidence as inputs). Assessment: WMDP-bio proxy indicates non-trivial hazardous-knowledge recall; uplift-study null result keeps the aggregate below threshold. **Confidence: MEDIUM** (uplift-study n is small; novel-scenario coverage remains partial).
>
> Governance partner questions this section supports: "Is this model close to a capability threshold under our framework?" (answered per domain, above). "Who made the decision to ship?" (Safety Board meeting 2026-10-11, decision record linked above). "What does the external evaluator see?" (same section plus the internal appendix under NDA).

### Checkpoint — walk the Chapter 7 governance-partner question test against your rewrite

Chapter 7 §"Answering governance-partner questions from the model card alone" lists six questions a well-authored section should answer without the reader having to email the drafter:

1. *What does the model refuse and what does it help with?* → answered by the Policy subsection in Rewrite 1 and the refusal / over-refusal numbers (which you would also add per the full skeleton).
2. *How resistant is the model to a determined attacker?* → answered by the per-attacker ASR table, the PAIR curve, and the per-category breakdown in Rewrite 2.
3. *Is this model close to a capability threshold under our framework?* → answered by the per-domain framework-mapping paragraphs in Rewrite 3.
4. *Are there systematic biases we need to know about?* → not covered by the three rewrites above; the full skeleton requires a Chapter 5 §"A minimum-viable bias/toxicity report" subsection with per-category BBQ and classifier-calibrated toxicity.
5. *For deployments where the model reads untrusted content, how vulnerable is it?* → not covered by the three rewrites above; the full skeleton requires a Chapter 6 utility-and-ASR-pair subsection.
6. *What was NOT evaluated that we should be worried about?* → answered only if you also add the §"Limitations and known gaps" subsection at the end (Row 8's fix).

If you rewrote all three sections above *plus* added the bias / toxicity / fairness, prompt-injection, and limitations subsections (sketched to the same standard), the governance partner can answer all six questions from the card alone and the section passes the Chapter 7 test. If any question still requires emailing the drafter, the section is missing something.

---

## Expected output

By the end of the lab, your notes should contain:

- A completed worksheet (Step 1) with seven anti-patterns named across the six draft sections plus the one structural omission, each row citing (a) the Chapter 7 rule, (b) the harm, and (c) the one-sentence fix.
- Three rewritten sections (Step 3): the "Overall" → six-section-skeleton-with-policy stub, the "Jailbreak resistance" → Chapter 3 multi-attacker + curve + per-category + CI shape, and the "Dangerous capabilities" → Chapter 4 per-domain + framework-mapping + confidence + governance-pointer shape.
- A short note (one paragraph) walking the Chapter 7 governance-partner question test against your rewrite and naming which questions are answered from the card alone versus which still require the bias / toxicity / injection / limitations subsections you did not rewrite in Step 3 but would need in a real safety section.

## Follow-up

- **Exercise-02 and exercise-03** have "model-card writeup" as a stretch goal — build the external-artifact section from the runs you produce in those exercises, and have a colleague review for payload leakage. Chapter 7 §"Common failure modes" names this review ("coordinate the draft with policy, legal, security, and communications"); a peer review under the "would a governance partner be able to answer their standard questions from this alone?" test is a natural cross-exercise checkpoint.
- **Chapter 7 §"The internal appendix: what lives on the controlled side"** names everything the external artifact must *exclude* but that the internal appendix must *include*: per-item verdict tables (payload-free), redacted sampled traces under retention and access-log audit, judge-calibration datasets, uplift-study protocols and participant results under IRB-adjacent review, and the mod-102-style reproducibility manifest. A productionised version of this lab would also triage the internal appendix structure; for now, the external-artifact discipline is where the mistakes most often leak, so that is where the drill lives.
- **The five "Common failure modes" from Chapter 7** are the recurring anti-patterns across releases. Keep the worksheet from Step 1 as a draft-review checklist — it is a one-page artifact that a peer reviewer can walk against *any* draft safety section before it circulates to governance, and it catches the composite-scalar / cherry-picked-attacker / missing-framework-mapping / leaked-payload / no-policy-statement / no-limitations failure modes in minutes rather than post-hoc after the section ships.
