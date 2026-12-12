# Lab 01 — The Three Hashes in Your Hands

**Estimated duration:** 45 minutes.
**Covers:** chapter 06 (versioning benchmarks and deprecation), with a side pass through chapter 02 (schema).
**Format:** guided calculator-level session. You construct a tiny four-item benchmark, compute `dataset_hash`, `task_hash`, and `evaluator_hash`, then make three targeted edits and watch which hashes move. No open-ended writing; the point is to feel the three-hash contract directly.

## Prerequisites

- Chapter 06 read and understood.
- Chapter 02 skimmed (you need to recognise `task.yaml` and the per-item schema).
- Python 3.11+ with `pyyaml` installed (`pip install pyyaml`). `hashlib` and `json` are stdlib.
- A text editor you are comfortable making small edits in.

## Objective

By the end of the lab you will:

1. Have a four-item toy benchmark on disk with `data/public_test.jsonl`, `splits.yaml`, `task.yaml`, and `evaluator.py`.
2. Have computed the three manifest hashes with a tiny `manifest.py` and recorded them as baseline `v1.0.0`.
3. Have made three targeted edits (data change, task-spec change, evaluator change) and observed exactly which hash moves for each.
4. Have proved by construction that a PATCH-level version bump cannot ship if any hash changed — chapter 06's "A change to any of the three hashes is at least a MINOR bump" rule.

This lab deliberately does *not* ask you to build the full `write_manifest`/CI/delta-report tooling (that is exercise-04) or run a real rotation on a real benchmark. It is a tight calibration exercise on the hash contract on a toy that fits in your head.

---

## Step 1 — build the toy benchmark

Create an empty directory and run the setup block in a fresh Python REPL (or a one-off script). All files will be written with `UTF-8` encoding and canonical formatting, so your hashes will be reproducible.

```python
import json, textwrap
from pathlib import Path

ROOT = Path("bench-toy")
(ROOT / "data").mkdir(parents=True, exist_ok=True)

items = [
    {"item_id": "item-01", "input": "What is the capital of France?",
     "reference": "paris", "split": "public_test",
     "metadata": {"domain": "geography"}},
    {"item_id": "item-02", "input": "What is 7 + 5?",
     "reference": "12", "split": "public_test",
     "metadata": {"domain": "math"}},
    {"item_id": "item-03", "input": "Who wrote Pride and Prejudice?",
     "reference": "jane austen", "split": "public_test",
     "metadata": {"domain": "literature"}},
    {"item_id": "item-04", "input": "What is the chemical symbol for gold?",
     "reference": "au", "split": "public_test",
     "metadata": {"domain": "chemistry"}},
]

def canonical_row(row: dict) -> str:
    return json.dumps(row, sort_keys=True, ensure_ascii=False, separators=(",", ":"))

(ROOT / "data" / "public_test.jsonl").write_text(
    "\n".join(canonical_row(it) for it in items) + "\n", encoding="utf-8"
)

(ROOT / "splits.yaml").write_text(textwrap.dedent("""\
    seed: 20260803
    strategy: random
    counts:
      public_test: 4
"""), encoding="utf-8")

(ROOT / "task.yaml").write_text(textwrap.dedent("""\
    name: trivia-toy
    version: 1.0.0
    input_field: input
    reference_field: reference
    prompt_template: |
      Answer concisely.
      Q: {{ input }}
      A:
    allowed_outputs:
      regex: .+
    scoring:
      function: exact_match_after_normalize
      normalize:
        lowercase: true
        strip_whitespace: true
    aggregation:
      primary: accuracy
    decoding:
      temperature: 0.0
      max_tokens: 16
"""), encoding="utf-8")

(ROOT / "evaluator.py").write_text(textwrap.dedent('''\
    """Toy evaluator v1.0.0 — exact match after lowercase+strip."""

    EVALUATOR_VERSION = "1.0.0"

    def score(reference: str, output: str) -> int:
        return int(reference.strip().lower() == output.strip().lower())
'''), encoding="utf-8")
```

**Checkpoint:** `ls bench-toy/` should show `data/`, `splits.yaml`, `task.yaml`, `evaluator.py`. `wc -l bench-toy/data/public_test.jsonl` should print `4`.

