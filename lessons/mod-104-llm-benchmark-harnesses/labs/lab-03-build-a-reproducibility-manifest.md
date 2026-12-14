# Lab 03 — Build a Reproducibility MANIFEST (and See Which Pins Catch a Harness Upgrade)

**Estimated duration:** 60 minutes.
**Covers:** chapter 07 (the per-task reproducibility protocol and the MANIFEST), with a side pass through chapter 02 (the `configs` block lm-eval emits) and chapter 04 (the four gap sources that a well-pinned MANIFEST surfaces).
**Format:** guided hands-on session. You receive a trimmed `results.json`-like config block, a `pip freeze` snapshot, and a canonical rendered-prompt string, and you assemble a complete MANIFEST plus a prompt-template hash. Then you apply a simulated harness upgrade that moves one YAML default, re-render the prompt, re-compute the hash, and diff the two MANIFESTs. No GPU, no real harness run — just `hashlib`, `json`, and a scratch file. The point is to feel the MANIFEST round-trip and see which pins move when a harness revision does, which is the claim Chapter 07 makes about why the pins have to be captured.

## Prerequisites

- Chapter 07 read and understood; Chapters 02 and 04 skimmed so field names are recognisable.
- Python 3.10+ with the stdlib (`hashlib`, `json`, `difflib`). No external packages required.
- A plain-text editor for writing `MANIFEST.md` (markdown or plain text is fine).

## Objective

By the end of the lab you will:

1. Have assembled a complete `MANIFEST.md` for a single lm-eval run, with every field from the Chapter-07 checklist filled in from the supplied inputs.
2. Have computed the `prompt_template_hash` — a `sha256` on the first-item rendered prompt — and recorded it under the MANIFEST's pins.
3. Have simulated a harness upgrade that shifts one default field, re-rendered the prompt, re-computed the hash, and seen the hash move exactly as Chapter 07 predicts.
4. Have produced the two-MANIFEST diff and named the one field that changed and the scalar consequence (if a reviewer ran the "same" task on the old vs. the new harness, the aggregate would move).

This lab deliberately does *not* ask you to actually install lm-eval or run a model (that is exercise-01), nor to sweep prompt templates (exercise-05), nor to reproduce a public number end-to-end (exercise-02). It is a tight calibration exercise on the MANIFEST arithmetic — which pin catches which upstream change, directly on bytes you can inspect.

---

## The scenario

You are shipping a quarterly eval report. The eval is `customer_sentiment_gen` — the generation-mode task from Chapter 02. It has run on `meta-llama/Meta-Llama-3-8B-Instruct` against 1000 test items from `myorg/customer-sentiment @ abc1234`. You have the harness's `results.json` config block, a `pip freeze` snapshot, the hardware line from your run script, and the first-item rendered prompt. Your deliverable is `MANIFEST.md`.

The inputs follow. Copy them into files on disk (`inputs/`) so you can hash them with `hashlib` without copy-paste noise.

### `inputs/configs.json` (the `configs[customer_sentiment_gen]` block the harness emitted)

```json
{
  "task": "customer_sentiment_gen",
  "task_version": "Yaml",
  "dataset_path": "myorg/customer-sentiment",
  "dataset_kwargs": {"revision": "abc1234"},
  "test_split": "test",
  "fewshot_split": "validation",
  "output_type": "generate_until",
  "doc_to_text": "Email: {{email}}\nSentiment (one of: positive, neutral, negative):",
  "doc_to_target": "{{label}}",
  "num_fewshot": 4,
  "fewshot_config": {"fewshot_seed": 42},
  "generation_kwargs": {
    "do_sample": false,
    "max_gen_toks": 8,
    "until": ["\n"]
  },
  "filter_list": [
    {"name": "extract-label",
     "filter": [
       {"function": "regex", "regex_pattern": "(positive|neutral|negative)"},
       {"function": "take_first"}
     ]}
  ],
  "metric_list": [
    {"metric": "exact_match", "aggregation": "mean", "higher_is_better": true,
     "ignore_case": true, "ignore_punctuation": true}
  ],
  "apply_chat_template": true,
  "fewshot_as_multiturn": true
}
```

