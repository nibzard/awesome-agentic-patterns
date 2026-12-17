---
title: Multi-Model Orchestration for Complex Edits
status: emerging
authors: ["Nikola Balic (@nibzard)"]
based_on: ["Aman Sanger (Cursor)"]
category: Orchestration & Control
source: "https://www.youtube.com/watch?v=BGgsoIgbT_Y"
tags: [multi-model, code-generation, code-editing, retrieval, pipeline, complex-tasks]
summary: "Splits complex code edits across specialized models: a retrieval model gathers context, a large model writes the changes, and smaller models apply them"
signals: ["Multi-file code edits need broad context plus precise changes", "One phase needs a different model because of cost, speed, or capability, such as a small model on routine steps", "Phases can pass distilled results instead of full history"]
anti_signals: ["One model finds the context and applies the edits well in one loop", "Team cannot afford to debug a multi-stage pipeline"]
updated_at: "2026-12-16"
last_reviewed: "2026-12-12"
review_verdict: "scoped"
---

## Problem

A single large language model, even if powerful, may not be optimally suited for all sub-tasks involved in a complex operation like multi-file code editing. Tasks such as understanding broad context, generating precise code, and applying edits might benefit from specialized model capabilities.

## Solution

Employ a pipeline or orchestration of multiple AI models, each specialized for different parts of a complex task. Different models excel at different cognitive tasks—specialization beats generalization. For code editing, this could involve:

1.  A **retrieval model** to gather relevant context from the codebase.
2.  A **large, intelligent generation model** (for example, Claude 3.5 Sonnet) to understand the user's intent and generate the primary code modifications based on the retrieved context.
3.  Potentially other **custom or smaller models** to assist in applying these generated edits accurately across multiple files or performing fine-grained adjustments.

Pass only distilled conclusions between models, not full conversation histories. This reduces token costs and maintains clean phase boundaries. This approach leverages the strengths of different models in a coordinated fashion to achieve a more resilient and effective outcome for complex operations than a single model might achieve alone.

## Example

```mermaid
flowchart TD
    A[User Request: Multi-File Edit] --> B[Retrieval Model: Gather Context]
    B --> C[Main Generation Model: Generate Edits]
    C --> D[Edit Application Model: Apply Edits Across Files]
    D --> E[Edited Codebase]
```

## How to use it

**Currency (December 2026):** The split still pays when a phase needs a different model, and Cursor wrote in January 2026 that it uses the model best suited for each role rather than one universal model. In the evaluation of Cursor, semantic search over an embedding index improved response accuracy by 12.5% on average. A benchmark of 2026 (abstract only) found small open-weight models sufficient for much routine, structured tool use, so a small model can take a routine phase. Claude Opus 4.6 improved substantially on long-context retrieval, a capability that a harness of Anthropic had been built to supplement, so that model needs less help with retrieval. No page of 2026 that this review opened describes a separate model that applies edits. Sources: [Securely indexing large codebases](https://cursor.com/blog/secure-codebase-indexing) (2026-01-27); [Scaling long-running autonomous coding](https://cursor.com/blog/scaling-agents) (2026-01-14); [AgentFloor: How Far Up the tool use Ladder Can Small Open-Weight Models Go?](https://arxiv.org/abs/2605.00334) (2026-05-01); [Harness design for long-running apps](https://www.anthropic.com/engineering/harness-design-long-running-apps) (2026-03-24).

- Use this when tasks need explicit control flow between planning, execution, and fallback.
- Start with one high-volume workflow before applying it across all agent lanes.
- Define ownership for each phase so failures can be routed and recovered quickly.
- Pass only distilled conclusions between model phases, not full conversation histories.

## Trade-offs

* **Pros:** Improves coordination across multi-step workflows, reduces hidden control flow, and enables cost optimization through right-sized model selection.
* **Cons:** Adds orchestration complexity and more states to debug.

## References

- Aman Sanger (Cursor) discusses this at 0:01:34: "...when you kind of mix the intelligence of a model like 3.5 Sonnet with a few other kind of custom models we use for retrieval and then applying the edits made by this larger model, you now have the ability to do kind of multi file edits."
- [How three YC startups built their companies with Claude Code](https://claude.com/blog/building-companies-with-claude-code) - Model-specific task delegation: Opus 4.1 for research and complex planning, Sonnet 4.5 for implementation execution
- Chen, L., Zaharia, M., & Zou, J. (2023). [FrugalGPT: How to Use Large Language Models More Cheaply](https://arxiv.org/abs/2305.05176) - LLM cascading achieves cost reduction through multi-model orchestration
- Lewis, P., Perez, E., Piktus, A., et al. (2020). [Retrieval-Augmented Generation for Knowledge-Intensive NLP Tasks](https://arxiv.org/abs/2005.11401) - Separating retrieval from generation improves performance
- Related pattern: [Discrete Phase Separation](discrete-phase-separation.md) - Extends multi-model orchestration to separate conversation phases
