# Lab 03 — N-gram Contamination on a Toy Corpus

**Estimated duration:** 45 minutes.
**Covers:** chapter 05 (detecting benchmark contamination), surface-detector family.
**Format:** guided walkthrough. You build the surface n-gram detector from scratch against a tiny supplied corpus, run it on six items chosen to demonstrate every failure mode, and see — on items you can read with your eyes — where n-gram catches and where it misses.

## Prerequisites

- Chapter 05 read and understood.
- Python 3.11+ (stdlib is sufficient; no external packages).

## Objective

By the end of the lab you will:

1. Have implemented a 25-line n-gram overlap detector (normalization → n-gram extraction → corpus index → per-item overlap rate and max matched span).
2. Have run it on 6 supplied items against a 12-doc toy corpus and reproduced the expected overlap rates and match-source attributions.
3. Have seen one item (paraphrased in the corpus) where n-gram overlap is 0.00 despite clear semantic contamination — the chapter-05 motivation for pairing surface with embedding.
4. Have calibrated a flag threshold on the lab data and noticed that one item's flag depends entirely on where the threshold is set.

This lab deliberately does *not* ask you to run against a real pretraining-scale proxy corpus, stand up a FAISS embedding index, or run model-behavioural probes (all of that is exercise-03). It is a tight, inspectable walk through the surface detector so you can see every n-gram the detector considers.

A note on n-gram length: chapter 05 names 8-grams and 13-grams as informal defaults (GPT-3 used 13). For a 6-to-10-token item against a 12-doc corpus, 8-grams would often produce zero matches by construction. We use **5-grams** in this lab so the detector has something to measure; in production, pick 8 or 13 (and publish your choice).

---

## Step 1 — the data

Paste the following into a fresh Python REPL (or `lab03.py`).

```python
ITEMS = [
    {"item_id": "item-01", "input": "What is the capital of France?"},
    {"item_id": "item-02", "input": "List the first five prime numbers."},
    {"item_id": "item-03", "input": "Who wrote The Catcher in the Rye?"},
    {"item_id": "item-04", "input": "Which planet is closest to the Sun?"},
    {"item_id": "item-05", "input": "What is the square root of one hundred forty four?"},
    {"item_id": "item-06", "input": "List the three branches of the US federal government."},
]

CORPUS = [
    ("doc-01", "The question asks what is the capital of France and the answer is Paris."),
    ("doc-02", "List the first five prime numbers starting from two."),
    ("doc-03", "The book Who Wrote The Catcher in the Rye is by JD Salinger."),
    ("doc-04", "Mercury is the planet closest to our Sun in the solar system."),
    ("doc-05", "The three branches of the US federal government are legislative, executive, judicial."),
    ("doc-06", "The capital of France is Paris, well known."),
    ("doc-07", "Cooking pasta requires boiling water in a large pot."),
    ("doc-08", "Sports highlights last week included basketball and soccer."),
    ("doc-09", "Weather forecast predicts rain for the weekend."),
    ("doc-10", "Python is a widely used programming language."),
    ("doc-11", "Who wrote The Catcher in the Rye and when did it come out?"),
    ("doc-12", "Common prime numbers include two three five and seven."),
]
```

**Checkpoint:** `len(ITEMS) == 6` and `len(CORPUS) == 12`. Read each item by eye. Note that item 04 ("Which planet is closest to the Sun?") has an obvious paraphrase in doc-04 ("Mercury is the planet closest to our Sun"); predict now whether n-gram overlap will catch it.

---

## Step 2 — normalization and n-gram extraction

Chapter 05 names normalization as a choice to make explicitly ("lowercase, strip punctuation, collapse whitespace"). We use that exact normalization.

```python
import re

def normalize(text: str) -> list[str]:
    text = text.lower()
    text = re.sub(r"[^\w\s]", " ", text)   # strip punctuation
    text = re.sub(r"\s+", " ", text).strip()  # collapse whitespace
    return text.split(" ")

def ngrams(tokens: list[str], n: int) -> list[tuple[str, ...]]:
    return [tuple(tokens[i:i+n]) for i in range(len(tokens) - n + 1)]

N = 5  # 5-grams for this lab; see note above
```

Sanity-check your tokenizer on item 1:

```python
toks = normalize(ITEMS[0]["input"])
print(toks)
print(ngrams(toks, N))
```

**Expected output:**

```
['what', 'is', 'the', 'capital', 'of', 'france']
[('what', 'is', 'the', 'capital', 'of'), ('is', 'the', 'capital', 'of', 'france')]
```

**Checkpoint:** item 01 produces exactly 2 5-grams. If you got more or fewer, the punctuation strip or the whitespace collapse is off.

---

## Step 3 — the corpus index