### `inputs/first_item_prompt.txt` (the first item's fully rendered prompt as it reached the model)

```
<|begin_of_text|><|start_header_id|>user<|end_header_id|>

Email: Received my order today. Works as described. Thanks!
Sentiment (one of: positive, neutral, negative):<|eot_id|><|start_header_id|>assistant<|end_header_id|>

positive<|eot_id|><|start_header_id|>user<|end_header_id|>

Email: The item is okay. Not thrilled, not upset.
Sentiment (one of: positive, neutral, negative):<|eot_id|><|start_header_id|>assistant<|end_header_id|>

neutral<|eot_id|><|start_header_id|>user<|end_header_id|>

Email: The product arrived broken.
Sentiment (one of: positive, neutral, negative):<|eot_id|><|start_header_id|>assistant<|end_header_id|>

negative<|eot_id|><|start_header_id|>user<|end_header_id|>

Email: Support never got back to me. Terrible experience.
Sentiment (one of: positive, neutral, negative):<|eot_id|><|start_header_id|>assistant<|end_header_id|>

negative<|eot_id|><|start_header_id|>user<|end_header_id|>

Email: Delivery was late but the item is fine.
Sentiment (one of: positive, neutral, negative):<|eot_id|><|start_header_id|>assistant<|end_header_id|>

```

(Four multi-turn few-shot demos — the chat template wrapped each few-shot pair as a `user`/`assistant` exchange — then the test item.)

### `inputs/pip_freeze.txt`

```
torch==2.4.0+cu121
transformers==4.44.0
tokenizers==0.19.1
sentencepiece==0.2.0
accelerate==0.33.0
lm_eval==0.4.3
datasets==2.21.0
numpy==1.26.4
```

### `inputs/hardware.txt`

```
GPU: 1x NVIDIA H100 80GB HBM3
Driver: 550.90.07
CUDA: 12.1
```

### `inputs/run_meta.json` (what your run script emitted alongside `results.json`)

```json
{
  "harness_git_hash": "3a4f5b7",
  "harness_tag_at_commit": "v0.4.3",
  "model_id": "meta-llama/Meta-Llama-3-8B-Instruct",
  "model_revision": "e1a2b3c",
  "precision": "bfloat16",
  "seed": 1234,
  "n_test": 1000,
  "wall_clock_seconds": 842,
  "cost_usd": null,
  "aggregate_score": {"exact_match": 0.683, "exact_match_stderr": 0.0147}
}
```

Create these five files on disk now:

```python
from pathlib import Path
Path("inputs").mkdir(exist_ok=True)
# (paste each block above into inputs/<filename>, exactly, before continuing)
```

Verify with `ls inputs/` that you have the five files.

---

## Step 1 — write the MANIFEST skeleton from Chapter 07's checklist

Chapter 07 names the minimum MANIFEST fields. Open `MANIFEST.md` and copy this skeleton verbatim, filling in each field from the supplied inputs. Do not skip any field — a MANIFEST is only reproducible when every field is pinned.

```markdown
# MANIFEST — customer_sentiment_gen

## Harness
- Name: lm-evaluation-harness
- Version tag: v0.4.3
- Git commit: 3a4f5b7

## Task
- Task name: customer_sentiment_gen
- Task version: Yaml
- Resolved config SHA-256: <fill in Step 2>

## Dataset
- HF repo: myorg/customer-sentiment
- Revision: abc1234
- Test split: test
- n_test: 1000

## Model
- ID: meta-llama/Meta-Llama-3-8B-Instruct
- Revision: e1a2b3c
- Precision: bfloat16

## Decoding
- do_sample: false
- max_gen_toks: 8
- until: ["\n"]
- temperature: n/a (greedy)

## Seed
- seed: 1234

## Few-shot
- num_fewshot: 4
- fewshot_split: validation
- fewshot_seed: 42
- fewshot_as_multiturn: true

## Prompt template
- Template SHA-256 (over first-item rendered prompt): <fill in Step 3>
- Chat template applied: yes (apply_chat_template=true)

## Environment
- Python: 3.11.x
- transformers: 4.44.0
- tokenizers: 0.19.1
- sentencepiece: 0.2.0
- torch: 2.4.0+cu121
- lm_eval: 0.4.3
- (see inputs/pip_freeze.txt for the full snapshot)

## Hardware
- GPU: 1x NVIDIA H100 80GB HBM3
- Driver: 550.90.07
- CUDA: 12.1

## Result
- exact_match: 0.683
- exact_match_stderr: 0.0147
- Wall-clock: 842 s
```

