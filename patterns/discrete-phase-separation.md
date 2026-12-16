---
title: Discrete Phase Separation
status: emerging
authors:
  - Nikola Balic (@nibzard)
based_on:
  - Jack Stettner (Ambral)
category: Orchestration & Control
source: 'https://claude.com/blog/building-companies-with-claude-code'
tags:
  - orchestration
  - planning
  - research
  - context-management
  - multi-model
slug: discrete-phase-separation
id: discrete-phase-separation
summary: "Splits work into separate research, planning, and implementation conversations, each with fresh context, passing only distilled outputs between phases"
signals: ["Complex features need significant background research", "Refactors where understanding existing code is critical", "Mixing research and implementation in one conversation causes a measured loss of quality on your model", "A written research document or plan is the handoff to a fresh session for the build"]
anti_signals: ["Small tasks where phase handoffs add more overhead than value", "Latency or total token usage must stay low", "The task fits one conversation on a model with a large context window and automatic compaction"]
updated_at: '2026-12-14'
last_reviewed: '2026-12-12'
review_verdict: 'scoped'
---

## Problem

When AI agents attempt to simultaneously research, plan, and implement solutions, context contamination occurs. Competing priorities within a single conversation degrade output quality as the agent struggles to balance exploration, strategic thinking, and execution. This results in incomplete research, unclear plans, and suboptimal implementations.

## Solution

Break development workflows into isolated phases with clean handoffs between them. Each phase runs in a separate conversation with a fresh context window, focusing exclusively on its objective:

**Research Phase (frontier reasoning model):**

- Deep exploration of requirements, existing code, and constraints
- Comprehensive background investigation
- No implementation concerns

**Planning Phase (frontier reasoning model):**

- Create structured implementation roadmap
- Define clear steps and dependencies
- No coding distractions

**Implementation Phase (fast coding model):**

- Execute each plan step systematically
- Focus purely on code quality and functionality
- Leverage the distilled outputs from previous phases

The source article pinned the then-current frontier and fast models; treat the model choice as a role decision (deep reasoning for research and planning, fast execution for implementation) rather than a pinned version.

**Key principle:** Pass only distilled conclusions between phases, not full conversation history. This prevents context pollution while maintaining necessary information flow.

```mermaid
graph LR
    A[Research Phase<br/>deep reasoning model] -->|Distilled Findings| B[Planning Phase<br/>deep reasoning model]
    B -->|Implementation Roadmap| C[Execution Phase<br/>fast coding model]

    style A fill:#e1f5ff
    style B fill:#fff4e1
    style C fill:#e8f5e9
```

## How to use it

**Currency (December 2026):** On current Claude models in Claude Code, the pattern holds for a feature that has a written spec. The best practices of Claude Code say to start a fresh session to build once the spec exists, so that the build starts with a clean context. Running out of context is rare on most current Claude models, which have a 1M-token window with automatic compaction, but a focused context still gets better answers and costs less. Anthropic gives a measurable loss of performance from context bloat as one condition for a fresh context, and one harness of Anthropic dropped its resets on Claude Opus 4.5. Split the phases when one conversation shows that loss on your model, and not by default. Sources: [Best practices for Claude Code](https://code.claude.com/docs/en/best-practices) (modified 2026-12-11); [Building agents: When to fold subagents into your main agent loop](https://claude.com/resources/articles/building-agents-when-to-fold-subagents-into-your-main-agent-loop) (2026-10-22); [Harness design for long-running apps](https://www.anthropic.com/engineering/harness-design-long-running-apps) (2026-03-24).

**When to apply:**

- Complex features requiring significant background research
- Refactoring projects where understanding existing code is critical
- New codebases where architectural decisions need careful consideration
- Any task where mixing research and implementation degrades quality

**Implementation approach:**

1. **Research phase** - Start a fresh conversation with a deep reasoning model:

- "Research the authentication system and document all OAuth flows"
   - Compile findings into a structured document
   - Close conversation

2. **Planning phase** - New conversation with a deep reasoning model:

- Provide distilled research findings (not full transcript)
   - "Create implementation plan for adding Google OAuth support"
   - Generate step-by-step roadmap
   - Close conversation

3. **Execution phase** - New conversation with a fast coding model:

- Provide the implementation plan
   - "Implement step 1: Create OAuth configuration module"
   - Execute systematically through each step

**Prerequisites:**

- Clear handoff documents between phases
- Discipline to resist combining phases
- Understanding of which model strengths to leverage

## Trade-offs

**Pros:**

- Higher quality outputs in each phase due to focused attention
- Prevents context contamination from competing objectives
- Leverages model-specific strengths (deep reasoning for research and planning, fast execution for implementation)
- Clearer mental model for complex projects
- Easier to debug which phase introduced issues

**Cons:**

- Requires more explicit phase management and handoffs
- Planning overhead adds latency and total token usage
- Requires discipline to maintain phase boundaries
- Information loss risk if handoffs are poorly structured
- Higher total token usage across multiple conversations

## References

- [How three YC startups built their companies with Claude Code](https://claude.com/blog/building-companies-with-claude-code) - Jack Stettner (CTO, Ambral) emphasizes: "Don't make Claude do research while it's trying to plan, while it's trying to implement".
- [Design Patterns for Securing LLM Agents against Prompt Injections](https://arxiv.org/abs/2506.08837) - Beurer-Kellner et al., 2025 (Section 3.1: Plan-Then-Execute)
- Related patterns: [Sub-Agent Spawning](sub-agent-spawning.md), [Plan-Then-Execute Pattern](plan-then-execute-pattern.md)
