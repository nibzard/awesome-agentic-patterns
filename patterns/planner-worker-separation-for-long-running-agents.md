---
title: Planner-Worker Separation for Long-Running Agents
status: emerging
authors: ["Nikola Balic (@nibzard)"]
based_on: ["Wilson Lin (Cursor)"]
category: Orchestration & Control
source: "https://cursor.com/blog/scaling-agents"
tags: [multi-agent, coordination, long-running, hierarchical, parallelism]
summary: "Splits agents into planners that create tasks, workers that complete them in isolation, and a judge that decides each cycle whether to continue"
signals: ["Many agents work in parallel on one large codebase for days or weeks", "Flat peer agents conflict, duplicate work, or wait on locks", "No agent owns hard problems or overall project direction"]
anti_signals: ["Small task that one agent can finish in a single session", "No budget to run many concurrent agents", "No orchestration infrastructure for roles and task distribution"]
updated_at: "2026-12-16"
last_reviewed: "2026-12-12"
review_verdict: "contested"
---

## Problem

Running multiple AI agents in parallel for complex, multi-week projects creates significant coordination challenges:

- **Flat structures** lead to conflicts, duplicated work, and agents stepping on each other
- **Dynamic coordination** through shared files with locking becomes a bottleneck - most agents spend time waiting rather than working
- **Equal status** agents become risk-averse, avoiding difficult tasks and making only small, safe changes instead of tackling end-to-end implementation
- **No agent takes ownership** of hard problems or overall project direction

## Solution

Separate agent roles into a hierarchical planner-worker structure:

- **Planners**: Continuously explore the codebase and create tasks. They can spawn sub-planners for specific areas, making planning itself parallel and recursive.
- **Workers**: Pick up tasks and focus entirely on completing them. They don't coordinate with other workers or worry about the big picture. They grind on their assigned task until done, then push changes.
- **Judge**: At the end of each cycle, determines whether to continue or if the goal is achieved.

This creates an iterative cycle. Cursor started each iteration fresh to combat drift and tunnel vision (January 2026).

## Evidence