**Checkpoint:** every field above either comes verbatim from an `inputs/` file or has a `<fill in>` marker that Steps 2–3 resolve. If any field is `"unknown"`, flag it — Chapter 07's rule is "never leave this to `latest`" and the dataset-revision field is where that silently breaks most often. The scenario here supplies every pin; a real run that cannot fill a field needs to resolve it or mark it `unknown — reproduction not possible on this axis` rather than leave it blank.

---

## Step 2 — compute the resolved-config hash

The *resolved* config — `configs[customer_sentiment_gen]` from the `results.json` — is the authoritative task definition at run time. Canonicalise it, hash it, and record the hash in the MANIFEST. Canonicalisation is the same shape as mod-102's three-hash protocol: sort keys, no insignificant whitespace, UTF-8 bytes.

```python
import hashlib, json
from pathlib import Path

def sha256_hex(b: bytes) -> str:
    return "sha256:" + hashlib.sha256(b).hexdigest()

configs = json.loads(Path("inputs/configs.json").read_text(encoding="utf-8"))
canon = json.dumps(configs, sort_keys=True, ensure_ascii=False,
                   separators=(",", ":")).encode("utf-8")
print("task_config_sha256 =", sha256_hex(canon))
```

**Expected output** (the exact 64-hex-digit value depends on the exact file content; `sort_keys=True` + fixed `separators` makes the hash stable across reruns on the same file, not a specific pre-published value):

```
task_config_sha256 = sha256:<64 hex digits>
```

Paste your hash into the MANIFEST's "Resolved config SHA-256" line.

**Checkpoint:** run the same command a second time; the hash must be byte-identical. If it is not, your `configs.json` has non-stable whitespace or encoding — check for trailing newlines, a BOM, or Windows line endings. Chapter 07's `prompt_template_hash` discipline depends on this canonicalisation being stable.

---

## Step 3 — compute the first-item prompt hash

Chapter 07 is explicit: *"Prompt template hash. `sha256` of the rendered prompt for a canonical example (the first item, say). This catches silent template changes across harness versions."* The hash is over the bytes of the rendered prompt — not the YAML, not the template string, the *final rendered text the model saw*.

```python
prompt_bytes = Path("inputs/first_item_prompt.txt").read_bytes()
print("prompt_template_sha256 =", sha256_hex(prompt_bytes))
print("prompt_bytes:", len(prompt_bytes))
```

**Expected output** (the specific hash depends on exact byte-for-byte content of `first_item_prompt.txt` — trailing newlines, BOM, Windows vs. Unix line endings all move the bytes and therefore the hash):

```
prompt_template_sha256 = sha256:<64 hex digits, byte-identical across reruns on the same file>
prompt_bytes: <integer, byte length of the file>
```

Run it twice; the two runs must produce the same hash. Paste the hash into the MANIFEST's "Template SHA-256" line.

**Checkpoint:** write the first-item-prompt hash into the MANIFEST. If a reviewer later reruns the eval and gets a different first-item prompt hash — even by one byte — they know the rendered prompt changed. Chapter 07: *"This catches silent template changes across harness versions."* The hash is cheaper than the full prompt and makes deltas machine-checkable.

---

## Step 4 — simulate a harness upgrade that changes a YAML default

Suppose the harness maintainers release `v0.4.4` with a backwards-compatible YAML upgrade: they decide that generation-mode tasks on chat-tuned models should include `"<|eot_id|>"` as an explicit stop token by default, to avoid spurious trailing text when the model is particularly chatty. The fix is small; they add it to `generation_kwargs.until`. The resolved config now reads:

