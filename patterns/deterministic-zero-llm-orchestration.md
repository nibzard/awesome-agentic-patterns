---
title: Deterministic Zero-LLM Orchestration
status: proposed
authors: ["Alex Chernysh (@chernistry)"]
based_on: []
category: Orchestration & Control
source: "https://github.com/sipyourdrink-ltd/bernstein"
tags: [orchestration, multi-agent, parallel-execution, deterministic, test-driven, zero-llm-overhead]
summary: "A deterministic code orchestrator splits goals, runs parallel coding agents, verifies with tests, and commits, spending LLM tokens only on the one-time goal decomposition"
signals: ["The workflow has a known structure, and rules can assign and order each task", "Each task has clear acceptance criteria and a check that verifies it, such as tests", "The tasks are independent, and parallel agents earn their cost"]
anti_signals: ["One agent loop can finish the work in a handful of tool calls", "The goal is ambiguous or exploratory, and the plan must change during the run", "Routing needs a semantic judgment that rules cannot write"]
updated_at: "2026-12-16"
last_reviewed: "2026-12-12"
review_verdict: "scoped"
---

## Problem

Multi-agent coding systems typically spend LLM tokens on coordination — deciding which agent works on what, routing tasks, merging results. This coordination overhead adds cost, latency, and non-determinism where none is needed.

## Solution

Keep the orchestrator as **deterministic Python code** that spends almost no LLM tokens on coordination. Decomposition makes a single LLM call ("One LLM call, then plain Python from there"), and everything after it — assignment, verification, git — is plain code. The LLM budget goes almost entirely to the agents doing actual work.

```
Goal → Decompose (one LLM call) → Assign to parallel agents → Verify (tests) → Commit
```

For a fully LLM-free path, write the plan file yourself and run it directly with `bernstein run plan.yaml`, skipping LLM planning entirely.

The orchestrator handles:
- Task decomposition via one LLM call, then rule-based planning in code
- Agent assignment and parallel spawning (Claude Code, Codex CLI, Gemini CLI)
- Result verification through test execution
- Git operations (branching, merging, committing)

Agents handle:
- Code generation
- Problem solving
- Implementation decisions

## How to use it

**Currency (December 2026):** Bernstein still documents a scheduler with "no LLM calls", one model call for the decomposition, a model review of a stalled queue, a janitor that checks tests, and a worktree for each coding task. Microsoft reaches the same design in Conductor: the routing "consumes zero tokens" for "workflows with known structure" (2026-05-14). Anthropic recommends code "Where deterministic rules are enough" (2026-12-07). On current Claude models, Anthropic advises to let Claude divide the work and to avoid fixed roles (2026-12-08). The pattern earns its cost when rules can assign and verify each task and parallel agents are necessary; no page that this review opened reports a run on a current frontier model. Sources: [Why Deterministic Orchestration](https://github.com/sipyourdrink-ltd/bernstein/blob/main/docs/architecture/WHY_DETERMINISTIC.md) (date not shown); [Conductor: Deterministic orchestration for multi-agent AI workflows](https://opensource.microsoft.com/blog/2026/05/14/conductor-deterministic-orchestration-for-multi-agent-ai-workflows) (2026-05-14); [How Anthropic's engineers turn ideas into AI agents](https://claude.com/resources/articles/how-anthropics-engineers-turn-ideas-into-ai-agents) (2026-12-07); [Unhobbling agent harnesses](https://claude.dev/blog/unhobbling-agent-harnesses/) (2026-12-08).

```bash
# Single goal → parallel agents → verified commits
bernstein -g "Add JWT auth with refresh tokens, tests, and API docs"

# Fully LLM-free: execute a plan file directly, skipping LLM planning
bernstein run plan.yaml

# Initialize a project, watch a run, stop it
bernstein init
bernstein live
bernstein stop
```

Key implementation choices:
- **No LLM router** — task-to-agent mapping is code, not prompts
- **Test-driven verification** — a janitor process runs tests after each agent completes
- **Git worktree isolation** — each agent works in its own worktree, no conflicts
- **Circuit breaker** — halt on test regression, no silent failures
- **Failed tasks go back to the queue** — a janitor checks tests, files, lint, and types, and a task with broken tests returns to the queue

## Trade-offs

**Pros:**
- Predictable coordination cost (one LLM call at setup, then plain Python; zero with a hand-written plan file)
- Deterministic scheduling — the same plan gives the same task graph; the one-time decomposition is a model call
- Faster iteration — no waiting for LLM to decide what to do next
- Supports heterogeneous agents (Claude Code, Codex CLI, Gemini CLI, Qwen)

**Cons:**
- Rigid decomposition — can't handle ambiguous goals that need LLM judgment to split
- Requires well-defined project structure for rule-based planning
- Less adaptive than LLM-routed orchestration for novel task types

## References

* [Bernstein](https://github.com/sipyourdrink-ltd/bernstein) — reference implementation of this pattern (repo transferred from `chernistry/bernstein`, which now redirects). Status per its README: beta, solo-maintained, under active development. The README that the review read in 2026 presents it as a governance layer for agents. Its scheduler still has no model call in the coordination loop.
* See also: [Sub-Agent Spawning](sub-agent-spawning.md) for the general multi-agent delegation pattern
* See also: [Plan-Then-Execute Pattern](plan-then-execute-pattern.md) for the planning phase approach
