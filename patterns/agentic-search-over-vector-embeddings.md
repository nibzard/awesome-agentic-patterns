---
title: Agentic Search Over Vector Embeddings
status: emerging
authors:
  - Nikola Balic (@nibzard)
based_on:
  - Cat Wu (Anthropic)
  - Boris Cherny (Anthropic)
category: Tool Use & Environment
source: >-
  https://every.to/podcast/transcript-how-to-use-claude-code-like-the-people-who-built-it
tags:
  - search
  - vector-embeddings
  - bash
  - grep
  - RAG
  - agentic-RAG
  - maintenance
slug: agentic-search-over-vector-embeddings
id: agentic-search-over-vector-embeddings
summary: "Replaces vector indexes with agent-driven grep, find, and file traversal that searches current file state on demand and refines iteratively"
signals: ["Codebase changes often or has local uncommitted changes", "Team has no dedicated vector infrastructure", "Security-sensitive deployment needs fewer dependencies", "The corpus is code or structured files with exact identifiers, and the token budget allows several search turns per question"]
anti_signals: ["Latency or the token budget cannot cover several search turns per question", "Queries need semantic matching across different terms, or the corpus is a large set of documents", "Model is not capable enough to search iteratively"]
updated_at: '2026-12-15'
last_reviewed: '2026-12-15'
review_verdict: 'scoped'
---

## Problem

Vector embeddings for code search require:

- Continuous re-indexing as code changes
- Handling local uncommitted changes
- Additional security surface area for enterprise deployments
- Infrastructure overhead (embedding models, vector databases)
- Stale indices when developers work on multiple branches

Traditional RAG approaches add complexity that may not be necessary with modern capable LLMs.

## Solution

Replace vector search with **agentic search** using bash, grep, file traversal, and other command-line tools. Modern LLMs are skilled enough at using search tools iteratively to achieve comparable accuracy without the maintenance burden of vector indices.

**Key approach:**

1. **Tool-based search**: Provide grep, ripgrep, find, ls, and other search utilities
2. **Iterative refinement**: Let the agent search multiple times, narrowing results
3. **No pre-indexing**: Search happens on-demand against current file state
4. **Optional MCP integration**: If teams want semantic search, expose it via MCP tool

```pseudo
# Instead of:
vector_db.index(codebase)  # requires continuous updates
results = vector_db.query(embedding(query))

# Use:
agent.call_tool("grep", pattern="function.*authenticate")
agent.call_tool("find", pattern="**/auth/*.ts")
agent.refine_search_based_on_results()
```

## How to use it

**Currency (December 2026):** No page that the review read tests agentic search against a vector index on a named frontier model of December 2026 for code. A blog post of 2026 says that agentic search is often cheaper in total for code-heavy and documentation-heavy use cases, and that embeddings still have a place for other data. A benchmark of 2026 on 326 documents tied on accuracy, but the agent without an index moved about 338 times more tokens on GPT-5.4-nano. One harness of a vendor pairs grep with its own semantic search. The pattern earns its cost for code that changes often, when the token budget allows several search turns per question. Sources: [RAG vs Agentic RAG: why search beats embeddings for code retrieval](https://explainx.ai/blog/rag-vs-agentic-rag-pageindex-2026) (2026-05-07); [Agentic RAG vs. Vectorless Retrieval: A 25-Query Benchmark](https://www.dataworkz.com/blog/agentic-rag-vs-vectorless-retrieval-benchmark) (2026-08-07); [Dynamic context discovery](https://cursor.com/blog/dynamic-context-discovery) (2026-01-06).

**When to use agentic search:**

- Code bases with frequent changes
- Teams without dedicated vector infrastructure
- Security-sensitive deployments (fewer external dependencies)
- Local development where files change constantly
- Multi-branch workflows

**Implementation:**

1. Provide comprehensive search tools (grep, ripgrep, find, fd, ast-grep)
2. Give agent permission to search iteratively
3. Optimize for fast tool execution rather than perfect first results
4. Let agent learn search strategies through system prompts

**Claude Code example:**

Claude Code initially used vector embeddings but switched to pure agentic search for:

- **Cleaner deployment**: No indexing step, works immediately
- **Local changes**: Always searches current file state
- **Security**: Reduced attack surface for enterprise
- **Accuracy**: Comparable results with Sonnet 4+ models

## Trade-offs

**Pros:**

- No indexing infrastructure to maintain
- Always searches current state (no stale results)
- Works with local uncommitted changes
- Simpler security model
- Faster setup for new repositories
- No embedding model costs

**Cons:**

- May require multiple search iterations (more tokens)
- Slower on very large codebases (millions of files)
- Less semantic understanding (e.g., "authentication" vs "login")
- Requires capable models (Sonnet 4+) for good results
- Higher latency for complex queries

## References

* Cat Wu (Anthropic): "We also found that actually Claude is really good and Claude models are really good at agentic search. So you can get to the same accuracy level with agentic search and it’s just a much cleaner deployment story." And: "They’re just really tricky to maintain because you have to continuously re-index the code and they might get out of date and you have local changes."
* Cat Wu: "If you do want to bring semantic search to Claude Code, you can do so via an MCP tool."
* [AI & I Podcast: How to Use Claude Code Like the People Who Built It](https://every.to/podcast/transcript-how-to-use-claude-code-like-the-people-who-built-it)
