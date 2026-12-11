# Lab 03 — Benjamini–Hochberg Correction and the Four-Question Protocol

**Estimated duration:** 60 minutes.
**Covers:** chapter 06 (BH FDR control) and chapter 07 (reading eval reports critically).
**Format:** guided walkthrough on a single supplied 15-slice p-value table and a short fictional report excerpt. You apply BH by hand, verify against `statsmodels`, then work the chapter-07 four-question protocol against the excerpt.

## Prerequisites

- Chapter 06 and chapter 07 read and understood.
- Python 3.10+ with `statsmodels` installed.
- Labs 01 and 02 completed (you need to know how to read a paired CI and a Wilson interval).

## Objective

By the end of the lab you will:

1. Have applied the Benjamini–Hochberg procedure to a 15-slice p-value table by hand and reproduced the result with `statsmodels.stats.multitest.multipletests`.
2. Have computed the Bonferroni threshold for contrast and seen why BH retains more power at the same `α`.
3. Have identified which numbers in the supplied report excerpt belong in the family (should be corrected) and which do not (should be reported as-is).
4. Have applied the chapter-07 four-question protocol to one specific claim in the excerpt.

This lab is a guided tour of the BH mechanics and the corrected-vs-not decision. Exercise-04 asks you to build the whole pipeline — pre-analysis plan, real/synthetic data, corrected report, Bonferroni comparison, descriptive-stat section — on your own data. This lab works a smaller supplied case so you can inspect each decision closely.

## The supplied slice p-values

A fictional `v4.1` model update is compared against `v4.0` on a 15-language helpfulness benchmark. Each slice uses a paired test (McNemar exact on binary pass/fail per prompt); raw p-values are given.

| slice | raw p |
|---|---:|
| en-US | 0.0008 |
| es-ES | 0.0041 |
| de-DE | 0.0070 |
| fr-FR | 0.0120 |
| pt-BR | 0.0180 |
| it-IT | 0.0220 |
| zh-CN | 0.0310 |
| ja-JP | 0.0450 |
| ko-KR | 0.0600 |
| ar-EG | 0.0700 |
| hi-IN | 0.0900 |
| tr-TR | 0.1200 |
| ru-RU | 0.1800 |
| pl-PL | 0.2400 |
| vi-VN | 0.3900 |

`m = 15`. Target `q = 0.05`.

---

## Step 1 — BH by hand

Chapter 06's procedure:

1. Sort ascending (already done).
2. Compute each rank's threshold `(k / m) · q`.
3. Find the largest `k` with `p_(k) ≤ (k/m)·q`.
4. Reject all hypotheses with p-value `≤ p_(k)`.

Fill in the table, then find the largest surviving `k`:

| k | slice | raw p | (k/15)·0.05 | p ≤ threshold? |
|---:|---|---:|---:|---|
| 1 | en-US | 0.0008 | 0.00333 | **YES** |
| 2 | es-ES | 0.0041 | 0.00667 | **YES** |
| 3 | de-DE | 0.0070 | 0.01000 | **YES** |
| 4 | fr-FR | 0.0120 | 0.01333 | **YES** |
| 5 | pt-BR | 0.0180 | 0.01667 | NO |
| 6 | it-IT | 0.0220 | 0.02000 | NO |
| 7 | zh-CN | 0.0310 | 0.02333 | NO |
| 8 | ja-JP | 0.0450 | 0.02667 | NO |
| ... | ... | ... | ... | ... |

The largest `k` with `p_(k) ≤ (k/15) · 0.05` is `k = 4` (`0.0120 ≤ 0.01333`). BH rejects all hypotheses with `p ≤ 0.0120`.

**Survivors (BH at q = 0.05):** `en-US, es-ES, de-DE, fr-FR`.

**Checkpoint:** verify the three negative verdicts at `k = 5, 6, 7` by re-reading chapter 06's rule. The rule is "largest `k` such that `p_(k) ≤ (k/m)·q`," not "every `k` where the inequality holds." Hypotheses after the largest surviving `k` are rejected only if their raw p is `≤ p_(k)`, i.e. they share or beat the surviving threshold. In this table, no slice beyond rank 4 satisfies that.

---

## Step 2 — verify with `statsmodels`

In the REPL:

