---
title: Swarm Migration Pattern
status: production
authors:
  - Nikola Balic (@nibzard)
based_on:
  - Boris Cherny (Anthropic)
  - Anthropic Internal Users
category: Orchestration & Control
source: >-
  https://every.to/podcast/transcript-how-to-use-claude-code-like-the-people-who-built-it
tags:
  - swarm
  - map-reduce
  - migration
  - parallelization
  - sub-agents
  - scalability
  - framework-migration
slug: swarm-migration-pattern
id: swarm-migration-pattern
summary: >-
  Main agent splits a large migration into independent chunks and orchestrates
  parallel subagents on them, with a count that depends on the harness, for
  framework upgrades, lint rule rollouts, and API migrations.
signals: ["Migration touches many files that can change independently", "Good test coverage can verify each chunk", "Clear, unambiguous migration rules exist"]
anti_signals: ["Fewer than about 10 files to migrate", "Files are tightly coupled and need coordinated changes", "Budget cannot cover many parallel agents"]
related: ["sub-agent-spawning", "llm-map-reduce-pattern", "deterministic-zero-llm-orchestration", "recursive-best-of-n-delegation", "planner-worker-separation-for-long-running-agents"]
updated_at: '2026-12-16'
last_reviewed: '2026-12-11'
review_verdict: 'changed'
---

## Problem

Large-scale code migrations are time-consuming when done sequentially:

- **Framework upgrades** (for example, testing library A → testing library B)
- **Lint rule rollouts** across hundreds of files
- **API migrations** when dependencies change
- **Code modernization** (for example, class components → hooks)
- **Refactoring patterns** across the codebase

Humans doing these manually is tedious; single agents doing them sequentially is slow.

## Solution

Use a **swarm architecture** where the main agent orchestrates 10-20 parallel subagents working simultaneously on independent chunks of the migration.

**Pattern:**

1. **Main agent creates migration plan**: Enumerate all files/targets needing migration
2. **Create todo list**: Break work into parallelizable chunks
3. **Spawn subagent swarm**: Start 10+ agents concurrently, each taking N items
4. **Map-reduce execution**: Each subagent migrates its chunk independently
5. **Verification**: Main agent validates results, may spawn additional agents for fixes
6. **Consolidation**: Combine results (single PR or coordinated merge)

```mermaid
graph TD
    A[Main Agent] --> B[Scan Codebase]
    B --> C[Create Todo List<br/>100 files need migration]
    C --> D[Spawn 10 Subagents]
    D --> E1[Subagent 1<br/>Files 1-10]
    D --> E2[Subagent 2<br/>Files 11-20]
    D --> E3[...]
    D --> E10[Subagent 10<br/>Files 91-100]
    E1 --> F[Main Agent Verifies]
    E2 --> F
    E3 --> F
    E10 --> F
    F --> G[Consolidated PR]
```

## How to use it