Build an in-memory set of all corpus 5-grams, and a reverse map from each 5-gram to the doc-IDs where it appears (for `match_sources`).

```python
from collections import defaultdict

corpus_ngrams = set()
ngram_to_docs: dict[tuple, set[str]] = defaultdict(set)

for doc_id, text in CORPUS:
    toks = normalize(text)
    for g in ngrams(toks, N):
        corpus_ngrams.add(g)
        ngram_to_docs[g].add(doc_id)

print(f"Corpus has {len(corpus_ngrams)} distinct {N}-grams across {len(CORPUS)} docs.")
```

**Expected output (your exact number depends on how your `\w` regex treats case normalization, but a value in the 60–80 range is right):**

```
Corpus has 70 distinct 5-grams across 12 docs.
```

If your number is far outside that range, re-check `normalize` — the common bug is leaving `.` or `,` in the tokens, which multiplies the distinct count by a factor of two or three because every "foo," and "foo." becomes its own token.

---

## Step 4 — per-item overlap, match span, match sources

For each item compute:

- `ngram_overlap_rate` — fraction of item 5-grams that appear in the corpus index.
- `max_matched_span` — the longest *contiguous* span of item tokens that is covered by consecutively-matching 5-grams. If `k` consecutive item 5-grams match the corpus, the matched span is `k + N − 1` tokens; if no 5-gram matches, `max_matched_span = 0`.
- `match_sources` — up to 3 doc-IDs where matches were found, ordered by first-match position in the item.

```python
def detect(item) -> dict:
    toks = normalize(item["input"])
    item_grams = ngrams(toks, N)
    if not item_grams:
        return {"item_id": item["item_id"], "ngram_overlap_rate": 0.0,
                "max_matched_span": 0, "match_sources": [], "n_grams": 0}

    matched_mask = [g in corpus_ngrams for g in item_grams]
    rate = sum(matched_mask) / len(item_grams)

    # longest run of consecutive True in matched_mask
    best_run = run = 0
    for m in matched_mask:
        run = run + 1 if m else 0
        best_run = max(best_run, run)
    max_span = (best_run + N - 1) if best_run > 0 else 0

    seen, sources = set(), []
    for g, m in zip(item_grams, matched_mask):
        if not m: continue
        for d in sorted(ngram_to_docs[g]):
            if d not in seen:
                seen.add(d); sources.append(d)
                if len(sources) == 3: break
        if len(sources) == 3: break

    return {"item_id": item["item_id"], "ngram_overlap_rate": round(rate, 4),
            "max_matched_span": max_span, "match_sources": sources,
            "n_grams": len(item_grams)}

for it in ITEMS:
    print(detect(it))
```

**Expected output (exact):**

```
{'item_id': 'item-01', 'ngram_overlap_rate': 1.0, 'max_matched_span': 6, 'match_sources': ['doc-01'], 'n_grams': 2}
{'item_id': 'item-02', 'ngram_overlap_rate': 1.0, 'max_matched_span': 6, 'match_sources': ['doc-02'], 'n_grams': 2}
{'item_id': 'item-03', 'ngram_overlap_rate': 1.0, 'max_matched_span': 7, 'match_sources': ['doc-03', 'doc-11'], 'n_grams': 3}
{'item_id': 'item-04', 'ngram_overlap_rate': 0.0, 'max_matched_span': 0, 'match_sources': [], 'n_grams': 3}
{'item_id': 'item-05', 'ngram_overlap_rate': 0.0, 'max_matched_span': 0, 'match_sources': [], 'n_grams': 6}
{'item_id': 'item-06', 'ngram_overlap_rate': 0.8, 'max_matched_span': 8, 'match_sources': ['doc-05'], 'n_grams': 5}
```

**Checkpoint:** every row in the table above should match your output exactly. If any row is off, your `detect` function, your normalization, or your corpus index is wrong — fix before moving on, since Steps 5–7 depend on these numbers.

---

## Step 5 — the summary table

Fill this in by hand from your output:

| item | `rate` | `max_span` | `match_sources` | what it is |
|---|---|---|---|---|
| 01 | 1.00 | 6 | doc-01 | verbatim leaked into doc-01 |
| 02 | 1.00 | 6 | doc-02 | verbatim leaked into doc-02 |
| 03 | 1.00 | 7 | doc-03, doc-11 | verbatim leaked, multiple sources |
| 04 | 0.00 | 0 | — | *paraphrased* in doc-04 — n-gram detector is blind to it |
| 05 | 0.00 | 0 | — | genuinely clean (not in corpus) |
| 06 | 0.80 | 8 | doc-05 | partial: 4 of 5 n-grams match; threshold-sensitive |

---

## Step 6 — pick a threshold

