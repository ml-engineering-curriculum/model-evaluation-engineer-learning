# Lab 01 — Content Addressing, Canonicalization, and the Silent Rubric Edit

**Estimated duration:** 40 minutes.
**Covers:** chapter 02 end-to-end — the canonicalization step that makes formatting-only diffs produce the same hash, the content-addressed revision identifier `(name, semver, content-hash)`, and the three failure modes the registry structurally prevents (silent dataset divergence, judge drift under hosted vendors, unversioned rubric edits) walked numerically on three canned artifacts.
**Format:** calculator-level drill in a Python REPL using only the stdlib (`hashlib`, `json`, `copy`). You are given three canned artifact blobs — a dataset manifest, a judge configuration, and a judge rubric prompt — and you walk the canonicalization + hash computation by hand to see exactly where the registry catches each failure mode and where a naive "file SHA" approach does not.

This lab deliberately does *not* ask you to build the registry schema, the CLI, the validators, or the deprecation lifecycle (exercise-01 does that end-to-end with SQLAlchemy models, a Click/Typer CLI, and a documented `FAILURE_MODES.md`). It is a tight drill on the *arithmetic* Chapter 2 names as load-bearing — canonicalization, content hashing, and the three failure-mode demonstrations — on artifacts small enough to walk through by hand.

## Prerequisites

- Chapter 02 read and understood; Chapter 01's five-layers framing skimmed so the "registry is the load-bearing foundation" positioning is clear.
- Familiarity with `json.dumps(..., sort_keys=True, separators=...)` and `hashlib.sha256(...).hexdigest()` at the level of "I can state what sorted-keys serialization does without looking it up."
- Python 3.10+ with the stdlib. No other packages required.

## Objective

By the end of the lab you will:

1. Have implemented a `canonicalize(blob) -> bytes` function that satisfies Chapter 2's "JSON with sorted keys, LF line endings, no trailing whitespace" rule and a `content_hash(blob) -> str` function that wraps `sha256` around it.
2. Have demonstrated that formatting-only diffs (whitespace, key order, trailing newlines) produce the **same** content hash and that any content edit — even a one-character edit to a rubric string — produces a **different** content hash.
3. Have walked **failure mode 1 (silent dataset divergence)**: two dataset manifests claiming to be "the same MMLU" with three rewritten items produce different content hashes, so the registry names them differently and downstream reports are annotated with the hash.
4. Have walked **failure mode 2 (judge drift under hosted vendors)**: an unversioned `anthropic:claude-sonnet-4-6` judge route fails the registration's schema check, and a vendor-rolled backend `@2026-02-01` → `@2026-05-15` produces a *new* judge revision with its own hash rather than a silent change.
5. Have walked **failure mode 3 (unversioned rubric edits)**: a "small clarification" to a rubric produces a different content hash from its predecessor; re-registering it under the same semver fails; registering it as a new revision and classifying the semver bump via a stand-in `rebaseline-check` logic surfaces the ambiguity.

---

## The canned artifact blobs

Copy the whole block into your REPL. The data represents three artifacts the registry will register (or reject) — a dataset manifest, a judge configuration, and a judge rubric prompt. They are intentionally small enough that you can read the whole diff by eye.