```python
upgraded = json.loads(Path("inputs/configs.json").read_text(encoding="utf-8"))
upgraded["generation_kwargs"]["until"] = ["\n", "<|eot_id|>"]
Path("inputs/configs_v0_4_4.json").write_text(
    json.dumps(upgraded, indent=2, ensure_ascii=False), encoding="utf-8")
```

Re-hash the new configs block:

```python
upgraded_bytes = json.dumps(upgraded, sort_keys=True, ensure_ascii=False,
                            separators=(",", ":")).encode("utf-8")
print("upgraded_task_config_sha256 =", sha256_hex(upgraded_bytes))
```

**Expected output:** a different `sha256:...` from Step 2. The hash *should* change — `generation_kwargs.until` is a resolved-config field and we moved it.

The rendered prompt for the first item does *not* change — the change is on the *stop-sequence* side, not on the prompt-rendering side. If you re-ran the eval with the new harness, the prompt hash from Step 3 would still match. The task-config hash from Step 2 would not.

**Checkpoint:** Chapter 07's "which pin catches what" matrix is doing its job here. The two hashes measure two different things:
- `task_config_sha256` moves whenever any resolved-config field moves (template, decoding, normalisation, metric flavour).
- `prompt_template_sha256` moves only when the rendered prompt itself changes (template string, chat template application, few-shot selection, tokenizer wrapping).

Both hashes moving is a template change. Only `task_config_sha256` moving is a decoding / normalisation / metric change. Only `prompt_template_sha256` moving is unusual — it typically means a stealthy upstream change in the chat template or the tokenizer's rendering, which is one of Chapter 07's "tokenization edge cases" and is the hardest category to catch without the hash.

---

## Step 5 — produce the two-MANIFEST diff

Write a second MANIFEST file, `MANIFEST_v0_4_4.md`, identical to your Step-1 MANIFEST except:
- Harness version tag: `v0.4.4`
- Harness git commit: `<a fictitious new commit, e.g. 9b8c7d6>`
- Resolved config SHA-256: the hash from Step 4
- Prompt template SHA-256: unchanged (same as Step 3)
- Result: (unknown — a reviewer would have to rerun to know)

Diff the two files:

```python
import difflib
old = Path("MANIFEST.md").read_text(encoding="utf-8").splitlines()
new = Path("MANIFEST_v0_4_4.md").read_text(encoding="utf-8").splitlines()
for line in difflib.unified_diff(old, new, "MANIFEST.md", "MANIFEST_v0_4_4.md", lineterm=""):
    print(line)
```

**Expected output** (abbreviated — only the changed lines):

```
- - Version tag: v0.4.3
- - Git commit: 3a4f5b7
+ - Version tag: v0.4.4
+ - Git commit: 9b8c7d6
- - Resolved config SHA-256: sha256:<Step 2 value>
+ - Resolved config SHA-256: sha256:<Step 4 value>
- - until: ["\n"]
+ - until: ["\n", "<|eot_id|>"]
- - exact_match: 0.683
- - exact_match_stderr: 0.0147
+ - (reproduction pending — rerun with the v0.4.4 pin required to populate)
```