```python
import numpy as np
from statsmodels.stats.multitest import multipletests

pvals = np.array([0.0008, 0.0041, 0.0070, 0.0120, 0.0180,
                  0.0220, 0.0310, 0.0450, 0.0600, 0.0700,
                  0.0900, 0.1200, 0.1800, 0.2400, 0.3900])
labels = ["en-US", "es-ES", "de-DE", "fr-FR", "pt-BR",
          "it-IT", "zh-CN", "ja-JP", "ko-KR", "ar-EG",
          "hi-IN", "tr-TR", "ru-RU", "pl-PL", "vi-VN"]
reject, p_adj, _, _ = multipletests(pvals, alpha=0.05, method="fdr_bh")
for L, p, pa, r in zip(labels, pvals, p_adj, reject):
    print(f"{L:6s}  raw_p={p:.4f}  adj_p={pa:.4f}  survives={r}")
```

**Expected output (adjusted p-values to 4 decimals):**

```
en-US   raw_p=0.0008  adj_p=0.0120  survives=True
es-ES   raw_p=0.0041  adj_p=0.0308  survives=True
de-DE   raw_p=0.0070  adj_p=0.0350  survives=True
fr-FR   raw_p=0.0120  adj_p=0.0450  survives=True
pt-BR   raw_p=0.0180  adj_p=0.0540  survives=False
it-IT   raw_p=0.0220  adj_p=0.0550  survives=False
zh-CN   raw_p=0.0310  adj_p=0.0664  survives=False
ja-JP   raw_p=0.0450  adj_p=0.0844  survives=False
ko-KR   raw_p=0.0600  adj_p=0.1000  survives=False
ar-EG   raw_p=0.0700  adj_p=0.1050  survives=False
hi-IN   raw_p=0.0900  adj_p=0.1227  survives=False
tr-TR   raw_p=0.1200  adj_p=0.1500  survives=False
ru-RU   raw_p=0.1800  adj_p=0.2077  survives=False
pl-PL   raw_p=0.2400  adj_p=0.2571  survives=False
vi-VN   raw_p=0.3900  adj_p=0.3900  survives=False
```

**Checkpoint:** confirm your by-hand survivor set (`en-US, es-ES, de-DE, fr-FR`) matches the `True` rows. If it doesn't, re-check which rank is the largest surviving `k` — the standard off-by-one error is picking the first `k` where the inequality fails and taking everything below *that* rank; the correct answer is the last `k` where the inequality *holds*.

Also note the adjusted-p-value formula — `p_adj_(k) = min_{j ≥ k} (m · p_(j) / j)` — contains a monotonicity (running-min) step. In this specific table the raw p-values are spread enough that the running-min is a no-op, but on a table with a reversal (e.g. rank-5 p-value yielding a smaller `m·p/j` than rank-4) the running-min changes the answer. Chapter 06 flags this as a common hand-implementation trip-up; prefer the library.

---

## Step 3 — Bonferroni for contrast

At Bonferroni, reject if `raw_p ≤ α/m = 0.05 / 15 ≈ 0.00333`.

Only one slice survives: `en-US (0.0008)`. BH recovered four survivors where Bonferroni recovered one — that is the power gain chapter 06 promised. You pay for it with a weaker guarantee (FDR ≤ 5%, not FWER ≤ 5%), which for exploratory slice reporting is the right trade.

**Checkpoint:** if the report were feeding a regulatory claim ("this model is better in every market we list"), which correction would be more appropriate? Why? The chapter-06 answer is Bonferroni / FWER, because a single false "better" claim has outsized cost. For an internal "where does the model improve" exploratory table, BH is the standard choice.

---

## The report excerpt

Now read this fictional model-card excerpt, which is the kind of text chapter 07 trains you to critique:

> **v4.1 Release Notes — Helpfulness Benchmark**
>
> On our internal `helpfulness-v3` benchmark (15 languages, 200 paired prompts per language, `n = 3000` total), the new release `v4.1` beats `v4.0` on 11 of 15 languages. Per-language paired win-rates are shown in the appendix. Overall win rate: 56.3% (unadjusted 95% CI `[0.545, 0.581]`, Wilson). Median latency improved from 184 ms to 169 ms. Judge: GPT-4o with the standard pairwise rubric; swap-and-average not applied this release. We recommend promoting `v4.1`.

Read it once, then work steps 4 and 5.

---

## Step 4 — the "corrected vs not corrected" decision

For each number in the excerpt, mark it `family` (belongs to the slice/metric family, should be corrected), `primary` (the pre-registered primary hypothesis, reported separately), `descriptive` (not a test, no correction), or `n/a` (not a number).

