# Lab 01 — Log-Likelihood vs. Generation on a Four-Item Toy

**Estimated duration:** 60 minutes.
**Covers:** chapter 03 (log-likelihood vs. generation evaluators), with a side pass through chapter 02 (what `acc` and `acc_norm` are computed from) and chapter 07 (the per-item disagreement discipline).
**Format:** guided calculator-level session. You compute `acc`, `acc_norm`, and generation-mode predictions on a 4-item, 3-choice toy task using supplied token-level log-probs and canned generations. No GPU, no harness install — just Python and a REPL. The point is to feel the mechanics the harness executes when it computes a multiple-choice score, and to see the log-likelihood-vs-generation disagreement directly on numbers you can audit line by line.

## Prerequisites

- Chapter 03 read and understood; Chapter 02's `output_type: multiple_choice` section skimmed.
- Python 3.10+ with `numpy` installed (`pip install numpy`). No model, no harness required.
- A plain-text scratch space (a notebook or a Python REPL) for intermediate arithmetic.

## Objective

By the end of the lab you will:

1. Have computed the raw log-likelihood sum per candidate for 4 items × 3 choices from supplied token-level log-probs.
2. Have computed `acc` (raw argmax) and `acc_norm` (byte-length normalised) over the toy task.
3. Have derived the generation-mode prediction for each item from a canned `(response_string, filter_regex)` pair and computed `exact_match`.
4. Have assembled the 2×2 ranking-vs-generation per-item agreement confusion table and read what the pattern says about this model.
5. Be able to state, in one sentence, the mechanism that caused the ranking–generation disagreement on each disagreeing item.

This lab deliberately does *not* ask you to register a lm-eval task (exercise-01 does that end-to-end on a real dataset), reproduce a public number (exercise-02), or sweep prompt templates (exercise-05). It is a tight calibration exercise on the per-item arithmetic every multiple-choice score rests on.

---

## The toy task

