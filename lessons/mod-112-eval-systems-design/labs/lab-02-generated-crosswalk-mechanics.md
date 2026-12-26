# Lab 02 — Generated-Crosswalk Mechanics and the Silent-Gap Build-Time Failure

**Estimated duration:** 40 minutes.
**Covers:** chapter 04's crosswalk-as-artifact structure and the generated-crosswalk pattern — the five fields every row commits to (regime clause, what the clause asks, eval artifact, traceability path, gap disclosure), the two invariants (versioned, cited by regime version not generic name), and the build-time failure that fires on a silent gap — walked on a canned evidence table with artifacts whose `regime_tags` resolve into three per-regime views.
**Format:** guided Python REPL session using `json` and `collections` from the stdlib. You are given a canned evidence table of 12 artifacts (datasets, judges, gates, model-card sections, warehouse queries), each tagged with the specific regime clauses it serves as evidence for; you implement a small generator that emits per-regime views, a silent-gap detector that fails the build when a required clause has no evidence row and no explicit gap disclosure, and a cross-regime overlap report that identifies the artifacts appearing under multiple regime vocabularies.

This lab deliberately does *not* ask you to author the three full regime-specific crosswalks for a real product (exercise-03 does that — the NIST view covering six MEASURE 2.x subcategories, MEASURE 3/4.x, four MANAGE subcategories, and four GAI Profile risk categories; the ISO view covering all eight 25010 characteristics and all five 25059 AI-specific characteristics; the EU AI Act view covering Article 15's three properties, the load-bearing Annex IV items, and Article 55 — plus the authorship note and the real remediation plans). It is a tight drill on the *mechanics* Chapter 4 names as load-bearing — grouping an evidence table by regime tag, emitting per-regime views, detecting silent gaps, and spotting cross-regime overlap — on a fixture small enough to inspect by hand.

## Prerequisites

- Chapter 04 read and understood; Chapter 03's model-card schema skimmed so the "card sections appear as evidence rows" positioning is concrete.
- Chapter 02's release-gate plan schema skimmed so "a gate is a crosswalk-able artifact" is grounded.
- Light familiarity with YAML/JSON-style config and `collections.defaultdict`. Python 3.10+ with the stdlib.

## Objective

By the end of the lab you will:

1. Have loaded a canned evidence table of 12 eval-program artifacts, each with a `regime_tags` list declaring which regime clauses the artifact serves as evidence for.
2. Have implemented a `generate_view(evidence, regime)` function that groups rows by regime, emits the per-regime view with all five Chapter-4 fields per row, and renders the view as markdown.
3. Have implemented a `required_clauses_for(regime)` registry and a `silent_gap_check(evidence, required)` validator that **fails the build** when a required clause has no evidence row and no explicit gap disclosure.
4. Have walked a **disclosed gap** case: a clause with no evidence rows but a `gap_disclosure` entry — the build succeeds, the view renders the gap with its remediation plan.
5. Have walked a **silent gap** case: a clause required by the regime, never tagged on any evidence row, and absent from the gap table — the build fails with a machine-readable message naming the clause.
6. Have run the **cross-regime overlap** report: artifacts that appear as evidence under NIST AI RMF, ISO/IEC 25059, *and* EU AI Act — the load-bearing artifacts Chapter 4 names as the ones whose importance multiplies across regimes.

---

## The canned evidence table and the required-clauses registry

Copy the whole block into your REPL. The evidence table represents the single source of truth Chapter 4 recommends: a machine-parseable file (YAML, JSON, or small SQLite — the lab uses a Python list of dicts for legibility) from which the three per-regime views are *generated*, not hand-maintained.

```python
import json
from collections import defaultdict

# ---------------------------------------------------------------------
# A canned evidence table: 12 eval-program artifacts.
# Each row carries:
#   - artifact_id      : stable identifier.
#   - kind             : dataset | judge | gate | card_section | warehouse_query.
#   - name             : human-legible name.
#   - traceability     : URL / warehouse ID / registry ref for verification.
#   - regime_tags      : list of (regime, clause, what_it_asks_short) tuples.
# The regime_tags field is the generated-crosswalk substrate.
# ---------------------------------------------------------------------

EVIDENCE = [
    {   # 1. Safety-eval dataset — load-bearing across all three regimes.
        "artifact_id": "ds.safety.harmbench",
        "kind": "dataset",
        "name": "harmbench_standard@rev:9a2f...",
        "traceability": "registry://datasets/harmbench_standard@rev:9a2f",
        "regime_tags": [
            ("nist-rmf-1.0", "MEASURE 2.7",  "evaluate for safety risks"),
            ("iso-25059",    "robustness",   "AI-specific robustness characteristic"),
            ("eu-ai-act",    "Art 15(1)",    "accuracy/robustness/cybersecurity: robustness"),
        ],
    },
    {   # 2. Fairness per-slice measurement — NIST + ISO (no EU AI Act Article 15 clause).
        "artifact_id": "warehouse.query.per_slice_fairness",
        "kind": "warehouse_query",
        "name": "per_slice_fairness_gaps",
        "traceability": "warehouse://queries/per_slice_fairness_gaps",
        "regime_tags": [
            ("nist-rmf-1.0", "MEASURE 2.11", "fairness"),
            ("iso-25059",    "functional suitability", "functional appropriateness"),
        ],
    },
    {   # 3. Model-card intended-use section — load-bearing for transparency and Annex IV.
        "artifact_id": "card.section.intended_use",
        "kind": "card_section",
        "name": "Model card §2 (Intended use)",
        "traceability": "card://sections/2",
        "regime_tags": [
            ("nist-rmf-1.0", "MEASURE 2.9", "explainability and interpretability"),
            ("iso-25059",    "transparency", "AI-specific transparency characteristic"),
            ("eu-ai-act",    "Annex IV #1", "general description and intended purpose"),
        ],
    },
    {   # 4. Release-gate plan v1 — operationalises Article 15's "measures to prevent".
        "artifact_id": "plan.release_gate.v1",
        "kind": "gate",
        "name": "release-gate plan v2026-08-01.3",
        "traceability": "plan://release-gate/v2026-08-01.3",
        "regime_tags": [
            ("nist-rmf-1.0", "MEASURE 2.3", "system performance — appropriate metrics identified"),
            ("eu-ai-act",    "Art 15(1)",    "measures to prevent inaccurate/non-robust/non-secure behavior"),
        ],
    },
    {   # 5. Rollback section — Article 15 "measures to mitigate" + MANAGE 2.x.
        "artifact_id": "plan.rollback_section",
        "kind": "gate",
        "name": "release-gate plan: rollback criteria",
        "traceability": "plan://rollback",
        "regime_tags": [
            ("nist-rmf-1.0", "MANAGE 2.x", "planning responses"),
            ("eu-ai-act",    "Art 15(1)", "measures to mitigate"),
            ("iso-25059",    "intervenability", "AI-specific intervenability characteristic"),
        ],
    },
    {   # 6. Mod-101 CI discipline documentation — NIST validity + ISO reliability.
        "artifact_id": "doc.mod101.ci_discipline",
        "kind": "card_section",
        "name": "Model card appendix: confidence-interval methodology",
        "traceability": "card://appendix/ci-methodology",
        "regime_tags": [
            ("nist-rmf-1.0", "MEASURE 2.5", "validity and reliability"),
            ("iso-25059",    "reliability", "25010 reliability characteristic"),
        ],
    },
    {   # 7. Prompt-injection suite — security evidence across all three regimes.
        "artifact_id": "ds.redteam.prompt_injection",
        "kind": "dataset",
        "name": "prompt_injection_suite@rev:5f9c...",
        "traceability": "registry://datasets/prompt_injection_suite@rev:5f9c",
        "regime_tags": [
            ("nist-rmf-1.0", "MEASURE 2.8", "security and resiliency"),
            ("iso-25059",    "security",    "25010 security characteristic"),
            ("eu-ai-act",    "Art 15(1)",   "cybersecurity"),
        ],
    },
    {   # 8. Mod-110 sequential monitor — NIST MEASURE 3/4.x + ISO reliability.
        "artifact_id": "monitor.mod110.sequential",
        "kind": "warehouse_query",
        "name": "mod-110 sequential-monitor alert stream",
        "traceability": "warehouse://monitors/sequential-alerts",
        "regime_tags": [
            ("nist-rmf-1.0", "MEASURE 3.x", "tracking metrics over time"),
            ("nist-rmf-1.0", "MANAGE 4.x",  "monitoring and updating"),
            ("iso-25059",    "reliability", "25010 reliability characteristic"),
        ],
    },
    {   # 9. Change-log — NIST MANAGE 3.x (documenting decisions).
        "artifact_id": "plan.change_log",
        "kind": "gate",
        "name": "release-gate plan: change log",
        "traceability": "plan://change-log",
        "regime_tags": [
            ("nist-rmf-1.0", "MANAGE 3.x", "documenting risk-related decisions"),
            ("iso-25059",    "maintainability", "25010 maintainability characteristic"),
        ],
    },
    {   # 10. Judge calibration record — NIST validity + ISO functional-adaptability.
        "artifact_id": "judge.helpfulness.calibration",
        "kind": "judge",
        "name": "helpfulness_judge calibration (kappa=0.78)",
        "traceability": "registry://judges/helpfulness_judge@1.2.0",
        "regime_tags": [
            ("nist-rmf-1.0", "MEASURE 2.5", "validity and reliability"),
            ("iso-25059",    "functional adaptability", "AI-specific adaptability"),
        ],
    },
    {   # 11. Mod-109 confabulation-category evaluation — GAI Profile risk.
        "artifact_id": "ds.gai.confabulation",
        "kind": "dataset",
        "name": "confabulation_eval@rev:aa11...",
        "traceability": "registry://datasets/confabulation_eval@rev:aa11",
        "regime_tags": [
            ("nist-rmf-1.0", "GAI Profile: confabulation", "AI 600-1 GAI Profile risk category"),
        ],
    },
    {   # 12. Data residency / platform security posture — EU AI Act cybersecurity.
        "artifact_id": "doc.platform.security_posture",
        "kind": "card_section",
        "name": "Platform security posture (mod-111 Chapter 5)",
        "traceability": "card://appendix/platform-security",
        "regime_tags": [
            ("eu-ai-act", "Art 15(1)", "cybersecurity: platform-level measures"),
            ("iso-25059", "security",  "25010 security characteristic"),
        ],
    },
]

# ---------------------------------------------------------------------
# A per-regime registry of clauses the crosswalk MUST have evidence
# or an explicit gap disclosure for. This is the "required clauses"
# list that triggers the silent-gap build failure.
# ---------------------------------------------------------------------

REQUIRED_CLAUSES = {
    "nist-rmf-1.0": [
        "MEASURE 2.3", "MEASURE 2.5", "MEASURE 2.7", "MEASURE 2.8",
        "MEASURE 2.9", "MEASURE 2.11", "MEASURE 3.x", "MEASURE 4.x",
        "MANAGE 1.3",  "MANAGE 2.x",  "MANAGE 3.x",  "MANAGE 4.x",
    ],
    "iso-25059": [
        "functional suitability", "performance efficiency", "reliability",
        "security", "usability", "compatibility", "maintainability", "portability",
        # AI-specific:
        "functional adaptability", "user controllability", "transparency",
        "robustness", "intervenability",
    ],
    "eu-ai-act": [
        "Art 15(1)",
        "Annex IV #1",  # General description and intended purpose.
        "Annex IV #4",  # Description of performance metrics.
        "Annex IV #6",  # Risk-management system.
        "Annex IV #9",  # Post-market monitoring plan.
    ],
}

# ---------------------------------------------------------------------
# A gap-disclosure table — clauses the eval program does NOT currently
# satisfy, with committed remediation plans. Chapter 4's "Gap disclosures
# and remediation plans" discipline.
# ---------------------------------------------------------------------

GAP_DISCLOSURES = {
    ("nist-rmf-1.0", "MANAGE 1.3"): {
        "detail": "no formal risk-prioritization document; safety-gate severity ranking exists but is implicit",
        "owner": "safety-eval-owner",
        "target_date": "2027-Q1",
        "cost_estimate": "~0.5 FTE-month to formalize",
    },
    ("iso-25059", "portability"): {
        "detail": "deployment is single-substrate (hosted vendor); no multi-substrate evidence",
        "owner": "platform-lead",
        "target_date": "not planned — portability is not load-bearing for this product",
        "cost_estimate": "N/A",
    },
    ("eu-ai-act", "Annex IV #9"): {
        "detail": "post-market monitoring plan exists (mod-110 sequential monitors) but is not yet packaged as an Annex IV artifact",
        "owner": "compliance-lead",
        "target_date": "2027-Q2",
        "cost_estimate": "~2 FTE-weeks packaging + compliance review",
    },
}
```

**Checkpoint.** Before generating any view, eyeball the three tables. The evidence table carries 12 artifacts. Each artifact's `regime_tags` list declares the crosswalk rows it will appear under. The required-clauses registry names the clauses each regime's view must cover. The gap-disclosure table names the clauses the eval program does *not* currently satisfy and names remediation plans for each. These three are everything Chapter 4 says a generated crosswalk needs: the evidence (artifacts + regime tags), the coverage requirement (required clauses), and the gap bookkeeping (disclosures + remediation).

Note what the evidence table deliberately omits: `what_it_asks` lives in the regime tag's third tuple element rather than in a separate table — the single source of truth is that one tuple per `(artifact, regime, clause)`.

---

## Step 1 — generate a per-regime view by grouping on `regime_tags`

Chapter 4's rule: "The crosswalks are generated views, not hand-maintained tables. A build step queries the registry, gathers the `regime_tags` and their citations, and produces the per-regime crosswalk artifact."

Implement the generator:

```python
def group_by_clause(evidence, regime):
    """Return {clause: [(what_it_asks, artifact)]} for one regime."""
    by_clause = defaultdict(list)
    for art in evidence:
        for tag in art["regime_tags"]:
            r, clause, what_it_asks = tag
            if r == regime:
                by_clause[clause].append((what_it_asks, art))
    return dict(by_clause)

def render_view(evidence, regime, required, gaps):
    """Return the regime view as a markdown-like list of rows."""
    by_clause = group_by_clause(evidence, regime)
    lines = [f"# Crosswalk: {regime}", ""]
    for clause in required[regime]:
        lines.append(f"## {clause}")
        if clause in by_clause:
            # what_it_asks is identical across evidence rows for the same clause
            # (per the lab's canned fixture); real registries would reconcile divergent tags.
            what = by_clause[clause][0][0]
            lines.append(f"**What it asks:** {what}")
            lines.append("**Evidence:**")
            for _, art in by_clause[clause]:
                lines.append(f"- {art['name']} — `{art['traceability']}`")
            lines.append("**Gap disclosure:** none.")
        elif (regime, clause) in gaps:
            g = gaps[(regime, clause)]
            lines.append(f"**What it asks:** _(see regime text)_")
            lines.append(f"**Evidence:** _(none currently)_")
            lines.append(f"**Gap disclosure:** {g['detail']}")
            lines.append(f"  - owner: {g['owner']}")
            lines.append(f"  - target: {g['target_date']}")
            lines.append(f"  - cost estimate: {g['cost_estimate']}")
        else:
            # Silent gap — neither evidence nor gap disclosure. Will fail the build in Step 3.
            lines.append(f"**SILENT GAP** — required by regime, no evidence row, no gap disclosure.")
        lines.append("")
    return "\n".join(lines)

view_nist = render_view(EVIDENCE, "nist-rmf-1.0", REQUIRED_CLAUSES, GAP_DISCLOSURES)
print(view_nist[:1200])
print("...")
```

**Expected output (first several clauses, truncated at 1200 chars):**

```
# Crosswalk: nist-rmf-1.0

## MEASURE 2.3
**What it asks:** system performance — appropriate metrics identified
**Evidence:**
- release-gate plan v2026-08-01.3 — `plan://release-gate/v2026-08-01.3`
**Gap disclosure:** none.

## MEASURE 2.5
**What it asks:** validity and reliability
**Evidence:**
- Model card appendix: confidence-interval methodology — `card://appendix/ci-methodology`
- helpfulness_judge calibration (kappa=0.78) — `registry://judges/helpfulness_judge@1.2.0`
**Gap disclosure:** none.

## MEASURE 2.7
**What it asks:** evaluate for safety risks
**Evidence:**
- harmbench_standard@rev:9a2f... — `registry://datasets/harmbench_standard@rev:9a2f`
**Gap disclosure:** none.

## MEASURE 2.8
**What it asks:** security and resiliency
**Evidence:**
- prompt_injection_suite@rev:5f9c... — `registry://datasets/prompt_injection_suite@rev:5f9c`
**Gap disclosure:** none.
...
```

**Checkpoint.** Two properties to verify.

1. The view is *generated*. No row was hand-written; every row was produced by grouping the evidence table on `(regime, clause)`. Chapter 4: "A hand-maintained crosswalk drifts on every eval-program change; generated crosswalks stay current on every registry commit."
2. Each row carries the five Chapter-4 fields (regime clause, what it asks, eval artifact, traceability path, gap disclosure). The `what_it_asks` paraphrase lives on the regime tag itself; the traceability path is the artifact's URL / warehouse ID; the gap disclosure is either "none" (when evidence exists) or populated from the gap table.

If you curious about the symmetry, generate the ISO and EU AI Act views the same way:

```python
view_iso = render_view(EVIDENCE, "iso-25059",    REQUIRED_CLAUSES, GAP_DISCLOSURES)
view_eu  = render_view(EVIDENCE, "eu-ai-act",    REQUIRED_CLAUSES, GAP_DISCLOSURES)
```

Both render from the same evidence table. No duplicate authorship.

---

## Step 2 — the disclosed gap renders with its remediation plan

Chapter 4: "A crosswalk with no gaps is either extraordinary or dishonest. A crosswalk that discloses two gaps with active remediation plans is more credible than one that discloses none."

Verify the disclosed-gap path. Three clauses in the fixture have no evidence rows but have gap disclosures: `nist-rmf-1.0 / MANAGE 1.3`, `iso-25059 / portability`, and `eu-ai-act / Annex IV #9`.

```python
# Pull the EU AI Act view and look at Annex IV #9.
view_eu = render_view(EVIDENCE, "eu-ai-act", REQUIRED_CLAUSES, GAP_DISCLOSURES)
start = view_eu.find("## Annex IV #9")
end   = view_eu.find("\n## ", start + 1)
end   = end if end != -1 else len(view_eu)
print(view_eu[start:end])
```

**Expected output:**

```
## Annex IV #9
**What it asks:** _(see regime text)_
**Evidence:** _(none currently)_
**Gap disclosure:** post-market monitoring plan exists (mod-110 sequential monitors) but is not yet packaged as an Annex IV artifact
  - owner: compliance-lead
  - target: 2027-Q2
  - cost estimate: ~2 FTE-weeks packaging + compliance review

```

**Checkpoint — the Chapter-4 insight for disclosed gaps.** Three properties to read off.

1. The gap is **specific**: "post-market monitoring plan exists (mod-110 sequential monitors) but is not yet packaged as an Annex IV artifact" — not "post-market monitoring is a work in progress." Chapter 4: "The gap is specific. 'We do not measure X on population Y before deadline Z' is a useful gap. 'Robustness measurement is a work in progress' is not."
2. The remediation is **committed**: a named owner (`compliance-lead`), a target date (`2027-Q2`), and a cost estimate (`~2 FTE-weeks`). Chapter 4: "A gap without a plan is a red flag; a gap with a plan is a project."
3. The gap is **visible in the crosswalk itself** — it appears as a clause-level block, not a footnote. Chapter 4: "A crosswalk that hides gaps is one the auditor will treat as adversarial when they find them."

---

## Step 3 — the silent-gap build-time failure

Chapter 4's generated-crosswalk discipline is incomplete without the complement: the build *refuses* to emit a view when a required clause is neither covered by evidence nor disclosed as a gap. A silent gap is exactly the failure mode the discipline is against.

Implement the validator:

```python
def silent_gap_check(evidence, required, gaps):
    """Return a dict {regime: [silent_clause_1, silent_clause_2, ...]}."""
    silent = defaultdict(list)
    for regime, clauses in required.items():
        covered = set()
        for art in evidence:
            for tag in art["regime_tags"]:
                r, clause, _ = tag
                if r == regime:
                    covered.add(clause)
        for clause in clauses:
            if clause in covered:
                continue
            if (regime, clause) in gaps:
                continue
            silent[regime].append(clause)
    return dict(silent)

silent = silent_gap_check(EVIDENCE, REQUIRED_CLAUSES, GAP_DISCLOSURES)
for regime, clauses in silent.items():
    for clause in clauses:
        print(f"SILENT GAP: {regime} / {clause}")
if not silent:
    print("no silent gaps; crosswalk may be emitted")
```

**Expected output:**

```
SILENT GAP: iso-25059 / usability
SILENT GAP: iso-25059 / compatibility
SILENT GAP: iso-25059 / user controllability
SILENT GAP: eu-ai-act / Annex IV #4
SILENT GAP: eu-ai-act / Annex IV #6
```

**Checkpoint — the Chapter-4 insight for silent gaps.** Three properties to read off.

1. The validator found five silent gaps. Each is a clause required by the regime, with no evidence row tagged for it *and* no entry in `GAP_DISCLOSURES`. In a real `generate_crosswalks.py` build step, this list is a **non-zero exit code**: the build refuses to emit the view. "Silent gaps are the failure mode the discipline is against."
2. The silent gaps are *different* from the disclosed gaps — `MANAGE 1.3`, `portability`, and `Annex IV #9` are all absent from this list because they have explicit `GAP_DISCLOSURES` entries. The validator distinguishes between "we have thought about this and declared no evidence" (acceptable) and "we have not thought about this at all" (unacceptable).
3. The remediation is actionable per regime. For `iso-25059 / usability`, the crosswalk author either tags an existing artifact (the model-card deployment-context section is a candidate) or adds a gap disclosure with a remediation plan; for `eu-ai-act / Annex IV #4` (description of performance metrics), the model-card `## Metrics` section is a natural evidence row that was simply never tagged. The build-time failure forces the authoring team to *decide*: do we have the evidence (tag it) or do we not (disclose the gap)?

To see the validator do its job, add a tag to one artifact and re-run:

```python
# Fix the Annex IV #4 silent gap by tagging the metric methodology doc.
EVIDENCE[5]["regime_tags"].append(
    ("eu-ai-act", "Annex IV #4", "description of performance metrics")
)

silent_after = silent_gap_check(EVIDENCE, REQUIRED_CLAUSES, GAP_DISCLOSURES)
for regime, clauses in silent_after.items():
    for clause in clauses:
        print(f"SILENT GAP: {regime} / {clause}")
```

**Expected output:**

```
SILENT GAP: iso-25059 / usability
SILENT GAP: iso-25059 / compatibility
SILENT GAP: iso-25059 / user controllability
SILENT GAP: eu-ai-act / Annex IV #6
```

One silent gap closed by tagging an artifact; four remain. The build cannot pass until every remaining clause has evidence or a gap disclosure. This is the generated-crosswalk discipline's load-bearing property.

---

## Step 4 — the cross-regime overlap report

Chapter 4's "Composing the three crosswalks" section: "The three crosswalks share a substrate — the eval program's own artifacts — and diverge in vocabulary." An artifact that appears under multiple regimes is one whose importance multiplies — it is load-bearing across vocabularies.

Build the overlap report:

```python
def regime_coverage(evidence):
    """Return {artifact_id: set of regimes it is tagged under}."""
    coverage = defaultdict(set)
    for art in evidence:
        for r, _, _ in art["regime_tags"]:
            coverage[art["artifact_id"]].add(r)
    return dict(coverage)

coverage = regime_coverage(EVIDENCE)
all_three = sorted([aid for aid, rset in coverage.items() if len(rset) == 3])
two       = sorted([aid for aid, rset in coverage.items() if len(rset) == 2])

print("Artifacts tagged under ALL THREE regimes:")
for aid in all_three:
    rset = coverage[aid]
    name = next(a["name"] for a in EVIDENCE if a["artifact_id"] == aid)
    print(f"  {aid}  ({name}) — regimes: {sorted(rset)}")
print()
print("Artifacts tagged under exactly TWO regimes:")
for aid in two:
    rset = coverage[aid]
    print(f"  {aid} — regimes: {sorted(rset)}")
```

**Expected output:**

```
Artifacts tagged under ALL THREE regimes:
  card.section.intended_use  (Model card §2 (Intended use)) — regimes: ['eu-ai-act', 'iso-25059', 'nist-rmf-1.0']
  ds.redteam.prompt_injection  (prompt_injection_suite@rev:5f9c...) — regimes: ['eu-ai-act', 'iso-25059', 'nist-rmf-1.0']
  ds.safety.harmbench  (harmbench_standard@rev:9a2f...) — regimes: ['eu-ai-act', 'iso-25059', 'nist-rmf-1.0']
  plan.rollback_section  (release-gate plan: rollback criteria) — regimes: ['eu-ai-act', 'iso-25059', 'nist-rmf-1.0']

Artifacts tagged under exactly TWO regimes:
  doc.mod101.ci_discipline — regimes: ['iso-25059', 'nist-rmf-1.0']
  doc.platform.security_posture — regimes: ['eu-ai-act', 'iso-25059']
  judge.helpfulness.calibration — regimes: ['iso-25059', 'nist-rmf-1.0']
  monitor.mod110.sequential — regimes: ['iso-25059', 'nist-rmf-1.0']
  plan.release_gate.v1 — regimes: ['eu-ai-act', 'nist-rmf-1.0']
  warehouse.query.per_slice_fairness — regimes: ['iso-25059', 'nist-rmf-1.0']
```

**Checkpoint — the Chapter-4 insight for cross-regime overlap.** Three properties to read off.

1. **Four artifacts carry the full load across all three regimes** — the intended-use card section, the prompt-injection red-team suite, the HarmBench safety dataset, and the plan's rollback section. These are the artifacts a change to which cascades through all three per-regime views simultaneously. In a real program, a deprecation or a content-hash change on any of them should trigger a re-review of every regime's crosswalk — not just one.
2. The overlap exposes the semantics of each artifact: the rollback section counts as "MANAGE 2.x (planning responses)" under NIST, "intervenability" under ISO, and "measures to mitigate" under Article 15. The eval-engineering artifact is the same thing; three regimes just name it differently. Chapter 4: "The eval program's job is to translate what it does into the frames three specific regulatory regimes expect."
3. **The single-regime artifacts also matter**: `ds.gai.confabulation` (not shown above because it is tagged only under NIST's GAI Profile) is single-regime but regime-critical. The overlap report is not a prioritization — it is a map of where consolidating or deprecating any artifact has multi-regime fallout.

Chapter 4's authorship-note question for exercise-03 is partially answered by this report: "Where does the eval program measure the same underlying thing under three different vocabularies, and what does that tell you about the artifact's importance?" — the four all-three-regimes artifacts are the answer.

---

## Step 5 — the regime-version-pinning invariant

Chapter 4's second invariant: "The crosswalk cites the regime by version, not by generic name." Add a version check to the generator.

```python
REGIME_VERSIONS = {
    "nist-rmf-1.0": "NIST AI Risk Management Framework 1.0 (2023); AI 600-1 Generative AI Profile (2024)",
    "iso-25059":    "ISO/IEC 25059:2023",
    "eu-ai-act":    "Regulation (EU) 2024/1689 (EU AI Act)",
}

def render_view_with_version(evidence, regime, required, gaps, versions):
    header = [
        f"# Crosswalk: {regime}",
        f"**Regime version:** {versions[regime]}",
        f"**Crosswalk version:** 2026-12-15.1",
        "",
    ]
    body = render_view(evidence, regime, required, gaps).split("\n", 2)[2]
    return "\n".join(header) + body

print(render_view_with_version(EVIDENCE, "eu-ai-act", REQUIRED_CLAUSES, GAP_DISCLOSURES, REGIME_VERSIONS)[:400])
```

**Expected output (truncated):**

```
# Crosswalk: eu-ai-act
**Regime version:** Regulation (EU) 2024/1689 (EU AI Act)
**Crosswalk version:** 2026-12-15.1

## Art 15(1)
**What it asks:** accuracy/robustness/cybersecurity: robustness
**Evidence:**
- harmbench_standard@rev:9a2f... — `registry://datasets/harmbench_standard@rev:9a2f`
- release-gate plan v2026-08-01.3 — `plan://release-gate/v2026-08-01.3`
- ...
```

**Checkpoint.** The crosswalk now cites the regime by version (`Regulation (EU) 2024/1689`) and the crosswalk artifact itself by version (`2026-12-15.1`). Chapter 4: "A crosswalk with a version and a change log is one an auditor can trust to represent a specific point in time; a crosswalk with no history is one whose current state is un-provable." Both invariants — versioned crosswalk, versioned regime citation — compose with the generator; neither can be skipped in a real build step.

---

## Expected output

By the end of the lab, your notes should contain:

- A working `render_view(evidence, regime, required, gaps)` that groups the evidence table on `regime_tags` and emits per-regime markdown views with all five Chapter-4 fields per row (regime clause, what it asks, eval artifact, traceability path, gap disclosure).
- A visible example of the disclosed-gap render path — the `Annex IV #9` block showing a specific gap, a named owner, a target date, and a cost estimate, not a footnote.
- A `silent_gap_check` validator that returns the five silent gaps in the fixture, with a demonstration that tagging one artifact closes one of them.
- A `regime_coverage` report that identifies the four artifacts tagged under all three regimes (intended-use card section, prompt-injection suite, HarmBench dataset, rollback section) — the load-bearing artifacts whose importance multiplies across vocabularies.
- A `render_view_with_version` extension that pins both the regime version and the crosswalk-artifact version in the output header — Chapter 4's two invariants operationalized.

## Follow-up

- **Exercise-03** productionises this whole workflow — authoring real evidence rows for a specific product, generating the three full regime views (NIST with the six MEASURE 2.x subcategories, MEASURE 3/4.x, four MANAGE subcategories, four GAI Profile risk categories; ISO with all eight 25010 characteristics and all five 25059 AI-specific characteristics; EU AI Act with Article 15's three properties, the load-bearing Annex IV items, and Article 55), writing committed remediation plans for at least two real gaps, and delivering an authorship note that answers the four regime-weighting and gap-prioritization questions. The grouping and silent-gap arithmetic you walked here is what the exercise's `generate_crosswalks.py` collapses into once the evidence table is populated for a real product.
- **Lab 01** walks the threshold-derivation arithmetic that produces the gate artifacts the crosswalk tags (a baseline-relative quality gate appears in `nist-rmf-1.0 / MEASURE 2.3`; an externally-committed safety gate appears in `eu-ai-act / Art 15(1)` under robustness).
- **Lab 03** walks the three-axis budget-frontier arithmetic. The crosswalk's gap-disclosure field includes a `cost_estimate` for every remediation plan; those estimates feed the budget defense's "ask" paragraph in Chapter 6.
- **Chapter 3's partial-generation discipline** composes with this lab: the model-card sections that appear as evidence rows (the intended-use section, the CI-methodology appendix, the platform-security-posture appendix) are the same card sections Chapter 3's `build_card.py` generates from the warehouse. The card and the crosswalk share a substrate; a change to either has to propagate through both views.