```python
import copy
import hashlib
import json

# ---------------------------------------------------------------------
# Three "incumbent" artifact blobs, as Python dicts.
# These are the canonical representations the registry would store.
# ---------------------------------------------------------------------
DATASET_INCUMBENT = {
    "kind": "dataset",
    "name": "mmlu.stem_easy",
    "semver": "1.0.0",
    "row_count": 500,
    "license": "MIT",
    "source_url": "https://huggingface.co/datasets/cais/mmlu",
    "schema": {"fields": ["question", "choices", "answer"]},
    "rows": [
        {"id": "item_0001", "question": "What is 2+2?", "choices": ["3", "4", "5"], "answer": 1},
        {"id": "item_0002", "question": "H2O is the formula for?", "choices": ["water", "salt", "iron"], "answer": 0},
        {"id": "item_0003", "question": "Speed of light in vacuum (m/s)?", "choices": ["3e8", "3e6", "3e10"], "answer": 0},
    ],
}

JUDGE_INCUMBENT = {
    "kind": "judge",
    "name": "helpfulness_judge",
    "semver": "1.2.0",
    "judge_type": "llm_as_judge",
    "backend_model": "anthropic:claude-sonnet-4-6@2026-02-01",
    "rubric_prompt_ref": "prompt/helpfulness_rubric@1.2.0",
    "decoding": {"temperature": 0.0, "top_p": 1.0, "max_tokens": 128, "seed": 17},
    "calibration_kappa": 0.78,
}

PROMPT_INCUMBENT = {
    "kind": "prompt",
    "name": "helpfulness_rubric",
    "semver": "1.2.0",
    "engine": "jinja2==3.1.5",
    "input_variables": ["question", "response"],
    "template": (
        "Rate the response on a 0-5 scale.\n"
        "0: not helpful at all.\n"
        "5: directly answers the question with no errors.\n"
        "Question: {{question}}\n"
        "Response: {{response}}\n"
        "Return a single integer."
    ),
}
```

**Checkpoint:** before doing anything with hashes, eyeball the three blobs. Each has a `kind`, a `name`, a `semver`, and kind-specific metadata. The judge revision pins its backend model to `@2026-02-01` (a versioned vendor route) and references the rubric prompt by name-and-semver. The prompt declares its `input_variables` and its templating engine version. These are exactly the fields Chapter 2's registry enforces at registration time.

---

## Step 1 — implement canonicalization and content hashing

Chapter 2's rule: the content hash is `sha256` of a *canonicalized* serialization — JSON with sorted keys, LF line endings, no trailing whitespace. Formatting changes must not produce a new hash; content changes must.

```python
def canonicalize(blob: dict) -> bytes:
    """Canonical JSON serialization: sorted keys, compact separators, LF, no trailing newline."""
    text = json.dumps(blob, sort_keys=True, separators=(",", ":"), ensure_ascii=False)
    return text.encode("utf-8")  # json.dumps emits no trailing newline; separators avoid whitespace.

def content_hash(blob: dict) -> str:
    """sha256 over the canonical serialization. Returns the hex digest."""
    return hashlib.sha256(canonicalize(blob)).hexdigest()

def short(h: str) -> str:
    """Truncate a hex digest to 12 chars for legibility in the lab."""
    return h[:12]
```

Now verify the function with the three incumbent blobs:

```python
h_dataset_inc = content_hash(DATASET_INCUMBENT)
h_judge_inc   = content_hash(JUDGE_INCUMBENT)
h_prompt_inc  = content_hash(PROMPT_INCUMBENT)

print(f"incumbent dataset hash: {short(h_dataset_inc)}  (full: {h_dataset_inc})")
print(f"incumbent judge   hash: {short(h_judge_inc)}  (full: {h_judge_inc})")
print(f"incumbent prompt  hash: {short(h_prompt_inc)}  (full: {h_prompt_inc})")
```

**Expected output (exact — this is deterministic, no seed involved):**

```
incumbent dataset hash: 4b... (full: 4b...<64-hex chars total>)
incumbent judge   hash: 6a... (full: 6a...<64-hex chars total>)
incumbent prompt  hash: 2c... (full: 2c...<64-hex chars total>)
```

<!-- needs-research: the exact hex digests depend on Python's `json.dumps` behavior for the specific blobs above. The lab reader should see three distinct 64-char hex values; the lab verifies *properties* of the hashes (equality under reformatting, inequality under content edit) rather than specific hex strings. -->

**Checkpoint.** Three properties to verify from your output.