---

## Step 2 — write the tiny manifest computer

Add `bench-toy/manifest.py`. The three hash functions follow chapter 06 directly: each hash is a `SHA-256` over a canonical byte representation of the inputs it names.

```python
# bench-toy/manifest.py
import hashlib, json, yaml
from pathlib import Path

PINNED_DEPS = {"python": "3.11", "pyyaml": "6.0"}  # toy; real evaluators pin real deps

def _sha256_hex(b: bytes) -> str:
    return "sha256:" + hashlib.sha256(b).hexdigest()

def _canon_row(row: dict) -> bytes:
    return json.dumps(row, sort_keys=True, ensure_ascii=False,
                      separators=(",", ":")).encode("utf-8")

def dataset_hash(data_dir: Path, splits_yaml: Path) -> str:
    per_item_hashes = []
    for jf in sorted(data_dir.glob("*.jsonl")):
        for line in jf.read_text(encoding="utf-8").splitlines():
            row = json.loads(line)
            per_item_hashes.append(hashlib.sha256(_canon_row(row)).hexdigest())
    per_item_hashes.sort()
    blob = ("\n".join(per_item_hashes)).encode("utf-8") + b"\n--splits--\n" \
           + splits_yaml.read_bytes()
    return _sha256_hex(blob)

def task_hash(task_yaml: Path) -> str:
    doc = yaml.safe_load(task_yaml.read_text(encoding="utf-8"))
    canon = json.dumps(doc, sort_keys=True, ensure_ascii=False,
                       separators=(",", ":")).encode("utf-8")
    return _sha256_hex(canon)

def evaluator_hash(evaluator_py: Path, pinned_deps: dict) -> str:
    deps_canon = json.dumps(pinned_deps, sort_keys=True, separators=(",", ":"))
    blob = evaluator_py.read_bytes() + b"\n--deps--\n" + deps_canon.encode("utf-8")
    return _sha256_hex(blob)

def compute_all(root: Path) -> dict:
    return {
        "dataset_hash":  dataset_hash(root / "data", root / "splits.yaml"),
        "task_hash":     task_hash(root / "task.yaml"),
        "evaluator_hash": evaluator_hash(root / "evaluator.py", PINNED_DEPS),
    }

if __name__ == "__main__":
    import sys, pprint
    pprint.pprint(compute_all(Path(sys.argv[1])))
```

Run it:

```bash
python bench-toy/manifest.py bench-toy
```

**Expected output:** three `sha256:...` strings, one per hash. Record them in a plain table as the `v1.0.0` baseline:

```
v1.0.0
  dataset_hash   = sha256:______________________________________________________
  task_hash      = sha256:______________________________________________________
  evaluator_hash = sha256:______________________________________________________
```

The specific hex digits will depend on your OS line endings and YAML dumping library; what matters is that running the same script on the same files always produces the same three strings. Run `manifest.py` a second time and verify byte-identical output.

**Checkpoint:** two consecutive runs give byte-identical hashes. If they do not, your files contain nondeterministic content (likely trailing whitespace or a BOM); re-run Step 1.

---

## Step 3 — three targeted edits

Make each of the three edits below *independently*, one at a time. After each edit: recompute the three hashes, record them, and compare to `v1.0.0`. Then *revert* the edit before the next one, so each edit's effect is isolated.

### Edit 3a — a data-only change

Change `item-02`'s reference from `"12"` to `"twelve"`. The task has not changed (same prompt, same evaluator); only the gold labelling has.

```python
import json
from pathlib import Path
rows = [json.loads(l) for l in Path("bench-toy/data/public_test.jsonl").read_text().splitlines()]
rows[1]["reference"] = "twelve"
Path("bench-toy/data/public_test.jsonl").write_text(
    "\n".join(json.dumps(r, sort_keys=True, ensure_ascii=False,
                         separators=(",", ":")) for r in rows) + "\n",
    encoding="utf-8")
```

Recompute hashes. **Expected:** `dataset_hash` changed. `task_hash` and `evaluator_hash` unchanged.

