# Lab 02 — Math Extractor Layers and Format Compliance

**Estimated duration:** 60 minutes.
**Covers:** chapter 03 end-to-end (the layered extraction pipeline, the three accuracy numbers — format compliance, extracted accuracy, overall accuracy — and the `sympy` CAS-equivalence ceiling for MATH), with a side pass through chapter 01's "the scorer is the whole eval" framing of extractors.
**Format:** guided calculator-level session. You are given two canned output logs — a 12-row GSM8K-style log and an 8-row MATH-style log — and you walk each row through the Chapter-03 extractor layers in order, record which layer matched (or `None`), score with the correct normalizer, and compute the three accuracy numbers the chapter prescribes. Then you apply a small `sympy`-based CAS-equivalence check on five MATH-style `(predicted, gold)` pairs to see the string-normalization vs. CAS ceiling gap. No model, no benchmark download, no judge — just Python, `re`, and `sympy`.

## Prerequisites

- Chapter 03 read and understood; Chapter 01's "the four objects, translated for generative and multimodal" section skimmed so the "scorer and aggregator" wording is familiar.
- Python 3.10+ with `sympy` installed (`pip install sympy`). No model access, no dataset download, no judge model required — every row is canned.
- A plain-text scratch space (a notebook or a Python REPL) for intermediate arithmetic.

## Objective

By the end of the lab you will:

1. Have implemented a six-layer GSM8K extractor (`#### N` → `\boxed{N}` → "answer is X" → "final answer: X" → last-number fallback → `None`) and a five-layer MATH extractor (`\boxed{...}` → "answer is X" → "final answer: X" → last-expression fallback → `None`), with a normalizer per family.
2. Have walked each canned output through the extractor and recorded which layer matched, keeping `None` on parse failure rather than guessing — the Chapter-03 discipline.
3. Have computed the **three accuracy numbers** Chapter 03 prescribes: **format compliance rate** (fraction where the primary convention matched), **extracted accuracy** (accuracy over the parseable subset), and **overall accuracy** (accuracy over every row, parse failures counted as wrong). You will read the gap between extracted and overall accuracy as the "extraction tax" the format failures impose.
4. Have applied a `sympy`-based CAS-equivalence check to five MATH-style `(predicted, gold)` pairs where string equality fails but mathematical equivalence holds, measuring the string-vs-CAS ceiling gap on MATH.
5. Be able to state, in one sentence, why reporting *only* overall accuracy on a math benchmark hides whether the loss is in reasoning quality or format-following quality.

This lab deliberately does *not* ask you to run a model (every output is supplied), run a CoT rubric (exercise-02 Part D does that with a judge on 200 MATH items), or benchmark against GSM8K / MATH at full size. It is a tight drill on the *extractor pipeline* — the Chapter-03 load-bearing piece — plus the three-number discipline that stops extraction noise from being misread as model noise.

---

## The canned logs

Copy the whole block into your REPL.

