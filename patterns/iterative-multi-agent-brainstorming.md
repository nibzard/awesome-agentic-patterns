---
title: Iterative Multi-Agent Brainstorming
status: emerging
authors: ["Nikola Balic (@nibzard)"]
based_on: ["Boris Cherny (via Claude Code capability)"]
category: Orchestration & Control
source: "https://www.nibzard.com/claude-code"
tags: [multi-agent, brainstorming, parallel processing, idea generation, sub-agents, collaborative ideation]
summary: "Spawns several agents in parallel on the same problem, often with different perspectives, then merges their ideas into one set of options"
signals: ["Task needs a wide range of ideas or solution approaches", "Each agent gets a perspective that can work without waiting for the other agents", "A single agent keeps converging on the same answer", "A lead session, a coordinator agent, or a human can synthesize the outputs"]
anti_signals: ["Task has one clear correct answer; the documentation of Claude Code says that the same task handed to a subagent does not make the answer better", "Budget cannot cover several parallel agent runs, because each agent has its own context window and consumes tokens on its own", "The parts depend on each other and must wait for each other, so a single session is more effective"]
updated_at: "2026-12-16"
last_reviewed: "2026-12-15"
review_verdict: "scoped"
---

## Problem

For complex problems or creative ideation, a single AI agent instance might get stuck in a local optimum or fail to explore a diverse range of solutions. Generating a breadth of ideas can be challenging for a sequential, monolithic process.

## Solution

Employ a multi-agent approach for brainstorming and idea generation. This involves:
1.  Defining a core problem or task.
2.  Spawning multiple independent (or semi-independent) AI agent instances.
3.  Assigning each agent the same initial task or slightly varied perspectives on the task.
4.  Allowing each agent to work in parallel to generate ideas, solutions, or approaches.
5.  Collecting the outputs from all agents.
6.  Optionally, a coordinating agent or a human user can then synthesize these diverse outputs, identify common themes, or select the most promising ideas for further development.

This pattern leverages parallelism to explore a wider solution space and can lead to more creative outcomes than a single agent might produce alone.

## Example (parallel brainstorming)

```mermaid
flowchart TD
    A[Core Problem/Task] --> B[Agent 1: Perspective A]
    A --> C[Agent 2: Perspective B]
    A --> D[Agent 3: Perspective C]

    B --> E[Solution Set 1]
    C --> F[Solution Set 2]
    D --> G[Solution Set 3]

    E --> H[Coordinator/Human]
    F --> H
    G --> H

    H --> I[Synthesized Solutions]
    H --> J[Common Themes]
    H --> K[Best Ideas Selected]
```

## Example

-   "Use 3 parallel agents to brainstorm ideas for how to clean up `@services/aggregator/feed_service.cpp`." (from Claude Code examples)

## How to use it

**Currency (December 2026):** The documentation of Claude Code gives the example of three teammates that explore a problem from different angles, and the lead session synthesizes the findings. Agent teams are disabled by default, and they use significantly more tokens than a single session. A study of 2026 on up to 12 frontier models finds that the gain from parallel sampling decreases with the model release date. The documentation of Claude Code says that the same task handed to a subagent does not make the answer better. The pattern earns its cost when the task has no single correct answer, each agent gets a different perspective, and a coordinator or a human synthesizes the outputs. Sources: [Orchestrate teams of Claude Code sessions](https://code.claude.com/docs/en/agent-teams) (modified 2026-12-14); [How Inference Compute Shapes Frontier LLM Evaluation](https://arxiv.org/html/2606.17930v1) (2026-06-16); [Best practices for Claude Code](https://code.claude.com/docs/en/best-practices) (modified 2026-12-11).

- Use this when you need diverse perspectives or want to avoid local optimum trapping.
- Assign distinct roles or perspectives to each agent (for example, critic, optimist, technical realist).
- Limit to 2-4 agents for manageable coordination (practitioner guidance, not a measured threshold); note that research on sampling-and-voting finds accuracy generally improves with more agents, so add agents when the task rewards coverage and you can afford the runs.
- Use a coordinating agent or human to synthesize and deduplicate outputs.

## Trade-offs

* **Pros:** Explores wider solution space, reduces local optimum trapping, enables diverse perspective exploration.
* **Cons:** Adds orchestration complexity, coordination overhead increases with agent count, requires synthesis mechanisms.

## References

-   Inspired by the example of using parallel agents for brainstorming in "Mastering Claude Code: Boris Cherny's Guide & Cheatsheet," section III.
-   [Self-Consistency Improves Chain of Thought Reasoning in Language Models](https://arxiv.org/abs/2203.11171) - Wang et al., 2022: sampling multiple reasoning paths and taking the most consistent answer
-   [More Agents Is All You Need](https://arxiv.org/abs/2402.05120) - Li et al., 2024: sampling-and-voting performance scales with the number of agents
-   Microsoft AutoGen: https://github.com/microsoft/autogen (archived by the owner on Nov 20, 2026; read-only)
-   MetaGPT: https://github.com/FoundationAgents/MetaGPT
-   Related: [Recursive Best-of-N Delegation](recursive-best-of-n-delegation.md) — runs N attempts and picks the best one. Distinct from that pattern: brainstorming merges diverse ideas into options rather than selecting a single best output.
-   Related: [Opponent-Processor Multi-Agent Debate](opponent-processor-multi-agent-debate.md) — agents argue opposing positions. Distinct from that pattern: brainstorming agents work independent perspectives in parallel instead of critiquing each other.

[Source](https://www.nibzard.com/claude-code)
