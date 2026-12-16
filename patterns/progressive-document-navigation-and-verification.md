---
title: "Progressive Document Navigation and Deterministic Verification"
status: proposed
authors: ["HuiYang Wu (@ryanvii)"]
based_on: ["AnchorDoc (contributor-owned implementation by @ryanvii)"]
category: "Context & Memory"
source: "https://github.com/ryanvii/AnchorDoc"
tags: [document-navigation, progressive-disclosure, verification, tables, citations]
summary: "Read a document in bounded steps, bind each claimed value to its source cell, and use the verification result to accept the claim or request more evidence."
signals: ["A claim names a metric, period and unit from a table", "A calculation depends on figures split across a statement and its notes", "The caller must see the source cell of a value before it accepts the claim"]
anti_signals: ["The task only needs a document summary", "The source has lost the headers or layout needed to identify a cell reliably", "You need a measured gain on a current frontier model: the results of the README are on DeepSeek-V4-Flash and DeepSeek-V4.1-Flash only"]
evidence_grade: low
evidence_snapshot: "One contributor-owned implementation has a reproducible wrong-year example on a synthetic filing. Independent replication of the full loop is still needed."
updated_at: "2026-12-16"
last_reviewed: "2026-12-14"
review_verdict: "scoped"
---

## Problem

An agent cites the correct page for FY2025 revenue. The cited row reads `Total revenue | 1,420 | 1,421`, with columns headed `FY2025 | FY2024`. The answer gives **1,421**. A page lookup, a row lookup and a search for the number all succeed. Accepting the claim requires checking which column supplied the value.

## Solution

1. **Map the document.** Index headings, printed page labels and table titles against physical pages. Keep the index and all later anchors tied to the same document revision.
2. **Locate candidate evidence.** Use the question's metric and period to shortlist pages. Carry the table header and any continuation or note references forward with each candidate.
3. **Read and resolve references.** Read the selected rows with their headers, units and line anchors. Follow a referenced note when the claim depends on it. Keep a visited-page set and stop at the read budget.
4. **Check the claim and act on the result.** Bind each input to a row, period, unit and printed value. Recompute a claimed calculation using those bindings and explicit conversion rules. A mismatch returns the conflicting cell. A missing input sends the agent back for a targeted read if budget remains. On exhaustion, report which part lacks evidence.

## Evidence

- **Evidence Grade:** `low`
- I own and maintain AnchorDoc, the only implementation cited for the full loop. Its synthetic filing includes both year columns on page 2. The verifier accepts 1,420 for FY2025 and flags 1,421 as belonging to FY2024. The fixture and recorded results are available together. [Sample and results](https://github.com/ryanvii/AnchorDoc/tree/v0.9.4/benchmarks/numeric-spot-check)
- FinQA provides annotated reasoning programs, and TAT-QA studies selecting table cells and text spans for arithmetic. Both inform the design of individual checks. Independent replication of the complete navigation and verification loop remains open.

## How to use it

**Currency (December 2026):** No page that this review opened tests the full loop on a current frontier model: the only measurement comes from the contributor, and it names DeepSeek-V4.1-Flash. On that model, the same agent scores 86.7% with the navigation tools and 60.0% with the full PDF in the prompt, and the repository and its Zenodo record name no independent replication. The verifier needs no model: on the synthetic filing, its recorded result marks 1,421 as a value of FY2024 and accepts 1,420 for FY2025. A test of April 2026 on Claude Opus 4.6, GPT-5.2, and three other models found table extraction up to 23 percentage points below the parsing pipeline of the company that ran the test. The pattern earns its cost when a claim must bind to one cell of a table and the caller needs that cell to accept or reject the claim. Sources: [AnchorDoc](https://github.com/ryanvii/AnchorDoc) (date not shown); [AnchorDoc: Zero-Index-Cost Long-Document Context Engineering with Falsifiable Evidence Chains](https://zenodo.org/records/24453581) (2026-11-23); [Frontier Models Are Strong But Document Parsing Is Harder](https://unstructured.io/blog/frontier-models-are-strong-but-document-parsing-is-harder) (2026-04-30).

Pass the checker a structured claim and a reference to the source document. For the example above, the input includes `row=Total revenue`, `period=FY2025`, `unit=USD millions` and `value=1421`. Return the claimed value, the observed value and the anchor together so the caller can explain the discrepancy. For a formula, check each data-bearing literal as well as each named operand. Record quote matching, input binding and arithmetic separately so the caller can tell which checks passed.

For an adjusted margin, first bind revenue and cost to the statement. If the adjustment depends on a note, retain those two bindings and request only the note.
If the note is missing, the caller can still report the stated revenue and cost, with their anchors, while leaving the adjusted margin unresolved.

## Trade-offs

Reading headers and following notes takes extra calls. It lets the agent explain a discrepancy down to a specific cell. The method depends on recovering enough of the table layout to identify that cell reliably.

### Failure modes

- **Flattened headers.** Text extraction can shift a value into the adjacent year. Preserve column geometry or read the rendered table. If the column remains ambiguous, leave the input unresolved.
- **Unsupported constants.** A formula can reproduce the proposed result using an invented input. Require evidence for every business figure and allow conventional conversion factors only in their defined operation.
- **Missing or cyclic notes.** A note may point back to the same page, or be absent from the document. Track visited references and return the outstanding dependency once the read budget is spent.
- **Alternative fix for the same failure class.** Researchers who reviewed 5,000 annual reports from 2014 through 2023 found that the overall error rate of AI fell to 9.19% when it worked from XBRL context, compared with 15.75% for HTML.

## References

- Chen et al., *FinQA: A Dataset of Numerical Reasoning over Financial Data*, EMNLP 2021. [Paper](https://aclanthology.org/2021.emnlp-main.300/)
- Zhu et al., *TAT-QA: A Question Answering Benchmark on a Hybrid of Tabular and Textual Content in Finance*, ACL-IJCNLP 2021. [Paper](https://aclanthology.org/2021.acl-long.254/)
- Related catalog entry on loading file content on demand. [Progressive Disclosure for Large Files](progressive-disclosure-large-files.md)
