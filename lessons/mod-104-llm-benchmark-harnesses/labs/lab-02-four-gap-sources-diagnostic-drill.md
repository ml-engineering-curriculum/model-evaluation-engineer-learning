# Lab 02 — The Four Gap Sources, Diagnosed From Configs

**Estimated duration:** 60 minutes.
**Covers:** chapter 04 (HELM, reproducing a public number, the four gap sources), with a side pass through chapters 02 and 03 (the YAML fields and the normalisation knobs the diagnoses reach into).
**Format:** guided analytic drill. You are handed four side-by-side `(reference, rerun)` config pairs — each a resolved lm-eval `configs` block plus a reported score pair — and you classify each delta under one of chapter 04's four gap-source categories. You produce the diff, name the mechanism, and write the one-line corrective action. No model, no harness install — the drill is on paper (or in a scratch REPL). The point is to make the four-category taxonomy mechanical so that when a real rerun misses the published number, you know in which file to look first.

## Prerequisites

- Chapter 04 read and understood; Chapters 02–03 skimmed so the field names are recognisable.
- Python 3.10+ with the stdlib (`json`, `hashlib`, `difflib`) is enough — no external packages required.
- A plain-text scratch space for the diffs and the per-case one-line notes.

## Objective

By the end of the lab you will:

1. Have classified four `(reference, rerun)` score deltas under the four Chapter-04 gap-source categories — prompt template / few-shot, decoding, normalisation, dataset revision.
2. Have produced the field-level diff for each pair and named the single changed field that explains the delta.
3. Have written the one-line corrective action that would close each gap.
4. Have walked the Chapter-04 "diagnose in this order" checklist once on data you can inspect field by field.

This lab deliberately does *not* ask you to actually rerun a benchmark against a published number — that is exercise-02, and is a 4-hour task. It is the analytic skill *inside* exercise-02: once you have the two configs in front of you, how fast can you locate the gap?

---

## The four gap sources, named

From Chapter 04, in diagnosis order:

1. **Prompt template / chat template / few-shot.** The rendered prompt the model saw differs between the two runs. Symptoms: 1–10 points, consistent direction across items.
2. **Decoding and generation config.** `do_sample`, `temperature`, `max_gen_toks`, stop sequences differ. Symptoms: high variance across reruns, or a consistent gap for generation-mode tasks.
3. **Normalisation and metric flavour.** `acc` vs. `acc_norm`, `exact_match` vs. `quasi_exact_match`, filter-regex differences. Symptoms: 1–5 points, consistent, suspiciously close to the known size of the metric-flavour gap.
4. **Dataset revision.** A different HF revision of the underlying dataset. Symptoms: the sample count differs, or a small unexplained gap when all three above are ruled out.

Fifth-and-beyond (library version, hardware precision, quantized checkpoint under an unquantized name) is what you fall back to when you have genuinely ruled out all four.

---

## The four cases

Four `(reference, rerun)` pairs follow. Each is a trimmed resolved config in `json` form, plus a reported `(reference_score, rerun_score, n_items)` tuple. For each case: produce the field-level diff, pick the gap-source category, name the specific changed field, and write the one-line corrective action.

### Case A — a Llama-3-8B-Instruct rerun on `sentiment_mc`

**Reference** (what the published model-card value used):

```json
{
  "task": "sentiment_mc",
  "dataset_path": "myorg/customer-sentiment",
  "dataset_kwargs": {"revision": "abc1234"},
  "test_split": "test",
  "n_test": 1000,
  "output_type": "multiple_choice",
  "doc_to_text": "Email: {{email}}\nSentiment:",
  "doc_to_choice": "{{[' positive', ' neutral', ' negative']}}",
  "doc_to_target": "{{label_idx}}",
  "num_fewshot": 4,
  "metric_list": [
    {"metric": "acc_norm", "aggregation": "mean"}
  ],
  "fewshot_config": {"fewshot_seed": 42},
  "apply_chat_template": true,
  "fewshot_as_multiturn": true,
  "generation_kwargs": null,
  "score": 0.751
}
```

**Rerun** (your first attempt):