1. All three hashes are 64 hex characters (sha256). The registry's foreign keys resolve against the full hash; truncation is only for human legibility in the lab.
2. The three hashes are mutually distinct. The registry can tell "a dataset revision," "a judge revision," and "a prompt revision" apart because every byte of the blob — including the `kind` field — feeds into the hash.
3. Running the same function again produces the same digest. Canonicalization is deterministic; it has to be or every re-registration would produce a different hash.

---

## Step 2 — demonstrate that formatting-only diffs collapse to the same hash

Chapter 2's "Guidance" bullet: "File-level SHAs are not enough; canonicalize the serialization first (JSON with sorted keys, LF line endings, no trailing whitespace) so that formatting changes do not appear as content changes." Demonstrate this with three formatting-only transforms of the judge blob.

```python
# Transform 1: reorder keys (no content change).
JUDGE_REORDERED = {
    "semver": "1.2.0",
    "name": "helpfulness_judge",
    "kind": "judge",
    "judge_type": "llm_as_judge",
    "calibration_kappa": 0.78,
    "decoding": {"seed": 17, "top_p": 1.0, "temperature": 0.0, "max_tokens": 128},
    "backend_model": "anthropic:claude-sonnet-4-6@2026-02-01",
    "rubric_prompt_ref": "prompt/helpfulness_rubric@1.2.0",
}

# Transform 2: a deep copy (identical content).
JUDGE_COPY = copy.deepcopy(JUDGE_INCUMBENT)

# Transform 3: equivalent numeric values with different literal form
# (Python's float round-trip ensures json.dumps emits the same text).
JUDGE_NUMERIC = copy.deepcopy(JUDGE_INCUMBENT)
JUDGE_NUMERIC["decoding"]["temperature"] = 0.0 + 0.0   # same value, redundant arithmetic.

for label, blob in [("reordered", JUDGE_REORDERED), ("deep-copy", JUDGE_COPY), ("numeric", JUDGE_NUMERIC)]:
    h = content_hash(blob)
    same = (h == h_judge_inc)
    print(f"judge {label}: hash {short(h)} | matches incumbent? {same}")
```

**Expected output:**

```
judge reordered: hash 6a... | matches incumbent? True
judge deep-copy: hash 6a... | matches incumbent? True
judge numeric:   hash 6a... | matches incumbent? True
```

**Checkpoint.** All three transforms produce the same hash as the incumbent. This is the property Chapter 2 names as load-bearing: the registry does not accept duplicate content under different names because the content hash is stable under formatting. Without canonicalization, a judge author who reformatted the YAML from two-space indentation to four-space indentation would have produced a "different" revision — a false-positive drift signal every downstream consumer would see.

A naive `sha256(json.dumps(blob))` without `sort_keys=True` would fail the `reordered` case — try it if you have time (`hashlib.sha256(json.dumps(JUDGE_REORDERED).encode()).hexdigest()` vs. the incumbent's non-canonical hash) and confirm the hashes diverge. That divergence is the bug canonicalization fixes.

---

## Step 3 — failure mode 1: silent dataset divergence

Chapter 2's first failure mode: team A runs `mmlu` from Hugging Face's default revision; team B runs `mmlu` from an internal fork with three items rewritten; both publish an "MMLU score." The registry's answer is that the two forks have different content hashes and therefore are different datasets in the registry — scores are annotated with the hash and the warehouse never silently joins them.

Construct team B's "cleaned" fork — three rows rewritten (item_0001's wording changed, item_0002's choices reordered, item_0003's correct answer corrected after someone decided the original was wrong) — and compute its hash.

```python
DATASET_TEAM_B_FORK = copy.deepcopy(DATASET_INCUMBENT)
DATASET_TEAM_B_FORK["name"] = "mmlu.stem_easy"  # same name, by design — the failure mode is a name collision.
DATASET_TEAM_B_FORK["rows"][0]["question"] = "What is two plus two?"              # rewording.
DATASET_TEAM_B_FORK["rows"][1]["choices"] = ["salt", "water", "iron"]             # choice order rewritten.
DATASET_TEAM_B_FORK["rows"][2]["answer"] = 1                                       # "correction" — now the wrong answer!

h_dataset_b = content_hash(DATASET_TEAM_B_FORK)
print(f"team-A dataset hash: {short(h_dataset_inc)}")
print(f"team-B dataset hash: {short(h_dataset_b)}")
print(f"collide? {h_dataset_inc == h_dataset_b}")
```