- **Evidence Grade:** `medium` (single vendor research blog; not independently verified)
- **Reported Findings:** Cursor reports hundreds of concurrent agents running for weeks on massive codebases (1M+ lines of code)
- **Disputed:** Community discussion questions whether the flagship browser repo compiles as published and whether its reported line counts are inflated ([Hacker News thread](https://news.ycombinator.com/item?id=46769965))
- **Academic Foundation:** Decades of research in hierarchical RL (Feudal Networks, 2017; Options Framework, 1999) provide theoretical backing for planning-execution separation
- **Multi-Source Validation:** Complementary implementations by Anthropic (initializer-maintainer), AMP (factory-over-assistant), and GitHub Agentic Workflows confirm pattern utility

```mermaid
graph TD
    subgraph Planning_Layer
        P1[Planner Agent]
        P1 --> SP1[Sub-Planner: Area A]
        P1 --> SP2[Sub-Planner: Area B]
        P1 --> SP3[Sub-Planner: Area C]
    end

    subgraph Execution_Layer
        SP1 -->|creates tasks| W1[Worker 1]
        SP1 -->|creates tasks| W2[Worker 2]
        SP2 -->|creates tasks| W3[Worker 3]
        SP2 -->|creates tasks| W4[Worker 4]
        SP3 -->|creates tasks| W5[Worker 5]
    end

    subgraph Evaluation_Layer
        W1 -->|push changes| J[Judge Agent]
        W2 -->|push changes| J
        W3 -->|push changes| J
        W4 -->|push changes| J
        W5 -->|push changes| J
        J -->|continue?| P1
    end
```

## How to use it

**Currency (December 2026):** Sources of 2026 support two sides of this pattern on current frontier models. A system of three roles scored higher than one agent on large tasks with Fable 5, Kimi K3, and GPT-5.6 Sol (August 2026). For one task, it used 14 times the credits and 13 times the wall time. Anthropic also built a C compiler with 16 agents of Claude Opus 4.6 and no orchestration agent, and a guide of December 2026 says to avoid fixed sub-agent roles. The pattern earns its cost when the task is large, the work separates into tasks, and one agent alone does not finish it on your model. Sources: [What it Takes for Coding Agents to Complete Large Software Tasks](https://factory.com/news/what-it-takes-for-coding-agents-to-complete-large-software-tasks) (2026-08-27); [Building a C compiler with a team of parallel Claudes](https://www.anthropic.com/research/building-c-compiler) (2026-02-05); [Unhobbling agent harnesses](https://claude.dev/blog/unhobbling-agent-harnesses/) (2026-12-08).

**Use cases for planner-worker separation:**

1. **Massive codebases**: Projects that would take human teams months (1M+ lines of code, 1000+ files)
2. **Ambitious goals**: Building complex systems from scratch (web browser, Windows emulator, Excel clone)
3. **Large-scale migrations**: In-place framework migrations (Solid to React, Java LSP implementation)
4. **Performance optimization**: Complete rewrites in different languages for speed (C++ to Rust)

**Implementation considerations:**

- **Model choice per role**: Different models excel at different roles. Use planning-focused models for planners even if coding-focused models exist for workers.
- **Fresh starts**: Each cycle should start fresh to combat drift and tunnel vision from long-running contexts. Cursor still needed periodic fresh starts in January 2026. One harness of Anthropic dropped its context resets with Claude Opus 4.5, because that model largely removed the habit to wrap up early (March 2026). Test the need on your model.
- **Parallel planning**: Planners can spawn sub-planners, making the planning process itself parallel and recursive.
- **Worker isolation**: Workers should be task-focused and not worry about coordination with other workers.

**Prompting is critical**: Getting agents to coordinate well, avoid pathological behaviors, and maintain focus over long periods requires extensive experimentation with prompts.

## Trade-offs

**Pros:**

- **Scalability**: Hundreds of agents can work concurrently on a single codebase for weeks
- **Clear ownership**: Planners own the big picture; workers own task completion
- **Parallel planning**: Planning itself scales through sub-planner spawning
- **Reduced coordination overhead**: Workers don't need to coordinate with each other
- **Combats tunnel vision**: Iterative cycles with fresh starts prevented drift for Cursor (January 2026)

**Cons:**

- **System complexity**: Requires orchestration infrastructure for role separation and task distribution
- **Prompt engineering difficulty**: Coordination behavior requires extensive prompt experimentation
- **Cost**: Running hundreds of concurrent agents for weeks is expensive
- **Not perfectly efficient**: Significant token waste, but far more effective than expected
- **Still evolving**: Planners should wake up when tasks complete; agents sometimes run too long
- **Counter-evidence of 2026**: Anthropic built a C compiler with 16 agents of Claude Opus 4.6 and no orchestration agent (February 2026). Each agent claimed a task by writing a text file. A guide on claude.dev of December 2026 says to avoid fixed sub-agent roles: a single agent with skills often did better than a team of specialists. A study in Nature Machine Intelligence on nine models up to Claude Sonnet 4.5, GPT-5, and Gemini-2.5 Pro finds a capability threshold. Above that threshold, more agents are unlikely to improve the result.

## Key Insights

1. **Model choice matters** (Cursor, January 2026): GPT-5.2 models were better at extended autonomous work than Opus 4.5, which tended to stop early and take shortcuts. Different models excel at different roles - GPT-5.2 was a better planner than GPT-5.1-codex, even though the latter is coding-specific. Compare the current models before you assign the roles.

2. **Remove complexity**: Many improvements came from removing complexity rather than adding it. An initial "integrator" role for quality control created more bottlenecks than it solved - workers were already capable of handling conflicts.

3. **Middle structure**: The right amount of structure is in the middle. Too little structure and agents conflict, duplicate work, and drift. Too much structure creates fragility.

4. **Distributed systems don't always translate**: Initial attempts to model systems from distributed computing and organizational design didn't work for agents.

## Examples

**Cursor's experiments:**

- **Web browser from scratch**: 1 million lines of code across 1,000 files, running for close to a week
- **Solid to React migration**: 3 weeks with +266K/-193K edits in the Cursor codebase
- **Video rendering optimization**: 25x speedup with efficient Rust rewrite
- **Java LSP**: 7.4K commits, 550K LoC
- **Windows 7 emulator**: 14.6K commits, 1.2M LoC
- **Excel clone**: 12K commits, 1.6M LoC

## References

* [Scaling long-running autonomous coding](https://cursor.com/blog/scaling-agents) - Cursor blog post on running hundreds of concurrent agents for weeks at a time
* [fastrender (the browser experiment repo)](https://github.com/wilsonzlin/fastrender) - described as research into collaborative parallel AI coding agents; line counts are disputed
* [Hacker News discussion](https://news.ycombinator.com/item?id=46769965) - independent reports questioning the repo's build state and line counts
* [FeUdal Networks for Hierarchical Reinforcement Learning (FuN)](https://arxiv.org/abs/1703.01161) - ICML 2017 paper introducing manager-worker separation in hierarchical RL (Vezhnevets et al.)
* [The Options Framework](https://doi.org/10.1016/S0004-3702(99)00052-1) - Seminal work on temporal abstraction creating planning-execution hierarchy (Sutton et al., 1999)
* [Data-Efficient Hierarchical Reinforcement Learning (HIRO)](https://arxiv.org/abs/1805.08296) - NeurIPS 2018 paper on high-level planners and low-level workers with off-policy correction (Nachum et al.)
* Related patterns: [Initializer-Maintainer Dual Agent Architecture](initializer-maintainer-dual-agent.md) splits one long-running agent into an initializer and a maintainer rather than a planner-worker-judge hierarchy; [Factory over Assistant](factory-over-assistant.md) runs parallel autonomous agents against automated feedback loops instead of explicit planner and judge roles.
