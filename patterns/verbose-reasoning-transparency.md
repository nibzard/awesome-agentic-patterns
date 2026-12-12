---
title: Verbose Reasoning Transparency
status: production
authors: ["Nikola Balic (@nibzard)"]
based_on: ["Boris Cherny (via Claude Code)"]
category: UX & Collaboration
source: "https://www.nibzard.com/claude-code"
tags: [explainability, debugging, transparency, agent reasoning, verbose mode, introspection]
summary: "Lets users open a verbose view on demand that shows the agent's interpretation, tool choices, intermediate steps, and raw tool outputs"
signals: ["Users must debug unexpected agent output", "Users need to learn how to prompt the agent better", "High-stakes tasks where users must know why the agent acted"]
anti_signals: ["Verbose output would expose sensitive system prompts or credentials", "Token overhead is not acceptable"]
related: ["chain-of-thought-monitoring-interruption", "reasoning-token-firewall", "llm-observability", "abstracted-code-representation-for-review"]
updated_at: "2026-12-10"
last_reviewed: "2026-12-10"
review_verdict: "changed"
---

## Problem

AI agents, especially those using complex models or multiple tools, can sometimes behave like "black boxes." Users may not understand why an agent made a particular decision, chose a specific tool, or generated a certain output. This lack of transparency can hinder debugging, trust, and the ability to effectively guide the agent.

## Solution

Implement a feature that allows users to inspect the agent's internal "thought process" or reasoning steps on demand. In Claude Code, `Ctrl+O` toggles the transcript viewer, which shows detailed tool usage and execution per assistant message; the `--verbose` flag (and the matching `verbose` setting) raises output detail for a session.

When activated, the verbose output might reveal:

-   The agent's interpretation of the user's prompt.
-   Alternative actions or tools it considered.
-   The specific tool(s) it selected and why (if available).
-   Intermediate steps or sub-tasks it performed.
-   Confidence scores or internal states, where a harness exposes them (Claude Code does not).
-   Raw outputs from tools before they are processed or summarized.

This transparency helps users understand the agent's decision-making process, identify issues if the agent is stuck or producing incorrect results, and learn how to prompt more effectively.

**Faithfulness caveat:** displayed reasoning is not guaranteed to be what actually drove the answer. Anthropic finds that reasoning models often do not verbalize their real reasoning ([Reasoning Models Don't Always Say What They Think](https://arxiv.org/abs/2505.05410)), and OpenAI reports that models under monitoring can learn to obfuscate ([arXiv:2503.11926](https://arxiv.org/abs/2503.11926)). Use verbose views to debug behavior; do not treat them as proof of the model's intent.

**Distinct from** [Chain-of-Thought Monitoring & Interruption](chain-of-thought-monitoring-interruption.md), which watches the reasoning stream continuously for safety: this pattern is a human opening the view on demand to debug or learn.

## Example (transparency activation)

```mermaid
sequenceDiagram
    participant User
    participant Agent
    participant UI as Interface

    User->>Agent: Complex task request
    Agent->>Agent: Process internally
    Agent-->>User: Standard output

    User->>UI: Ctrl+O (transcript viewer)
    UI->>Agent: Request verbose details
    Agent-->>UI: Internal reasoning steps
    Agent-->>UI: Tool selection rationale
    Agent-->>UI: Raw tool outputs
    UI-->>User: Detailed transparency view
```

## How to use it

**Currency (December 2026):** The view on demand still holds: `Ctrl+O` in Claude Code shows detailed tool usage and execution, but what it can show of the reasoning changed. On Claude Opus 5.5, the thinking field is empty at the default and holds a summary when you set `thinking.display` to `"summarized"`; the vendor says to treat it "as display text only". A third-party report of June 2026 says that the thinking output of Claude Code "isn't the raw chain-of-thought reasoning". A prompt that pushes the model to reproduce its reasoning in the response text can be declined. Anthropic says: "You can still ask for a short explanation of the answer or a summary of the actions". Sources: [Interactive mode](https://code.claude.com/docs/en/interactive-mode) (date not shown); [All settings](https://code.claude.com/docs/en/settings-reference) (date not shown); [Prompting Claude Opus 5.5](https://platform.claude.com/docs/en/build-with-claude/prompt-engineering/prompting-claude-opus-5-5) (date not shown); [Claude Opus 5.5 migration guide](https://platform.claude.com/docs/en/models/opus-5-5/migration-guide) (date not shown); [Claude Code's Extended Thinking Is a Summary - What That Means for You](https://www.developersdigest.tech/blog/claude-code-extended-thinking-summary) (2026-06-22, updated 2026-10-18).

- Debugging agents that produce incorrect or unexpected outputs: read the tool calls and their full input and output in the transcript view.
- Learning how to prompt more effectively: read the steps that the agent took and its answer. Do not build a lesson on the reasoning text: on Claude Opus 5.5, it is a summary or is empty.
- Building trust in high-stakes scenarios: ask the agent for a short explanation of the answer or a summary of its actions. Do not ask it to write its reasoning in the response, because Claude Opus 5.5 can decline that request.
- Building your own view with the Claude API (application programming interface): set `thinking.display` to `"summarized"` to get readable summaries. The default, `"omitted"`, returns an empty thinking field.
- Complementing human-in-the-loop approval workflows with transparency.

## Trade-offs

* **Pros:** Enables debugging of unexpected agent behavior, supports prompt engineering, and builds trust through explainability.
* **Cons:** Requires careful handling of sensitive information (system prompts, credentials); displayed reasoning can be unfaithful to the model's actual computation (see the caveat above), so it can mislead as well as explain.

## References

-   [Claude Code interactive mode](https://code.claude.com/docs/en/interactive-mode) — `Ctrl+O` toggles the transcript viewer (detailed tool usage and execution); `Ctrl+R` is reverse command history search.
-   [Reasoning Models Don't Always Say What They Think](https://arxiv.org/abs/2505.05410) — Anthropic (2025): displayed chain of thought often omits the real reasoning.
-   [Monitoring Reasoning Models for Misbehavior and the Risks of Promoting Obfuscation](https://arxiv.org/abs/2503.11926) — OpenAI (2025): monitoring reasoning can reward obfuscation.
-   Wei et al. (2022). "Chain-of-Thought Prompting Elicits Reasoning in Large Language Models." *NeurIPS*. https://arxiv.org/abs/2201.11903
-   Mohseni, S., Zarei, N., & Ragan, E. D. (2021). "A Multidisciplinary Survey and Framework for Design and Evaluation of Explainable AI Systems." *ACM TiiS*, [arXiv:1811.11839](https://arxiv.org/abs/1811.11839)

[Source](https://www.nibzard.com/claude-code)
