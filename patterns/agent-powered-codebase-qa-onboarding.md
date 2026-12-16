---
title: Agent-Powered Codebase Q&A / Onboarding
status: production
authors: ["Nikola Balic (@nibzard)"]
based_on: ["Lukas Möller (Cursor)", "Aman Sanger (Cursor)"]
category: Context & Memory
source: "https://www.youtube.com/watch?v=BGgsoIgbT_Y"
tags: [code-understanding, onboarding, q&a, retrieval, search, context-awareness, knowledge-base]
summary: "Agent indexes the codebase with embeddings and code graphs and answers natural-language questions about where code is and how it behaves"
signals: ["An organization already runs a code search or retrieval index over a large repository, and the agent queries it", "Developers onboard to a large or unfamiliar codebase and ask where code is and how it behaves", "The harness supplies a prebuilt index as its search tool, as the codebase indexing of Roo Code does"]
anti_signals: ["A current Claude model in Claude Code answers the questions with its own search tools and the built-in Explore agent, so there is no index to build", "Codebase is small enough to read directly", "Team cannot keep indexes current as code changes"]
related: ["precomputed-code-graph-lookup", "agentic-search-over-vector-embeddings", "curated-code-context-window", "dynamic-context-injection"]
updated_at: "2026-12-16"
last_reviewed: "2026-12-11"
review_verdict: "scoped"
---

## Problem

Understanding a large or unfamiliar codebase can be a significant challenge for developers, especially when onboarding to a new project or trying to debug a complex system. Manually searching and tracing code paths is time-consuming.

## Solution

Leverage an AI agent with retrieval, search, and question-answering capabilities to assist developers in understanding a codebase. The agent can:

- **Index the codebase** using semantic embeddings, AST parsing (for example, Tree-sitter), and code graphs that capture symbol relationships
- **Respond to natural language queries** about code behavior, location of features, and component interactions
- **Support multiple query types**: location ("Where is X implemented?"), behavioral ("What happens when Y?"), impact ("What modules are affected?"), and relationship queries
- **Generate documentation** and summaries automatically from code analysis

Effective systems combine semantic search (embeddings) with structural understanding (code graphs) for repository-scale context, not just file-level analysis.

## Example

```mermaid
sequenceDiagram
    Developer->>Agent: "Where is the database connection configured?"
    Agent->>Codebase: Search/Analyze
    Agent-->>Developer: "It's configured in `config/database.js` and used by the `UserService`."
```

## Evidence

- **Practitioner reports:** the Cursor team (Cursor is now Grok Build) describes Q&A and search as one use case when onboarding to an unfamiliar codebase (see quoted remarks in References)
- **Shipped products:** agentic codebase Q&A is a standard capability of current coding agents, for example Cursor (https://cursor.com/docs) and Claude Code's codebase search workflows (https://code.claude.com/docs/en/common-workflows)
- **Research:** RepoAgent generates repository-level documentation with LLMs (EMNLP 2024); SWE-agent shows agent-computer interfaces enable autonomous software engineering (NeurIPS 2024)

## How to use it

**Currency (December 2026):** In Claude Code on current Claude models, a question about a codebase needs no index that you build. Claude delegates broad searches to its built-in Explore agent, and the recipe for a new codebase is a plain prompt in a fresh session. Cursor, whose site now shows the name Grok Build, also gives fewer details up front and lets the agent pull context with tools such as grep and semantic search. The pattern is valid when your organization already runs a code search or retrieval index over a large repository, or when your harness supplies that index as a search tool. Sources: [Best practices for Claude Code](https://code.claude.com/docs/en/best-practices) (modified 2026-12-11); [Common workflows](https://code.claude.com/docs/en/common-workflows) (modified 2026-12-08); [Create custom subagents](https://code.claude.com/docs/en/sub-agents) (modified 2026-12-11); [Set up Claude Code in a monorepo or large codebase](https://code.claude.com/docs/en/large-codebases) (modified 2026-12-08); [Codebase Indexing](https://roocodeinc.github.io/Roo-Code/features/codebase-indexing) (modified 2026-05-15); [Dynamic context discovery](https://cursor.com/blog/dynamic-context-discovery) (2026-01-06).

- Use for onboarding to new codebases, exploring legacy systems, and answering repository-wide questions
- Provide configuration files (for example, CLAUDE.md) with project-specific instructions to guide agent behavior
- Consider MCP (Model Context Protocol) integration for standardized tool and data source connectivity
- Combine single-agent approaches (simpler, lower cost) with multi-agent systems for specialized roles (navigation, QA, documentation)

## Trade-offs

* **Pros:** Accelerates onboarding and codebase understanding; enables natural language exploration of complex systems; scales from single-file to repository-wide context.
* **Cons:** Indexing quality directly impacts answer accuracy; requires ongoing maintenance of code graphs and embeddings as codebases evolve.

## References

- Lukas Möller (Cursor) at 0:03:58: "...when initially getting started with a code base that one might not be too knowledgeable about that using kind of the QA features a lot using a lot of search... doing research in a code base and figuring out how certain things interact with each other."
- Aman Sanger (Cursor) at 0:05:50: "...as you got to places where you're really unfamiliar with Lukas is describing and you're kind of coming into a new code base, it's just there's this massive step function that you get from using these models..."
- Luo, Q., et al. (2024). "RepoAgent: An LLM-Powered Open-Source Framework for Repository-level Code Documentation Generation." [arXiv:2402.16667](https://arxiv.org/abs/2402.16667) - EMNLP 2024
- Yang, J., et al. (2024). "SWE-agent: Agent-Computer Interfaces Enable Automated Software Engineering." [arXiv:2405.15793](https://arxiv.org/abs/2405.15793) - NeurIPS 2024
- Claude Code docs: codebase search and exploration workflows: https://code.claude.com/docs/en/common-workflows
- Cursor documentation: https://cursor.com/docs
- Primary source: https://www.youtube.com/watch?v=BGgsoIgbT_Y
- Related patterns: [Precomputed Code Graph Lookup](precomputed-code-graph-lookup.md) (graph store built offline, queried at run time) and [Agentic Search Over Vector Embeddings](agentic-search-over-vector-embeddings.md) (embedding index plus agentic retrieval) — this pattern covers the interactive Q&A workflow those retrieval mechanisms serve