Four items, three choices each. The prompt template is `"Email: {email}\nSentiment:"`, the three choices are `[" positive", " neutral", " negative"]` (leading space is part of the target, per Chapter 02's whitespace convention), and the gold labels and generation-mode responses have been collected from a hypothetical chat-tuned model at `T=0`. Copy the full block into your REPL.

```python
import numpy as np

# Per-item metadata. Gold is the index into CHOICES.
ITEMS = [
    {"id": "i00", "email": "The product arrived broken.",                            "gold": 2},  # negative
    {"id": "i01", "email": "Received my order today. Works as described. Thanks!",   "gold": 0},  # positive
    {"id": "i02", "email": "The item is okay. Not thrilled, not upset.",             "gold": 1},  # neutral
    {"id": "i03", "email": "Support never got back to me. Terrible experience.",     "gold": 2},  # negative
]

CHOICES = [" positive", " neutral", " negative"]
CHOICE_BYTES = [len(c.encode("utf-8")) for c in CHOICES]  # [9, 8, 9]

# Token-level log-probs of each choice continuation given the item's prompt.
# One list per (item, choice); numbers are log P(token_k | prompt, previous target tokens).
# Realistic for a chat-tuned ~7B model at T=0 with the completion-style prompt; shape chosen
# so (i) length bias is visible on `acc_norm`, and (ii) item i02 flips ranking vs. generation.
TOKEN_LOGPROBS = {
    # item_id -> {choice_idx: [per-token logprobs]}
    "i00": {0: [-5.20, -0.90],          # " positive"  -> " positive"
            1: [-6.40, -1.10],          # " neutral"
            2: [-1.80, -0.70]},         # " negative"   <- correct (gold=2)
    "i01": {0: [-1.20, -0.80],          # " positive"   <- correct (gold=0)
            1: [-4.80, -1.00],
            2: [-5.10, -1.40]},
    "i02": {0: [-2.70, -0.95],          # " positive"   <- shortest-strongest trap
            1: [-3.40, -0.80],          # " neutral"    <- correct (gold=1)
            2: [-4.60, -1.30]},
    "i03": {0: [-5.80, -1.10],
            1: [-5.20, -0.90],
            2: [-1.50, -0.60]},         # " negative"   <- correct (gold=2)
}

# Canned generation-mode responses for the same prompts at T=0, verbatim strings.
GENERATIONS = {
    "i00": "The sentiment is negative.",
    "i01": "positive",
    "i02": "The customer sounds positive overall, I think.",   # <- flips vs. ranking
    "i03": "negative",
}
```

**Checkpoint:** before computing anything, confirm you understand each piece:
- `TOKEN_LOGPROBS["i00"][2]` is the per-token log-prob list for `" negative"` continuation of item `i00`'s prompt. Summing it gives `log P(" negative" | prompt_i00)`.
- `CHOICE_BYTES = [9, 8, 9]` — `" positive"` is 9 bytes (space + 8 letters), `" neutral"` is 8, `" negative"` is 9.
- Golds are indices into `CHOICES`. So `ITEMS[2]["gold"] == 1` means `" neutral"` is correct for `i02`.

If any of those statements surprises you, re-read Chapter 02's `doc_to_choice` and leading-space section before continuing.

---

## Step 1 — compute the raw log-likelihood (`acc`)

The raw log-likelihood of a candidate continuation is the sum of the per-token log-probs. The `acc` metric picks the argmax across the three candidates.

Fill in this helper and run it.

```python
def loglik(item_id, choice_idx):
    return float(np.sum(TOKEN_LOGPROBS[item_id][choice_idx]))

def predict_acc(item_id):
    scores = [loglik(item_id, c) for c in range(len(CHOICES))]
    return int(np.argmax(scores)), scores

for item in ITEMS:
    pred, scores = predict_acc(item["id"])
    gold = item["gold"]
    print(f"{item['id']}: scores={[round(s, 3) for s in scores]} "
          f"pred={CHOICES[pred]!r} gold={CHOICES[gold]!r} correct={pred == gold}")
```

**Expected output:**

```
i00: scores=[-6.1, -7.5, -2.5]   pred=' negative' gold=' negative' correct=True
i01: scores=[-2.0, -5.8, -6.5]   pred=' positive' gold=' positive' correct=True
i02: scores=[-3.65, -4.2, -5.9]  pred=' positive' gold=' neutral'  correct=False
i03: scores=[-6.9, -6.1, -2.1]   pred=' negative' gold=' negative' correct=True
```

Three of four correct → `acc = 3/4 = 0.75`.

**Checkpoint:** item `i02`'s raw sums are `[-3.65, -4.2, -5.9]`, so `" positive"` wins. The gold is `" neutral"`. The model prefers `" positive"` under raw log-likelihood even though `" positive"` and `" neutral"` are near each other in score. This is the length / prior-driven trap Chapter 03 warns about — `" neutral"` is *shorter in bytes* than `" positive"` but has a *lower raw sum* because its per-token distribution happens to be more spread. Raw log-likelihood is where the "surface-form competition" shows up. (We fix it with `acc_norm` in the next step; we flip it again with generation in Step 3.)

---

## Step 2 — compute the byte-length-normalised log-likelihood (`acc_norm`)

Chapter 03's `acc_norm`: `log P(T | C) / len(T)`, where `len(T)` is the **byte length** of the candidate string. Compute it per candidate, pick the argmax, and score.

```python
def loglik_norm(item_id, choice_idx):
    return loglik(item_id, choice_idx) / CHOICE_BYTES[choice_idx]

def predict_acc_norm(item_id):
    scores = [loglik_norm(item_id, c) for c in range(len(CHOICES))]
    return int(np.argmax(scores)), scores

for item in ITEMS:
    pred, scores = predict_acc_norm(item["id"])
    gold = item["gold"]
    print(f"{item['id']}: norm_scores={[round(s, 4) for s in scores]} "
          f"pred={CHOICES[pred]!r} gold={CHOICES[gold]!r} correct={pred == gold}")
```

**Expected output:**

```
i00: norm_scores=[-0.6778, -0.9375, -0.2778]  pred=' negative' gold=' negative' correct=True
i01: norm_scores=[-0.2222, -0.725,  -0.7222]  pred=' positive' gold=' positive' correct=True
i02: norm_scores=[-0.4056, -0.525,  -0.6556]  pred=' positive' gold=' neutral'  correct=False
i03: norm_scores=[-0.7667, -0.7625, -0.2333]  pred=' negative' gold=' negative' correct=True
```

Three of four correct → `acc_norm = 3/4 = 0.75`.

**Checkpoint:** on this toy, `acc` and `acc_norm` happen to agree on all four items. Chapter 03 names this explicitly: the two metrics "disagree by 1–5 points on the same task," and on a 4-item toy they will often agree exactly. The difference between the two is per-item *position within the margin*, not always the argmax — compare `i02`'s raw vs. normalised scores: the raw gap between `" positive"` and `" neutral"` was `-0.55`; the normalised gap is `-0.12`. Normalisation compressed the gap, but not enough to flip it. A dataset where normalisation flips many items would be one where the candidates differ in *byte length* more sharply than our `[9, 8, 9]` — try replacing `" positive"` with `" yes"` (4 bytes) and see what happens as a stretch exercise.

---

## Step 3 — compute the generation-mode predictions (`exact_match`)

The generation evaluator does not rank anything; it takes the model's free-form string, runs a filter, and compares to the target string. Chapter 02's filter pattern for a label set is a regex over the alternatives followed by `take_first`.

```python
import re

LABEL_RE = re.compile(r"(positive|neutral|negative)", re.IGNORECASE)
GOLD_STRINGS = ["positive", "neutral", "negative"]  # gold index -> label string

def predict_gen(item_id):
    raw = GENERATIONS[item_id]
    m = LABEL_RE.search(raw)
    return (m.group(0).lower() if m else None), raw

for item in ITEMS:
    pred, raw = predict_gen(item["id"])
    gold = GOLD_STRINGS[item["gold"]]
    print(f"{item['id']}: raw={raw!r} extracted={pred!r} gold={gold!r} correct={pred == gold}")
```

**Expected output:**

```
i00: raw='The sentiment is negative.'                       extracted='negative' gold='negative' correct=True
i01: raw='positive'                                         extracted='positive' gold='positive' correct=True
i02: raw='The customer sounds positive overall, I think.'   extracted='positive' gold='neutral'  correct=False
i03: raw='negative'                                         extracted='negative' gold='negative' correct=True
```

Three of four correct → `exact_match = 3/4 = 0.75`.

The three evaluators are tied at `3/4` in aggregate. **But the per-item answers are not identical.** Chapter 03's agreement-rate discipline is about seeing that on a per-item basis, not by comparing aggregates.

---

## Step 4 — the 2×2 ranking-vs-generation agreement table

Chapter 03 says "join the two `--log_samples` JSONL files on `doc_id` and compute the per-item disagreement rate." Do it. Use `acc_norm`'s argmax as the "ranking" prediction (so Chapter 03's Case-1 patterns apply cleanly), and `LABEL_RE`'s extraction as the "generation" prediction.