| Element | Category | Why |
|---|---|---|
| Per-language p-values across 15 slices | **family** | Chapter 06 lists "reporting slice-by-slice significance across a fixed set of pre-registered slices" as the canonical BH case. `m = 15`. |
| Overall win rate 56.3% with Wilson CI | **primary** | This is the single decision-relevant question ("does v4.1 beat v4.0 overall"). One test. Chapter 06 is explicit: do not fold it into the slice family. |
| "beats on 11 of 15 languages" | **family** (indirectly) | This is the same 15 slice tests re-framed as a count. Chapter 07 §"reading protocol" Step 4 and chapter 06 §"garden of forking paths" both flag this: slice counts without BH are directional noise under the global null. Run the BH analysis you did in step 1; report the survivor count. |
| Median latency improvement 184 → 169 ms | **descriptive** | Latency is reported for context, not tested. Chapter 06 is explicit: "do not apply FDR to descriptive summaries; a 'CI' on latency is fine, an 'adjusted p-value' is a category error." |

**Checkpoint:** before moving on, convince yourself in one sentence why the overall win rate is *not* in the slice family. A good sentence names "the overall metric is a pre-registered primary hypothesis answering a single decision question; the slice family answers *where* the improvement lives." They are separate questions, separately reported.

---

## Step 5 — the chapter-07 four-question protocol

Apply the four questions (validity, sampling, power, contamination) to the headline claim "v4.1 beats v4.0 with 56.3% overall win rate." Write one short bullet for each.

### 1. Validity

- Construct: the construct is "helpfulness." The operationalization is "GPT-4o preference on `helpfulness-v3`." Per chapter 02, the top two construct-irrelevant-variance channels for LLM-judge comparisons are **length bias** (judge rewards longer answers) and **position bias** (A always shown first). The excerpt explicitly notes that swap-and-average was **not** applied — this release has an uncontrolled position-bias channel. That is a load-bearing validity concern; flag it in review.
- Rubric: the excerpt says "standard pairwise rubric" without pointing to a frozen prompt version. Chapter 02's rubric-ambiguity threat applies.

### 2. Sampling

- The excerpt is silent on where the 3000 prompts came from. Internal eval set? User traffic? Hand-curated? That is a chapter-07 checklist item (#2) that is not satisfied. In the memo, ask the author for the sampling frame.
- Per-language counts are `200 per language`. That is enough for a moderately-sensitive paired test in each language (chapter-05 MDE table gives ~`±0.10` at `b + c = 200`). Not a red flag on its own, but see the power check below.

### 3. Statistical power

- Overall: 56.3% on `n = 3000` with a paired bootstrap would give a CI well-separated from 0.50 — the headline is well-powered. Good.
- Per language (`n = 200`): the real effective sample size is the discordant count `b + c`, not 200. Without knowing the agreement rate, you cannot evaluate power. If agreement is ~80% (typical for good models), `b + c ≈ 40` per language, and from chapter 05's MDE table that is only powered to detect `±0.22` effects. The report should quote `b + c` per slice; most reports don't. Ask.

### 4. Contamination

- Internal helpfulness benchmark, so public-benchmark contamination is not the first concern. The subtler question: did `helpfulness-v3` include prompts from publicly-available datasets (e.g. LMSYS Chatbot Arena logs, Anthropic HHH) that the models or the judge trained on? The excerpt is silent. Chapter 07 §"reading protocol for judge-based reports" calls this out — ask.

**Checkpoint:** compare your four bullets against the 12-item checklist in chapter 07. For each `no` you discovered (prompt template not pinned, swap-and-average off, sampling frame undocumented, per-slice `b + c` not given, judge-training-set contamination not addressed), note the specific checklist item number it hits.

---

## Expected output

By the end of the lab, your notes should contain:

- The BH survivor set (`en-US, es-ES, de-DE, fr-FR`) with a working-through showing how you picked `k = 4`.
- Matching `statsmodels` output.
- A Bonferroni contrast with one survivor (`en-US`) and a one-sentence note on when FWER wins over FDR.
- A four-row categorization of the report excerpt's numbers (family / primary / descriptive).
- Four short bullets applying the chapter-07 protocol to the headline claim.

## Follow-up

- Exercise-04 asks you to build the whole FDR pipeline — pre-analysis plan, real or synthetic multi-slice data, corrected report, and the descriptive-stat section — on your own dataset. This lab's BH worked example is the computational core you will reuse.
- Exercise-05 asks you to apply the full chapter-07 protocol to a real published eval report (model card, system card, or benchmark paper). The five-step "corrected vs not" habit you just practiced is directly reusable there.
