---
title: Distributed Execution with Cloud Workers
status: emerging
authors:
  - Nikola Balic (@nibzard)
based_on:
  - Dexter Horthy (HumanLayer)
category: Orchestration & Control
source: 'https://claude.com/blog/building-companies-with-claude-code'
tags:
  - distributed-systems
  - parallelization
  - cloud
  - worktrees
  - scalability
  - team-coordination
slug: distributed-execution-cloud-workers
id: distributed-execution-with-cloud-workers
summary: "Runs many agent sessions in parallel on cloud workers, each in its own git worktree, with dependency-aware scheduling, merge coordination, and approval gates"
signals: ["Team-wide migrations, refactors, or framework upgrades touch many files", "Work can be split into parallel units with clear dependencies", "Cloud compute and orchestration infrastructure are available"]
anti_signals: ["Small tasks that one agent session can finish", "Changes are tightly coupled and would cause constant merge conflicts", "Infrastructure complexity or parallel model cost is not acceptable"]
updated_at: '2026-12-16'
last_reviewed: '2026-12-12'
review_verdict: 'changed'
---

## Problem

Single-session AI agent execution cannot scale to meet enterprise team demands. Complex projects require multiple simultaneous code changes across different parts of the codebase, but coordinating multiple agents introduces challenges around communication, conflict resolution, merge coordination, and infrastructure management.

## Solution

Implement a distributed execution framework that runs multiple Claude Code sessions in parallel using git worktrees and cloud-based worker infrastructure. This enables team-scale AI code generation with proper synchronization and conflict management.

**Core architecture:**

**Git worktrees for isolation:**

- Each agent session runs in dedicated worktree
- Shared Git object database (lightweight storage)
- Independent indexes and working directories per agent
- Parallel development without checkout conflicts

**Cloud worker deployment:**

- Agent sessions execute on remote infrastructure
- Scale horizontally based on workload
- Centralized task distribution and coordination

**Synchronization layer:**

- Merge conflict detection and resolution
- Inter-agent communication protocols
- Shared state management for coordination
- Dependency-aware task scheduling (DAG-based)
- Work-stealing for load balancing

**Human oversight integration:**

- Approval gates for risky operations (see [Human-in-the-Loop Approval Framework](human-in-loop-approval-framework.md))
- Centralized monitoring dashboard
- Team notification channels (Slack, email)

```mermaid
graph TB
    subgraph "Control Plane"
        Coordinator[Task Coordinator]
        Monitor[Progress Monitor]
    end

    subgraph "Distributed Workers"
        W1[Worker 1<br/>Claude + Worktree A]
        W2[Worker 2<br/>Claude + Worktree B]
        W3[Worker 3<br/>Claude + Worktree C]
        WN[Worker N<br/>Claude + Worktree N]
    end

    subgraph "Git Repository"
        Main[main branch]
        WT1[worktree-1]
        WT2[worktree-2]
        WT3[worktree-3]
        WTN[worktree-n]
    end

    Coordinator -->|Assign tasks| W1
    Coordinator -->|Assign tasks| W2
    Coordinator -->|Assign tasks| W3
    Coordinator -->|Assign tasks| WN

    W1 -.->|Works in| WT1
    W2 -.->|Works in| WT2
    W3 -.->|Works in| WT3
    WN -.->|Works in| WTN

    W1 -->|Report progress| Monitor
    W2 -->|Report progress| Monitor
    W3 -->|Report progress| Monitor
    WN -->|Report progress| Monitor

    WT1 -->|Merge| Main
    WT2 -->|Merge| Main
    WT3 -->|Merge| Main
    WTN -->|Merge| Main
```

## How to use it

