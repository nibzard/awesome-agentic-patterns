---
title: Session-Scoped Context Runtime for Agent Tools
status: proposed
authors: ["Yves Gugger (@yvgude)"]
based_on: ["Anthropic Model Context Protocol Specification", "LeanCTX (contributor-owned reference implementation by @yvgude)"]
category: "Context & Memory"
source: "https://github.com/yvgude/lean-ctx"
tags: [mcp, context-compression, session-cache, agent-tools, coding-assistants]
summary: "Interpose a context runtime that caches structured reads and normalizes tool output so sessions reuse compact representations instead of repeating raw tokens."
signals: ["Coding agents read the same files and command outputs many times per session", "Repeated raw tool output drives up cost and latency", "The host can route tools through an MCP server"]
anti_signals: ["Short sessions with few repeated reads", "Agents cannot be pointed at the runtime consistently"]
tools: [mcp-server, editor-integration]
domains: [coding]
updated_at: "2026-12-16"
last_reviewed: "2026-12-12"
review_verdict: "changed"
---

## Problem

Coding agents read the same files and command outputs many times per session. Each hop typically pastes full text into the model context, so cost and latency grow with repetition and verbosity even when the underlying artifact has not changed.

## Solution

Introduce a **context runtime** alongside the agent—commonly as an MCP server—that owns how workspace state enters the model:

1. **Cached reads** for read operations with cheap revalidation (for example, file mtime) so identical reads return compact references instead of full payloads.
2. **Structured read modes** (for example, dependency maps, signatures, diffs, or task-filtered excerpts) so the agent requests the smallest representation that still supports the next decision.
3. **Normalized tool channels** so shell and search results pass through compressing adapters where patterns are stable (for example, common `git` or package-manager shapes).

The runtime sits between the IDE or host and the model: tools call into it first; it returns compact, typed context and records what is already hot in-session.

The reference implementation has outgrown the session scope: lean-ctx now also persists session memory and a project knowledge graph across chats (task and fact history that survives compaction), exports that state as a portable `.ctxpkg` package, which the README marks as research and experimental, and enforces configured path permissions, content filters, and context budgets on calls that pass through it. Treat the pattern as a workspace-level context layer with a session-scoped cache, not a cache that dies with the session.

```pseudo
on_tool_read(path, mode):
  if cache_valid(path): return cache_entry(path, mode)
  ast_or_text = load_and_parse(path)
  projected = project(ast_or_text, mode)  // map | signatures | diff | ...
  store_cache(path, mode, projected)
  return projected
```

## How to use it

**Currency (December 2026):** The revision of 2026-07-28 of MCP removed the protocol session, so a server that needs state across calls passes a server-minted handle as an ordinary tool argument. Most current Claude models have a 1M-token window, and on Claude Opus 5.5 a cache read costs $0.20 per million tokens next to $4 for input. Compact output still pays in one report: a team cut its cost per turn by 38% when it capped each tool output (2026-08-18; the article ran that test on DeepSeek). The vendor of the reference implementation states the condition of a payoff: daily use, sessions with much shell output, and a medium or large repository. The same vendor withdrew its earlier compression table and reports no quality study with and without the tool, so measure on your own repository first. Sources: [Key Changes](https://modelcontextprotocol.io/specification/2026-07-28/changelog) (modified 2026-11-24); [Best practices for Claude Code](https://code.claude.com/docs/en/best-practices) (modified 2026-12-11); [Claude Opus 5.5](https://platform.claude.com/docs/en/models/opus-5-5/overview) (date not shown); [Context Engineering in 2026: Why We Stopped Compacting Our Agent's Context](https://www.louisbouchard.ai/context-engineering-2026) (2026-08-18); [GitHub - yvgude/lean-ctx: LeanCTX is the Context Gateway for AI Systems.](https://github.com/yvgude/lean-ctx) (date not shown).

- Expose read, search, shell, and tree operations through the runtime so routing is consistent.
- Give the cache its scope with an explicit handle. The revision of 2026-07-28 of MCP has no protocol session, and a server that needs state across calls passes server-minted handles as ordinary tool arguments.
- Default to a neutral automatic mode, then tighten to maps or signatures when the task only needs structure.
- Invalidate or refresh on explicit edits, branch changes, or when the host signals a new subagent boundary.
- Pair with existing context hygiene patterns (for example, auto-compaction or minimization) so hot cache entries still respect global window budgets.

## Trade-offs

- **Pros:** Fewer redundant tokens on repeated exploration; easier enforcement of “structure-first” context; can centralize policy for what leaves the workspace.
- **Cons:** Additional moving parts and correctness responsibility (cache staleness, mode selection bugs); host integration work; behavior differs from stock tools unless agents are pointed at the runtime consistently.
- **Evidence caveat:** the only public implementation cited here is the tool author's own repository (4.0k stars on 2026-12-12); no independent production adoption has been verified, so treat the reported compression behavior as vendor-reported until you measure it.

## References

- lean-ctx (reference implementation; the open-source engine is under Apache-2.0): https://github.com/yvgude/lean-ctx
- Model Context Protocol specification: https://modelcontextprotocol.io/
- Related catalogue patterns: [MCP Pattern Server for Coding Assistants](mcp-pattern-server-for-coding-assistants.md), [Context-Minimization Pattern](context-minimization-pattern.md), [Semantic Context Filtering Pattern](semantic-context-filtering.md)
- Distinct from [Semantic Context Filtering Pattern](semantic-context-filtering.md): that pattern transforms one raw input (HTML, API response) into its semantic elements at the edge, while this one interposes a persistent runtime that caches and projects every workspace read across a session
