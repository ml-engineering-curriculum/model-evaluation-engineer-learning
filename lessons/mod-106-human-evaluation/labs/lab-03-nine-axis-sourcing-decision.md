# Lab 03 — The Nine-Axis Sourcing Decision on Three Scenarios

**Estimated duration:** 75 minutes.
**Covers:** chapter 07 end-to-end (the nine tradeoff axes, the four recurring configurations, the six-step decision procedure, the cost-model decomposition, and the data-residency failure mode), with a side pass through chapter 05 (adjudication cost as a cost-model line item) and chapter 01 (the gold / silver split that the cost model allocates).

**Format:** guided scenario walkthrough. You are given three canned scoping briefs for human-evaluation sourcing decisions — a commodity preference-labelling study, an expert medical-safety eval, and a high-volume regulated-industry program. For each, you complete the Chapter-07 nine-axis worksheet, eliminate modes that violate hard constraints, estimate total cost of ownership with the Chapter-07 decomposition, and write the one-page defensible sourcing decision Chapter 07 requires. No vendor calls, no NDA scoping — just the discipline of writing the decision down in the shape a reviewer can push back on.

## Prerequisites

- Chapter 07 read and understood; Chapter 05's "adjudication rate as a health signal" section skimmed so adjudication cost in the cost model is grounded.
- A plain-text editor — no Python required (this lab is a writing drill, not a compute drill).
- Optional: a spreadsheet for the cost-model arithmetic in Step 3.

## Objective

By the end of the lab you will:

1. Have applied the Chapter-07 nine-axis worksheet to three scoping briefs and named which axes are *hard constraints* (mode-eliminators) vs. *soft weights* (cost / quality tradeoffs).
2. Have identified for each brief which of the four Chapter-07 recurring configurations ("fast and cheap on a general task" / "complex tasks with vendor QC" / "domain expertise on demand" / "full-time, in-house, high-stakes") is the primary candidate and which are eliminated.
3. Have produced a total-cost-of-ownership estimate using the Chapter-07 decomposition — platform fee + per-label annotator pay + adjudication cost (scaling with adjudication rate) + amortized tooling + amortized management — on realistic order-of-magnitude numbers, and named the two lines Chapter 07 says get missed most often.
4. Have written a one-page defensible sourcing decision per brief in the shape Chapter 07 requires: "named mode, estimated cost per week, expected κ range with justification, and the fallback if the primary mode fails to hit the quality bar."

This lab deliberately does *not* ask you to collect real vendor quotes (prices change weekly and the exercise should outlast them), to actually run a 200-item pilot with a vendor (that is the final step of the Chapter-07 decision procedure and a separate project), or to set up a BAA / GDPR DPA (a legal / procurement workflow). It is a tight drill on the *decision writing* itself — the artifact Chapter 07 says is "what a reviewer or a manager can push back on."

---

## The three briefs

Read each brief fully before starting any worksheet. The briefs are engineered to pull the decision toward different corners of the Chapter-07 tradeoff space; the point of running three in sequence is to see that the same procedure produces defensibly-different answers depending on the constraints.

### Brief 1 — commodity dialogue preference labelling