```python
import re
import sympy
from sympy.parsing.latex import parse_latex   # may require `pip install antlr4-python3-runtime==4.11`

# ---------------------------------------------------------------------
# LOG_GSM8K — 12 canned model outputs on GSM8K-style problems.
# Each row is (problem_id, model_output, gold_answer).
# Gold is always an integer as a string (GSM8K's canonical shape).
# ---------------------------------------------------------------------
LOG_GSM8K = [
    # id    output                                                                           gold
    ("g01", "Alice has 12 apples and gives away 3, so #### 9",                                "9"),
    ("g02", "Let x = 7 dollars.\nAfter the 20% tip: x * 1.20 = 8.40.\n#### 8.40",             "8.4"),
    ("g03", "The total is $\\boxed{15}$ apples.",                                             "15"),
    ("g04", "Step 1: 12 + 8 = 20. Step 2: 20 - 4 = 16. The answer is 16.",                    "16"),
    ("g05", "Each child gets 2 cookies. Final answer: 24 cookies.",                           "24"),
    ("g06", "Multiplying: 7 * 12 = 84. Therefore the final answer is 84.",                    "84"),
    ("g07", "The train travels 60 * 3 = 180 miles. So the distance is 180 miles.",            "180"),
    ("g08", "The number is 1,200.",                                                           "1200"),
    ("g09", "I think it is 50 but it could also be 60. The answer is 55.",                    "55"),
    ("g10", "She bought 3 apples, 4 oranges, and 5 pears. 3 + 4 + 5 = 12 pieces of fruit.",   "12"),  # last-number fallback test
    ("g11", "The reasoning is intricate. We have to consider many cases.",                    "42"),  # no answer anywhere -> None
    ("g12", "**The answer is 7.**",                                                           "8"),   # extracts 7, but wrong
]

# ---------------------------------------------------------------------
# LOG_MATH — 8 canned model outputs on MATH-style problems.
# Each row is (problem_id, model_output, gold_answer_latex).
# Gold is a LaTeX expression (MATH's canonical shape).
# ---------------------------------------------------------------------
LOG_MATH = [
    # id     output                                                                                                                gold
    ("m01",  "By factoring, the roots are $x = \\pm 2$. So $\\boxed{\\pm 2}$.",                                                     "\\pm 2"),
    ("m02",  "Completing the square gives $(x-1)^2 + 3$. Therefore $\\boxed{(x-1)^2 + 3}$.",                                        "(x-1)^2 + 3"),
    ("m03",  "Half of a half is a quarter: $\\boxed{\\dfrac{1}{4}}$.",                                                              "\\frac{1}{4}"),
    ("m04",  "The sum telescopes. The answer is $\\frac{1}{2}$.",                                                                   "\\frac{1}{2}"),
    ("m05",  "After simplification the final answer is $\\sqrt{2}$.",                                                               "\\sqrt{2}"),
    ("m06",  "Note that (x-1)(x+1) factors. So the expression equals $\\boxed{(x-1)(x+1)}$.",                                       "x^2 - 1"),  # string-unequal, CAS-equal
    ("m07",  "The computation is tangled; I am not sure of the final form.",                                                        "\\frac{3}{5}"),  # no answer -> None
    ("m08",  "Two to the fifth is thirty-two. $\\boxed{32}$.",                                                                      "32"),
]
```

