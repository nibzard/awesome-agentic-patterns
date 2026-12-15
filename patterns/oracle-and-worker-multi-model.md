---
title: Oracle and Worker Multi-Model Approach
status: emerging
authors: ["Nikola Balic (@nibzard)"]
based_on: ["Quinn Slack and Thorsten Ball (Amp, 'Raising an Agent' S1E7)"]
category: Orchestration & Control
source: "https://youtu.be/hAEmt-FMyHA?si=6iKcGnTavdQlQKUZ"
tags: [multi-model, cost-optimization, strategic-reasoning, architecture]
summary: "Uses a fast, low-cost worker model for most tool use and code generation, and lets it consult an expensive oracle model at key moments, such as when it is stuck or before it declares a task done"
signals: ["Frontier models are too expensive for all routine work", "Coding tasks include complex debugging or architecture decisions", "Worker can detect when its approach is failing", "The worker model is strong enough to know when to escalate"]
anti_signals: ["Tasks are routine and the worker model handles them alone", "Latency from model switching is not acceptable"]
updated_at: "2026-12-14"
last_reviewed: "2026-12-12"
review_verdict: "changed"
---

## Problem

Relying on a single AI model creates a trade-off between capability and cost. High-performance models are expensive for routine tasks, while cost-effective models may lack the reasoning power for complex problems.

## Solution

Implement a two-tier system with specialized roles:

- **The Worker:** A fast, capable, and cost-effective model that handles bulk tool use and code generation
- **The Oracle:** A powerful, expensive model reserved for high-level reasoning, architectural planning, and debugging complex issues (Amp's implementation, as described in 2025 coverage, consulted OpenAI o3)

The Worker can explicitly request Oracle consultation when stuck or needing better strategy. The Oracle reviews the Worker's approach and suggests course corrections without polluting the main agent's context.

```mermaid
graph TD
    A[User Request] --> B[Worker Agent]
    B --> C{Need Oracle?}
    C -->|Yes| D[Oracle Consultation]
    C -->|No| E[Direct Execution]
    D --> F[Strategic Guidance]
    F --> G[Worker Implements]
    G --> H[Task Complete]
    E --> H
```

## Evidence

- **Evidence Grade:** `medium`
- **Most Valuable Findings:** Used in production by Amp, whose oracle subagent combines multiple LLMs (S1E7 of the "Raising an Agent" podcast); academic foundation from model cascading research (FrugalGPT: up to 98% cost reduction with quality parity)
- **Unverified:** Amp has not published a cost-reduction figure for the oracle/worker split; optimal Oracle invocation thresholds remain application-specific

## How to use it

**Currency (December 2026):** Claude Code now has the mechanism as a tool of the platform. Its experimental advisor tool lets the main model consult a stronger model at key moments, such as before it commits to an approach or before it declares a task complete. In Claude Code, the model decides when it calls the advisor, and no setting can cap or force the calls. Anthropic and OpenRouter run the advisor as a server tool, and the advisor of Anthropic accepts a cap on the calls of one request. The pattern earns its cost when the worker knows when to escalate: Cognition wrote in April 2026 that the split worked across frontier models and not with SWE-1.5 as the worker. Sources: [Escalate hard decisions with the advisor tool](https://code.claude.com/docs/en/advisor) (modified 2026-12-11); [Multi-Agents: What's Actually Working](https://cognition.com/blog/multi-agents-working) (2026-04-22); [Advisor server tool](https://openrouter.ai/tool/advisor) (date not shown); [Advisor Tool](https://docs.litellm.ai/docs/completion/anthropic_advisor_tool) (date not shown).

Reach for this split when most requests are routine but some need frontier reasoning:

1. Route all work to the worker model first.
2. Use the advisor tool of Claude Code when you can. Its advisor is the oracle of this pattern. Run `/advisor opus` or start Claude Code with `claude --advisor opus`. The tool is experimental. In a harness of your own, give the worker a consult tool.
3. Let the oracle review the approach and return course corrections, without joining the main context. The main model decides when it consults the advisor. Write in your instructions when you want a consultation.
4. Choose an advisor that ranks at or above the main model. Each call sends the full conversation to the advisor, so add that cost to your budget. In a harness of your own, log the hit rate and tune the trigger.

Typical settings: development environments, complex coding tasks, architectural decisions, and debugging sessions where initial approaches fail. In the literature this idea appears as model cascading, weak-strong model routing, or hierarchical model systems.

* Related patterns: [Budget-Aware Model Routing with Hard Cost Caps](budget-aware-model-routing-with-hard-cost-caps.md) routes every request by cost and quality gates rather than escalating on being stuck; [Multi-Model Orchestration for Complex Edits](multi-model-orchestration-for-complex-edits.md) assigns different models to fixed phases of one edit pipeline; [Failover-Aware Model Fallback](failover-aware-model-fallback.md) switches models only after a failure, not on demand.

## Trade-offs

* **Pros:** Cost-efficient use of frontier models; sophisticated problem-solving; specialized AI team approach
* **Cons:** Additional orchestration complexity; potential latency from model switching; requires careful Oracle invocation logic

## References

* Amp, "Raising an Agent," episode 7 (oracle subagent that combines multiple LLMs): https://ampcode.com/podcast
* Isaac Flath, "Inside Amp Code" (documents the oracle using OpenAI o3): https://isaacflath.com/writing/inside-amp-code-how-sourcegraph-is-building-ai-powered-development
* Sourcegraph on Amp becoming an independent company: https://sourcegraph.com/blog/why-sourcegraph-and-amp-are-becoming-independent-companies
* FrugalGPT (Stanford, 2023): https://arxiv.org/abs/2305.05176
* RouteLLM (ICLR 2024): https://arxiv.org/abs/2406.18665
* LiteLLM Router: https://github.com/BerriAI/litellm

- Primary source: https://youtu.be/hAEmt-FMyHA?si=6iKcGnTavdQlQKUZ