**Currency (December 2026):** The worktree for each session and the cloud worker are now features of the agent platforms, so a team does not build them. Claude Code has the flag `--worktree`, cloud sessions that start with `claude --cloud`, and dynamic workflows that run many subagents from a script. The Agents API of OpenAI delegates subtasks to subagents that work in parallel, and a sandbox of OpenAI is one option for the environment of the agent. One run of 1,000 agents on an early version of Claude Fable 5.2 gave each agent a sandbox on its own virtual machine, because one shared machine hit its limits at about 100 agents. The scheduling of dependent tasks and the order of the merges stay with your team, so add a coordinator only for work that splits into independent units. Sources: [Run parallel sessions with worktrees](https://code.claude.com/docs/en/worktrees) (modified 2026-12-11); [Claude Code in the cloud](https://code.claude.com/docs/en/claude-code-on-the-web) (modified 2026-12-11); [Orchestrate subagents at scale with dynamic workflows](https://code.claude.com/docs/en/workflows) (modified 2026-12-11); [Introducing the Agents API](https://openai.com/index/introducing-the-agents-api) (2026-09-10); [Safely scaling multi-agent teams with Claude Fable 5.2](https://claude.dev/blog/safely-scaling-multi-agent-teams-with-fable-5-2) (2026-11-09).

**When to apply:**

- Team-wide code migrations or refactoring
- Parallel feature development across multiple services
- Large-scale testing infrastructure changes
- Framework upgrades affecting many files
- Organizations with high AI agent adoption

**Example workflow (the design of this pattern):**

1. **Task decomposition:**
   - Break project into parallelizable units
   - Assign each unit to worker session
   - Define dependencies and ordering constraints

2. **Worker deployment:**
   - Start each session in its own git worktree with the flag `--worktree`: `claude -w feature-auth` starts a session in a new worktree
   - Start a session on a cloud worker with `claude --cloud` and a task description; each command starts one session that runs on its own
   - Give each agent its own sandbox or worker when the team is large: at Anthropic, a shared machine hit its limits at about 100 agents
   - Configure agent sessions with task contexts

3. **Parallel execution:**
   - Workers execute independently
   - Progress reported to central monitor
   - Conflicts flagged for resolution

4. **Synchronization:**
   - Coordinate merge order based on dependencies
   - Resolve conflicts with human assistance when needed
   - Integrate results into main branch

**Prerequisites:**

- Git worktrees: Claude Code creates one for each session with the flag `--worktree`
- Cloud sessions of Claude Code (`claude --cloud`), or other cloud compute resources
- Task coordination system
- Merge conflict resolution strategy
- Team communication channels

**Related patterns:**

Extends [Sub-Agent Spawning](sub-agent-spawning.md) and [Swarm Migration Pattern](swarm-migration-pattern.md) to cloud infrastructure with team coordination.

## Trade-offs

**Pros:**

- Massive parallelization for suitable tasks (throughput is bounded by the number of parallel workers, not by one session)
- Scales to enterprise team needs
- Centralizes agent management and monitoring
- Enables team-wide AI adoption
- Reduces bottlenecks in large migrations

**Cons:**

- Significant infrastructure complexity
- Merge conflict management overhead
- Coordination logic development required
- Higher cost from parallel model usage
- Requires sophisticated orchestration system
- Network latency for cloud workers

## References

- [How three YC startups built their companies with Claude Code](https://claude.com/blog/building-companies-with-claude-code) - HumanLayer's CodeLayer enables "teams run multiple Claude agent sessions in parallel"
- [HumanLayer](https://www.humanlayer.dev) - human-in-the-loop agent coordination (the former docs.humanlayer.dev subdomain serves an expired TLS certificate; use the apex domain)
- [Claude Code CLI reference](https://code.claude.com/docs/en/cli-reference) - native parallel sessions via the `--worktree` flag, which starts Claude in an isolated git worktree per session
- [Introducing the Agents API](https://openai.com/index/introducing-the-agents-api) - OpenAI, Sep 2026: managed cloud agents with long-running sessions for parallel work
- Related patterns: [Sub-Agent Spawning](sub-agent-spawning.md), [Swarm Migration Pattern](swarm-migration-pattern.md), [Human-in-the-Loop Approval Framework](human-in-loop-approval-framework.md)