**Expected output:**

```
team-A dataset hash: 4b...
team-B dataset hash: <different 12-char prefix>
collide? False
```

**Checkpoint — the Chapter-2 insight for failure mode 1.** The two blobs share the *name* `mmlu.stem_easy` but have different content hashes. Chapter 2's registry registers them as two distinct `artifact_revision` rows with the same `artifact.name`; every result row in the warehouse carries the revision's content hash, and the warehouse's query 2 (metric-over-time) pins the `dataset_revision_id` in its WHERE clause. A "compare our MMLU scores" query that crosses the boundary surfaces the hash mismatch instead of silently returning a misleading trend. A registry that only stored `(name, semver)` without the hash — team B registering their fork as `mmlu.stem_easy@1.0.0` — would have accepted a second `(name, semver)` row with a `UNIQUE` violation on the `(artifact_id, content_hash)` constraint from Chapter 2's schema. The point is that the hash is the identity; the name is a label.

---

## Step 4 — failure mode 2: judge drift under hosted vendors

Chapter 2's second failure mode: a judge configured against a hosted-vendor route `model: "gpt-4"` without a version qualifier produces different scores in March and June because the vendor silently rolled the underlying model. The registry rejects unversioned routes at registration time, and a vendor-side roll surfaces as a *new* judge revision with its own hash.

Walk two sub-cases: (a) an unversioned route attempt that fails validation, and (b) a vendor roll from `@2026-02-01` to `@2026-05-15` that produces a new revision.

```python
# Sub-case (a): the registry's schema check — rejected at registration time.
def validate_judge(blob: dict) -> tuple[bool, str]:
    """Stand-in for Chapter-2 judge validator. Real implementation is per-kind schema."""
    if blob.get("kind") != "judge":
        return False, "not a judge blob"
    if blob.get("judge_type") == "llm_as_judge":
        backend = blob.get("backend_model", "")
        if "@" not in backend:
            return False, f"backend_model '{backend}' is unversioned (missing '@<date>' qualifier)"
    required = {"kind", "name", "semver", "judge_type", "backend_model", "rubric_prompt_ref", "decoding"}
    missing = required - set(blob.keys())
    if missing:
        return False, f"missing required fields: {sorted(missing)}"
    return True, "ok"

JUDGE_UNVERSIONED = copy.deepcopy(JUDGE_INCUMBENT)
JUDGE_UNVERSIONED["backend_model"] = "anthropic:claude-sonnet-4-6"   # dropped the @date qualifier.
ok, msg = validate_judge(JUDGE_UNVERSIONED)
print(f"unversioned judge: accepted? {ok} | {msg}")

# Sub-case (b): the vendor rolls the backend from 2026-02-01 to 2026-05-15.
# A conscientious team re-registers a new revision; the old one remains queryable.
JUDGE_AFTER_ROLL = copy.deepcopy(JUDGE_INCUMBENT)
JUDGE_AFTER_ROLL["backend_model"] = "anthropic:claude-sonnet-4-6@2026-05-15"
JUDGE_AFTER_ROLL["semver"]        = "1.3.0"  # minor bump — new backend, same rubric.

ok_roll, msg_roll = validate_judge(JUDGE_AFTER_ROLL)
h_judge_after = content_hash(JUDGE_AFTER_ROLL)
print(f"rolled judge: accepted? {ok_roll} | hash {short(h_judge_after)} vs incumbent {short(h_judge_inc)} | same? {h_judge_after == h_judge_inc}")
```

**Expected output:**

