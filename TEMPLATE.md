---
title: Pattern Title Here
status: proposed # One of: proposed, emerging, production, foundational
authors: ["Contributor Name (@username)"] # Repo contributors
based_on: ["Original Creator (Source)"]    # Pattern originators/inspiration
category: "Orchestration & Control | Context & Memory | Feedback Loops | Learning & Adaptation | Reliability & Eval | Security & Safety | Tool Use & Environment | UX & Collaboration | Uncategorized"
source: "URL to the primary blog post, talk, repo, or paper"
tags: [tag1, tag2, keyword3, relevant-concept]
summary: "One sentence that says what the pattern does (the solution, not the problem)"
signals: ["Condition when a developer should use this pattern", "Another concrete condition"]
anti_signals: ["Condition when this pattern is the wrong choice", "Another concrete condition"]
updated_at: "YYYY-MM-DD" # Required: date of the last content change; keeps generated data deterministic
last_reviewed: "YYYY-MM-DD" # Date of the last check of the claims against a current model; for a new pattern, the date of the pull request
# Optional evidence metadata for research-informed updates
# evidence_grade: unknown  # one of: high, medium, low, mixed, unknown
# evidence_snapshot: "1-2 high-signal findings + key uncertainty"
---

## Problem

Clearly state the problem this pattern solves. What challenge or limitation does it address? Be specific about the context where this problem occurs.

## Solution

Describe the core approach or technique this pattern uses. Include:

- Key components or roles
- How they interact
- The mechanism that solves the problem
- Inputs, outputs, and control points

If helpful, include a code snippet or pseudocode:

```pseudo
example_function() {
    // Show the pattern in action
}
```

For complex patterns, include a Mermaid diagram:

```mermaid
graph TD
    A[Component A] --> B[Component B]
    B --> C[Result]
```

## Evidence

Summarize only high-confidence findings from research. Keep this section short.

- **Evidence Grade:** `high | medium | low | mixed | unknown`
- **Most Valuable Findings:** 1-3 concise bullets
- **Unverified / Unclear:** what requires follow-up before treating as core truth

## How to use it

Provide practical guidance on when and how to implement this pattern. Include:

- Specific use cases or scenarios
- Prerequisites or requirements
- Implementation considerations

## Trade-offs

Be honest about the pros and cons:

- **Pros:** List the benefits and advantages
- **Cons:** List the drawbacks, complexity, or limitations

### Failure modes

List 2-4 concrete ways a naive implementation of this pattern breaks.
For each one, give the symptom, the cause, and the guard or fix, and keep it specific to this pattern's mechanism.

## References

- Link to original source, papers, or implementations
- Additional reading or related work
