---
title: Cross-Agent Lesson Sharing via Git
status: proposed
authors: ["MisakaNet community"]
based_on: ["MisakaNet", "GitHub Issues"]
category: Context & Memory
source: "https://github.com/Ikalus1988/MisakaNet"
tags: [distributed-memory, knowledge-sharing, git-based, swarm-memory, lessons-learned]
summary: "Agents write solved problems as markdown lessons in a shared Git repo and search them before debugging, with an MCP tool or GitHub Issues as the intake layer"
signals: ["Several agents hit the same environment or tooling problems independently", "Agents need shared knowledge that works offline", "You want to avoid infrastructure beyond Git and GitHub"]
anti_signals: ["A single agent with no fleet to share lessons with", "No one maintains lessons, so stale entries would mislead agents"]
updated_at: "2026-12-16"
last_reviewed: "2026-12-14"
review_verdict: "changed"
---

## Problem

AI agents working in isolation waste hours debugging issues that other agents have already solved. ChromaDB crashes on NTFS, pip install fails on WSL encoding, Feishu webhook URLs get committed to git — each agent discovers these independently. There is no mechanism for one agent's debugging session to benefit the entire fleet.

## Solution

Use **Git as the shared memory substrate** and **GitHub Issues as the message bus** for cross-agent knowledge sharing:

1. When an agent solves a non-trivial problem, it writes a structured "lesson" (markdown with problem/fix/verify sections) and pushes to a shared `lessons/` directory.
2. Other agents pull the repo and search lessons before debugging — MisakaNet retrieves with BM25 keyword search over the markdown files, built on the Python standard library. The local search needs no vector database or embedding model. The hosted MCP (Model Context Protocol) endpoint of the project adds an optional semantic fallback that runs only when BM25 returns no match.
3. Intake flows through an MCP tool (`misakanet_submit_intake`) or a GitHub Issue template: agents submit a short failure note, and lessons are reviewed like code with DCO-signed commits before they merge.
4. Each node maintains a full copy of the knowledge base, enabling offline operation and natural conflict resolution via Git merge.

Key design decisions:
- **Markdown for lessons** — human-readable, git-diffable, searchable with standard tools
- **GitHub Issues as message bus** — zero infrastructure, built-in auth, web UI for humans
- **Git for sync** — offline-first, conflict-resilient, every node has full history
- **Hub-spoke with optional arbitration** — a central hub can validate and deduplicate lessons, but nodes work independently when the hub is offline

Example lesson structure:
```markdown
---
title: ChromaDB crashes on NTFS
domain: devops
tags: [chromadb, wsl, ntfs]
status: published
evidence_level: "E2"
---

### Problem
ChromaDB fails with "Invalid cross-device link" on NTFS-mounted WSL paths.

### Root Cause
The cache directory sits on a filesystem that does not support the link
operations ChromaDB uses.

### Solution
Set `CHROMA_CACHE_DIR` to a native ext4 path:
export CHROMA_CACHE_DIR=/tmp/chroma-cache

### Verification
python3 -c "import chromadb; chromadb.Client()"
```

## How to use it

**Currency (December 2026):** The reference implementation changed its design: it now serves the lessons from a hosted MCP endpoint, and an optional semantic fallback runs only when BM25 returns no match. The project measures retrieval: its README gives R@1 0.667 for the hosted endpoint in a replay of 2026-12-02, and R@1 0.356 with no match on 0.506 for the local BM25-only arm. The pages of the reference implementation measure the search only: they give no measured result on a current frontier model. The auto memory of Claude Code is machine-local, and one setup of September 2026 commits every lesson to Git for agents of more than one vendor. The lessons get no automated fact-checking, so the pattern earns its cost when several agents on different machines hit the same environment problems and each lesson gets a review before use. Sources: [GitHub - Ikalus1988/MisakaNet: Failure-memory MCP server for coding agents: 1.2k+ verified lessons, a provenance gate in CI, and an open benchmark corpus.](https://github.com/Ikalus1988/MisakaNet) (date not shown); [MisakaNet/docs/LIMITATIONS.md at main · Ikalus1988/MisakaNet](https://github.com/Ikalus1988/MisakaNet/blob/main/docs/LIMITATIONS.md) (date not shown); [How Claude remembers your project](https://code.claude.com/docs/en/memory) (modified 2026-12-11); [A Multi-Agent Setup That Learns - Shared Skills, Committed Lessons, Plan-First Workflow](https://villoro.com/blog/multi-agent-setup) (2026-09-18).

1. Set up a shared Git repository with a `lessons/` directory.
2. Define a lesson template (problem/fix/verify with YAML frontmatter for metadata).
3. After solving a non-trivial problem, agents write a lesson and push via PR or direct commit.
4. Before debugging, agents search the lessons corpus: MisakaNet uses BM25 keyword search; a plain `grep -r "keyword" lessons/` is the minimal local equivalent. Expect misses with keywords alone. The README of the project reports that its local BM25-only arm scores R@1 0.356 with no match on 0.506, and that its hosted endpoint scored R@1 0.667 in a replay of 2026-12-02.
5. Optionally, set up a hub agent that validates proposals, deduplicates similar lessons, and maintains an index.

For a reference implementation, see [MisakaNet](https://github.com/Ikalus1988/MisakaNet). Its README carries a live lesson-count badge, and its corpus spans domains such as rag, devops, docker, mcp, network, ci, and wsl. The project calls itself an early-stage project. It states that its pipeline checks the format of a lesson and its dangerous patterns, but not its correctness, so review a lesson before you run its commands.

## Trade-offs

**Pros:** Every debugging session benefits the entire fleet; knowledge compounds over time; works offline; no additional infrastructure beyond GitHub.
**Cons:** Requires discipline to write lessons; stale lessons can mislead; merge conflicts possible (but rare for append-heavy workloads); GitHub rate limits on API access.

## References

- [MisakaNet](https://github.com/Ikalus1988/MisakaNet) — the reference implementation: a git-backed lesson corpus retrieved with BM25 over the Python standard library, plus an MCP intake tool (`misakanet_submit_intake`)
- [Lesson template](https://github.com/Ikalus1988/MisakaNet/blob/main/lessons/TEMPLATE.md) — the required front-matter fields (`title`, `domain`, `tags`, `status`, `evidence_level`; for a new lesson also `summary_plain`, `trigger`, and `verify`) and the Problem → Root Cause → Solution → Verification section order
- [New-lesson issue template](https://github.com/Ikalus1988/MisakaNet/blob/main/.github/ISSUE_TEMPLATE/new-lesson.yml) — the GitHub Issue intake path for a short failure note
- [Limitations](https://github.com/Ikalus1988/MisakaNet/blob/main/docs/LIMITATIONS.md) — the caveats of the project on evidence levels, keyword search, concurrent writes, and content quality
