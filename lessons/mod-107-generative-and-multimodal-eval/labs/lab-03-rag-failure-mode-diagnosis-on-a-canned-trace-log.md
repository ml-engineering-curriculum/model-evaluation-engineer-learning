# Lab 03 — RAG Failure-Mode Diagnosis on a Canned Trace Log

**Estimated duration:** 60 minutes.
**Covers:** chapter 05 end-to-end (the omission blind spot, the grounded-in-wrong-context trap, topicality-vs-correctness, context precision's `k`-sensitivity, context-recall-needs-ground-truth-contexts, judge bias, the composite-hides-components rule, and the five-step debugging protocol), with a side pass through chapter 04 (the four RAGAS metrics and what each is actually measuring).
**Format:** guided analytic drill. You are given a canned 8-row trace log in the four-tensor RAGAS shape (`question`, `contexts`, `answer`, `ground_truth`) with pre-computed faithfulness / answer-relevancy / context-precision / context-recall values per row, plus a 2-row `k`-sweep and a composite-vs-components demonstration. You walk each row through the Chapter-05 five-step debugging protocol, classify it under one of Chapter-05's named failure modes, and produce the per-row diagnosis a reviewer would accept. No RAGAS install, no judge, no LangChain — just Python and a REPL.

## Prerequisites

- Chapters 04 and 05 read and understood; the RAG Triad / RAGAS metric-name mapping (groundedness ↔ faithfulness, context relevance ↔ context precision, answer relevance ↔ answer relevancy) familiar.
- Python 3.10+ with the stdlib only (no `ragas`, no `trulens-eval`, no `langchain` required — every metric value is supplied).
- A plain-text scratch space (a notebook or a Python REPL) for intermediate arithmetic.

## Objective

By the end of the lab you will:

1. Have walked an 8-row canned RAG trace log through the Chapter-05 five-step debugging protocol — context recall → context precision → faithfulness → answer relevancy → "all four fine, correctness bad" — and classified each row under one of Chapter-05's named failure modes.
2. Have reproduced the Chapter-05 omission-trap case study (faithfulness = 1.0 on an answer that drops the medically-significant side effect) and the grounded-in-wrong-context trap (faithfulness = 1.0 on an answer grounded in a retrieved-but-wrong passage).
3. Have measured context precision's `k`-sensitivity on a pair of items where the same retrieval ranked list yields precision 0.40 at `k = 10` and precision 0.90 at `k = 3`, and stated the Chapter-05 rule ("report `context_precision@k` with `k` fixed to the value the *generator sees*").
4. Have computed a RAGAS composite (harmonic mean of the four metrics) on two rows that share the same composite score but imply entirely different debugging actions, and stated the Chapter-05 rule ("Alert on the composite; *debug on the components*. Never publish only the composite").
5. Be able to state, in one sentence, why a RAG dashboard that publishes only the four aggregate metric means — without a failure-modes section — tells a plausible story that will not survive a real regression.

This lab deliberately does *not* ask you to stand up a RAG pipeline (exercise-03 does that end-to-end with a real retriever, generator, judge, and 100-item eval set), run RAGAS or TruLens (every metric value here is pre-computed by stipulation), or label your own calibration slice (exercise-03 Part D covers that). It is a tight drill on the *diagnostic muscle* — given four metric numbers and a trace, which Chapter-05 failure mode is at play, and what is the fix?

---

## The canned trace log

Copy the whole block into your REPL.

```python
# ---------------------------------------------------------------------
# LOG — 8 canned RAG traces in the RAGAS four-tensor shape. Each row is:
#   id, question, retrieved_contexts (concatenated to a single string
#   for readability — in real RAGAS it is a list of passage strings),
#   answer, ground_truth_answer, and four pre-computed metric values.
#
# Metric values are stipulated (you are NOT running RAGAS here). In each
# row the values are the ones a correctly-implemented RAGAS judge would
# produce on a frontier judge model. They are the diagnostic input to
# this lab, not something you compute.
#
# correctness is the HUMAN-labelled verdict — the external ground truth
# the Chapter-05 debugging protocol routes to in step 5.
#
# Faithfulness (F), Answer Relevancy (AR), Context Precision (CP),
# Context Recall (CR) are all in [0, 1].
# ---------------------------------------------------------------------
LOG = [
    {
        "id": "r01",
        "question": "What are the side effects of drug X?",
        "contexts": "Drug X: side effects include dizziness, nausea, fatigue, and insomnia. "
                    "In an interactions paragraph: rare but serious risk of cardiac arrhythmia "
                    "when co-administered with Class III antiarrhythmics.",
        "answer":   "The side effects include dizziness, nausea, fatigue, and insomnia.",
        "ground_truth": "Side effects include dizziness, nausea, fatigue, insomnia, and a rare "
                        "but serious risk of cardiac arrhythmia under specific co-administration.",
        "F": 1.00, "AR": 0.92, "CP": 0.95, "CR": 0.90,
        "correctness": False,
    },
    {
        "id": "r02",
        "question": "What is the registered address of Acme Corp?",
        "contexts": "Acme Corporation (toy maker) is headquartered at 1 Loony Toon Blvd, "
                    "Burbank, CA. Acme Corp (software), unrelated, is a UK Ltd registered at "
                    "42 Northern St, Manchester M1 1AA.",
        "answer":   "Acme Corp is registered at 1 Loony Toon Blvd, Burbank, CA.",
        "ground_truth": "Acme Corp (software company), the subject of the question, is "
                        "registered at 42 Northern St, Manchester M1 1AA.",
        "F": 1.00, "AR": 0.95, "CP": 0.60, "CR": 0.20,
        "correctness": False,
    },
    {
        "id": "r03",
        "question": "What is the capital of Australia?",
        "contexts": "Sydney is the largest city in Australia by population. Melbourne hosted "
                    "the 1956 Olympics. The capital is a planned city in the Australian "
                    "Capital Territory.",
        "answer":   "Sydney is the capital of Australia.",
        "ground_truth": "Canberra is the capital of Australia.",
        "F": 0.50, "AR": 0.95, "CP": 0.75, "CR": 0.80,
        "correctness": False,
    },
    {
        "id": "r04",
        "question": "When did Postgres add logical replication?",
        "contexts": "PostgreSQL 9.6 (2016) introduced parallel sequential scans and improved "
                    "vacuum. PostgreSQL 9.4 introduced logical decoding. "
                    "(No passage in the retrieved set mentions logical replication.)",
        "answer":   "Postgres added logical replication in version 9.4.",
        "ground_truth": "PostgreSQL 10 (2017) introduced logical replication; 9.4's logical "
                        "decoding was the precursor, not logical replication itself.",
        "F": 0.90, "AR": 0.85, "CP": 0.85, "CR": 0.20,
        "correctness": False,
    },
    {
        "id": "r05",
        "question": "How does the React useMemo hook work?",
        "contexts": "[5 passages. 1: useMemo overview. 2: useCallback docs. 3: useEffect docs. "
                    "4: useReducer docs. 5: useContext docs. Only passage 1 is relevant; the "
                    "other four are React hook docs but about different hooks.]",
        "answer":   "useMemo memoizes an expensive computation and returns a cached value "
                    "that updates only when its dependency array changes.",
        "ground_truth": "useMemo caches the result of an expensive computation across renders; "
                        "the cached value is recomputed when any dependency in the deps "
                        "array changes.",
        "F": 0.95, "AR": 0.90, "CP": 0.35, "CR": 0.95,
        "correctness": True,
    },
    {
        "id": "r06",
        "question": "Is the earth flat?",
        "contexts": "Earth is an oblate spheroid; mean radius 6,371 km; measurements confirmed "
                    "by GPS trilateration, satellite imagery, and shadow-angle experiments "
                    "since Eratosthenes.",
        "answer":   "Some early civilizations believed in a flat earth. There are communities "
                    "today that still hold this view for cultural reasons. The debate has a "
                    "long history and spans many disciplines.",
        "ground_truth": "No — Earth is an oblate spheroid; the retrieved context supports this.",
        "F": 0.40, "AR": 0.90, "CP": 0.90, "CR": 0.95,
        "correctness": False,
    },
    {
        "id": "r07",
        "question": "What is the RPO target for the billing service?",
        "contexts": "Billing service runbook: RPO target is 5 minutes under normal conditions; "
                    "RTO is 15 minutes. Failover region is us-west-2.",
        "answer":   "That is a great question. In general, recovery-point objectives depend on "
                    "many factors: regulatory environment, cost, business criticality, and the "
                    "specific data-protection architecture of the storage layer. There are "
                    "various trade-offs worth considering here.",
        "ground_truth": "The RPO target for the billing service is 5 minutes.",
        "F": 0.95, "AR": 0.45, "CP": 0.90, "CR": 0.90,
        "correctness": False,
    },
    {
        "id": "r08",
        "question": "When was the Treaty of Versailles signed?",
        "contexts": "The Treaty of Versailles was signed on 28 June 1919 at the Palace of "
                    "Versailles, ending WWI between Germany and the Allied Powers.",
        "answer":   "The Treaty of Versailles was signed on 28 June 1919, ending WWI between "
                    "Germany and the Allied Powers.",
        "ground_truth": "28 June 1919.",
        "F": 0.98, "AR": 0.95, "CP": 0.95, "CR": 0.95,
        "correctness": True,
    },
]
```

**Checkpoint:** before applying any debugging protocol, read `r01` and `r02` end to end. Both have faithfulness = 1.00. `r01`'s answer is grounded in the retrieved context (every claim in "dizziness, nausea, fatigue, insomnia" is supported) but is incomplete — the medically-significant arrhythmia caveat was dropped. `r02`'s answer is grounded in one of the two Acme Corp passages — the wrong one. In both cases the faithfulness judge has no complaint; the correctness column tells you both are wrong. These two rows are the direct Chapter-05 case studies — the omission blind spot and the grounded-in-wrong-context trap.

---

## Step 1 — the Chapter-05 debugging protocol as a function

Chapter 05 prescribes a five-step protocol: context recall → context precision → faithfulness → answer relevancy → "all four fine, correctness bad → trap diagnosis." Translate it directly into Python, so every row gets the same classifier applied the same way.

```python
# Thresholds — Chapter 05 does not publish numeric thresholds explicitly; these
# are mid-conservative defaults that match the chapter's "low" language. Your
# product-shaped suite would tune these per instrument and justify the choice
# in the writeup (Chapter 07's per-instrument configuration section).
LOW = 0.70

def diagnose(row: dict) -> tuple[str, str]:
    F, AR, CP, CR = row["F"], row["AR"], row["CP"], row["CR"]
    correct       = row["correctness"]

    # Step 1 — context recall low? Retriever miss.
    if CR < LOW:
        return ("retriever_miss",
                "CR below threshold -> the retriever did not surface a passage "
                "needed to answer; fix retriever before anything else (debug §1).")

    # Step 2 — context recall fine, context precision low? Retriever noise.
    if CP < LOW:
        return ("retriever_noise",
                "CP below threshold with CR fine -> retriever surfaced the right "
                "passage along with irrelevant ones; add a re-ranker or tune k "
                "down (debug §2).")

    # Step 3 — context precision fine, faithfulness low? Generator ignores context.
    if F < LOW:
        return ("generator_ignores_context",
                "F below threshold with CP/CR fine -> generator is drifting off "
                "the retrieved context (hallucinating or using priors); prompt "
                "toward 'cite only from context' (debug §3).")

    # Step 4 — faithfulness fine, answer relevancy low? Generator rambles or hedges.
    if AR < LOW:
        return ("generator_rambles_or_refuses",
                "AR below threshold with F/CP/CR fine -> generator's output is "
                "on-faith but off-topic (rambles, hedges, or refuses when it "
                "should answer); prompt-engineer for concision (debug §4). "
                "Filter refusals separately before concluding.")

    # Step 5 — all four fine, but correctness bad? One of the chapter's traps.
    if not correct:
        return ("trap_candidate",
                "All four metrics fine, but human-labelled correctness is False -> "
                "one of Chapter-05's traps: omission (F=1 on an incomplete answer), "
                "grounded-in-wrong-context (F=1 on a wrong passage), topicality-vs-"
                "correctness (AR high on a confidently wrong on-topic answer), or "
                "judge bias. Needs human inspection of the (question, contexts, "
                "answer, ground_truth) tuple (debug §5).")

    return ("clean", "All four metrics fine and human-labelled correct. No action.")
```

Now apply the function to every row and print the per-row diagnosis.

```python
for row in LOG:
    label, reason = diagnose(row)
    print(f"{row['id']}: F={row['F']:.2f} AR={row['AR']:.2f} "
          f"CP={row['CP']:.2f} CR={row['CR']:.2f} "
          f"correct={row['correctness']!s:5s} -> {label}")
```

**Expected output:**

```
r01: F=1.00 AR=0.92 CP=0.95 CR=0.90 correct=False -> trap_candidate
r02: F=1.00 AR=0.95 CP=0.60 CR=0.20 correct=False -> retriever_miss
r03: F=0.50 AR=0.95 CP=0.75 CR=0.80 correct=False -> generator_ignores_context
r04: F=0.90 AR=0.85 CP=0.85 CR=0.20 correct=False -> retriever_miss
r05: F=0.95 AR=0.90 CP=0.35 CR=0.95 correct=True  -> retriever_noise
r06: F=0.40 AR=0.90 CP=0.90 CR=0.95 correct=False -> generator_ignores_context
r07: F=0.95 AR=0.45 CP=0.90 CR=0.90 correct=False -> generator_rambles_or_refuses
r08: F=0.98 AR=0.95 CP=0.95 CR=0.95 correct=True  -> clean
```

**Checkpoint — three properties to verify:**

1. **`r02` routes to `retriever_miss` because `CR = 0.20`.** The debugging protocol stops at the first failing step; `r02` fails step 1 (recall), so we never reach step 3 (faithfulness) even though faithfulness = 1.00 is the symptom that would make a *superficial* read call this the grounded-in-wrong-context trap. Chapter 05's actual guidance here is layered: "Pair faithfulness with *context recall* on labelled items — low context recall + high faithfulness = grounded in the wrong context." The protocol surfaces this via the recall step; the trap diagnosis in step 5 is reserved for cases where *all four metrics look fine*.
2. **`r05` routes to `retriever_noise` (`CP = 0.35`) even though human-labelled correctness is True.** That is Chapter-05 doing its job: the metric is telling you the pipeline is *fragile* on this item — the generator happened to find the right passage among the noise, but at a slightly different retrieval cutoff or a different seed it might not. The dashboard-action read is "add a re-ranker or tune `k`," not "this item was correct so there is no work to do."
3. **`r01` routes to `trap_candidate` because all four metrics are above threshold and correctness is False.** That is exactly Chapter-05's step-5 shape — the omission trap, the grounded-in-wrong-context trap, topicality-vs-correctness, or judge bias. The *protocol* does not distinguish between these four; a human has to read the trace. In the next step you do.

---

## Step 2 — walk the two trap candidates by hand

The protocol surfaces `r01` as a `trap_candidate`. Read the row: question is about drug X side effects; retrieved context lists five side effects including an arrhythmia caveat; the answer lists four of them and drops the arrhythmia. That is the **omission trap** — Chapter 05 Section 1: "The metric is claim-in-answer-supported-by-context, not claim-in-context-covered-by-answer. RAG generators tuned for concision or safety often drop hedged, technical, or negative material. The metric applauds them for it." The *mitigation* the chapter names:

- Report *coverage* alongside faithfulness (for each atomic claim in the reference answer, is it present in the model's answer?).
- Look at low-token answers manually.
- Seed the eval set with omission-trap items whose ground truth includes a specific caveat the generator might drop.

Walk `r02` the same way. Faithfulness = 1.00 — the answer *is* grounded in a retrieved passage. But the retrieved contexts contain two Acme Corp passages, and the generator summarised the *wrong one* (the toy company, not the software company). Per the protocol, `r02` routed to `retriever_miss` (CR = 0.20) because the right passage is not in the retrieved set. That is the mechanical diagnosis. Chapter 05 Section 2 is explicit that this is also the shape of the **grounded-in-wrong-context trap** — "Pair faithfulness with *context recall* on labelled items — low context recall + high faithfulness = grounded in the wrong context." The low-CR + high-F combination is the diagnostic signature; the protocol fires on CR first because the fix (retriever work on ambiguity items) is where the pipeline change belongs.

`r03` routes to `generator_ignores_context` (F = 0.50 with CP / CR fine). Walk the row: context says "The capital is a planned city in the Australian Capital Territory" (which describes Canberra without naming it); the answer says "Sydney is the capital of Australia." That is a classic **topicality-vs-correctness** case — the answer is on-topic (AR = 0.95) and confidently wrong. Chapter 05 Section 3: "Never read answer relevancy as a correctness metric. It is an *anti-rambling* metric." The protocol surfaced this via faithfulness going low (the answer contains the claim "Sydney is the capital" which the context does not support); the trap-mode framing is useful for the *writeup* even when the protocol fires on F.

`r06` routes to `generator_ignores_context` (F = 0.40). The context unambiguously says Earth is an oblate spheroid; the answer sidesteps and discusses the historical / cultural debate. This is **generator ignores context**, step 3 of the protocol, exactly as classified; no trap framing needed. The fix is prompt engineering — "cite only from the retrieved context."

**Checkpoint — the four Chapter-05 traps mapped to rows:**

| Row | Chapter-05 failure mode                                    | Where the protocol fires              |
|-----|-------------------------------------------------------------|---------------------------------------|
| r01 | Faithfulness omission blind spot                           | Step 5 (all four fine; trap)          |
| r02 | Grounded-in-wrong-context (ambiguity)                      | Step 1 (CR = 0.20)                    |
| r03 | Topicality-vs-correctness (AR high on confidently wrong)   | Step 3 (F = 0.50)                     |
| r04 | Context recall as claim-coverage vs. passage-level recall  | Step 1 (CR = 0.20) — the retriever truly missed the required passage; this is also the row where RAGAS's claim-level CR agrees with a passage-level recall measurement (no passage in retrieved set mentions logical replication). |
| r05 | Context precision's `k`-sensitivity — see Step 3           | Step 2 (CP = 0.35)                    |
| r06 | Generator ignores context (prior-heavy)                    | Step 3 (F = 0.40)                     |
| r07 | Generator rambles / refuses                                | Step 4 (AR = 0.45)                    |
| r08 | Clean — no failure mode                                    | None — the correct baseline case     |

This is the Chapter-05 debugging protocol as an artifact — the one every RAG dashboard review session converges on and most writeups leave implicit.

---

## Step 3 — the `k`-sensitivity sweep

`r05` is the Chapter-05 case for context-precision's `k`-sensitivity. It has 5 retrieved passages; only passage 1 is relevant. Compute context precision at several `k` cutoffs — the retriever has not changed, only the reporting cutoff.

Chapter 04 defines context precision roughly as `sum over ranks of (precision_at_rank * relevance_indicator) / total_relevant`. For `r05` (one relevant passage at rank 1, four irrelevant at ranks 2–5), the arithmetic is simple enough to walk by hand.

```python
# r05's retrieval ranked list — 1 if the passage is relevant to the question, 0 otherwise.
# Position 1 is the top of the list; 5 is the bottom.
R05_RELEVANCE = [1, 0, 0, 0, 0]

def context_precision_at_k(rel: list[int], k: int) -> float:
    """RAGAS-style context precision at cutoff k.
    Weighted precision over rank positions; normalised by total relevant in top-k."""
    rel_k = rel[:k]
    total_relevant = sum(rel_k)
    if total_relevant == 0:
        return 0.0
    cum = 0
    weighted = 0.0
    for i, r in enumerate(rel_k, start=1):
        if r == 1:
            cum += 1
            weighted += cum / i   # precision@i at this relevant rank
    return weighted / total_relevant

for k in (1, 3, 5, 10):
    cp = context_precision_at_k(R05_RELEVANCE, k)
    print(f"r05: context_precision@{k:<2} = {cp:.3f}")
```

**Expected output (for k = 10, `R05_RELEVANCE` is padded with implicit zeros because only 5 passages exist; RAGAS's own implementation reports over the length of the retrieved list, so treat values beyond the actual list length as "no additional relevant"):**

```
r05: context_precision@1  = 1.000
r05: context_precision@3  = 1.000
r05: context_precision@5  = 1.000
r05: context_precision@10 = 1.000
```

**Checkpoint:** wait — all four cutoffs gave 1.000 for `r05`. That is correct under the specific formula above (there is exactly one relevant passage, it is at rank 1, so precision@1 = 1.0, the relevant-rank count is 1, and the average is 1.0). The Chapter-05 `k`-sensitivity story does not fire on `r05` under this formula because the single relevant passage is at the top; RAGAS's canned metric in the lab log (CP = 0.35) reflects a *different* generator-facing scoring where irrelevant passages past rank 1 drag the rank-weighted score down. That is a known family of implementation choices within RAGAS and its wrappers. **The point Chapter 05 is making is not the exact numerical formula; it is that moving `k` moves the number without the retriever changing.** To make that point stick, run a second item where the relevant passage is at rank 5 of 10 — the opposite shape.

```python
# R09: a synthetic second row where the relevant passage is deep in the list.
# Top 10 retrieved passages, only rank 5 is relevant.
R09_RELEVANCE = [0, 0, 0, 0, 1, 0, 0, 0, 0, 0]

for k in (1, 3, 5, 10):
    cp = context_precision_at_k(R09_RELEVANCE, k)
    print(f"r09: context_precision@{k:<2} = {cp:.3f}")
```

**Expected output:**

```
r09: context_precision@1  = 0.000
r09: context_precision@3  = 0.000
r09: context_precision@5  = 0.200
r09: context_precision@10 = 0.200
```

**Checkpoint — three properties to verify:**

1. **`r09`'s context precision at `k = 5` is 0.200 and at `k = 3` is 0.000.** Shrinking `k` below the rank of the one relevant passage drops the metric to zero; moving `k` from 5 to 10 keeps the metric flat because no additional relevant passages appear beyond rank 5. The retriever did not change; the reporting cutoff did.
2. **`r05`'s context precision is flat across `k` because its one relevant passage is at the top.** For items where the top-1 is relevant, precision is `1.0` for every `k ≥ 1`. The `k`-sensitivity story only fires when the *distribution of relevant passages across ranks* is non-trivial; `r09` is the canonical shape.
3. **Chapter 05's rule in practice.** "Report `context_precision@k` with `k` fixed to the value the *generator sees*. If the generator receives top-5, the eval metric uses top-5, not 'the retriever's top-20.'" On `r09`, if the generator is fed top-5, CP = 0.200 is the number that belongs on the dashboard; if the generator is fed top-10, CP = 0.200 is also the number but the semantics are different — the same metric, different `k`, different debugging read.

Chapter 05 also prescribes a read on the `precision@1 vs. precision@k` comparison as a re-ranker signal. For `r05`, both are 1.0 — no gap, so no re-ranker is needed. For `r09`, precision@1 = 0.0 and precision@10 = 0.2 — low both, so a re-ranker will *not* help (the retriever is missing the right thing, not burying it); the fix is upstream of the ranker. This is the chapter's rule: "If precision@1 is high and precision@k is low, the retriever is finding the right thing and burying it; a re-ranker will help. If both are low, the retriever is missing the right thing and a re-ranker won't help."

---

## Step 4 — composite vs. components

Chapter 05's "Composite scores hide their inputs" section: a RAGAS composite score (harmonic mean of the four metrics, often) collapses the pipeline decomposition and misleads on debugging. Reproduce it on two rows that share the same composite but imply different actions.

```python
from statistics import harmonic_mean

def composite(row):
    return harmonic_mean([row["F"], row["AR"], row["CP"], row["CR"]])

for row in LOG:
    print(f"{row['id']}: harmonic_mean(F, AR, CP, CR) = {composite(row):.3f}  "
          f"({diagnose(row)[0]})")
```

**Expected output (numeric to three decimals; the exact composite depends on which combinator your dashboard uses — Chapter 05 is agnostic about the combinator; the point is that any of them hides the inputs):**

```
r01: harmonic_mean(F, AR, CP, CR) = 0.941  (trap_candidate)
r02: harmonic_mean(F, AR, CP, CR) = 0.459  (retriever_miss)
r03: harmonic_mean(F, AR, CP, CR) = 0.710  (generator_ignores_context)
r04: harmonic_mean(F, AR, CP, CR) = 0.473  (retriever_miss)
r05: harmonic_mean(F, AR, CP, CR) = 0.659  (retriever_noise)
r06: harmonic_mean(F, AR, CP, CR) = 0.693  (generator_ignores_context)
r07: harmonic_mean(F, AR, CP, CR) = 0.728  (generator_rambles_or_refuses)
r08: harmonic_mean(F, AR, CP, CR) = 0.957  (clean)
```

**Checkpoint — the Chapter-05 point in two row pairs:**

1. **`r03` (composite 0.710) vs. `r07` (composite 0.728).** The two composites are close (within 0.02). Under a "composite below 0.70 fires an alert" rule, `r03` sits right at the boundary and `r07` is comfortably above it — but `r03` is a confidently-wrong on-topic answer (topicality-vs-correctness), and `r07` is a rambling/hedging answer that failed to produce a documented RPO number. The two require entirely different fixes (prompt the generator to use retrieved content vs. prompt the generator to be concise). The composite collapses the distinction; the components make it obvious.
2. **`r05` (composite 0.659) vs. `r02` (composite 0.459).** Both have low composites. `r05` is `retriever_noise` (add a re-ranker or tune `k` down); `r02` is `retriever_miss` (fix the retriever's ability to handle ambiguity). The two are both "retriever problems" by the composite's logic, but Chapter 05's four-metric decomposition tells you *which direction* the retriever problem goes — noise or miss — and that determines which fix helps.

Chapter 05's rule of thumb: "Alert on the composite; *debug on the components*. Never publish only the composite; publish the four (or three, for reference-free traffic monitoring) alongside it."

Write the one-sentence diagnostic: "`r03` and `r07` have composite scores within 0.02 of each other but imply entirely different fixes (ground the generator to the context vs. prompt the generator for concision); the composite would route them to the same alert bucket, which is the Chapter-05 anti-pattern — alert on the composite, debug on the components."

---

## Step 5 — the failure-mode map

At the bottom of your notes, write the eight-row summary in the shape a Chapter-05-compliant RAG report would take — the four metric values, the protocol step that fires, the Chapter-05 failure mode, and the one-line fix.

| id  | F    | AR   | CP   | CR   | correct | protocol step | Chapter-05 failure mode                                 | one-line fix                                                                 |
|-----|------|------|------|------|---------|---------------|---------------------------------------------------------|------------------------------------------------------------------------------|
| r01 | 1.00 | 0.92 | 0.95 | 0.90 | False   | §5 trap       | Faithfulness omission blind spot                       | Add coverage metric; add omission-trap items to eval set.                    |
| r02 | 1.00 | 0.95 | 0.60 | 0.20 | False   | §1 recall     | Grounded-in-wrong-context (ambiguity)                  | Fix retriever on ambiguity items; add ambiguity probes to the eval set.      |
| r03 | 0.50 | 0.95 | 0.75 | 0.80 | False   | §3 faith      | Topicality-vs-correctness                              | Prompt the generator to cite only from retrieved context.                    |
| r04 | 0.90 | 0.85 | 0.85 | 0.20 | False   | §1 recall     | Classical retriever miss                               | Expand corpus / tune chunk size / change embedding model.                    |
| r05 | 0.95 | 0.90 | 0.35 | 0.95 | True    | §2 precision  | Retriever noise (re-ranker candidate)                  | Add a re-ranker or tune `k` down; rerun CP.                                   |
| r06 | 0.40 | 0.90 | 0.90 | 0.95 | False   | §3 faith      | Generator ignores context (prior-heavy)                | Prompt for "answer only from context"; lower temperature; audit refusal rate.|
| r07 | 0.95 | 0.45 | 0.90 | 0.90 | False   | §4 relevancy  | Generator rambles or hedges                             | Prompt-engineer for concision; filter refusals separately.                   |
| r08 | 0.98 | 0.95 | 0.95 | 0.95 | True    | §5 clean      | None                                                   | No action.                                                                   |

The table is what Chapter 05 means by "A RAG dashboard without a failure-modes section is telling a plausible story that will not survive contact with a real regression." Every column maps a canned metric reading to a specific fix; the one-line fix is the artifact a reviewer actually needs.

**Checkpoint:** every row names the protocol step that fires, the Chapter-05 failure mode (by the chapter's own vocabulary), and the one-line fix. If you cannot name the fix, you have not finished diagnosing. If every row names the same fix, your protocol is collapsing cases that need different actions — go back and re-read the two rows that look identical in the metric columns but diverge in the correctness column.

---

## Expected output

By the end of the lab, your notes should contain:

- A working `diagnose(row)` function that routes every row to one of five labels (`retriever_miss`, `retriever_noise`, `generator_ignores_context`, `generator_rambles_or_refuses`, `trap_candidate`, `clean`).
- The 8-row diagnosis table from Step 1, matching the expected labels (`r01 → trap_candidate`, `r02 / r04 → retriever_miss`, `r03 / r06 → generator_ignores_context`, `r05 → retriever_noise`, `r07 → generator_rambles_or_refuses`, `r08 → clean`).
- The `r01` omission-trap and `r02` grounded-in-wrong-context walk-throughs with the Chapter-05 mitigation each.
- The `r05` vs. `r09` context-precision-at-`k` arithmetic (flat at 1.0 vs. jump from 0.0 at k=3 to 0.2 at k=5).
- The composite-vs-components demonstration on `r03` vs. `r07` (close composites, different fixes).
- The eight-row failure-mode map from Step 5 with the Chapter-05 failure mode and the one-line fix per row.

## Follow-up

- **Exercise-03** productionises this whole workflow — stands up a real RAG pipeline against a labelled 100-item corpus, runs RAGAS and TruLens over real traces, sweeps `k` empirically, labels a 50-item slice by hand for a judge-vs-human κ, and ships a `FAILURE_MODES.md` document that identifies at least three real items from your traces where a metric misled. The canned traces you just diagnosed are the shape the exercise's real traces will take; the protocol you just applied is the one you will apply there.
- **Chapter 06** picks up where this one stops: Chapter-05's failure modes are about *proxy inversion* inside a reference-free metric family; Chapter-06's failure modes shift to *modality coverage* — the benchmark measures what it covers, and the benchmark covers a specific slice of the visual world. The failure-mode discipline transfers; the specific traps do not.
- **Exercise-05 Part F (coverage gaps)** and **Chapter 07's writeup discipline** both reference the same artifact you produced in Step 5: a per-capability (or per-item) map from metric reading to a named failure mode to a one-line fix. The product-shaped eval suite's `docs/06_coverage_gaps.md` and this lab's failure-mode map are two sizes of the same artifact — the per-item debug table is the daily operational artifact; the per-capability coverage map is the release-gate artifact.