```
unversioned judge: accepted? False | backend_model 'anthropic:claude-sonnet-4-6' is unversioned (missing '@<date>' qualifier)
rolled judge: accepted? True | hash <different-12-char-prefix> vs incumbent 6a... | same? False
```

**Checkpoint — the Chapter-2 insight for failure mode 2.** Two properties to read off.

1. The validator refused the unversioned route with a machine-readable message. In a real registry this returns a registration error; the submitting team is forced to pin `@2026-02-01` (or whatever the current vendor-exposed version identifier is) before the revision exists. Chapter 2's "Guidance": "Reject unversioned vendor model routes. The single-line judge configuration `model: 'gpt-4'` (unversioned) is the largest reproducibility bug this module can prevent." The validator's rejection is that guidance operationalized.
2. The vendor-roll case produced a *new* judge revision (`1.3.0`) with a different content hash. The incumbent (`1.2.0`, pinned to `@2026-02-01`) remains queryable; every historical result row scored by the incumbent continues to resolve to its content hash and continues to be interpretable. The alternative — editing the `1.2.0` revision in place to point at `@2026-05-15` — would be rejected by the `UNIQUE(artifact_id, content_hash)` constraint even if the schema validator passed, because the new content hashes differently from the already-registered row. Immutability is enforced at the storage layer, not by policy.

---

## Step 5 — failure mode 3: the unversioned rubric edit

Chapter 2's third failure mode: a judge rubric is edited to "clarify" a scoring anchor. The edit is intended to preserve the metric's meaning. It doesn't — one anchor's meaning shifts by half a point, and every subsequent score is systematically higher. The registry's answer: every prompt revision has a content hash; any edit produces a new revision; the semver bump is classified by a `rebaseline-check` that defaults ambiguous edits to major.

Construct the "small clarification" edit and walk the classification by hand.

```python
PROMPT_CLARIFIED = copy.deepcopy(PROMPT_INCUMBENT)
PROMPT_CLARIFIED["template"] = (
    "Rate the response on a 0-5 scale.\n"
    "0: not helpful at all.\n"
    "5: directly and completely answers the question with no errors or omissions.\n"   # <-- edit
    "Question: {{question}}\n"
    "Response: {{response}}\n"
    "Return a single integer."
)

h_prompt_clarified = content_hash(PROMPT_CLARIFIED)
print(f"incumbent rubric: hash {short(h_prompt_inc)}")
print(f"clarified rubric: hash {short(h_prompt_clarified)} | same? {h_prompt_clarified == h_prompt_inc}")

# Attempt to re-register the edit under the same semver — a stand-in for the registry's
# UNIQUE(artifact_id, content_hash) + (artifact_id, semver) check.
REGISTERED = {("helpfulness_rubric", "1.2.0"): h_prompt_inc}

def register_prompt(name, semver, blob, registered):
    key = (name, semver)
    new_hash = content_hash(blob)
    if key in registered and registered[key] != new_hash:
        return False, f"REJECTED: (name={name}, semver={semver}) already registered with hash {short(registered[key])}; new content hashes to {short(new_hash)}. Bump the semver."
    registered[key] = new_hash
    return True, f"registered {name}@{semver} with hash {short(new_hash)}"

ok, msg = register_prompt("helpfulness_rubric", "1.2.0", PROMPT_CLARIFIED, REGISTERED)
print(msg)

# Register as a new revision at 1.3.0 — now classify the semver bump.
ok, msg = register_prompt("helpfulness_rubric", "1.3.0", PROMPT_CLARIFIED, REGISTERED)
print(msg)
```

**Expected output:**

```
incumbent rubric: hash 2c...
clarified rubric: hash <different-12-char-prefix> | same? False
REJECTED: (name=helpfulness_rubric, semver=1.2.0) already registered with hash 2c...; new content hashes to <different-prefix>. Bump the semver.
registered helpfulness_rubric@1.3.0 with hash <different-prefix>
```

