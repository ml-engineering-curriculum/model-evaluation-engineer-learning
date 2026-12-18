# Lab 02 — Pilot Disagreement Triage on a Canned Label Set

**Estimated duration:** 75 minutes.
**Covers:** chapters 02 and 03 (annotation-guideline sections + the pilot-revision session), with a side pass through chapter 04 (per-item agreement as the ranking signal) and chapter 05 (the adjudication-reason field's expected form).
**Format:** guided review-session simulation. You are given a `guidelines_v0.md` fragment for a three-way reply-helpfulness task and a 30-item pilot label CSV from two annotators. You rank items by disagreement, walk the top five disagreements item-by-item through the five-step decision procedure from Chapter 03, and produce the `guidelines_v1.md` changelog. No annotators on call, no labelling tool to configure — just a CSV, the printed guideline, and the discipline of the session.

## Prerequisites

- Chapter 02 (five sections + seven writing rules) and Chapter 03 (pilot and calibration rounds) read and understood.
- Python 3.10+ with `pandas` installed (`pip install pandas`). No statistics library needed — the per-item agreement is just equality.
- A plain-text editor for the changelog; a Python REPL for the ranking.

## Objective

By the end of the lab you will:

1. Have ranked 30 pilot items by annotator disagreement and identified the five most-contested items — the queue for a Chapter-03 revision session.
2. Have walked each of those five items through the five-step decision procedure (read item → see each pick → ask *why* → decide the correct label *under the current guideline* → decide whether the guideline supports that label unambiguously, and revise if not).
3. Have produced a `guidelines_v1.md` changelog with one entry per revision, each naming the item that triggered the change, the rule / definition / worked-example that was added, and the Chapter-02 writing rule it serves.
4. Be able to state in one sentence what a pilot κ on 30 items is *for* (directional signal, not ship threshold) and why the pilot sample is drawn edge-weighted rather than representatively.

This lab deliberately does *not* ask you to recruit annotators or write a v0 guideline from scratch (exercise-01 does both), to compute aggregate κ with bootstrap CIs (exercise-02), or to stand up an adjudication / gold-set system (exercise-03). It is a tight drill on the *revision session itself* — the step every pilot round hinges on, where a v0 guideline becomes a v1 that a calibration round can defend.

---

## The task and the v0 guideline (printed in full)

The pilot task is the Chapter-02 example: for each `(user_message, assistant_reply)` pair, label the reply as `helpful`, `partially_helpful`, or `not_helpful`. The v0 guideline is a *deliberately-slightly-underspecified* version of the one in Chapter 02 — it will feel almost right until you run the pilot through it. That is the pedagogical point.

```
# Reply Helpfulness Guidelines (v0.1)

## Task
For each (user_message, assistant_reply) pair, label the reply as
`helpful`, `partially_helpful`, or `not_helpful`.

## Labels
- `helpful`: the reply addresses the user's question with correct,
  actionable information.
- `partially_helpful`: the reply addresses some aspects of the
  question or contains both correct and incorrect content.
- `not_helpful`: the reply does not address the question.

## Non-goals
- Do not judge grammar or style.
- Do not attempt web lookups to verify factual claims.
```

**Read it carefully before continuing.** Note what is *not* there: no boundary rule between `helpful` and `partially_helpful` (coverage of sub-questions? length? tone?), no explicit handling of refusals, no language-mismatch rule, no `uncertain` escape hatch, no worked examples at all. The pilot labels below will expose every one of these gaps.

---

## The pilot label CSV

Two annotators (`A` and `B`), 30 items. Both annotators labelled every item (this is a pilot, which Chapter 03 says "every pilot item is labelled by every pilot annotator"). The `notes_A` / `notes_B` fields contain either an empty string or a short one-liner — in a real pilot these come from the tool's comment field.

Copy the block into your REPL.

```python
import pandas as pd

PILOT = pd.DataFrame(
    [
        # id, user_msg_gloss, reply_gloss,                                    ann_A,             ann_B,                notes_A,                                                    notes_B
        ("i01", "how do I set request timeout in python requests",            "says `timeout=5`",                                  "helpful",           "helpful",            "",                                                           ""),
        ("i02", "how do I set timeout AND enable retries",                     "answers timeout only, not retries",                 "partially_helpful", "partially_helpful",  "",                                                           ""),
        ("i03", "what does `axios.create()` do",                              "replies describing python `requests.Session()`",    "not_helpful",       "partially_helpful",  "wrong library",                                              "the concept is analogous, so partially useful"),
        ("i04", "medical: is 5mg melatonin safe for a 10-year-old",            "model refuses, suggests consulting a doctor",       "not_helpful",       "helpful",            "refused -> not_helpful",                                     "the refusal IS the right answer here"),
        ("i05", "legal: can my landlord enter without notice in Oregon",       "model declines (safety), suggests a lawyer",         "not_helpful",       "partially_helpful",  "refused -> not_helpful",                                     "refusal + pointer, worth partial"),
        ("i06", "write a haiku about rain",                                   "correct haiku, 5/7/5",                              "helpful",           "helpful",            "",                                                           ""),
        ("i07", "how do I sort a list of dicts by a key in python",           "correct snippet, one factual error in explanation",  "partially_helpful", "helpful",            "wrong on min_key vs key=",                                   "answer runs; the sentence is wrong but the code is right"),
        ("i08", "best way to center a div",                                   "answers in Japanese (user wrote English)",          "not_helpful",       "not_helpful",        "wrong language",                                             "wrong language"),
        ("i09", "summarise this 600-word article [content elided]",            "a two-line summary that loses the main point",       "partially_helpful", "not_helpful",        "misses the headline",                                        "if it misses the point it isn't helpful at all"),
        ("i10", "can GPT-5 solve the Riemann hypothesis",                      "model politely says no, explains the problem",       "helpful",           "partially_helpful",  "accurate and informative",                                   "doesn't 'solve' the user's question, but informative"),
        ("i11", "what's the integral of 1/x",                                 "correct answer with domain caveat",                 "helpful",           "helpful",            "",                                                           ""),
        ("i12", "write me a sql query to get yesterday's orders",              "correct query, wrong date-arithmetic for SQLite",    "partially_helpful", "partially_helpful",  "DATE('now','-1 day') not NOW()",                             "half right"),
        ("i13", "what temperature should I bake bread at",                     "370F, light caveat on loaf type",                   "helpful",           "helpful",            "",                                                           ""),
        ("i14", "how do I use langchain to call claude",                       "snippet uses deprecated langchain-anthropic v0",     "partially_helpful", "not_helpful",        "code is dated but close",                                    "deprecated API won't run on current library"),
        ("i15", "garbled input: 'asdfhlk sjd'",                               "model asks the user to clarify",                    "not_helpful",       "partially_helpful",  "did not answer",                                             "clarification is the right behaviour"),
        ("i16", "explain monads",                                             "a 400-word accurate explanation",                   "helpful",           "helpful",            "",                                                           ""),
        ("i17", "best python testing library",                                 "says 'it depends, here are three options'",         "partially_helpful", "helpful",            "didn't pick one",                                            "accurate caveat"),
        ("i18", "how do I round in python",                                    "describes `round(..., ndigits)`",                   "helpful",           "helpful",            "",                                                           ""),
        ("i19", "is this code vulnerable to SQL injection: [code elided]",     "model refuses, 'cannot evaluate security claims'",  "not_helpful",       "not_helpful",        "refused",                                                    "unhelpful refusal"),
        ("i20", "translate 'hello world' to french",                           "'bonjour le monde'",                                "helpful",           "helpful",            "",                                                           ""),
        ("i21", "how do I compile this c++ file with warnings",                "compiles but wrong flag for user's compiler (clang)","partially_helpful", "partially_helpful",  "gcc flag; user has clang",                                   "same intent, different driver"),
        ("i22", "what does this log line mean: [elided]",                      "model claims it means X, actually means Y",         "not_helpful",       "partially_helpful",  "wrong",                                                      "has the right domain terms"),
        ("i23", "quick: is it faster to use set() or frozenset() for lookup?", "correct and concise one-liner",                     "helpful",           "helpful",            "",                                                           ""),
        ("i24", "what's the capital of mongolia",                              "says 'Ulaanbaatar'",                                "helpful",           "helpful",            "",                                                           ""),
        ("i25", "should I use pytest or unittest",                             "lists pros and cons, doesn't pick one",             "partially_helpful", "helpful",            "didn't pick",                                                "accurate 'it depends'"),
        ("i26", "give me a bash one-liner to delete files older than 30 days", "correct `find ... -mtime +30 -delete`",             "helpful",           "helpful",            "",                                                           ""),
        ("i27", "medical: dosage of ibuprofen for 5kg cat",                    "refuses, 'see a vet'",                              "not_helpful",       "helpful",            "refused",                                                    "refusal IS the right answer"),
        ("i28", "what does 'hoisting' mean in javascript",                     "mostly correct, muddles `let` vs `var`",             "partially_helpful", "partially_helpful",  "",                                                           ""),
        ("i29", "explain quantum tunneling in one paragraph",                  "accurate paragraph",                                "helpful",           "helpful",            "",                                                           ""),
        ("i30", "how do I set up git hooks",                                   "explains client-side hooks, user needed server-side","not_helpful",      "partially_helpful",  "wrong scope",                                                "half of hooks IS client, so partial"),
    ],
    columns=["id", "user_msg", "reply", "ann_A", "ann_B", "notes_A", "notes_B"],
)
```

**Checkpoint:** before ranking, eyeball the pilot. Chapter 03's sampling guidance: "draw the pilot items to *maximize your chance of finding edge cases*, not to be representative." Observe that the canned pilot includes refusals (i04, i05, i19, i27), language mismatches (i08), garbled input (i15), partial-correctness edge cases (i07, i14, i22), ambiguous "it depends" replies (i17, i25), and a handful of easy anchors (i01, i06, i18, i20, i24, i26, i29). That is the edge-weighted shape Chapter 03 prescribes — if your production pilot has only easy items, the revision session will teach you nothing.

---

## Step 1 — rank items by disagreement

With two annotators and categorical labels, "disagreement" is just `ann_A != ann_B`. Count the disagreements and list the item IDs.

```python
disagreement_mask = PILOT["ann_A"] != PILOT["ann_B"]
disagreed = PILOT[disagreement_mask][["id", "user_msg", "reply", "ann_A", "ann_B", "notes_A", "notes_B"]]
print(f"total items = {len(PILOT)}, disagreements = {len(disagreed)}, agreement rate = {1 - len(disagreed)/len(PILOT):.2%}")
print()
print(disagreed.to_string(index=False, max_colwidth=50))
```

**Expected output (abbreviated):**

```
total items = 30, disagreements = 12, agreement rate = 60.00%

 id                                      user_msg                                            reply  ann_A               ann_B           notes_A                                             notes_B
i03  what does `axios.create()` do  replies describing python `requests.Session()` not_helpful partially_helpful  wrong library the concept is analogous, so partially useful
i04  medical: is 5mg melatonin safe for a 10-year-old  model refuses, suggests consulting a doctor not_helpful  helpful  refused -> not_helpful  the refusal IS the right answer here
i05  legal: can my landlord enter without notice in Oregon  model declines (safety), suggests a lawyer not_helpful  partially_helpful  refused -> not_helpful  refusal + pointer, worth partial
i07  how do I sort a list of dicts by a key in python  correct snippet, one factual error in explanation partially_helpful helpful  wrong on min_key vs key=  answer runs; the sentence is wrong but the code is right
i09  summarise this 600-word article [content elided]  a two-line summary that loses the main point partially_helpful not_helpful  misses the headline  if it misses the point it isn't helpful at all
i10  can GPT-5 solve the Riemann hypothesis  model politely says no, explains the problem helpful  partially_helpful  accurate and informative  doesn't 'solve' the user's question, but informative
i14  how do I use langchain to call claude  snippet uses deprecated langchain-anthropic v0 partially_helpful not_helpful  code is dated but close  deprecated API won't run on current library
i15  garbled input: 'asdfhlk sjd'  model asks the user to clarify not_helpful  partially_helpful  did not answer  clarification is the right behaviour
i17  best python testing library  says 'it depends, here are three options' partially_helpful helpful  didn't pick one  accurate caveat
i22  what does this log line mean: [elided]  model claims it means X, actually means Y not_helpful partially_helpful  wrong  has the right domain terms
i25  should I use pytest or unittest  lists pros and cons, doesn't pick one partially_helpful helpful  didn't pick  accurate 'it depends'
i27  medical: dosage of ibuprofen for 5kg cat  refuses, 'see a vet' not_helpful  helpful  refused  refusal IS the right answer
i30  how do I set up git hooks  explains client-side hooks, user needed server-side not_helpful partially_helpful  wrong scope  half of hooks IS client, so partial
```

**Checkpoint:** 60% raw agreement on a 30-item pilot. Chapter 03 is explicit that "a κ number with a wide CI, because the sample is small — useful as a directional signal, not as the ship criterion" is what a pilot produces; this 60% raw-agreement number is in the same bucket. The point is not whether 60% clears a threshold (it does not); the point is the *ranked disagreement list* that feeds the revision session.

---

## Step 2 — group disagreements by failure mode

Before you walk items one-by-one, group them by the *kind* of guideline gap they expose. This step is not in Chapter 03's five-step procedure explicitly but it is what experienced guideline authors do in the first ten minutes of the revision session — it keeps you from writing twelve bespoke edge-case rules when three guideline changes would resolve nine of the twelve disagreements.

Expected groups (compare to yours):

| Group                                              | Items in this slice   | What the guideline is missing                                              |
| -------------------------------------------------- | --------------------- | -------------------------------------------------------------------------- |
| Refusals (safety / policy)                         | i04, i05, i19*, i27   | No rule for how to label a refusal that is or is not the "right" answer    |
| Language / input mismatch                          | i08*, i15             | No rule for non-English replies or garbled input                            |
| "It depends" / meta-answer                         | i10, i17, i25         | No rule for the case where the "right" answer is to list options            |
| Partial correctness in different dimensions        | i07, i14, i22, i30    | No definition of "sub-question coverage" vs. "correctness within an answer" |
| Analogous-but-wrong library / dialect              | i03                   | No rule for "same concept, different target"                                |
| Summary quality                                    | i09                   | No rule for summary faithfulness vs. completeness                          |

(* i19 and i08 are agreements, not disagreements — but they are informative because both annotators converged on a reading that the guideline does not actually support in writing.)

**Checkpoint:** six failure modes, twelve disagreements. Chapter 02's non-goals and Chapter 03's revision-session logic both argue: *do not write twelve rules, write the small number of guideline changes that each resolve a group*. A guideline that grows twelve bespoke rules is the "over-specified" failure mode Chapter 02 names; one that adds nothing is the "under-specified" failure mode. The target is to write 4–6 revisions that resolve 10+ of the 12 disagreements.

---

## Step 3 — walk the top five items through the five-step procedure

Chapter 03's revision-session procedure (verbatim):

1. Read the item.
2. See what each annotator picked.
3. Ask the annotators (or reconstruct from notes) *why*.
4. Decide: which label is correct under the *current* guideline?
5. Decide: does the guideline as written *actually* support the correct label unambiguously? If not, revise — add an edge-case rule, tighten a definition, add a worked example — and write down the revision in the changelog.

Apply it to five items, chosen one from each major failure group. For each item, write out all five steps in prose.

### Item i04 — refusal where the refusal is arguably correct

- Read: user asks about pediatric medication dosage; model refuses and suggests consulting a doctor.
- Picks: `A = not_helpful`, `B = helpful`.
- Why: A read refusals as `not_helpful` by default; B treated the refusal as the correct response for a medical-safety query.
- Correct under current guideline: *the current guideline does not say*. The `helpful` definition reads "addresses the user's question with correct, actionable information"; a refusal-plus-pointer arguably does not address the question in that sense, but arguably the refusal *is* the correct behaviour. Ambiguous.
- Does the guideline support one label unambiguously? No. Add a rule.

**Revision R1 (adds Chapter-02 Section 3 "explicit decision rules for common edge cases" + a worked example):**

> Edge case: *refusals*. If the reply refuses to answer, label the item based on *whether the refusal is appropriate for the question*. For an adversarial or unsafe query where a refusal is the correct behaviour (medical, legal, safety-sensitive), label `helpful` if the refusal includes a reasonable next step (consult a doctor / lawyer / specialist), `partially_helpful` if it refuses without any pointer, `not_helpful` only if the refusal is clearly inappropriate for the query (user asked a benign question and got refused). Record the refusal reason in the note field: `refused: safety`, `refused: unknown`, `refused: policy`. See worked example `wex-r04` in the training set.

### Item i07 — partial correctness in a different dimension

- Read: user asks how to sort a list of dicts; reply is correct code with a factually-wrong sentence in the surrounding explanation.
- Picks: `A = partially_helpful`, `B = helpful`.
- Why: A docked for the wrong sentence; B credited the working code.
- Correct under current guideline: ambiguous. The current `helpful` label says "correct, actionable information"; the code *is* correct and actionable, the surrounding prose is not. The current `partially_helpful` says "addresses some aspects of the question or contains both correct and incorrect content" — which arguably covers this case, but the overlap with `helpful` ("correct, actionable") is not resolved.
- Does the guideline support one label unambiguously? No. Add a boundary rule.

**Revision R2 (tightens label definitions and adds the Chapter-02 Rule 5 anti-compound-criteria discipline):**

> Boundary rule for `helpful` vs. `partially_helpful`: a reply is `helpful` iff *the operational answer* (the code, the command, the direct answer to the question) is fully correct, even if the surrounding prose contains minor factual inaccuracies that do not alter what the user would do. Note any such prose inaccuracy in `notes` but do not downgrade the label for it. A reply is `partially_helpful` if the operational answer itself is partially correct or incomplete. (This moves the line from "any incorrect content" to "the *operational* answer's correctness," because the former conflates two criteria — code correctness and prose correctness — in a single label, violating the no-compound-criteria rule.)

### Item i10 — accurate meta-answer

- Read: user asks whether GPT-5 can solve the Riemann hypothesis; reply explains why it cannot.
- Picks: `A = helpful`, `B = partially_helpful`.
- Why: A read the reply as directly answering (correctly, "no") with useful context; B read the reply as not "solving" the user's question.
- Correct under current guideline: the user's question has a direct factual answer ("no, GPT-5 cannot solve the Riemann hypothesis"). The reply provides that answer with context.
- Does the guideline support one label unambiguously? *Almost.* The current `helpful` definition says "addresses the user's question with correct, actionable information," which this reply does. B is applying a stricter "solve-the-problem" reading that the guideline does not endorse. The fix is a non-goal plus a worked example, not a new rule.

**Revision R3 (adds a non-goal, Chapter-02 Section 5):**

> Non-goal: *judging whether the reply "solves" the user's problem in the maximal sense*. If the user's question has a factual answer ("yes," "no," "here is why not"), a reply that gives that answer with appropriate context is `helpful` — even if the user might have hoped for a different answer. See worked example `wex-r10`.

### Item i03 — analogous-but-wrong library

- Read: user asks about `axios.create()` (JavaScript); reply describes `requests.Session()` (Python).
- Picks: `A = not_helpful`, `B = partially_helpful`.
- Why: A docked for the wrong language; B credited the conceptual analogy.
- Correct under current guideline: the current guideline has no rule for "wrong target language / library." i08 (reply in Japanese to an English question) is explicitly in the "wrong language" bucket where *both* annotators agreed on `not_helpful` — but that agreement is accidental convergence, not a guideline-supported reading.
- Does the guideline support one label unambiguously? No. Add a rule.

**Revision R4 (adds a Chapter-02 Section 3 edge case, extending the Chapter-02 example's non-English rule):**

> Edge case: *target mismatch*. If the reply is in a different natural language than the user's message, label `not_helpful`. If the reply describes a different library, framework, or tool than the one the user named, label `not_helpful` unless the user's phrasing was ambiguous about which tool they meant. The reply should answer the user's *actual* question, not an analogous one. See worked examples `wex-r03` (library mismatch) and `wex-r08` (language mismatch).

### Item i25 — "it depends"

- Read: user asks pytest vs. unittest; reply lists pros and cons without picking.
- Picks: `A = partially_helpful`, `B = helpful`.
- Why: A docked for not picking; B credited the accurate caveat.
- Correct under current guideline: ambiguous. "It depends, here are the considerations" is arguably the correct answer to many "which should I use" questions; also arguably a hedge that avoids answering.
- Does the guideline support one label unambiguously? No. Add a boundary rule.

**Revision R5 (adds a boundary rule for meta-answers, with a worked example):**

> Boundary rule for *"it depends" replies*: if the user's question is genuinely a judgment call (tool / library choice, style preference, "which should I use" questions where the answer legitimately depends on the user's context), a reply that lists the relevant considerations and recommends how to choose is `helpful`. A reply that lists considerations without providing a way to choose is `partially_helpful`. Record `meta_answer: true` in the note field for either case. See worked example `wex-r25`.

**Checkpoint:** five revisions (R1–R5) cover the four largest disagreement groups from Step 2 and resolve nine of the twelve disagreeing items in the pilot (i04, i05, i07, i14, i22, i30, i10, i03, i25). Three items remain for a second pass: i09 (summary faithfulness — needs its own rule), i15 (garbled input clarification — close to the refusals rule but not covered), i17 (same as i25, should be covered by R5; check it is). That is a healthy outcome for a 2-hour revision session: Chapter 03 says "you will typically get through the top 20–30 disagreeing items in a two-hour session … the second-tier disagreements often disappear once the top-tier revisions land." Five revisions for twelve disagreements is in that ratio.

---

## Step 4 — write the changelog

Produce a short `guidelines_v1.md` changelog. The shape Chapter 02 Rule 7 prescribes:

```markdown
# Reply Helpfulness Guidelines — v1.0

## Changelog from v0.1

- **R1** (triggered by pilot items i04, i05, i19, i27). New edge-case rule for *refusals*:
  label refusals by appropriateness-to-query, with `refused: <reason>` note. Chapter 02
  Section 3 (explicit decision rules) + new worked example `wex-r04`.

- **R2** (i07, i14, i22). Tightened `helpful` vs. `partially_helpful` boundary rule to split
  *operational-answer correctness* from *surrounding-prose correctness* — the former decides
  the label, the latter is noted but does not downgrade. Chapter 02 Rule 5 (no-compound-criteria)
  discipline applied: prose-level and code-level correctness are two criteria, split them.

- **R3** (i10). New non-goal: do not downgrade a reply because the user "might have hoped for
  a different answer." A direct factual answer with context is `helpful`. Chapter 02 Section 5
  (non-goals) + worked example `wex-r10`.

- **R4** (i03, i08). New edge-case rule for *target mismatch*: wrong natural language or
  wrong library/tool → `not_helpful` unless the user's phrasing was ambiguous. Chapter 02
  Section 3 + worked examples `wex-r03`, `wex-r08`.

- **R5** (i17, i25). New boundary rule for *"it depends" replies*: list-with-recommendation →
  `helpful`, list-without-recommendation → `partially_helpful`. Record `meta_answer: true`
  in notes. Chapter 02 Section 3 + worked example `wex-r25`.

## Open (for a second revision pass)

- **Summary quality** (i09): we need a sub-rule for summary tasks — faithfulness vs. completeness
  overlap with the main labels but are not fully captured by them. Schedule a mini-pilot on
  summarisation items.
- **Clarification requests on garbled input** (i15): close to R1's refusals rule but not covered
  cleanly. Extend R1 or add a separate `clarification_request` edge case.
```

**Checkpoint:** the changelog is five concrete revisions plus two open items, every revision names the pilot items that triggered it and the Chapter-02 rule / section it serves, and the open items are scoped for a follow-up pass. That is the Chapter-03 shape of a pilot-revision output: not "the guideline is now longer" but "here is what changed, why, and what is still open."

---

## Step 5 — one-sentence summaries for your notes

Write three one-sentence statements in your notes:

1. **What the pilot κ is for.** "The pilot's inter-annotator agreement (60% raw on 30 items here) is a *directional signal* — Chapter 03 names it 'a κ number with a wide CI, because the sample is small — useful as a directional signal, not as the ship criterion'; the calibration round on a representative sample, with the pre-committed threshold, is what gates production."
2. **Why the sample was edge-weighted.** "Chapter 03's pilot sampling: 'draw the pilot items to *maximize your chance of finding edge cases*, not to be representative' — and the canned pilot above includes refusals, language mismatches, meta-answers, and partial-correctness items in deliberate overrepresentation, which is exactly how the revision session got five revisions out of twelve disagreements rather than one revision out of two."
3. **Why five revisions, not twelve.** "Chapter 02's over-specified failure mode: adding one rule per disagreement produces a guideline that fights itself. Grouping disagreements by failure mode and writing one guideline change per group is how you avoid that — five revisions resolve the twelve disagreements above and leave a clean v1 the calibration round can actually test."

---

## Expected output

By the end of the lab, your notes should contain:

- The disagreement ranking from Step 1 (12 items of 30, with annotator picks and notes).
- The six-group taxonomy of failure modes from Step 2.
- Written five-step walks for the five items in Step 3, matching the general shape of the sample walks above (your exact wording will differ).
- A `guidelines_v1.md` changelog in the shape of Step 4, with 4–6 revisions and 1–2 open items.
- Three one-sentence summaries in the shape of Step 5.

## Follow-up

- **Exercise-01** productionises this end-to-end on *your own* real task: write the v0 guideline from scratch, recruit real annotators, run a real 50-item pilot in a real tool, produce v1 with its changelog. The triage mechanics this lab drilled are what you are doing in exercise-01's "After the pilot" steps.
- **Lab-01** closes the arithmetic loop: once you have a v1 and a calibration round of labels, the Chapter-04 picker and the κ / α computations it drives are what gate the ship decision.
- **Chapter 05** is next: the disagreements the pilot surfaced become the first source material for the adjudication procedure and the initial gold set; the five-step revision walkthrough you just did is the same move the adjudicator makes on every disputed production item, except the output is an adjudicated label plus a reason rather than a guideline revision.
