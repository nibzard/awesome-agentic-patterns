---
title: Markdown Polis — Multi-Vendor Agent Coordination via Filesystem Constitution
status: proposed
authors: ["Yehuda Levy (@ymxlx)"]
based_on: ["Polis Protocol (https://github.com/ymxlx/polis-protocol)"]
category: "Orchestration & Control"
source: "https://github.com/ymxlx/polis-protocol"
tags: [multi-agent, coordination, markdown, bandit-routing, governance, vendor-agnostic]
summary: "Coordinates agents from different vendors through versioned markdown files: capability cards, work contracts, and bandit routing that learns from settled work"
complexity: medium
effort: days
impact: high
signals: ["Multiple agents from different vendors need to share state on the same project", "Routing decisions should improve from past outcomes, not just static capability declarations", "Process rules need to evolve without breaking running work"]
anti_signals: ["Single-agent solo session", "Pure RPC between two agents with no shared state", "Hard real-time coordination (sub-second latency requirements)"]
prerequisites: ["A shared filesystem (git repo, shared drive) all agents can read and write", "Each agent can read structured markdown with YAML frontmatter"]
related: [board-mediated-inter-agent-coordination, versioned-constitution-governance]
domains: ["coding", "research", "ops", "documentation"]
updated_at: "2026-12-16"
last_reviewed: "2026-12-15"
review_verdict: "contested"
---

## Problem