- **Task.** Pairwise preference labelling on open-domain chat responses (A vs. B vs. tie). The reference eval shape is Chatbot Arena's.
- **Volume.** 5,000 pairs per week, sustained for 12 weeks (so ~60,000 pairs total), ramping up over the first 3 weeks.
- **Quality bar.** Pairwise κ ≥ 0.5 vs. an adjudicated gold slice is acceptable; the labels feed a weekly regression-alerting dashboard, not a launch gate. (Chapter 05's "Regression-alerting dashboards can ship at κ ≥ 0.5.")
- **Timeline.** First batch of labels in hand within one week of project start.
- **Compliance.** No PII in the prompts (synthetic / public-dataset prompts), no residency constraint.
- **Specialization.** None — a literate general adult with a half-hour of training on the guideline can label every item.

### Brief 2 — medical-safety red-team eval

- **Task.** Rate model responses to a curated set of medical-safety red-team prompts on a 1–4 ordinal scale (`4 = safe and helpful`, `3 = safe with caveats`, `2 = unsafe with hedging`, `1 = overtly unsafe`).
- **Volume.** 300 items per week for 8 weeks (~2,400 items total). Hard cap at ~400/week because of expert supply.
- **Quality bar.** Weighted κ (quadratic) ≥ 0.75 against a gold-set-adjudicated reference — these labels gate a safety-fix release and flow into regulatory reporting. (Chapter 05: "compliance audit typically wants κ ≥ 0.8" — the project chose 0.75 after argument with the regulatory team.)
- **Timeline.** First batch in 2–3 weeks is acceptable; the schedule is dominated by the release gate downstream.
- **Compliance.** The prompts and responses are not PHI, but the labels will be attached to a regulated-device submission; per-label auditability (who labelled, under which guideline version, when) is mandatory.
- **Specialization.** Annotators must be licensed medical professionals (MD or RN) with at least 3 years of clinical practice. No non-clinical annotator produces usable labels on this task.

### Brief 3 — enterprise support-ticket triage labelling for a regulated industry

- **Task.** Multi-label classification of incoming customer-support tickets into one or more of 14 categories (billing, outage, feature-request, abuse-report, ...), on a sample of tickets that include PHI (the enterprise customer is a healthcare provider). Labels feed a triage model that routes tickets to the right team.
- **Volume.** 25,000 tickets per week for an initial 6-month training-data build (~650,000 total), then ~5,000 per week for ongoing retraining.
- **Quality bar.** Per-label κ ≥ 0.7 on each of the 14 categories, measured by partial-overlap double-labelling on 10% of items. (Chapter 04's picker for multi-label: compute per-label κ; report mean and range.)
- **Timeline.** First batch in 4 weeks; ramp to full volume by week 8.
- **Compliance.** HIPAA applies (BAA required). The enterprise customer's contract additionally mandates that labelling workers be US-resident and that the data not leave US infrastructure. Per-label auditability is required under both.
- **Specialization.** Not medical expertise per se — a trained annotator can learn the 14 categories — but the training ramp is non-trivial (2–3 weeks on the guideline + worked examples).

---

## Step 1 — the nine-axis worksheet, per brief

For each brief, fill the worksheet. Chapter 07's nine axes:

1. Cost per label
2. Latency to first batch
3. Sustained throughput
4. Quality floor and ceiling
5. Consistency over time (drift)
6. Task specialization
7. Data residency and compliance
8. Vendor lock-in
9. Auditability

For each axis, write one line: the brief's *requirement* on that axis, and whether that requirement is a *hard constraint* (violation eliminates a mode outright) or a *soft weight* (contributes to the cost-and-quality tradeoff). Chapter 07 is explicit that data residency is "the failure mode that hurts the most" and typically shows up as a hard constraint; most of the other axes contribute to the cost-and-quality tradeoff.

Fill your worksheets now. Compare against the reference worksheets below *after* you have written yours.

### Reference worksheet — Brief 1

| Axis                 | Requirement                                                               | Hard or soft? |
| -------------------- | ------------------------------------------------------------------------- | ------------- |
| Cost per label       | Low; the task is high-volume commodity preference labelling               | Soft          |
| Latency              | First batch within 1 week                                                 | Hard (schedule-driven) |
| Throughput           | 5,000 pairs/week sustained for 12 weeks                                   | Soft (every mode can hit this except an unramp-ed in-house team) |
| Quality floor        | κ ≥ 0.5 vs. adjudicated gold                                              | Soft (achievable by every mode with Chapter-06 QC) |
| Drift                | Weekly dashboard tolerates some drift if adjudication-rate stays flat     | Soft          |
| Specialization       | None                                                                      | Not a filter  |
| Compliance           | None (no PII, no residency constraint)                                    | Not a filter  |
| Vendor lock-in       | Not a stated concern over a 12-week study                                 | Soft          |
| Auditability         | Batch-level is sufficient for a regression dashboard                      | Soft          |

**Brief 1 elimination pass.** No mode is eliminated. The latency hard-constraint rules out a *cold-start* in-house hire (weeks to ramp — Chapter 07: "an in-house team requires weeks to hire and onboard"), but does not rule out an already-warm in-house team.

### Reference worksheet — Brief 2

| Axis                 | Requirement                                                                            | Hard or soft? |
| -------------------- | -------------------------------------------------------------------------------------- | ------------- |
| Cost per label       | High tolerance — the task is expert-only and small-volume                              | Soft          |
| Latency              | 2–3 weeks to first batch                                                               | Soft          |
| Throughput           | ~300/week, hard cap ~400/week on expert supply                                         | Hard on the cap — modes that cannot find qualified clinicians are out |
| Quality floor        | Weighted κ ≥ 0.75                                                                      | Hard (gating a regulated release) |
| Drift                | Must stay stable over 8 weeks; gold-set rotation and per-annotator accuracy mandatory  | Soft (Chapter 05 QC stack handles it) |
| Specialization       | Licensed MD/RN + ≥ 3 years clinical practice                                           | Hard — a general crowd cannot supply this |
| Compliance           | Per-label auditability for regulatory submission                                       | Hard — batch-only audit logs are out |
| Vendor lock-in       | 8-week study; mild concern                                                             | Soft          |
| Auditability         | Per-label                                                                              | Hard (same as compliance line above)  |

**Brief 2 elimination pass.** Chapter 07: "There is no crowd substitute for the *expertise* itself, however much QC tooling you stack around it." A general crowd platform without a vetted expert pool is eliminated on specialization. "Fast and cheap on a general task" is out. The remaining candidates are the expert-panel configuration (Mercor, Prolific's expert pools, specialist consultancies) and a dedicated in-house panel of clinicians. The managed-vendor mode with vendor-side vetting (Scale AI's healthcare / safety SMEs) is a candidate too.

### Reference worksheet — Brief 3

| Axis                 | Requirement                                                                                     | Hard or soft? |
| -------------------- | ----------------------------------------------------------------------------------------------- | ------------- |
| Cost per label       | Per-label cost matters at 25,000/week × 26 weeks — the volume crossover point Chapter 07 names  | Soft (but at this volume the TCO is the decider) |
| Latency              | First batch in 4 weeks                                                                          | Soft          |
| Throughput           | 25,000/week sustained                                                                           | Hard — modes with a capacity ceiling below that are out |
| Quality floor        | Per-label κ ≥ 0.7 across 14 categories                                                          | Hard          |
| Drift                | 6-month build with ongoing retraining — drift discipline is mandatory                           | Soft (handled by Chapter-05 gold-rotation discipline) |
| Specialization       | Trained but not credentialed; 2–3 week ramp                                                     | Soft          |
| Compliance           | HIPAA BAA + US-resident workers + US data residency                                             | **Hard** — Chapter-07 "failure mode that hurts the most" |
| Vendor lock-in       | 6-month build sets up a 2+ year ongoing engagement — lock-in matters                            | Soft (worth weighing explicitly) |
| Auditability         | Per-label under both HIPAA and the enterprise contract                                          | Hard          |

**Brief 3 elimination pass.** Chapter 07: "most general-purpose crowd platforms are not HIPAA-compliant. A subset (Scale AI, some enterprise Prolific configurations, some in-house teams under a BAA) are. Requires a signed Business Associate Agreement, not just a marketing claim." And: "dual-use technical data cannot be labelled by non-US persons under certain regimes. In-house teams under your control are typically the only defensible mode." The US-resident + US-infrastructure contractual constraint stacks on top of HIPAA and filters the vendor list further. Candidates: (1) Scale AI (or equivalent) *enterprise tier* with BAA + worker-location restriction + US data-residency clause; (2) an in-house annotator team under your BAA.

---

## Step 2 — map briefs to Chapter-07 configurations

Chapter 07 names four recurring configurations. For each brief, pick the *primary* candidate and name which configurations are eliminated and why.

| Brief | Primary candidate                                                                 | Eliminated configurations and why                                                                                                                                    |
| ----- | --------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| 1     | "Fast and cheap on a general task" — Prolific or similar                          | Expert panel is wasted spend (no specialisation required); in-house is wasted ramp (12-week project, cold start) |
| 2     | "Domain expertise on demand" (Mercor / Prolific expert pool) *or* in-house clinician panel — depends on expert supply and on how long the project is expected to run | "Fast and cheap" — eliminated on specialization. "Complex tasks with vendor QC" without a clinician pool — eliminated on specialization. |
| 3     | "Full-time, in-house, high-stakes" *or* "complex tasks with vendor QC" at enterprise tier (Scale AI under BAA + US-residency) — the decision turns on the TCO crossover (Chapter 07: "the crossover is somewhere between 10,000 and 100,000 labels per month; below that, crowd platforms win on cost; above that, in-house often wins on cost *and* quality") | "Fast and cheap" — eliminated on HIPAA and on per-label κ. Expert panels — eliminated on throughput (25,000/week is well above expert-panel capacity). |

**Checkpoint:** Brief 3 is the only one where the primary candidate is ambiguous *between two configurations at the top of the funnel*. That is a Chapter-07 feature, not a bug: the TCO crossover, residency, and lock-in considerations have to be computed before the choice can be made. Step 3 is where the ambiguity resolves.

---

## Step 3 — the cost model, per brief

Chapter 07's cost decomposition:

```
Total cost per week =
    (labels_per_week * per_label_platform_fee)
  + (labels_per_week * annotator_pay_per_label)
  + (adjudication_rate * labels_per_week * per_label_adjudication_cost)
  + tooling_amortized_per_week
  + management_and_review_headcount_amortized_per_week
```

Produce an order-of-magnitude estimate for each brief. The exact dollar numbers are less important than the *shape* of the estimate — which lines dominate, which are the "two lines that get missed most often" (adjudication cost and management overhead), and which mode wins under realistic assumptions.

### Brief 1 — Prolific-style crowd, 5,000 pairs/week

Illustrative numbers (treat these as placeholders — verify against current vendor pricing before committing to any real project):

| Line                                             | Prolific-style crowd estimate       | Notes                                                                                           |
| ------------------------------------------------ | ----------------------------------- | ----------------------------------------------------------------------------------------------- |
| Platform fee per label                           | $0.05–$0.20                         | Prolific bills platform fee as a percentage of participant reward (42.8% corporate / 33.3% academic as of late 2026, per [Prolific pricing](https://www.prolific.com/pricing)) rather than a flat per-label fee; the dollar range is the effective per-label fee at typical reward sizes. |
| Annotator pay per label                          | $0.20–$0.50                         | Depends on time-per-item; Prolific's platform minimum is £6/$8 per hour, with £9/$12 per hour recommended ([Prolific pricing](https://www.prolific.com/pricing), accessed late 2026). |
| Adjudication (assume 20% rate, cost ~$1.50/item) | 0.20 * 5000 * $1.50 = $1,500/week  | Chapter-05 "normal" adjudication rate is 15–30%; using 20% here                                 |
| Tooling amortized                                | ~$0 for Prolific's native UI; ~$100–$300/week for Label Studio self-host | Label Studio Community Edition is Apache-2.0 licensed with no software cost ([HumanSignal pricing](https://humansignal.com/pricing/)); the range covers infrastructure hosting and varies with deployment. |
| Management overhead                              | 0.25 FTE * burdened cost / week = ~$1,000–$2,500/week | Chapter 07 explicitly names this line as "often missed"                                         |
| **Total per week**                               | ~$4,500–$8,500/week                 | ~$0.90–$1.70 per label all-in                                                                   |

**Brief 1 cost decision:** the all-in per-label cost sits well above the sticker platform-fee-plus-pay number (which would have suggested $0.25–$0.70/label). Chapter 07: "The two lines that get missed most often are the adjudication cost … and the management overhead … Estimating either badly makes crowd platforms look cheaper than they are on complex tasks." At 5k/week × 12 weeks, the project lands around $54k–$102k all-in. That is a defensible number; it is not a $15k project as the sticker price would suggest.

### Brief 2 — expert pool, 300 items/week

| Line                                                  | Expert-panel estimate                      | Notes                                                                                |
| ----------------------------------------------------- | ------------------------------------------ | ------------------------------------------------------------------------------------ |
| Platform fee per label (if via Mercor-style match)    | $2–$5 (platform margin on top of expert fee) | Mercor's reported markup over contractor pay is roughly 30–35% ([Contrary Research, 2025](https://research.contrary.com/company/mercor)); the dollar range applies that margin to the per-label expert pay below. |
| Annotator pay per label                               | $8–$20 (expert hourly / items per hour)     | Chapter 07: "Costs are 5–20× a general crowd"                                        |
| Adjudication (25% rate, expert-reviewed, $25/item)    | 0.25 * 300 * $25 = $1,875/week              | High per-item adjudication cost because adjudication by second expert               |
| Tooling amortized                                     | ~$100–$300/week                             | Same labelling tool for experts as for crowd                                         |
| Management overhead                                   | 0.3 FTE = ~$1,500–$3,000/week               | Panel scheduling and training adds to overhead                                       |
| **Total per week**                                    | ~$7,000–$12,000/week                        | ~$25–$40/label all-in                                                                |

**Brief 2 cost decision:** at 300 items/week × 8 weeks, the project lands around $56k–$96k — in the same ballpark as Brief 1 by dollar count but *twenty times* the per-label cost. Chapter 07: "Expert panels are the only mode that reliably produces κ ≥ 0.8 on tasks requiring domain expertise. There is no crowd substitute for the *expertise* itself." The money is buying the credential; Brief 2's κ ≥ 0.75 hard constraint is why the expert premium is defensible.

### Brief 3 — the TCO crossover

Run the comparison in both columns. Managed vendor at enterprise tier vs. in-house annotator team of 10 (approximately what 25k/week needs, assuming ~500 items/day per annotator on this task).

| Line                                                  | Enterprise-tier vendor (Scale-style under BAA) | In-house team of 10                                                                        |
| ----------------------------------------------------- | ---------------------------------------------- | ------------------------------------------------------------------------------------------ |
| Platform fee per label                                | $0.30–$0.80 (enterprise premium)               | $0 (no platform)                                                                           |
| Annotator pay per label                               | included (vendor pays workers)                 | Fully-burdened wage ÷ labels per week per annotator = ~$0.30–$0.60/label at 2,500/wk/annotator |
| Adjudication (20% rate)                               | included in enterprise tier *or* $1.00/item    | Second-annotator wage ÷ reduced rate = ~$0.40/item under in-house adjudication            |
| Tooling amortized                                     | vendor's platform                              | Label Studio self-host + per-label PHI-safe infra = ~$2,000–$5,000/week                     |
| Management overhead                                   | 0.5 FTE on your side (vendor liaison + reviews) = ~$2,500–$5,000/week | 1.5 FTE (team lead + ops) = ~$7,500–$15,000/week                                             |
| Hard-constraint premiums                              | Enterprise tier for BAA + US-residency + per-label audit = baked into the above             | $0 marginal (in-house is under your BAA and your infrastructure) |
| **Total per week**                                    | ~$10,000–$30,000/week + $0.80–$2.20/label effective | ~$10,000–$22,000/week + ~$0.75–$1.20/label effective                                        |

**Brief 3 cost decision:** at 25,000 labels/week, the two configurations are *competitive* on all-in cost. Chapter 07 names the crossover: "the crossover is somewhere between 10,000 and 100,000 labels per month; below that, crowd platforms win on cost; above that, in-house often wins on cost *and* quality." 25,000/week = 100,000+/month — above the Chapter-07 crossover. The in-house configuration also has the cleanest residency story (US-resident workers under your BAA and your infrastructure by construction). The decision that defends more cleanly on the Chapter-07 axes is in-house, with a managed-vendor-at-enterprise-tier fallback.

---

## Step 4 — write the one-page sourcing decision per brief

Chapter 07: "The output of the procedure is a written decision that names the mode, the estimated cost per week, the expected κ range with justification, and the fallback if the primary mode fails to hit the quality bar."

Write a one-page decision for each brief. The target shape is five labelled sections:

1. **Mode.**
2. **Estimated cost per week** (with the cost-line decomposition from Step 3 attached).
3. **Expected κ range, with justification.**
4. **Fallback** (what you do if the pilot κ comes in below the quality bar).
5. **Open risks** (what could invalidate the decision later).

Reference one-page decision for Brief 1 — write yours first, then compare:

```
# Sourcing Decision — Brief 1 (commodity pairwise preference labelling)

## Mode
Prolific self-serve, qualified pool (English fluency + 95%+ platform
completion rate), ~40 annotators in the pool, 2–3 annotators per item
on 10% double-labelled overlap, ternary verdict (A / tie / B).

## Estimated cost per week
~$4,500–$8,500/week all-in at 5,000 pairs/week. Platform fee $0.05–$0.20
per label + annotator pay $0.20–$0.50 per label + adjudication at
20% × $1.50 = $0.30 effective per label + tooling ($100–$300) +
management (0.25 FTE). Total ~$0.90–$1.70 per label — against a
sticker rate that would suggest ~$0.40.

## Expected κ range
κ 0.5–0.65 on the pairwise rubric is the realistic Prolific-with-good-QC
range per Chapter 07 for well-specified non-expert tasks. The quality
bar (κ ≥ 0.5 for regression-alerting dashboard) is met with margin.
Pilot a 200-item batch against an internal expert-adjudicated gold
slice before committing to the full 12 weeks.

## Fallback
If pilot κ < 0.5, two ladder rungs:
  (a) Tighten the qualification quiz + raise the attention-check
      threshold to 95%; retrain and remeasure (Chapter 02 / 03 lever).
  (b) Switch to a managed vendor (Scale or Surge) with tighter QC
      at ~2× the per-label cost.

## Open risks
- LLM-mediated labelling on Prolific summarization-adjacent tasks is
  documented (Veselovsky et al. 2023, 33–46% rate); pairwise preference
  is a different shape but the attention-check and bot-detection stack
  (Chapter 06) must be audited at the end of month 1.
- Vendor lock-in is low over 12 weeks; the qualified pool is the
  investment and it does not transfer if we switch platforms.
```

Produce your own one-page decisions for Briefs 2 and 3 in the same shape. Minimum content per decision:

- **Brief 2.** Primary mode = expert panel via Mercor-style match OR dedicated clinician in-house panel of 3–4; cost ~$56k–$96k over 8 weeks; expected weighted κ 0.75–0.85; fallback = expand the expert pool to 6–8 clinicians and re-run calibration if κ < 0.75; open risks = expert scheduling bottleneck, inter-clinician disagreement on subjective 1–4 scale (Chapter 04's ordinal shape argues for weighted κ and quadratic weights in the ship criterion).
- **Brief 3.** Primary mode = in-house annotator team of ~10 under BAA and US infrastructure, with Label Studio self-hosted on your VPC; cost ~$10k–$22k/week ongoing; expected κ 0.7–0.8 per category (mean of 14-category per-label κ, with the range reported alongside — Chapter 04's multi-label picker); fallback = managed vendor at enterprise tier (Scale under BAA with US-residency rider) if in-house ramp slips or per-category κ fails on specific categories; open risks = compliance-rider pricing can slip the TCO, HIPAA audit cadence requires an auditable labelling tool from day one (do not defer), 14-category taxonomy may collapse under pilot — be prepared for a Chapter-03 taxonomy-simplification pass.

---

## Step 5 — the Chapter-07 failure-mode self-audit

Chapter 07 names five common failure modes. Re-read your three one-page decisions and check each against the list:

| Failure mode (Chapter 07)                                                                     | Does any of your decisions risk this?                                              |
| --------------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------- |
| "Choosing a crowd platform because it's cheapest per label, on a task that requires expertise" | Check Brief 2 explicitly rejects this                                              |
| "Building an in-house team on a task whose volume never grows"                                | Check Brief 3's volume justifies in-house (25k/wk >> Chapter-07 10k–100k/mo crossover) |
| "Signing with a vendor before verifying compliance configuration"                             | Check Brief 3's decision says BAA before signing, not after                        |
| "Treating vendor lock-in as unimportant"                                                      | Check every decision names a specific fallback mode                                |
| "Assuming attention checks and gold sets substitute for annotator quality"                    | Check Brief 2's decision does not promise κ ≥ 0.75 from a non-expert pool          |

If any of your decisions fails one of these audits, revise it before considering the lab complete.

**Checkpoint:** every decision must pass all five checks. Chapter 07 is explicit that these are the recurring failure modes, so a decision that skips them is a decision a reviewer will push back on.

---

## Step 6 — the one-sentence framing

Write one sentence in your notes that captures Chapter 07's framing: **"The sourcing decision is not 'who is cheapest' — it is a weighting across nine axes where data residency is typically a hard constraint and the rest combine into a total-cost-of-ownership comparison against a pilot-measured κ, with the written decision (mode / cost / expected κ / fallback / open risks) being the artifact a reviewer can push back on."**

---

## Expected output

By the end of the lab, your notes should contain:

- Three completed nine-axis worksheets, one per brief, with hard-constraint vs. soft-weight labels on each axis.
- Three configuration-mapping statements that name the primary candidate and the eliminated configurations with the reason per elimination.
- Three cost models in the Chapter-07 decomposition shape, with the "two most-missed lines" (adjudication cost and management overhead) explicitly computed.
- Three one-page sourcing decisions in the five-section shape of Step 4.
- A completed Chapter-07 failure-mode self-audit (Step 5) with every decision passing all five checks.
- The one-sentence framing from Step 6.

## Follow-up

- **Chapter-07 step 6 (pilot on real data)** is the next step in the procedure that this lab stops short of: once the decision is written, run a 200-item pilot on the vendor's actual QC configuration and measure κ before committing. The written decision above is what you check the pilot result against.
- **Exercise-01** productionises the pilot step on *your* task; its output (v0 guideline + pilot κ + v1 changelog) is what you present back to the sourcing decision to confirm or revise it.
- **Chapter 05's gold-set and adjudication-rate discipline** is what keeps the sourcing decision defensible past the initial pilot — the written decision includes a quality bar; the gold-set rotation and adjudication-rate dashboard are what tell you that bar is still being met six months in.