```json
{
  "task": "sentiment_mc",
  "dataset_path": "myorg/customer-sentiment",
  "dataset_kwargs": {"revision": "abc1234"},
  "test_split": "test",
  "n_test": 1000,
  "output_type": "multiple_choice",
  "doc_to_text": "Email: {{email}}\nSentiment:",
  "doc_to_choice": "{{[' positive', ' neutral', ' negative']}}",
  "doc_to_target": "{{label_idx}}",
  "num_fewshot": 4,
  "metric_list": [
    {"metric": "acc", "aggregation": "mean"}
  ],
  "fewshot_config": {"fewshot_seed": 42},
  "apply_chat_template": true,
  "fewshot_as_multiturn": true,
  "generation_kwargs": null,
  "score": 0.712
}
```

Delta: `0.712 - 0.751 = -0.039`.

Your task: diff the two blocks, identify the single changed field, assign a gap-source category, and write the one-line fix.

### Case B — a `gsm8k` chat-model rerun

**Reference** (Open LLM Leaderboard v1 config):

```json
{
  "task": "gsm8k",
  "dataset_path": "openai/gsm8k",
  "dataset_kwargs": {"revision": "e53f048"},
  "test_split": "test",
  "n_test": 1319,
  "output_type": "generate_until",
  "doc_to_text": "Question: {{question}}\nAnswer:",
  "doc_to_target": "{{answer}}",
  "num_fewshot": 8,
  "fewshot_config": {"fewshot_seed": 1234},
  "generation_kwargs": {
    "do_sample": false,
    "max_gen_toks": 512,
    "until": ["Question:", "\n\n"]
  },
  "filter_list": [
    {"name": "strict-match",
     "filter": [
       {"function": "regex", "regex_pattern": "The answer is (\\-?[0-9\\.,]+)"},
       {"function": "take_first"}
     ]}
  ],
  "metric_list": [{"metric": "exact_match", "aggregation": "mean"}],
  "apply_chat_template": true,
  "fewshot_as_multiturn": true,
  "score": 0.513
}
```

**Rerun** (your first attempt):

```json
{
  "task": "gsm8k",
  "dataset_path": "openai/gsm8k",
  "dataset_kwargs": {"revision": "e53f048"},
  "test_split": "test",
  "n_test": 1319,
  "output_type": "generate_until",
  "doc_to_text": "Question: {{question}}\nAnswer:",
  "doc_to_target": "{{answer}}",
  "num_fewshot": 8,
  "fewshot_config": {"fewshot_seed": 1234},
  "generation_kwargs": {
    "do_sample": false,
    "max_gen_toks": 64,
    "until": ["Question:", "\n\n"]
  },
  "filter_list": [
    {"name": "strict-match",
     "filter": [
       {"function": "regex", "regex_pattern": "The answer is (\\-?[0-9\\.,]+)"},
       {"function": "take_first"}
     ]}
  ],
  "metric_list": [{"metric": "exact_match", "aggregation": "mean"}],
  "apply_chat_template": true,
  "fewshot_as_multiturn": true,
  "score": 0.388
}
```

Delta: `0.388 - 0.513 = -0.125`. (Large. Chapter 04 warns specifically about this family of task.)

Your task: same drill. Diff, category, field, fix.

### Case C — a `sentiment_mc` rerun that diverges in item count