```python
rows = []
for item in ITEMS:
    rank_pred_idx, _ = predict_acc_norm(item["id"])
    gen_pred_str, _ = predict_gen(item["id"])
    gold_idx = item["gold"]
    gold_str = GOLD_STRINGS[gold_idx]
    rank_correct = rank_pred_idx == gold_idx
    gen_correct = gen_pred_str == gold_str
    rows.append({
        "id": item["id"],
        "rank_pred": CHOICES[rank_pred_idx].strip(),
        "gen_pred": gen_pred_str,
        "gold": gold_str,
        "rank_correct": rank_correct,
        "gen_correct": gen_correct,
    })

for r in rows:
    print(r)
```

**Expected output (abbreviated):**

```
{'id': 'i00', 'rank_pred': 'negative', 'gen_pred': 'negative', 'gold': 'negative', 'rank_correct': True,  'gen_correct': True}
{'id': 'i01', 'rank_pred': 'positive', 'gen_pred': 'positive', 'gold': 'positive', 'rank_correct': True,  'gen_correct': True}
{'id': 'i02', 'rank_pred': 'positive', 'gen_pred': 'positive', 'gold': 'neutral',  'rank_correct': False, 'gen_correct': False}
{'id': 'i03', 'rank_pred': 'negative', 'gen_pred': 'negative', 'gold': 'negative', 'rank_correct': True,  'gen_correct': True}
```