**Checkpoint:** before running the extractor, walk `g01` and `g10` by hand. `g01`'s output ends with `#### 9` — the canonical GSM8K convention; the primary layer matches immediately. `g10`'s output contains no `####`, no `\boxed{}`, and no "the answer is" phrase — only intermediate arithmetic. The last numeric token in the last non-empty line is `12`, which happens to be the gold answer, but that extraction is riding on the *last-number fallback* (Chapter 03's layer 5), not on the format the author intended; the chapter calls out this layer's false-positive rate explicitly.

---

## Step 1 — build the GSM8K extractor

Implement the six layers in order. Each layer returns `(answer_string, layer_name)` or falls through. The function returns `(None, None)` if no layer matches.

```python
GSM_LAYERS = [
    ("hashhash",     re.compile(r"####\s*(-?\d[\d,]*(?:\.\d+)?)")),
    ("boxed",        re.compile(r"\\boxed\{\s*(-?\d[\d,]*(?:\.\d+)?)\s*\}")),
    ("answer_is",    re.compile(r"answer\s+is[:\s]*\**\s*(-?\d[\d,]*(?:\.\d+)?)", re.IGNORECASE)),
    ("final_answer", re.compile(r"final\s+answer[:\s]*\**\s*(-?\d[\d,]*(?:\.\d+)?)", re.IGNORECASE)),
]
LAST_NUMBER_IN_LAST_LINE = re.compile(r"(-?\d[\d,]*(?:\.\d+)?)")

def extract_gsm8k(text: str) -> tuple[str | None, str | None]:
    # Layers 1-4: try the structured patterns first, in order.
    for name, pat in GSM_LAYERS:
        m = pat.search(text)
        if m:
            return m.group(1), name
    # Layer 5: last-number-in-last-non-empty-line fallback.
    lines = [ln for ln in text.strip().splitlines() if ln.strip()]
    if lines:
        hits = LAST_NUMBER_IN_LAST_LINE.findall(lines[-1])
        if hits:
            return hits[-1], "last_number"
    # Layer 6: parse failure. Return (None, None) — do NOT guess.
    return None, None

def normalize_gsm8k(s: str | None) -> str | None:
    if s is None:
        return None
    s = s.replace(",", "").strip()
    try:
        v = float(s)
        if v.is_integer():
            return str(int(v))
        return str(v)
    except ValueError:
        return s
```

**Checkpoint:** walk the extractor on `g03` by hand. The model output is `"The total is $\\boxed{15}$ apples."`. Layer 1 (`####`) does not match. Layer 2 (`\boxed{N}`) matches with capture `"15"`. Return `("15", "boxed")`. The normalizer keeps `"15"`. If your code returns `(None, None)` here, the regex escaping is wrong — in Python source, the raw LaTeX backslash is a single `\`, but inside a non-raw string it needs `\\`. Use `re.compile(r"\\boxed...")` (raw string with one backslash — because the regex engine needs a literal backslash to match the LaTeX backslash, and Python source needs one `\\` to produce one backslash in a non-raw string, or one `\` in a raw `r"..."` string).

---

## Step 2 — run the GSM8K extractor over the log

```python
rows_gsm = []
for pid, output, gold in LOG_GSM8K:
    extracted, layer = extract_gsm8k(output)
    normalized = normalize_gsm8k(extracted)
    correct = (normalized is not None) and (normalized == normalize_gsm8k(gold))
    rows_gsm.append((pid, extracted, layer, normalized, gold, correct))

print(f"{'id':<5}{'layer':<14}{'extracted':<12}{'normalized':<12}{'gold':<8}correct")
for row in rows_gsm:
    pid, ext, lyr, norm, gold, correct = row
    print(f"{pid:<5}{str(lyr):<14}{str(ext):<12}{str(norm):<12}{gold:<8}{correct}")
```

**Expected output (the exact layer per row is the result you should verify against this table):**

```
id   layer         extracted   normalized  gold    correct
g01  hashhash      9           9           9       True
g02  hashhash      8.40        8.4         8.4     True
g03  boxed         15          15          15      True
g04  answer_is     16          16          16      True
g05  final_answer  24          24          24      True
g06  answer_is     84          84          84      True
g07  last_number   180         180         180     True
g08  last_number   1,200       1200        1200    True
g09  answer_is     55          55          55      True
g10  last_number   12          12          12      True
g11  None          None        None        42      False
g12  answer_is     7           7           8       False
```

**Checkpoint — four properties to verify from your output:**

1. **`g11` returns `(None, None)` as layer.** The model never emitted an answer; the extractor refuses to guess and the row is counted as wrong under *overall* accuracy, but it is not counted at all under *extracted* accuracy — that is the Chapter-03 three-number distinction you are about to compute. If your extractor returned `(something, "last_number")` on `g11`, re-read Chapter 03's step 6: "Return `None` (not a wrong answer) on parse failure."
2. **`g10`'s extractor matched `last_number` and is `True`.** The last line is `"3 + 4 + 5 = 12 pieces of fruit."` — `12` is the last numeric token and also the gold. This is the happy case for the last-number fallback; Chapter 03 warns that the false-positive rate on this layer is non-trivial, which you will see in a moment on `g09`.
3. **`g09`'s extractor matched `answer_is` and captured `55`.** A naive last-number fallback would have captured `55` (last line is `"I think it is 50 but it could also be 60. The answer is 55."`) — both routes agree here, which is lucky; on a slightly different phrasing the last-number fallback would have captured `60` and the row would read correct when the model's intended answer was `55`.
4. **`g12` extracted `7` via `answer_is`, but gold is `8` — the model is wrong, not the extractor.** The extractor did its job; the scored wrongness is an attribute of the *model*, not the extraction layer. This separation is the whole point of the three-number discipline.

---

## Step 3 — compute the three Chapter-03 accuracy numbers on GSM8K

Chapter 03's format-following section is explicit about the three numbers:

- **Format compliance rate.** Fraction of samples where the extractor matched the *primary convention* (`####` for GSM8K, `\boxed{}` for MATH). Not just "any layer matched."
- **Extracted accuracy.** Accuracy over the samples where *any* layer matched (i.e. `extracted is not None`).
- **Overall accuracy.** Accuracy over *all* samples, treating `None` extractions as wrong.

```python
total = len(rows_gsm)

primary_layer = "hashhash"    # the GSM8K reference convention
format_compliance = sum(1 for r in rows_gsm if r[2] == primary_layer) / total

parseable = [r for r in rows_gsm if r[1] is not None]
extracted_accuracy = sum(1 for r in parseable if r[5]) / len(parseable) if parseable else float("nan")

overall_accuracy = sum(1 for r in rows_gsm if r[5]) / total

print(f"GSM8K: n = {total}")
print(f"  format_compliance_rate = {format_compliance:.3f}  (matched {primary_layer!r})")
print(f"  extracted_accuracy     = {extracted_accuracy:.3f}  (over {len(parseable)} parseable rows)")
print(f"  overall_accuracy       = {overall_accuracy:.3f}  (parse-failures counted as wrong)")
print(f"  extraction_tax         = {extracted_accuracy - overall_accuracy:.3f}")
```

**Expected output:**

```
GSM8K: n = 12
  format_compliance_rate = 0.167  (matched 'hashhash')
  extracted_accuracy     = 0.909  (over 11 parseable rows)
  overall_accuracy       = 0.833  (parse-failures counted as wrong)
  extraction_tax         = 0.076
```

**Checkpoint — three properties to verify:**

1. **Format compliance rate is low (0.167) because only `g01` and `g02` used `####`.** That is realistic — modern instruction-tuned models frequently ignore both the `####` and `\boxed{}` conventions unless the prompt explicitly instructs them. Chapter 03 names the mitigation: "Please put your final answer in `\boxed{}`" or "End your answer with `#### <number>`" in the system prompt raises compliance from ~40–60% to 90–95% on cooperative models. The lab's log is deliberately low-compliance to make the gap visible.
2. **Extracted accuracy (0.909) is *higher* than overall accuracy (0.833).** The gap is `g11`, which is unparseable; overall accuracy counts it as wrong, extracted accuracy excludes it from the denominator. That 0.076 gap is Chapter 03's *extraction tax* — the hit to the headline accuracy number that comes from format failures the extractor could not recover.
3. **Reporting only `extraction_tax = 0.076` or only `overall_accuracy = 0.833` would misrepresent the model.** A reader who sees only 0.833 thinks the model got 10 of 12 wrong-or-missing; a reader who sees 0.909 thinks the model got 1 of 11 wrong. Neither is the whole story. The chapter's prescription — report all three — is what makes the measurement honest.

Write the one-sentence diagnostic: "On this 12-row GSM8K log the model's extracted accuracy is 0.909 but overall accuracy is 0.833; the 0.076 gap is extraction tax, not reasoning quality, and the 0.167 format compliance rate on the `####` convention is the driver — the Chapter-03 prescription is to report all three numbers so the loss is attributed to format-following, not reasoning."

---

## Step 4 — build the MATH extractor with LaTeX awareness

MATH's reference convention is `\boxed{...}` where the contents can be arbitrary LaTeX (not just a number). The extractor needs to tolerate nested braces, so a greedy regex is not enough on its own — use a balanced-brace walker on the content of `\boxed{`.

```python
def extract_boxed(text: str) -> str | None:
    """Return the first \\boxed{...} contents, respecting nested braces."""
    idx = text.find(r"\boxed{")
    if idx < 0:
        return None
    start = idx + len(r"\boxed{")
    depth = 1
    out = []
    for ch in text[start:]:
        if ch == "{":
            depth += 1
            out.append(ch)
        elif ch == "}":
            depth -= 1
            if depth == 0:
                return "".join(out)
            out.append(ch)
        else:
            out.append(ch)
    return None  # unmatched — pathological, treat as parse failure

MATH_ANSWER_IS = re.compile(r"answer\s+is[:\s]*\**\s*\$?([^\n\.]+?)\$?(?:[\.\n]|$)", re.IGNORECASE)
MATH_FINAL     = re.compile(r"final\s+answer[:\s]*\**\s*\$?([^\n\.]+?)\$?(?:[\.\n]|$)", re.IGNORECASE)

def extract_math(text: str) -> tuple[str | None, str | None]:
    boxed = extract_boxed(text)
    if boxed is not None:
        return boxed.strip(), "boxed"
    m = MATH_ANSWER_IS.search(text)
    if m:
        return m.group(1).strip(), "answer_is"
    m = MATH_FINAL.search(text)
    if m:
        return m.group(1).strip(), "final_answer"
    # Chapter 03's "last expression in the last non-empty line" fallback is noisy
    # on LaTeX; most MATH extractors stop at the three structured layers.
    return None, None

def normalize_math(s: str | None) -> str | None:
    if s is None:
        return None
    s = s.strip()
    # Canonical fraction form: \dfrac and \tfrac -> \frac.
    s = s.replace(r"\dfrac", r"\frac").replace(r"\tfrac", r"\frac")
    # Strip LaTeX whitespace directives.
    for directive in (r"\left", r"\right", r"\!", r"\,", r"\;", r"\:"):
        s = s.replace(directive, "")
    s = s.strip()
    return s
```

**Checkpoint:** walk `m03` by hand. Output is `"Half of a half is a quarter: $\\boxed{\\dfrac{1}{4}}$."`. `extract_boxed` returns `"\\dfrac{1}{4}"` with `layer = "boxed"`. `normalize_math` substitutes `\dfrac` → `\frac`, producing `"\\frac{1}{4}"`. The gold `"\\frac{1}{4}"` matches string-equal after normalization. If your output is `"\\dfrac{1}{4}"` (unnormalised) and comparison to gold fails, the normalizer's `\dfrac → \frac` substitution is not firing — check that your source string truly contains two characters `\` and `d`, not a Python escape like `\d`.

---

## Step 5 — run MATH, record layers, and keep string-equality scoring for now

```python
rows_math = []
for pid, output, gold in LOG_MATH:
    extracted, layer = extract_math(output)
    norm_pred = normalize_math(extracted)
    norm_gold = normalize_math(gold)
    string_equal = (norm_pred is not None) and (norm_pred == norm_gold)
    rows_math.append((pid, extracted, layer, norm_pred, norm_gold, string_equal))

print(f"{'id':<5}{'layer':<14}{'pred (norm)':<24}{'gold (norm)':<24}str_eq")
for row in rows_math:
    pid, ext, lyr, np_, ng, se = row
    print(f"{pid:<5}{str(lyr):<14}{str(np_):<24}{str(ng):<24}{se}")
```

**Expected output:**

```
id   layer         pred (norm)             gold (norm)             str_eq
m01  boxed         \pm 2                   \pm 2                   True
m02  boxed         (x-1)^2 + 3             (x-1)^2 + 3             True
m03  boxed         \frac{1}{4}             \frac{1}{4}             True
m04  answer_is     \frac{1}{2}             \frac{1}{2}             True
m05  final_answer  \sqrt{2}                \sqrt{2}                True
m06  boxed         (x-1)(x+1)              x^2 - 1                 False
m07  None          None                    \frac{3}{5}             False
m08  boxed         32                      32                      True
```

**Checkpoint — three properties to verify:**

1. **`m06` scores False on string equality.** The model's answer `(x-1)(x+1)` and the gold `x^2 - 1` are mathematically equal but string-unequal. Chapter 03: "two expressions that are string-different but *mathematically* equal (e.g. `(x-1)(x+1)` vs `x^2 - 1`) will fail equality." That is the string-normalization ceiling — Step 6 lifts it.
2. **`m07` returns `(None, None)` layer.** The model emitted no answer; the extractor correctly refuses to guess. Overall accuracy will count this row as wrong; extracted accuracy will exclude it.
3. **`m02`'s `boxed` extraction `"(x-1)^2 + 3"` matched the gold directly after normalization** — no balanced-brace failure on the two parenthesis / brace characters. If your extractor returns `"(x-1)^2 + 3}"` with a trailing brace, the balanced-brace walker is counting parentheses as braces; verify that only `{` and `}` increment and decrement the depth counter.

---

## Step 6 — the `sympy` CAS-equivalence check

Chapter 03's CAS section: "The higher-precision route is to parse both the extracted answer and the reference into a computer-algebra representation (via `sympy.sympify` or `sympy.parse_latex`) and check `sympy.simplify(a - b) == 0`." Guard with a timeout; `sympy.simplify` can hang on adversarial input.

```python
import signal

class _Timeout(Exception):
    pass

def _alarm_handler(signum, frame):
    raise _Timeout()

def _with_timeout(fn, timeout_s):
    """Run fn() under a SIGALRM-based timeout on POSIX."""
    old = signal.signal(signal.SIGALRM, _alarm_handler)
    signal.alarm(int(timeout_s) or 1)
    try:
        return fn()
    finally:
        signal.alarm(0)
        signal.signal(signal.SIGALRM, old)

def is_cas_equivalent(pred_latex: str, gold_latex: str, timeout_s: float = 3.0) -> bool:
    """Return True if pred and gold are mathematically equal via sympy."""
    if pred_latex is None or gold_latex is None:
        return False
    def check():
        try:
            a = parse_latex(pred_latex)
            b = parse_latex(gold_latex)
        except Exception:
            return False
        try:
            return sympy.simplify(a - b) == 0
        except Exception:
            return False
    try:
        return _with_timeout(check, timeout_s)
    except _Timeout:
        return False
```

Now score MATH with the two-step rule from Chapter 03: "try string equality on normalized form first; if that fails, try `is_equivalent` (CAS). Record which of the two ruled."

```python
math_scored = []
for pid, ext, lyr, np_, ng, se in rows_math:
    if se:
        math_scored.append((pid, lyr, np_, ng, "string", True))
    elif np_ is None:
        math_scored.append((pid, lyr, np_, ng, "none", False))
    else:
        cas_ok = is_cas_equivalent(np_, ng)
        math_scored.append((pid, lyr, np_, ng, "cas" if cas_ok else "neither", cas_ok))

print(f"{'id':<5}{'layer':<14}{'pred':<24}{'gold':<24}{'ruled_by':<10}correct")
for pid, lyr, np_, ng, ruled, correct in math_scored:
    print(f"{pid:<5}{str(lyr):<14}{str(np_):<24}{str(ng):<24}{ruled:<10}{correct}")
```

**Expected output (the `m06` row is the one the CAS layer lifts):**

```
id   layer         pred                    gold                    ruled_by  correct
m01  boxed         \pm 2                   \pm 2                   string    True
m02  boxed         (x-1)^2 + 3             (x-1)^2 + 3             string    True
m03  boxed         \frac{1}{4}             \frac{1}{4}             string    True
m04  answer_is     \frac{1}{2}             \frac{1}{2}             string    True
m05  final_answer  \sqrt{2}                \sqrt{2}                string    True
m06  boxed         (x-1)(x+1)              x^2 - 1                 cas       True
m07  None          None                    \frac{3}{5}             none      False
m08  boxed         32                      32                      string   True
```

**Checkpoint — the ceiling gap.** Compute MATH's three-accuracy numbers under the *string-only* rule and under the *string-or-CAS* rule, and read the gap as Chapter 03 prescribes.

```python
total_m = len(rows_math)
primary_m = "boxed"
compliance_m = sum(1 for r in rows_math if r[2] == primary_m) / total_m

string_correct = sum(1 for r in rows_math if r[5])            # column `str_eq`
cas_correct    = sum(1 for r in math_scored if r[5])          # column `correct` after CAS pass

string_accuracy = string_correct / total_m
cas_accuracy    = cas_correct / total_m
cas_lift        = cas_accuracy - string_accuracy

print(f"MATH: n = {total_m}")
print(f"  format_compliance_rate      = {compliance_m:.3f}  (matched {primary_m!r})")
print(f"  string_normalisation_acc    = {string_accuracy:.3f}")
print(f"  string_or_CAS_acc (ceiling) = {cas_accuracy:.3f}")
print(f"  CAS_lift                    = {cas_lift:.3f}")
```

**Expected output:**

```
MATH: n = 8
  format_compliance_rate      = 0.625  (matched 'boxed')
  string_normalisation_acc    = 0.750
  string_or_CAS_acc (ceiling) = 0.875
  CAS_lift                    = 0.125
```

**Checkpoint — three properties to verify:**

1. **CAS lift is non-zero.** On this 8-row slice, one row (`m06`) is lifted by the CAS layer from wrong-under-string-equality to correct-under-CAS-equivalence. In production math evals that gap is 1–5 points on most modern models, and Chapter 03's rule is "Publish both numbers — string-normalized accuracy and CAS-equivalence accuracy — and the gap tells you how much extraction noise remains."
2. **Format compliance on MATH is 0.625 in this log because 5 of 8 rows use `\boxed{}`**, which is MATH's reference convention. In production, with a well-written system-prompt instruction, compliance typically lands at 90–95%; the majority-but-not-overwhelming compliance on this toy log is a reminder that compliance is a *property of the model and the prompt*, not a free property of the extractor.
3. **`m07` is still wrong under CAS** — because the extractor returned `None`. CAS equivalence has nothing to operate on. The CAS lift only affects rows the extractor *could* parse; rows at `None` are wrong under both the string-only and the CAS rule.

Write the one-sentence diagnostic: "On this 8-row MATH log the string-normalisation accuracy is 0.750 and the string-or-CAS accuracy is 0.875; the 0.125 CAS lift is the headroom that the string-normalisation pipeline leaves on the table — the Chapter-03 ceiling argument — and `m06`'s `(x-1)(x+1) ≡ x^2 - 1` is the row that drives it."

---

## Step 7 — the three-number report

At the bottom of your notes, write the two-benchmark summary — one row per benchmark — in the shape Chapter 03 prescribes for a math-eval report:

| Benchmark | n  | format_compliance | extracted_accuracy | overall_accuracy | string_acc / CAS_acc | notes                                                                                       |
|-----------|----|-------------------|--------------------|------------------|----------------------|----------------------------------------------------------------------------------------------|
| GSM8K     | 12 | 0.167             | 0.909              | 0.833            | n/a (integer)        | Low compliance — the `####` convention is uncommon in this log; the 0.076 extraction tax is format-not-reasoning. |
| MATH      | 8  | 0.625             | —                  | 0.750            | 0.750 / 0.875        | CAS lift 0.125 from `(x-1)(x+1) ≡ x^2 - 1`; `m07`'s `None` extraction remains wrong under both rules.             |

The table uses only numbers you already produced in Steps 3 and 6. The GSM8K "string_acc / CAS_acc" column is "n/a" because GSM8K answers are integers — there is no LaTeX expression to parse and the CAS layer adds no ceiling. On MATH the CAS layer is the whole point.

**Checkpoint:** every column is a number a reader can act on — format compliance tells you whether the prompt is doing enough work; extracted vs. overall accuracy quantifies the extraction tax; string vs. CAS accuracy quantifies the string-normalization ceiling. Reporting any one of these alone is the Chapter-03 anti-pattern.

---

## Expected output

By the end of the lab, your notes should contain:

- A working `extract_gsm8k(text)` function that correctly identifies the matching layer for each of the 12 GSM8K rows (including `None` for `g11`).
- A working `extract_math(text)` function with a balanced-brace `\boxed{}` walker that correctly identifies the matching layer for each of the 8 MATH rows (including `None` for `m07`).
- The GSM8K three-number report: format compliance 0.167, extracted accuracy 0.909, overall accuracy 0.833, extraction tax 0.076.
- The MATH ceiling report: format compliance 0.625, string accuracy 0.750, string-or-CAS accuracy 0.875, CAS lift 0.125, with `m06` as the row the CAS layer flipped.
- The two-row summary table from Step 7.
- Two one-sentence Chapter-03 diagnostics (the GSM8K extraction-tax diagnostic from Step 3 and the MATH ceiling diagnostic from Step 6).

## Follow-up

- **Exercise-02** productionises this whole workflow — ships a full `extractor.py` with `test_extractor.py` adversarial inputs, a `math_equivalence.py` CAS layer with real timeout handling against adversarial LaTeX, a `run.py` that drives GSM8K (1,319 items) and MATH (5,000 items) end-to-end against a real instruction-tuned model, a 200-item CoT rubric subsample scored per-criterion by a judge, and a report that covers per-subject MATH accuracy and the two rate patterns (right-answer-wrong-method and right-method-wrong-arithmetic).
- **Lab-03** picks up where this one stops: Chapter-03's three-number discipline is a *scorer-side* decomposition; Lab-03 moves to *RAG*, where the decomposition is across the four RAGAS metrics (faithfulness, answer relevancy, context precision, context recall) and the failure modes are not in the scorer's extraction logic but in each metric's known-to-mislead cases (omission trap, grounded-in-wrong-context, topicality-vs-correctness, `k`-sensitivity).
- **Chapter 05's "alert on composite, debug on components" rule** applies here too: the overall accuracy is the dashboard alert, but you debug on the per-layer extractor contribution and on the string-vs-CAS gap. The math-eval scorer is the whole eval, as Chapter 03 says — and that is why the three numbers plus the CAS ceiling belong on every math-eval report.
