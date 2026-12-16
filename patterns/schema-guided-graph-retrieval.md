---
title: Schema-Guided Graph Retrieval for Multi-Hop Reasoning
status: emerging
authors:
  - Nikola Balic (@nibzard)
based_on:
  - Hanson Dong (Tencent Cloud ADP)
  - Siyu An (Tencent Cloud ADP)
category: Context & Memory
source: https://github.com/TencentCloudADP/youtu-graphrag
tags:
  - graphrag
  - schema-guided
  - multi-hop-reasoning
  - query-decomposition
  - type-filtered-retrieval
  - knowledge-graph
  - schema-evolution
  - community-detection
summary: >-
  Use one shared domain schema to align graph construction, schema evolution,
  query decomposition, and typed retrieval so multi-hop reasoning over private
  knowledge stays precise as domains change.
signals: ["Multi-hop questions over private or domain-specific knowledge", "Flat chunk retrieval returns too much irrelevant context", "Domain ontology is stable enough to define types up front"]
anti_signals: ["Simple vector search already gives enough precision", "No capacity for upfront schema design and ongoing governance"]
updated_at: '2026-12-16'
last_reviewed: '2026-12-14'
review_verdict: 'contested'
---

## Problem

Complex QA over private or domain-specific corpora often needs more structure than flat chunk retrieval, but naive GraphRAG systems still fail in predictable ways:

- **Retrieval is too broad:** entity, relation, keyword, and summary nodes all compete during search, so evidence gets noisy.
- **Question decomposition is disconnected from storage:** the planner breaks a query into sub-questions without knowing which entity types or relations actually exist in the graph.
- **Domain transfer is expensive:** each new corpus needs hand-tuned ontology work or brittle prompt rewrites.
- **Large graphs become hard to navigate:** even when the graph is correct, retrieval quality drops as the system lacks higher-level abstractions for routing.

The core issue is misalignment. Construction, retrieval, and reasoning each use different assumptions about the domain, so the graph accumulates structure that the retriever cannot reliably exploit.

## Solution

Treat the schema as the control surface for the entire GraphRAG pipeline, not just an extraction hint.

The same schema should guide:

1. **Graph construction:** define seed entity types, relations, and attributes that bound extraction.
2. **Schema evolution:** let the extraction stage propose high-confidence additions when new domains require new types.
3. **Hierarchical graph organization:** build higher-level keyword or community layers so retrieval can move across abstractions, not only raw triples.
4. **Query decomposition:** prompt an agent with the same schema to produce focused sub-questions plus the node, relation, and attribute types likely involved.
5. **Typed retrieval:** filter or bias retrieval toward those schema types before scoring and aggregating evidence.
6. **Parallel evidence gathering:** run the decomposed sub-questions concurrently, then merge triples and chunk evidence for final reasoning.

```text
schema = load_seed_schema()

graph = build_graph(
  documents,
  schema=schema,
  allow_schema_evolution=true
)

graph = add_keyword_and_community_layers(graph)

plan = decompose_question(
  question,
  schema=schema
)
# returns:
# {
#   sub_questions: [...],
#   involved_types: { nodes: [...], relations: [...], attributes: [...] }
# }

evidence = parallel_map(plan.sub_questions, sub_q =>
  retrieve(
    graph,
    query=sub_q,
    type_filter=plan.involved_types
  )
)

answer = reason_over(merge(evidence))
```

```mermaid
graph TD
    A[Seed Schema] --> B[Graph Construction]
    B --> C[Schema Evolution]
    C --> D[Hierarchical Graph]
    A --> E[Query Decomposition]
    D --> F[Typed Retrieval]
    E --> F
    F --> G[Parallel Sub-question Search]
    G --> H[Evidence Merge + Reasoning]
```

The distinctive move is not "use a graph" by itself. It is **reusing one schema across ingestion, planning, and retrieval** so the system can ask better sub-questions, search a narrower part of the graph, and adapt to new domains without redesigning the whole stack.

## Evidence

- **Evidence Grade:** `high` (peer-reviewed)
- **Peer review:** the Youtu-GraphRAG paper was accepted at ICLR 2026 (announced in the repository news, January 2026).
- **Reported results:** the paper's abstract reports moving the Pareto frontier "with up to 90.71% saving of token costs and 16.62% higher accuracy" over state-of-the-art baselines across six benchmarks; the repository tagline quotes 33.6% lower token cost at the frontier.
- **Most Valuable Findings:** the repository contains concrete implementations of schema-guided decomposition, filtering in the knowledge tree, parallel sub-question execution, and schema evolution during extraction, with news entries through February 2026.
- **Supporting benchmark:** the project publishes AnonyRAG, a fair anonymous dataset built to test retrieval performance against knowledge leakage from LLM or embedding pretraining.
- **Benchmark provenance:** two of the six benchmarks of the paper come from the team of the paper: the GraphRAG-Bench page lists Junnan Dong, Qian-wen Zhang, Di Yin, Xing Sun, and Xiao Huang among its authors, and the paper proposes the AnonyRAG datasets to prevent knowledge leaking.
- **Unverified / Unclear:** generality across domains and the exact contribution of each subsystem outside the project's evaluation setup.