Now the 2×2:

|                        | **gen correct** | **gen wrong** |
|------------------------|----------------:|--------------:|
| **ranking correct**    | 3               | 0             |
| **ranking wrong**      | 0               | 1             |

Checksums: cells sum to `n_items = 4`. Row sums `(3, 1)` match ranking accuracy `3/4`. Column sums `(3, 1)` match generation accuracy `3/4`.

**Checkpoint:** both evaluators make the *same* mistake on `i02` and are correct on the other three items. Agreement rate (fraction of items where the two evaluators assigned the same label to the model) is `4/4 = 1.0`. On this toy, picking ranking or generation would not change the shipping decision — the signal is at the per-item level, and here it is identical.

Now compare to Chapter 03's reporting table shape:

| Evaluator | Metric | Score | n | Notes |
| --- | --- | --- | --- | --- |
| log-likelihood ranking (`acc`) | accuracy | 0.75 | 4 | raw log-likelihood argmax over 3 choices |
| log-likelihood ranking (`acc_norm`) | accuracy | 0.75 | 4 | byte-normalised argmax, same three choices |
| generation → regex extract | `exact_match` | 0.75 | 4 | greedy, regex `(positive\|neutral\|negative)` |
| **ranking-vs-generation agreement** | — | 1.00 | 4 | fraction of items where ranking (`acc_norm`) and generation picked the same label |

**Checkpoint:** write one sentence in your notes answering *"For this model on this toy, would you ship the ranking or the generation evaluator as the headline?"* A defensible answer is "either — they agree on every item, so the choice is aesthetic; I would pick generation because the subject is chat-tuned and generation is closer to how the model will be used in deployment (Chapter 03's chat-model recommendation)."

---

## Step 5 — flip the gap deliberately

The point of Chapter 03 is that the two evaluators *can* disagree, not that they always do. Modify item `i02`'s generation to simulate the chat-model-reasons-to-a-hedged-answer failure mode:

```python
GENERATIONS["i02"] = "I'd say it's neutral, but with a slight positive lean."
```

Re-run Step 3. The regex `LABEL_RE` is non-greedy over alternation order — Python's `re` returns the *first* match in the string, which is `"neutral"`, not the one the model would most want you to take.

**Expected output for i02:** `extracted='neutral' gold='neutral' correct=True`.