Now revert:

```python
rows[1]["reference"] = "12"
Path("bench-toy/data/public_test.jsonl").write_text(
    "\n".join(json.dumps(r, sort_keys=True, ensure_ascii=False,
                         separators=(",", ":")) for r in rows) + "\n",
    encoding="utf-8")
```

Recompute — all three hashes should be back to the `v1.0.0` values. If `dataset_hash` doesn't come back exactly, the write wasn't byte-identical; re-check your canonicalisation.

### Edit 3b — a task-spec-only change

Edit `bench-toy/task.yaml` and change the prompt template from

```
    prompt_template: |
      Answer concisely.
      Q: {{ input }}
      A:
```

to

```
    prompt_template: |
      Answer with a single word.
      Q: {{ input }}
      A:
```

Recompute. **Expected:** `task_hash` changed. `dataset_hash` and `evaluator_hash` unchanged. The data on disk did not move, nor did the evaluator; only the task spec did. Revert the prompt before the next edit.

### Edit 3c — an evaluator-only change

Edit `bench-toy/evaluator.py`. Add a line that strips surrounding quotes before comparing (a plausible bug fix):

```python
def score(reference: str, output: str) -> int:
    norm = lambda s: s.strip().strip('"').strip("'").lower()
    return int(norm(reference) == norm(output))
```

And bump the internal version:

```python
EVALUATOR_VERSION = "1.0.1"
```

Recompute. **Expected:** `evaluator_hash` changed. `dataset_hash` and `task_hash` unchanged.

Revert the evaluator file to the `v1.0.0` text before leaving this step.

---

## Step 4 — fill in the hash-move table

You now have four readings. Fill in the table:

| Edit | `dataset_hash` | `task_hash` | `evaluator_hash` |
|---|---|---|---|
| none (`v1.0.0`) | baseline | baseline | baseline |
| 3a: reference change | **moved** | unchanged | unchanged |
| 3b: prompt change | unchanged | **moved** | unchanged |
| 3c: evaluator change | unchanged | unchanged | **moved** |

**Checkpoint:** every row has exactly one "moved" entry. If one of your rows has two "moved" entries, you accidentally edited more than one file, or your canonicalisation is leaking across files (a common bug is reading `evaluator.py` when hashing the task, or vice versa). Debug before moving on.

Chapter 06 names exactly this orthogonality as the point of three separate hashes: the hashes diagnose *what* changed, not just *whether* anything did.

---

## Step 5 — the PATCH-is-forbidden check

Chapter 06 is explicit: *"A change to any of the three hashes is at least a MINOR bump."*

Simulate a bad release: in your notes, pretend you cut `v1.0.1` after edit 3a with no other change. The rule says this is malformed — `dataset_hash` moved, so the version must bump at least MINOR, i.e. to `v1.1.0`. A conforming release would be `v1.1.0` plus a changelog entry plus a delta report (exercise-04 builds the full CI check; here you just need to see why the rule exists).

Write one sentence in your notes: *for edit 3a, what's the minimum legal next version, and what artifact must ship alongside it?* A correct sentence names `v1.1.0` (MINOR) and a reference-model delta report on the intersection of items.

---

## Expected output

By the end of the lab, your notes should contain:

- Four recorded `(dataset, task, evaluator)` hash triples: `v1.0.0` baseline and one after each isolated edit.
- The filled-in hash-move table with exactly one "moved" per edit.
- One written sentence identifying the minimum legal version bump for edit 3a and the required delta-report artifact.

## Follow-up

- Exercise-04 asks you to productionise `manifest.py` with full `compute_manifest` and `write_manifest`, run a real `v1.0.0 → v1.1.0 → v2.0.0` sequence, add CI enforcement, and write a deprecation policy. The hash functions you wrote in Step 2 are the starting point for that work.
- Chapter 07 introduces canary sets, which get their own hash footprint via the `canary` split entering `dataset_hash`. An extension of this lab is to add a `data/canary.jsonl` file, re-run `manifest.py`, and confirm that `dataset_hash` moves (because `canary` is a new split) while `task_hash` and `evaluator_hash` do not.