## How to use it

**Currency (December 2026):** No page that this review opened tests the schema-guided pipeline on a current frontier model: the paper of 2025 measures it on DeepSeek-V3-0324 and Qwen3-32B. A preprint of May 2026 evaluates five frontier models with a 1M-token window, and finds single-fact retrieval at 1M tokens essentially solved on the three strongest, among them Claude Opus 4.7 and GPT-5.5. Multi-hop accuracy decays between 512K and 1M on some of the five models, and a study of June 2026 on Claude 3.7 Sonnet finds that simpler RAG variants give competitive performance at lower cost. That study also finds that an agent with a few tools scores higher than GraphRAG, and that more retrieval does not improve answer quality in proportion. The pattern earns its cost for multi-hop questions over a private corpus too large for the context window, when the schema is stable and a test on your base model confirms the gain. Sources: [Youtu-GraphRAG: Vertically Unified Agents for Graph Retrieval-Augmented Complex Reasoning](https://arxiv.org/html/2508.19855v3) (2025-09-03); [Retrieval and Multi-Hop Reasoning in 1M-Token Context Windows: Evaluating LLMs on Classical Chinese Text](https://arxiv.org/abs/2605.02173) (2026-05-04); [Is GraphRAG Needed? From Basic RAG to Graph-/Agentic Solutions with Context Optimization](https://arxiv.org/abs/2606.25656) (2026-06-24).

Use this pattern when:

- you need multi-hop reasoning over private or domain-specific knowledge;
- flat chunk retrieval produces too much irrelevant context;
- your domain has a stable enough ontology to define useful types up front;
- you want a GraphRAG system that can expand into adjacent domains without rebuilding everything.

Implementation guidance:

1. Start with a **small seed schema**. Define only the entity, relation, and attribute types that materially improve retrieval quality.
2. Store `schema_type` on extracted nodes and relations so the retriever can use it later.
3. Have the decomposer return both **sub-questions** and **involved schema types**. Without the second output, decomposition does not help retrieval much.
4. Apply typed filtering or typed ranking before global semantic search.
5. Add keyword/community layers only after the base graph works. They help large graphs, but they are not a substitute for good schema design.
6. Put strict thresholds around schema evolution. Otherwise the graph will drift into ontology sprawl.
7. Evaluate separately for:
   - retrieval precision/recall,
   - answer accuracy,
   - token cost,
   - latency added by decomposition and graph traversal.

## Trade-offs

**Pros:**

- Improves retrieval precision by narrowing search to relevant schema types.
- Makes multi-hop questions easier to answer through explicit sub-question planning.
- Creates a cleaner domain-transfer path than fully hand-crafted ontologies.
- Produces more interpretable reasoning traces than flat dense retrieval alone.
- Supports combining low-level evidence with higher-level community summaries.

**Cons:**

- Requires upfront schema design and ongoing governance.
- Bad schema choices can hide relevant evidence instead of improving search.
- Schema evolution can introduce noisy or overlapping types if left unchecked.
- More moving parts than simple vector search: extraction, graph maintenance, decomposition, typed retrieval, and aggregation.
- Parallel sub-question retrieval improves coverage but increases orchestration complexity and latency variance.
- Sources of 2026 do not settle the value of a graph for a current model. On Claude 3.7 Sonnet, one study finds that simpler RAG variants give competitive performance at lower cost, and that an agent with a few tools scores higher than GraphRAG. The same study finds that more retrieval does not improve answer quality in proportion. On five frontier models with a 1M-token window, multi-hop accuracy decays between 512K and 1M tokens for some models.

## References

- [Youtu-GraphRAG repository](https://github.com/TencentCloudADP/youtu-graphrag) (ICLR 2026; AnonyRAG anti-leakage benchmark; enterprise edition launched on Tencent Cloud ADP, February 2026)
- [Youtu-GraphRAG paper entry on arXiv](https://arxiv.org/abs/2508.19855) (accepted at ICLR 2026; abstract reports up to 90.71% token-cost saving and 16.62% higher accuracy)
- Related: [Agentic Search Over Vector Embeddings](agentic-search-over-vector-embeddings.md)
- Related: [Agent-Driven Research](agent-driven-research.md)