Now generation gets `i02` right; ranking still gets it wrong (we haven't changed `TOKEN_LOGPROBS`). Re-build the 2×2:

|                        | **gen correct** | **gen wrong** |
|------------------------|----------------:|--------------:|
| **ranking correct**    | 3               | 0             |
| **ranking wrong**      | 1               | 0             |

Ranking accuracy `3/4 = 0.75`; generation accuracy `4/4 = 1.0`. Agreement rate drops to `3/4 = 0.75`. The one "ranking wrong, generation correct" cell is *the* disagreement cell Chapter 03 describes:

> "Chat-tuned model wins under generation, loses under log-likelihood. The archetypal case. Report both."

**Checkpoint:** change the regex to `re.compile(r"(negative|neutral|positive)", re.IGNORECASE)` (reverse the alternation order). Re-run. The extracted label on `i02` is still `"neutral"` — regex `|` is left-to-right among alternatives but `.search` scans left-to-right through the *string*, so the first occurrence wins regardless of alternation order. Try instead putting the modifier phrase first: `GENERATIONS["i02"] = "A positive lean overall, though I'd call it neutral."`. Now `.search` finds `"positive"` first, so the extracted label is `"positive"` and the item flips back to generation-wrong. This is Chapter 03's "decoding and parsing noise" source — the generation evaluator's correctness depends on the parser's behavior on the specific response text, not just on the model.

Revert your edits before leaving this step:

```python
GENERATIONS["i02"] = "The customer sounds positive overall, I think."
LABEL_RE = re.compile(r"(positive|neutral|negative)", re.IGNORECASE)
```

---

## Step 6 — write the one-sentence mechanism notes

For each per-item disagreement you produced in Step 5 (originally `i02`), write a single-sentence mechanism label. The Chapter 03 vocabulary:

- **Chat-tuned verbosity:** the model wants to write "I'd say it's..." rather than a bare label; ranking punishes that because the bare labels carry little prior under the model, while generation (with a hedged-phrasing-friendly regex) can still recover the right label.
- **Length / prior bias in raw log-likelihood:** one candidate's per-token distribution puts most of its mass on a common first token; raw log-likelihood favors it. `acc_norm` sometimes compensates and sometimes doesn't.
- **Parser fragility:** the model wrote the right word but your regex either missed it, took the wrong alternative, or extracted from the wrong position in the string.

For the edited-`i02` case from Step 5, the one-sentence mechanism is:

> "Ranking lost on `i02` because `" positive"`'s raw / byte-normalised log-probability was higher than `" neutral"`'s under the chat-tuned model, consistent with Chapter 03's chat-model distortion — the model had higher mass on continuing with `" positive"` as a bare completion even when its free-form response (correctly extracted) said `"neutral"`. Reporting generation as the headline on this subject is defensible."

Chapter 03 requires one such mechanism note *per disagreement cell* when the per-item table is reported — not a dismissive aggregate comparison.

---

## Expected output

By the end of the lab, your notes should contain:

- Per-item `acc` scores for all 4 items with correct/incorrect flags and `acc = 0.75`.
- Per-item `acc_norm` scores with `acc_norm = 0.75`; one sentence on why `acc` and `acc_norm` happened to agree on this toy and under what change they would not.
- Generation-mode predictions for all 4 items with `exact_match = 0.75` under the original canned generations.
- A filled 2×2 ranking-vs-generation agreement table under the original data (all cells confirmed to sum to `n = 4`, row and column marginals match the two accuracies).
- A re-filled 2×2 under the Step-5 edited `i02`, showing ranking `0.75` / generation `1.00` / agreement `0.75` — the archetypal Chapter 03 disagreement cell.
- A one-sentence mechanism label on the `i02` disagreement from Step 5 that names one of the three Chapter-03 vocabulary items.

## Follow-up

- **Exercise-01** productionises this whole workflow — register `*_mc.yaml` and `*_gen.yaml` lm-eval tasks on a real dataset, run them against a real chat-tuned model, and join the per-sample logs to produce exactly the 2×2 table you built here. The arithmetic you just ran is what `acc`, `acc_norm`, and `exact_match` compute at scale; seeing it on four items makes the aggregate numbers debuggable.
- **Exercise-05** picks up from Step 5 and asks what happens to the per-item disagreement as you sweep prompt templates — the sensitivity axis Chapter 07 names as dominant. A natural extension of this lab is to add a third "evaluator" column that reports what happens when the prompt template changes from `"Email: {email}\nSentiment:"` to `"Classify as positive/neutral/negative:\n{email}"`, with the same `TOKEN_LOGPROBS` structure.
- **mod-105** opens the next question — what happens when the scorer itself is an LLM — but every aggregation in that module still runs on tables of per-item verdicts that look like the one in Step 4. Getting comfortable at the per-item level here is where the rest of the track pays off.