When agents from different vendors (Claude Code, Codex, Gemini CLI, Cursor, local Ollama, and so on) work on the same long-lived project, they have no native channel for "who's good at what," "what did we already try," or "what does this team consider done." Each session starts cold. Hardcoded handoff prompts grow stale. The cheap-but-fragile alternative — declarative `AGENTS.md` rules — captures intent but never learns from outcomes. That alternative got stronger while this pattern was idle: [AGENTS.md](https://agents.md) is now a vendor-neutral instruction-file standard stewarded by the Agentic AI Foundation under the Linux Foundation and read by more than twenty coding agents and tools, so bridge files are a reliable entry point even though they still do not learn.

## Solution

Treat the polis (Greek *πόλις*, "the body politic") as a folder of markdown files versioned alongside the project. Three primitives:

- **Capability card** — each agent publishes a signed YAML card declaring tags, model, tool, throughput, and historical track record.
- **Contract** — every unit of work is a structured markdown contract: tags required, acceptance criteria, status, settlement notes.
- **Routing stats** — a per-tag ε-greedy multi-armed bandit picks the citizen with the best confidence-weighted historical score on the contract's tags. Settled contracts ship lessons that update the stats on the next reconcile.

Two governance affordances on top:

- **Chavruta review** (paired review for high-stakes contracts) — any contract with `stakes: high` gets a second citizen from a different vendor as reviewer before execution.
- **Amendments** — citizens propose changes to the constitution itself; ratified amendments are appended (never overwritten) and update the rules of routing or review.

```mermaid
graph TD
    A[Open contract] --> B{Router}
    B -->|ε-greedy pick by tag score| C[Assigned citizen]
    C --> D[Work + settle]
    D --> E[Lesson file]
    E --> F[Reconcile updates routing_stats.yml]
    F --> B
    G[Citizen proposes amendment] --> H[Vote]
    H --> I[Ratified amendment appended to constitution]
    I --> B
```

## Evidence

- **Evidence Grade:** `low` (one open-source reference implementation with minimal external adoption so far)
- **Most Valuable Findings:** A frozen snapshot of a three-citizen polis from a real-shape project, with a routing leader-shift after a lesson and a ratified amendment, is published at `examples/research-team/` in the reference repo. Settlement-driven routing learning is the smallest unit of compounding the pattern produces — capability cards alone aren't enough.
- **Unverified / Unclear:** Whether the amendment-vote mechanism scales past ~10 active citizens; whether bandit routing's exploration rate (default 15%) is right for low-volume contract streams.

## How to use it

**Currency (December 2026):** No page that this review read tests the polis on a current frontier model, and its worked example names `claude-opus-4-7`, `gpt-5`, and `gemini-2.5-pro`. The benchmark of the author is a modeled run on synthetic tasks: learned routing beats random and round-robin routing there, but accurate static self-ratings stay competitive on quality. A benchmark of 2026 on the routing of requests to models finds that many routing methods perform alike, and that several fail to beat a simple baseline. Anthropic still names shared state as one of five coordination patterns, and one team built a C compiler with 16 agents that coordinated through files and no orchestrator. The pattern earns its cost when a team mixes vendors with different strengths, the stream of contracts lets history replace self-ratings, and each routing decision has an explanation. Sources: [GitHub - ymxlx/polis-protocol: Markdown protocol for multi-vendor AI agent teams — capability cards, bandit routing, and lessons that compound. · GitHub](https://github.com/ymxlx/polis-protocol) (date not shown); [LLMRouterBench: A Massive Benchmark and Unified Framework for LLM Routing](https://arxiv.org/abs/2601.07206) (2026-01-12); [Multi-agent coordination patterns: Five approaches and when to use them](https://claude.com/resources/articles/multi-agent-coordination-patterns) (2026-04-10).

Use when:

- You have ≥ 3 long-running agent sessions touching the same codebase or knowledge base.
- Coordination cost is currently routed through humans (you Slack one agent's output to another).
- You want process rules (review thresholds, routing weights) to evolve from real outcomes, not vibes.

Implementation outline:

1. Add a `_polis/` directory to your project root with `CONSTITUTION.md`, `citizens/`, `contracts/open/`, `contracts/settled/`, `lessons/`, `routing_stats.yml`, `amendments/`, and `chronicle.md`.
2. Each agent reads its own citizen card on session start, scans `contracts/open/`, and routes via the router (or runs the supplied `polis route --contract <file> --explain` for an audit-trail decision).
3. After completing a contract, the agent writes a settlement note + a lesson with `quality_impact: <int>` so the next reconcile shifts routing scores.
4. Bridge files (`CLAUDE.md`, `AGENTS.md`, `GEMINI.md`) point each vendor's native pre-prompt to the polis, keeping the protocol vendor-agnostic.

## Trade-offs

- **Pros:** Vendor-agnostic — works across any tool that reads markdown. Audit trail is git-native. Routing improves with use. Governance changes (amendments) are first-class, not retrofitted comments. Low operational overhead — no daemon, no database.
- **Cons:** Markdown-only loop has higher latency than direct RPC. Bandit routing under low contract volume is noisy. The amendment process is overkill for small teams. Trust model assumes citizens don't lie about their own capability cards — fine for cooperating-vendor teams, weaker for adversarial settings.
- **Counter-evidence on learned routing:** The benchmark of the author is a modeled run on synthetic tasks. It reports that learned routing beats random and round-robin routing, and that accurate static self-ratings stay competitive on quality. A benchmark of 2026 on the routing of requests to models finds that many routing methods perform alike, and that several of them fail to beat a simple baseline.

## References

- Reference implementation: [polis-protocol](https://github.com/ymxlx/polis-protocol) (MIT). The repository moved from `yehudalevy-collab/polis-protocol`, and old links still redirect there.
- Worked example with 3 citizens, leader-shift after a lesson, and a ratified amendment: [`examples/research-team/`](https://github.com/ymxlx/polis-protocol/tree/main/examples/research-team)
- Routing math: [`references/routing.md`](https://github.com/ymxlx/polis-protocol/blob/main/references/routing.md)
- Ecosystem context: [AGENTS.md](https://agents.md) — the vendor-neutral instruction-file standard the bridge files build on
- Related: [Board-Mediated Async Inter-Agent Coordination](board-mediated-inter-agent-coordination.md) — also coordinates separate agent sessions through a shared artifact. Distinct from that pattern: the polis coordinates through versioned contracts and learned routing, not a board's comment threads and inbox cards.
- Related: [Versioned Constitution Governance](versioned-constitution-governance.md) — also evolves rules as versioned documents. Distinct from that pattern: amendments here also re-weight routing and review thresholds, not only policy text.
- Related: [Cross-Agent Lesson Sharing](cross-agent-lesson-sharing.md) — also compounds lessons across agents. Distinct from that pattern: lessons here feed a bandit router that assigns the next contract.