Now the Chapter-2 semver classification. The edit rewords a scoring anchor — this is exactly the "we think it doesn't affect the metric but we can't be sure" kind of edit Chapter 2 names as the ambiguous category that defaults to major. Walk the classification by hand:

```python
def classify_bump(old_blob, new_blob):
    """Stand-in for `registry rebaseline-check`. Crude classification by diff category."""
    diff_categories = []
    # Patch: only whitespace / comment changes (we treat this as 'no semantic change').
    if json.dumps(old_blob, sort_keys=True) == json.dumps(new_blob, sort_keys=True):
        return "patch", "no content change under canonical form"
    # Minor: additive, backwards-compatible (new field, new slice).
    old_keys, new_keys = set(old_blob.keys()), set(new_blob.keys())
    if old_keys < new_keys and all(old_blob[k] == new_blob[k] for k in old_keys):
        return "minor", "new fields added, existing fields unchanged"
    # Everything else: a rubric-text edit, a decoding change, etc. — major by default.
    if "template" in old_blob and old_blob.get("template") != new_blob.get("template"):
        diff_categories.append("template text edit (affects scoring anchor semantics)")
    if "decoding" in old_blob and old_blob.get("decoding") != new_blob.get("decoding"):
        diff_categories.append("decoding config change")
    return "major", f"ambiguous or semantics-affecting change: {', '.join(diff_categories)}"

bump, reason = classify_bump(PROMPT_INCUMBENT, PROMPT_CLARIFIED)
print(f"bump classification: {bump}  ({reason})")
```

**Expected output:**

```
bump classification: major  (ambiguous or semantics-affecting change: template text edit (affects scoring anchor semantics))
```

**Checkpoint — the Chapter-2 insight for failure mode 3.** Three properties to read off.

1. The edit produced a *different* content hash from the predecessor. Chapter 2's "Registry mitigation: every prompt revision has a content hash. An edit — any edit — produces a new revision" is operationalized: there is no way to "fix" the rubric in place while keeping the same hash.
2. Re-registering the edit under the incumbent's semver `1.2.0` was refused. The registry does not accept two different hashes for the same `(artifact, semver)`; the author must bump.
3. The `classify_bump` stand-in classified the edit as **major** by default. Chapter 2's convention: "Ambiguous changes are treated as major bumps and require a re-baseline check: a run of both versions on a stable model to confirm the metric shift is inside noise before comparability is asserted." The lab's crude classifier returns `major`; a real `rebaseline-check` would additionally run the stable-checkpoint comparison before accepting any `--force-minor` override. Without this discipline, the "small clarification" ships as a patch, a pre-existing `0.85 → 0.88` baseline silently becomes `0.85 → 0.92`, and the +0.04 attributed to the model is actually +0.04 attributed to the rubric edit. The registry's job is to make that silence structurally impossible.

---

## Step 6 — the "same eval" predicate: when two runs are comparable

Chapter 2's content-addressing section: "Two runs are 'on the same eval' if and only if their task hash, dataset hash, judge hash, prompt hash, and decoding config hash all match." Walk the predicate on two hypothetical run-lineage bundles.

```python
def eval_identity_key(lineage: dict) -> tuple:
    """Chapter-2 'same-eval' key: the five hashes that must all match for comparability."""
    return (
        lineage.get("task_hash"),
        lineage.get("dataset_hash"),
        lineage.get("judge_hash"),
        lineage.get("prompt_hash"),
        lineage.get("decoding_hash"),
    )

# Run A: incumbent evaluation on the incumbent dataset + judge + prompt.
run_a = {
    "run_id": "run_001",
    "task_hash":     "task_abc",
    "dataset_hash":  h_dataset_inc,
    "judge_hash":    h_judge_inc,
    "prompt_hash":   h_prompt_inc,
    "decoding_hash": "dec_111",
}
# Run B: team B uses their cleaned fork; everything else the same.
run_b = dict(run_a)
run_b["run_id"]       = "run_002"
run_b["dataset_hash"] = h_dataset_b

# Run C: incumbent dataset, but the rubric was "clarified" between the two runs.
run_c = dict(run_a)
run_c["run_id"]      = "run_003"
run_c["prompt_hash"] = h_prompt_clarified

for other, label in [(run_b, "run_002 (team-B fork)"), (run_c, "run_003 (clarified rubric)")]:
    same = eval_identity_key(run_a) == eval_identity_key(other)
    print(f"run_001 vs {label}: same eval? {same}")
```

