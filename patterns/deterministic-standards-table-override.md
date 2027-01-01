---
title: Deterministic Standards Table Override
status: proposed
authors: ["Calder (Lin Luo) (@calderbuild)"]
based_on: ["QualityAgent (IEEE IRAI 2026, Lin Luo and A. Matharaarachchi)"]
category: "Reliability & Eval"
source: "https://calderbuilder.com/tools/pfmea-ap/"
tags: [determinism, compliance, lookup-table, post-processing, pfmea, guardrails]
summary: "Overrides LLM-generated values on closed standards tables with deterministic lookup code after the model extracts the input indices."
signals:
  - "An agent outputs fields governed by a published matrix, threshold table, or closed formula (for example, AIAG-VDA PFMEA Action Priority from Severity, Occurrence, and Detection)."
  - "Spot checks show fluent but incorrect LLM lookups on regulated or audit-facing fields."
anti_signals:
  - "The mapping depends on open-ended domain judgment with no closed lookup rule."
  - "Upstream input indices (such as S, O, and D scores) are unvalidated guesses where deterministic lookup would only mask bad extraction."
updated_at: "2027-01-01"
last_reviewed: "2027-01-01"
evidence_grade: "medium"
evidence_snapshot: "QualityAgent spot checks found a 66% LLM error rate on fixed AIAG-VDA Action Priority lookups; overriding the field in deterministic code reached 100% lookup accuracy, though upstream S/O/D rating validity still requires grounding or human review."
---

## Problem

When an agent pipeline generates compliance or engineering reports, language models handle unstructured descriptions well yet fail on fixed discrete tables. In the QualityAgent industrial defect pipeline (IEEE IRAI 2026), spot checks caught the LLM getting 66% of AIAG-VDA PFMEA Action Priority lookups (`High`, `Medium`, `Low`) wrong while writing fluent rationales around each wrong label.

## Solution

Split index extraction from rule evaluation so the language model never decides closed-table outputs:

1. Let the model extract structured integer indices (`Severity`, `Occurrence`, `Detection` in `1..10`) and free-text justifications grounded in retrieved standards context.
2. Run a deterministic post-processing function (`fix_deterministic_fields`) that ignores the model's prose priority label and recomputes Action Priority directly from the closed 1,000-cell AIAG-VDA 2019 matrix.
3. Log diffs between the raw model label and the deterministic value so systematic prompt or extraction drift remains auditable.

```python
S_LOWS, O_LOWS, D_LOWS = (9, 7, 4, 2, 1), (8, 6, 4, 2, 1), (7, 5, 2, 1)
AP_TABLE = (
    ("HHHH", "HHHH", "HHHM", "HMLL", "LLLL"),  # severity 9-10
    ("HHHH", "HHHM", "HMMM", "MMLL", "LLLL"),  # severity 7-8
    ("HHMM", "MMML", "MLLL", "LLLL", "LLLL"),  # severity 4-6
    ("MMLL", "LLLL", "LLLL", "LLLL", "LLLL"),  # severity 2-3
    ("LLLL", "LLLL", "LLLL", "LLLL", "LLLL"),  # severity 1
)

def band(lows, rating):
    if type(rating) is not int or not 1 <= rating <= 10:
        raise ValueError(f"rating must be an integer from 1 to 10, got {rating!r}")
    return next(i for i, low in enumerate(lows) if rating >= low)

def lookup_action_priority(s, o, d):
    return AP_TABLE[band(S_LOWS, s)][band(O_LOWS, o)][band(D_LOWS, d)]
```

## Evidence

- **Evidence Grade:** `medium`
- **Most Valuable Findings:** In QualityAgent (MVTec AD, 15 object and texture categories), moving AIAG-VDA Action Priority mapping from LLM generation into `fix_deterministic_fields` moved lookup accuracy from 34% (66% LLM error rate) to 100% by construction.
- **Unverified / Unclear:** Single-system empirical report so far; deterministic override guarantees table consistency only and does not verify whether upstream `Severity`, `Occurrence`, or `Detection` ratings are accurate on real factory logs.

## How to use it

- **Use cases:** Standards compliance tables (AIAG-VDA PFMEA Action Priority, risk matrices, tax/tariff brackets, SLA escalation tiers, medical or regulatory cutoffs) inside agent report generators.
- **Prerequisites:** Authoritative versioned table specification, strict schema validation on extracted input indices (reject out-of-range or non-integer values rather than clamping silently), and unit tests covering every cell or band boundary.
- **Implementation considerations:** Run the deterministic override after structured extraction and before final report serialization, and preserve the original model label in an audit log to monitor silent under-classification of high-risk rows.

## Trade-offs

- **Pros:** Eliminates 100% of closed-table arithmetic and lookup hallucinations at zero token cost; makes compliance fields reproducible and trivially unit-testable.
- **Cons:** Requires maintaining versioned lookup tables in code when standards change; can create false confidence if teams assume 100% table accuracy implies accurate upstream input ratings.

### Failure modes

- **Garbage-in, certified-out:** Symptom: Action Priority is table-accurate yet safety-critical defects are rated Low. Cause: upstream LLM assigned underestimated `Severity` or `Occurrence` ratings. Guard: pair the table override with standards RAG grounding and mandatory human sign-off on high-severity rows.
- **Silent clamping of malformed indices:** Symptom: out-of-range or string ratings (for example, `"High"` or `0`) quietly default to `Low`. Cause: permissive coercion in the lookup helper. Guard: fail closed with explicit validation errors when any index is not an integer in `1..10`.
- **Stale standard revision:** Symptom: deterministic outputs diverge from current audits. Cause: standard handbook updated (or FMEA-MSR applied with a DFMEA/PFMEA table). Guard: tag every output with the exact standard edition (for example, `AIAG-VDA 1st Ed. 2019`) and cover all 1,000 triples with automated tests.

## References

- Interactive 1,000-cell lookup matrix and batch CSV LLM auditor: https://calderbuilder.com/tools/pfmea-ap/
- QualityAgent (IEEE IRAI 2026) project overview: https://calderbuilder.com/projects/qualityagent/
- Empirical write-up on deterministic guardrails and LLM-as-judge failure modes: https://calderbuilder.com/blog/2026/12/06/why-clean-benchmarks-and-llm-judges-fail/