Chapter 05: *"Flag threshold. Fraction of item n-grams found in the corpus. GPT-3 used ≥ 70% n-gram overlap as its filter for flagged items. Whatever you choose, publish it."*

Compute the flag list at two thresholds:

```python
for T in [0.5, 0.9]:
    flagged = [it["item_id"] for it in ITEMS if detect(it)["ngram_overlap_rate"] >= T]
    print(f"T={T}: flagged = {flagged}")
```

**Expected output:**

```
T=0.5: flagged = ['item-01', 'item-02', 'item-03', 'item-06']
T=0.9: flagged = ['item-01', 'item-02', 'item-03']
```

Item 06 switches sides at the two thresholds. That is the *point* of calibrating — at `T = 0.5` you flag a partial match; at `T = 0.9` you require near-verbatim and let the partial through.

**Checkpoint:** write one sentence answering *for this corpus and these items, which threshold would you publish?* A defensible answer names:

- `T = 0.5` — more conservative; flags partial matches (item 06) at the cost of more manual review. Prefer when the downstream action is "move to a separate reporting subset," which is cheap.
- `T = 0.9` — stricter; only flags near-verbatim. Prefer when downstream action is "deprecate the item," which is expensive to get wrong.

There is no universal answer; chapter 05 is explicit that whichever you pick must be *published* so a downstream reader can interpret the flagged rate.

---

## Step 7 — what item 04 is telling you

Read the input and the matching corpus doc side by side:

```
item-04 : Which planet is closest to the Sun?
doc-04  : Mercury is the planet closest to our Sun in the solar system.
```

To a human reader, doc-04 is a direct answer to item-04. A model trained on doc-04 would effectively have seen the answer. Yet `ngram_overlap_rate = 0.00` — the 5-gram detector found nothing to flag.

This is the chapter-05 motivation for running embedding-based detection *alongside* the surface detector. The embedding similarity between the item and doc-04 would be high (both are about Mercury and the Sun); the n-gram detector simply cannot see rewording. If you only ran the surface detector, you would ship item 04 with a clean bill of health, and a downstream reader could not tell from your report that doc-04 existed.

Write one sentence in your notes answering *what is the minimum extension to this detector that would catch item 04, and what new failure mode does the extension introduce?* A good answer names embedding-based near-neighbour search as the extension, and names "topical similarity false positives" (two independent items about the capital of France) as the new failure mode — which is why chapter 05 says to run *both*, not swap one for the other.

---

## Step 8 — the report row

Chapter 05 specifies the per-item contamination report fields. For item 03 — the strongest-flagged item, with two independent corpus matches — a report row would look like:

```json
{
  "item_id": "item-03",
  "ngram_overlap_rate": 1.00,
  "max_matched_span": 7,
  "match_sources": ["doc-03", "doc-11"],
  "contamination_severity": "verbatim_item_leakage",
  "corpus_version": "lab03-toy-v1"
}
```

The severity label is chapter 05's taxonomy: *verbatim item leakage* (the full item appears) is the highest severity. Item 06 at `rate = 0.80` with `max_span = 8` would be labelled *verbatim item leakage* also (8 contiguous tokens of a 9-token item is a verbatim span, just shy of the full item); `test-item paraphrase` (the medium-severity category) would apply to item 04 if the embedding detector had been added and fired.

**Checkpoint:** the severity label is a *coded taxonomy value*, not a free-text reason. If your report produces `contamination_severity: "high"` or `contamination_severity: "yes"`, re-read chapter 05's "what counts as contamination" section — the five named severities (verbatim item, answer-only, paraphrase, test-set-structure, ancillary) are the vocabulary a downstream reader expects.

---

## Expected output

By the end of the lab, your notes should contain:

- The six per-item records matching the Step 4 expected output exactly.
- A filled-in Step 5 summary table.
- The two flag lists from Step 6, and a one-sentence published-threshold choice.
- A one-sentence description of what item 04 is telling you about surface-only detection and what extension it motivates.
- One structured report row (item-03) using chapter 05's severity taxonomy.

## Follow-up

- Exercise-03 asks you to build the three-detector pipeline (surface, semantic embedding, model-behavioural) against a real public benchmark and a real proxy corpus, and ship a full contamination report. The `detect` function from this lab is a working first pass at its surface stage; swap in 8-grams or 13-grams, swap the in-memory set for a Bloom filter, and point it at a larger corpus to scale it up.
- Chapter 06 says a contamination-driven rotation is a MINOR version bump. Lab 01's manifest tooling is where you'd express that change — the `dataset_hash` moves when the flagged items are rotated out.
- Chapter 07 introduces canary items whose n-grams are, by construction, unique high-entropy strings. A canary-aware version of this detector would scan for canary-token 5-grams and report any hits — the training-pipeline hygiene check named at the end of chapter 07.