**Currency (December 2026):** In Claude Code, the fan-out for a mechanical change is now a command: `/batch` splits one big change across many files into 5 to 30 units and shows the plan. After your approval, each unit gets its own worktree and opens a pull request or reports what happened. OpenAI writes that Codex removed Enzyme at Asana from a five-sentence prompt, with up to four agents in parallel and an engineer who reviewed every proposed change. The conditions did not change: the targets must be independent, the rules must be clear, and tests must verify each chunk. Sources: [Best practices for Claude Code](https://code.claude.com/docs/en/best-practices) (modified 2026-12-11); [Asana completed a years-long code migration in 2 weeks with Codex](https://openai.com/index/asana) (2026-08-18).

**Implementation approach:**

In Claude Code, start with the command `/batch` for one big mechanical change across many files. Write the fan-out in the prompt, as in the pseudo-code below, when your harness has no such command.

```pseudo
# Main agent orchestration
main_agent.prompt = """
1. Find all files matching pattern (for example, *.test.js using old framework)
2. Create todo list with file paths
3. Divide into batches of 10 files each
4. For each batch, spawn subagent with instructions:
   
- Migrate these specific files
   - Follow migration guide at docs/migration.md
   - Run tests after each change
   - Commit if tests pass
5. Monitor all subagents
6. Verify all todos completed
"""

# Spawn swarm
for batch in batches:
    spawn_subagent(
        task=f"Migrate {batch.files} from Framework A to B",
        context=migration_guide,
        auto_commit=True
    )
```

**Real-world usage at Anthropic:**

> "There's a bunch of people, there's actually an increasing number of people internally at Anthropic that are using a lot of credits every month. Like, you know, spending like over a thousand bucks every month. And this percent of people was growing actually pretty fast. And I think the common use case is code migration. And so what they're doing is framework A to framework B. There's the main agent, it makes a big to-do list for everything and then just kind of map reduces over a bunch of subagents. So you instruct Claude like, yeah, start 10 agents and then just go like, you know, 10 at a time and just migrate all the stuff over." —Boris Cherny

**Common migration types:**

- **Lint rule enforcement**: Apply new ESLint/Biome rules across files
- **Framework migration**: Jest → Vitest, Mocha → Jest, and so on.
- **API updates**: Update to new library versions
- **Code modernization**: var → const/let, callbacks → async/await
- **Import path changes**: Relative → absolute paths

## Trade-offs

**Pros:**

- **Massive parallelization**: Many chunks migrate concurrently instead of one at a time. OpenAI reports one measured case: with Codex, Asana completed a code migration in about two weeks, for which it projected roughly five more years at its prior pace.
- **Easy verification**: Each subagent handles tractable chunk
- **Fault isolation**: One subagent failing doesn't break others
- **Reproducible**: Same migration applied consistently across all files

**Cons:**

- **High token cost**: Running 10+ agents simultaneously
- **Coordination complexity**: Main agent must track all subagents
- **Merge conflicts**: Parallel changes might conflict
- **Requires independence**: Only works if migration targets are separable
- **Verification burden**: Need to validate 10+ agent outputs

**Prerequisites:**

- **Atomic migrations**: Each file can be migrated independently
- **Clear specification**: Migration rules must be unambiguous
- **Good test coverage**: Automated verification of correctness
- **Sandbox environment**: Safe to run many agents simultaneously

**When NOT to use:**

- **< 10 files**: Sequential execution is more efficient
- **High coupling**: Files require coordinated changes
- **Complex semantic changes**: Require holistic understanding
- **High expected failure rate**: If chunks fail often, iterate carefully instead of fanning out
- **Extremely constrained budget**: Token costs scale with parallelism

**Optimization tips (heuristics, not measured optima):**

- **Batch size tuning**: Start with about 10 files per agent; adjust based on complexity
- **Swarm size**: 10-20 agents is a common starting range; add only when verification keeps up
- **Staged rollout**: Migrate 10% first, verify, then do the rest
- **Failure handling**: Have main agent retry failed batches with refined instructions
- **Resource limits**: Cap parallel agents to avoid overwhelming infrastructure

## References

* Boris Cherny: "there’s actually an increasing number of people internally at Anthropic that are using a lot of credits every month. Like, you know, spending like over a thousand bucks every month. And this percent of people was growing actually pretty fast. And I think the common use case is code migration. And so what they’re doing is framework A to framework B. There’s the main agent, it makes a big to-do list for everything and then just kind of map reduces over a bunch of subagents. So you instruct Claude like, yeah, start 10 agents and then just go like, you know, 10 at a time and just migrate all the stuff over."
* Boris Cherny: "I think the most classic is lint rules. So there’s, you know, there’s some kind of lint rule you’re rolling out, there’s no auto fixer because it’s like, you know, static analysis can’t really—it’s kind of too simplistic for it. I think other stuff is framework migrations. Like, we just migrated from one testing framework to a different one. That’s a pretty common one where it’s super easy to verify the output."
* [AI & I Podcast: How to Use Claude Code Like the People Who Built It](https://every.to/podcast/transcript-how-to-use-claude-code-like-the-people-who-built-it)
* [Scaling long-running autonomous coding](https://cursor.com/blog/scaling-agents) — a post on experiments that describes what Cursor learned from running hundreds of concurrent agents on a single project; Cursor calls the migration of Solid to React in its codebase "Another experiment": it took over three weeks, with +266K/-193K edits, and "It still needs careful review"
* [Environment-in-the-Loop: Rethinking Code Migration with LLM-based Agents](https://arxiv.org/html/2602.09944v1) (2026) — academic treatment of LLM migration agents
* [AI-Assisted Codebase Migration at Scale: Automating the Upgrades Nobody Wants to Touch](https://tianpan.co/blog/2026/04/17/ai-codebase-migration-agents-scale) (2026) — a guide that reports the numbers of Airbnb and Google: Airbnb migrated 3,500 test files in 6 weeks, against an estimate of 1.5 years of manual effort; in the 39 migrations that Google studied, 74% of the edits were AI-generated and the timeline was cut by 50%
* [LLM-Powered Code Migration at Scale: From Years to Weeks](https://zylos.ai/research/2026-04-18-llm-powered-code-migration-at-scale) (2026) — a research note of a vendor that reports the results of Google (a 50% reduction in migration time across 39 ID-widening migrations), Stripe (a 10,000-line Scala-to-Java migration in four days), and Uber (a projected cut of the Java-to-Kotlin migration timeline from eight years to four)
* Related patterns: this is the large-scale specialization of [Sub-Agent Spawning](sub-agent-spawning.md), which covers the general delegation mechanics; [Adaptive Sandbox Fan-Out Controller](adaptive-sandbox-fanout-controller.md) tunes sandbox batch size from early signals.