Four lines of changes: the harness version, the harness commit, the resolved-config hash, and the one YAML field that moved. Everything else — model, dataset revision, decoding `do_sample`, few-shot seed, chat template application, environment, hardware — is byte-identical. The `prompt_template_sha256` line is also unchanged, which is the observation Chapter 07 is emphasising: *the rendered prompt did not move,* so prompt-template sensitivity (Chapter 07's largest known noise source) is not in play here; the question is whether the new stop-token semantics move the aggregate.

**Checkpoint:** write one sentence in your notes answering *"before you rerun, what is your prior on whether the aggregate `exact_match` will change with the `v0.4.4` upgrade?"* A defensible answer is: "It can change — the stricter stop tokens will prevent some currently-correct items from over-generating, but could also preempt the model's `"positive"` output mid-word if the chat template's `<|eot_id|>` ever appears mid-response. The delta is bounded by the fraction of currently-correct items whose extracted label depended on text after the new stop point, likely < 1 point but not guaranteed. The 2024 Open LLM Leaderboard v2 post-mortem documents 1–3-point score movements on comparable harness tweaks."

---

## Step 6 — walk the Chapter-07 checklist against your MANIFEST

Chapter 07 ends with a reproducibility checklist. Walk it against the MANIFEST you built, item by item:

- [ ] MANIFEST captures every field on the Chapter-07 list.
- [ ] `--log_samples` (or equivalent) was on and the per-sample log is stored alongside `results.json`. *(The scenario did not supply the per-sample log, but your MANIFEST should refer to its path even if the file is not in `inputs/`.)*
- [ ] Prompt-template hash is included and the actual rendered prompt for the first item is inspectable. *(Yes — `inputs/first_item_prompt.txt` is the inspectable artifact.)*
- [ ] Decoding is deterministic (`do_sample=false` for classification; explicit seed if sampling). *(Yes — `do_sample=false`.)*
- [ ] Dataset revision is pinned. *(Yes — `abc1234`.)*
- [ ] Harness version is pinned to a commit. *(Yes — `3a4f5b7`.)*
- [ ] For any comparison across models: same task version, dataset revision, and decoding config across runs. *(Not applicable — one model.)*
- [ ] For any comparison against a published number: harness, version, adapter named; reproduction attempt under those conditions. *(Not applicable here — no published number cited.)*
- [ ] For any model-graded score: grader, grader prompt, grader-vs-human κ. *(Not applicable — generation + regex filter, not model-graded.)*
- [ ] For any prompt-sensitive task: at least a small template variance measurement (say 3 variants) has been run. *(Not covered in this lab — the sensitivity sweep is exercise-05's work.)*

Which of these are *not* satisfied by your MANIFEST, and why? Write a one-line note per unresolved item.

**Checkpoint:** the checklist walk is what makes the difference between "we captured the fields" and "we captured the fields that actually matter for this report's use case." A MANIFEST that passes Chapter-07's checklist buys you the right to say "same seed, same pins, same hardware → same number." A MANIFEST that leaves fields unresolved buys you nothing, no matter how many lines it has.

---

## Expected output

By the end of the lab, your notes and files should contain:

- `inputs/` with the five scenario files on disk.
- `MANIFEST.md` for the `v0.4.3` run with every Chapter-07 checklist field filled in.
- The `task_config_sha256` from Step 2 pasted into `MANIFEST.md`.
- The `prompt_template_sha256` from Step 3 pasted into `MANIFEST.md`.
- `MANIFEST_v0_4_4.md` for the simulated harness upgrade, differing from the first MANIFEST in exactly the four lines named in Step 5.
- A diff between the two MANIFESTs (via `difflib` or `diff`) showing the four changed lines and no others.
- A one-line "prior on the aggregate delta" note from Step 5 and a one-line note per unresolved Chapter-07 checklist item from Step 6.

## Follow-up

- **Exercise-01** is the end-to-end version of this MANIFEST workflow against a real lm-eval run — register a task, run against a real model, capture the pins, and produce exactly the MANIFEST you built here but with live numbers. The hash helpers you wrote in Steps 2–3 drop into the exercise's `run.sh`.
- **Exercise-02** forces the "two-MANIFEST diff" into service: reproducing a published number means diffing your MANIFEST against the published one (field by field, where the published MANIFEST is partial or implicit) and classifying every differing field against Chapter 04's four gap sources. The diff-and-classify primitive from Lab 02 and the hash primitive from this lab are the pair that makes that work.
- **Exercise-05** builds on the prompt-template hash: a sensitivity sweep is, at its heart, N MANIFESTs that differ only in the `prompt_template_sha256` field. The hash is what makes the "did every cell render a distinct prompt?" check cheap and machine-checkable.
- **Chapter 07's harness-version discipline:** your MANIFEST should always pin the harness to a *git commit*, not just a version tag. Pip tags move; commits do not. If your run script computes `git -C <harness_dir> rev-parse HEAD` and writes the result into the MANIFEST automatically, you never forget this pin — which is Chapter 07's whole point about discipline.