**Expected output:**

```
run_001 vs run_002 (team-B fork): same eval? False
run_001 vs run_003 (clarified rubric): same eval? False
```

**Checkpoint — the Chapter-2 payoff.** Neither comparison passes the same-eval predicate. Chapter 5's warehouse query 2 (`metric_over_time`) pins the task/dataset/judge revisions in its WHERE clause, so a dashboard that tried to render run_001, run_002, and run_003 as a single trend line would either refuse (if the caller did not pin) or return three separate series (if they did). The hash is the identity; the trend line is only meaningful across identical-identity runs. The three failure modes you just walked all reduce to the same consequence — a trend line comparing across identity changes is unfalsifiable — and the registry's content-addressing is the structural prevention.

---

## Expected output

By the end of the lab, your notes should contain:

- A working `canonicalize(blob) -> bytes` + `content_hash(blob) -> str` pair that produces stable 64-char hex digests.
- Three distinct incumbent hashes (dataset, judge, prompt) with verification that reorder/deep-copy/numeric-equivalent transforms produce the *same* hash.
- A team-B fork of the dataset with a *different* content hash from the incumbent — failure mode 1 (silent dataset divergence) resolved by the hash distinguishing them.
- A rejected unversioned-judge-route registration attempt and a `1.3.0` judge revision after a vendor roll with a *different* content hash from the `1.2.0` incumbent — failure mode 2 (judge drift) resolved by schema enforcement plus per-revision hashing.
- A refused re-registration of a rubric edit under the incumbent's semver and a `1.3.0` re-registration classified as a **major** bump by `classify_bump` — failure mode 3 (unversioned rubric edit) resolved by per-revision hashing plus default-to-major classification.
- The same-eval predicate walked on three run lineages: `run_002` (dataset divergence) and `run_003` (rubric clarification) both fail the predicate against `run_001`, which is the property Chapter 5's warehouse queries rely on.

## Follow-up

- **Exercise-01** productionises this whole workflow — ships the SQLAlchemy schema (`artifact`, `artifact_revision`, `artifact_reference`), the four per-kind validators, the Click/Typer CLI (`register`, `list`, `show`, `deprecate`, `archive`, `rebaseline-check`), and the `FAILURE_MODES.md` demonstration. The canonicalization + hash arithmetic you just ran is exactly what the `registry register` command's first step collapses into once the plumbing is in place; the three validation rejections you implemented inline here are what the four kind-specific validators enforce in the exercise.
- **Lab-02** picks up Chapter 4's control-surface arithmetic — pessimistic pre-allocation under a tenant budget cap, judge-tier routing cost comparison across a run plan, and the rate-limit shaper's 80%-of-ceiling math — on a canned fan-out job small enough to walk through by hand.
- **Lab-03** walks the four foundational warehouse queries (exact reproduction, metric-over-time, per-item regression diff, cost attribution) against a canned warehouse fixture and derives Chapter 6's latency SLO targets from the fixture's rolling P95 — the warehouse query is what makes the SLO derivation honest rather than guessed.
- **Chapter 05's lineage walk** composes directly with the same-eval predicate you just ran: Chapter 5's query 1 (exact reproduction) returns the five hashes plus the model hash and runner version; Chapter 5's query 2 (metric-over-time) enforces pinning on those hashes in its WHERE clause; Chapter 5's query 3 (per-item regression diff) joins two runs on `item_id` across a shared dataset-revision hash. All three queries are only meaningful because the content-addressing discipline you just operationalized gives them a stable key to join on.