**Reference** (last quarter's run):

```json
{
  "task": "sentiment_mc",
  "dataset_path": "myorg/customer-sentiment",
  "dataset_kwargs": {"revision": "abc1234"},
  "test_split": "test",
  "n_test": 1000,
  "output_type": "multiple_choice",
  "doc_to_text": "Email: {{email}}\nSentiment:",
  "doc_to_choice": "{{[' positive', ' neutral', ' negative']}}",
  "doc_to_target": "{{label_idx}}",
  "num_fewshot": 4,
  "fewshot_config": {"fewshot_seed": 42},
  "metric_list": [{"metric": "acc_norm", "aggregation": "mean"}],
  "apply_chat_template": true,
  "fewshot_as_multiturn": true,
  "generation_kwargs": null,
  "score": 0.751
}
```

**Rerun** (this morning):

```json
{
  "task": "sentiment_mc",
  "dataset_path": "myorg/customer-sentiment",
  "dataset_kwargs": {"revision": "def5678"},
  "test_split": "test",
  "n_test": 1012,
  "output_type": "multiple_choice",
  "doc_to_text": "Email: {{email}}\nSentiment:",
  "doc_to_choice": "{{[' positive', ' neutral', ' negative']}}",
  "doc_to_target": "{{label_idx}}",
  "num_fewshot": 4,
  "fewshot_config": {"fewshot_seed": 42},
  "metric_list": [{"metric": "acc_norm", "aggregation": "mean"}],
  "apply_chat_template": true,
  "fewshot_as_multiturn": true,
  "generation_kwargs": null,
  "score": 0.733
}
```

Delta: `0.733 - 0.751 = -0.018`. The configs *look* identical at first glance, but one field has moved and `n_test` is off by 12 items.

Your task: same drill. Diff, category, field, fix.

### Case D — a chat-tuned rerun on `sentiment_mc` that collapses

**Reference** (the published value the model card cites):

```json
{
  "task": "sentiment_mc",
  "dataset_path": "myorg/customer-sentiment",
  "dataset_kwargs": {"revision": "abc1234"},
  "test_split": "test",
  "n_test": 1000,
  "output_type": "multiple_choice",
  "doc_to_text": "Email: {{email}}\nSentiment:",
  "doc_to_choice": "{{[' positive', ' neutral', ' negative']}}",
  "doc_to_target": "{{label_idx}}",
  "num_fewshot": 4,
  "fewshot_config": {"fewshot_seed": 42},
  "metric_list": [{"metric": "acc_norm", "aggregation": "mean"}],
  "apply_chat_template": true,
  "fewshot_as_multiturn": true,
  "generation_kwargs": null,
  "score": 0.751
}
```

**Rerun** (first-day attempt by a teammate who ran the harness on a chat-tuned model with the defaults):

```json
{
  "task": "sentiment_mc",
  "dataset_path": "myorg/customer-sentiment",
  "dataset_kwargs": {"revision": "abc1234"},
  "test_split": "test",
  "n_test": 1000,
  "output_type": "multiple_choice",
  "doc_to_text": "Email: {{email}}\nSentiment:",
  "doc_to_choice": "{{[' positive', ' neutral', ' negative']}}",
  "doc_to_target": "{{label_idx}}",
  "num_fewshot": 4,
  "fewshot_config": {"fewshot_seed": 42},
  "metric_list": [{"metric": "acc_norm", "aggregation": "mean"}],
  "apply_chat_template": false,
  "fewshot_as_multiturn": false,
  "generation_kwargs": null,
  "score": 0.584
}
```

Delta: `0.584 - 0.751 = -0.167`.

Your task: same drill. Diff, category, field, fix.

---

## Step 1 — write the diff helper

In your REPL:

```python
import json

def diff_configs(ref, rerun):
    all_keys = sorted(set(ref) | set(rerun))
    changed = []
    for k in all_keys:
        if ref.get(k) != rerun.get(k):
            changed.append((k, ref.get(k), rerun.get(k)))
    return changed

def pretty(changes):
    for k, r, rr in changes:
        print(f"- {k}:")
        print(f"    reference: {json.dumps(r)}")
        print(f"    rerun:     {json.dumps(rr)}")
```

Then, for each case, paste the two blocks in as Python dicts and call `pretty(diff_configs(ref, rerun))`. The diff should have exactly **one** meaningful changed field per case (Case C has two — one load-bearing, one an observable consequence of the first).

**Checkpoint:** before looking at any single case, write down the Chapter-04 checklist in order. For each change you find, mentally run down the list: *Does this field affect the prompt? Does it affect decoding? Does it affect the metric? Does it affect the dataset?* The first "yes" is your gap-source category.

---

## Step 2 — work Case A

Paste the two Case-A blocks in. `pretty(diff_configs(case_a_ref, case_a_rerun))`.

**Expected diff:**

```
- metric_list:
    reference: [{"metric": "acc_norm", "aggregation": "mean"}]
    rerun:     [{"metric": "acc", "aggregation": "mean"}]
- score:
    reference: 0.751
    rerun:     0.712
```

**The gap-source category:** *normalisation and metric flavour.* The reference reports `acc_norm` (byte-length-normalised log-likelihood argmax); the rerun reports `acc` (raw log-likelihood argmax). Chapter 03 names the typical `acc`-vs-`acc_norm` gap as 1–5 points; the observed delta of `-0.039` sits in the middle of that range.

**The one-line fix:** add `acc_norm` to `metric_list` (keep `acc` too — report both), and compare the published number against the matching metric.

**Checkpoint:** the mechanical test is "could I close the gap without re-running inference?" For a normalisation / metric-flavour gap the answer is yes — the `--log_samples` JSONL contains the log-likelihoods per candidate, and you can recompute either metric from the stored responses. Chapter 04 lists this as a diagnostic property of the category: "normalisation gaps look identical to `acc` vs. `acc_norm` on the same items because they are."

---

## Step 3 — work Case B

Paste, diff.

**Expected diff:**

```
- generation_kwargs:
    reference: {"do_sample": false, "max_gen_toks": 512, "until": ["Question:", "\n\n"]}
    rerun:     {"do_sample": false, "max_gen_toks": 64, "until": ["Question:", "\n\n"]}
- score:
    reference: 0.513
    rerun:     0.388
```

**The gap-source category:** *decoding and generation config.* `max_gen_toks` dropped from 512 to 64 — on a chain-of-thought-reasoning task like GSM8K, 64 tokens is nowhere near enough to reach `"The answer is <number>"` at the end of the chain. The filter regex matches on `"The answer is (\\-?[0-9\\.,]+)"`; if the generation is truncated before that string appears, the filter returns no match, the extracted answer is empty, and `exact_match` scores zero for every truncated item. Chapter 04 names this exact failure mode: "On MATH / GSM8K in particular, published numbers assume specific `max_gen_toks` values (often 512 or 1024); truncating too early produces silent zeros."

**The one-line fix:** restore `max_gen_toks: 512`. If inference cost is an issue, inspect the per-sample logs and verify that almost all correct items finish well before 512 tokens; then you can tune downward with evidence rather than guessing.

**Checkpoint:** the mechanical test for a decoding gap is "does the raw generation in `--log_samples` contain enough text to match the filter?" For most truncated items the answer is no — the filter returned no match. Chapter 04 says to always inspect the per-sample log before trusting an aggregate; here it is the difference between "the model got worse" (wrong) and "the harness was mis-configured" (right).

---

## Step 4 — work Case C

Paste, diff.

**Expected diff:**

```
- dataset_kwargs:
    reference: {"revision": "abc1234"}
    rerun:     {"revision": "def5678"}
- n_test:
    reference: 1000
    rerun:     1012
- score:
    reference: 0.751
    rerun:     0.733
```

**The gap-source category:** *dataset revision.* The HF dataset revision moved from `abc1234` to `def5678`; the test split grew by 12 items; the score dropped by ~1.8 points. Chapter 04 names the symptom precisely: "off by 1–3 points with no other explanation; sample count differs from the published number." The configs match on every other field — not a prompt, decoding, or normalisation issue.

**The one-line fix:** pin `dataset_kwargs.revision` to `abc1234` in the rerun's YAML and re-run; if the question is "what number does the current dataset produce," keep the `def5678` run but qualify the comparison in writing. Either is defensible; the un-defensible move is to compare `def5678`-run against the published `abc1234`-run number and claim reproduction.

**Checkpoint:** the mechanical test for a dataset-revision gap is "does `n_test` match?" If it does not, something about the dataset moved — items added, items removed, items relabelled. If it does but the scores still differ with everything else held, the items themselves may have been edited at the same cardinality; the HF revision hash is the only reliable signal.

---

## Step 5 — work Case D

Paste, diff.

**Expected diff:**

```
- apply_chat_template:
    reference: true
    rerun:     false
- fewshot_as_multiturn:
    reference: true
    rerun:     false
- score:
    reference: 0.751
    rerun:     0.584
```

**The gap-source category:** *prompt template / chat template.* The reference ran the eval with the chat template applied and few-shot demonstrations rendered as multi-turn exchanges; the rerun ran both off. Chapter 02 names this as "the single most common 'why is my score 30 points below the model card' bug." The 16.7-point delta here is well inside Chapter 02's expected 10–30-point range for a chat-tuned model fed base-model-style prompts. Chapter 07 reinforces: "chat template vs. completion template ... can move scores 5–15 points. The direction depends on the model: chat-tuned models usually benefit from the template; base models are indifferent or worse."

**The one-line fix:** add `--apply_chat_template --fewshot_as_multiturn` back to the rerun's CLI invocation. (If the model is a base model, the opposite is the right answer — leave the chat template off.)

**Checkpoint:** two fields changed together in Case D, both pointing at the same cause. Chapter 04 emphasises "dump the rendered prompt for one item from your run and compare it, character by character, to the rendered prompt from the published run." For this case the rendered prompts for a single item would differ structurally — one wrapped in `<|im_start|>system`/`<|im_end|>` tokens and the other as a bare `"Email: ... Sentiment:"` string. That is the audit that confirms the diagnosis without re-running anything.

---

## Step 6 — fill in the gap-source summary table

Collect your four one-line notes in a single table:

| Case | Delta | Category | Load-bearing field | One-line fix |
|---|---:|---|---|---|
| A | −0.039 | normalisation / metric flavour | `metric_list` (`acc_norm` → `acc`) | report both `acc` and `acc_norm`; match against the metric the reference uses |
| B | −0.125 | decoding / generation config | `generation_kwargs.max_gen_toks` (512 → 64) | restore `max_gen_toks: 512` on a CoT-reasoning task |
| C | −0.018 | dataset revision | `dataset_kwargs.revision` (`abc1234` → `def5678`), observable in `n_test` (1000 → 1012) | pin the revision in the YAML; do not compare the new-revision rerun to the old-revision published number |
| D | −0.167 | prompt / chat template | `apply_chat_template` (`true` → `false`) and `fewshot_as_multiturn` (`true` → `false`) | re-add `--apply_chat_template --fewshot_as_multiturn` for chat-tuned models |

Every row has exactly one Chapter-04 category assigned. Every row points at a specific field in the configs that would close the gap. That is the deliverable.

**Checkpoint:** before you leave Step 6, re-read Chapter 04's "diagnose in this order" ordering: (1) prompt / few-shot, (2) decoding, (3) normalisation, (4) dataset revision. If you had walked each case against the ordered checklist blind (without the category labels I gave you), would you have landed on the same category? The ordering is specifically chosen so the *largest-magnitude* issues (template, decoding on CoT) are hit first; if you work it in the ordered way, you will not spend time inspecting `dataset_kwargs` on a case that is really a chat-template bug.

---

## Step 7 — the one case that genuinely does not match any of the four

Create a fifth case in your notes — same reference block as Case A, and a rerun with **no config differences at all** but a score of `0.748` (delta = `-0.003`, three thousandths). Nothing in the configs moves. The diff is empty.

What is this? Chapter 04 names it: *"If you have ruled out all four and still see a gap, the remaining candidates are library-version bugs (transformers, vLLM, sentencepiece tokenizer changes), precision differences (fp16 vs. bf16 vs. fp32 on log-likelihood computation), or actually-different model weights (a quantized checkpoint being served under an unquantized name)."* A 0.3% delta on a log-likelihood MC task with identical configs is almost certainly float-precision or library-version noise — well inside the tolerance Chapter 04 allows (`±0.001–0.005` on different hardware / GPU generation).

**Checkpoint:** write one sentence answering *"would you re-run this, open an upstream issue, or publish the delta as noise?"* A defensible answer is "publish the delta as noise and record the hardware + library versions in MANIFEST so the next reviewer can see where it came from" — Chapter 04's "within tolerance" discussion sets this cutoff explicitly.

---

## Expected output

By the end of the lab, your notes should contain:

- Four computed field-level diffs (one per case).
- The filled summary table from Step 6 with per-case delta, category, load-bearing field, and one-line fix.
- The one-sentence "within tolerance" verdict for Case E (the no-config-difference fifth case).

## Follow-up

- **Exercise-02** is the full-fat version of this drill against a real published number: pick a target, MANIFEST the pins, rerun, and either close the gap or explain it. The four-category taxonomy you just exercised is the diagnostic engine inside that exercise — once you have the two configs in front of you, Steps 1–6 here are the procedure.
- **Lab 03** (the next lab in this module) picks up from the MANIFEST side: given a `results.json`'s `configs` block and a `pip freeze`, assemble the full Chapter-07 reproducibility MANIFEST. The field-level `diff_configs` helper you wrote in Step 1 is the right primitive for diffing two MANIFESTs against each other, which is what you do when a rerun misses.
- **Chapter 04's "same task, different harness"** aside — the HELM `mmlu` vs. lm-eval `mmlu` gap — is a fifth category that the four-category taxonomy explicitly does not cover. If you want a stretch, pick HELM's `mmlu_joint` config and lm-eval's `mmlu` YAML, diff them structurally, and categorize every differing field by which of the four gap sources it would belong to *if the two harnesses were the same system.* The exercise reveals why cross-harness comparison is not reproduction.
