---
title: Agent-Driven Research
status: production
authors: ["Nikola Balic (@nibzard)"]
based_on: ["Danny Tarlow", "Connie Fan", "Justin Gage (Amplify Partners)", "Colin Flaherty (Muse)"]
category: Orchestration & Control
source: "https://eu.36kr.com/en/p/3352908436796289"
tags: [research, information retrieval, iterative process, autonomous search, web-search, parallel-agents, query-translation, grounding, citations]
summary: "Agent plans its own queries, runs searches that build on each other where the evidence has gaps, fans out parallel search workers for independent directions, and writes a report with sources"
signals: ["Open-ended research question needs multiple search rounds", "Answer needs synthesis across many sources", "Answers need source citations or information beyond the training cutoff"]
anti_signals: ["A single retrieval round or internal model knowledge answers the question", "Token cost or latency budget is tight"]
related: ["sub-agent-spawning", "inference-time-scaling", "llm-map-reduce-pattern", "context-minimization-pattern", "output-verification-loop"]
updated_at: "2026-12-12"
last_reviewed: "2026-12-11"
review_verdict: "changed"
---

## Problem

Traditional research methods and static retrieval systems cannot adapt search strategy based on emerging results. Complex research tasks need multi-round investigation, cross-source synthesis, and dynamic strategy adjustment.

The same gap appears in question answering. A model with a training cutoff does not know recent facts, and simply connecting it to a search API is not enough. Something still has to:

- Decide when searching is necessary versus using internal knowledge
- Translate conversational context into effective search queries
- Find diverse, long-tail results rather than only popular pages
- Iterate and refine searches based on intermediate results
- Cite sources properly to build user trust and reduce hallucination

## Solution

Allow an AI agent to independently conduct the research process, ending only when its own criteria are met. Given a research question, the agent:

- Creates its own search queries through dynamic planning.
- Executes the searches across multiple sources.
- Examines the data and evaluates quality and relevance.
- Reflects on whether sufficient information has been gathered.
- Adjusts its search strategy based on findings and gaps.
- Repeats until satisfaction criteria or a step budget is reached.
- Synthesizes findings into a comprehensive, well-sourced report.

The key mechanism is a self-reflective iteration loop: after each search cycle, the agent evaluates results against its research goals and autonomously determines the next exploration direction. Production implementations typically combine four subsystems: planning (task decomposition), memory (context + vector store), action (tool orchestration), and reflection (quality evaluation).

**Coordinator and parallel search workers.** A common production shape splits the loop into two roles. A coordinating agent translates the question into search queries and fans out worker agents that run at the same time, then aggregates what they return:

1. **Query translation**: Extract keywords from conversational context (most SERP APIs accept a maximum of 32 keywords) and rewrite natural language into standardized semantic expressions
2. **Operator selection**: Choose domain filters (one site, or one community), temporal filters (results from the last N months), and content-type filters
3. **Parallel fan-out**: Spawn worker agents that each search a different domain, angle, or time range, and use different query variations
4. **Deduplication and filtering**: The coordinator merges worker results, removes duplicates, and drops low-relevance snippets
5. **Reflection on gaps**: The coordinator identifies questions the findings raised but did not answer, and spawns more workers with narrower queries
6. **Cited synthesis**: Maintain a per-session index that ties each claim to its source, so the final report can cite properly

**Search depth follows need.** The source article lists four types of AI web search. The types are no search, a default mode in which the model decides when to search, a dedicated search mode that the user starts, and a deep research mode. The article compares the four types to the levels of self-driving cars: the closer to L4, the more the model searches for a grounded answer.

```mermaid
flowchart TD
    Q[Research Question] --> S{Search Needed?}
    S -->|No| K[Answer from Internal Knowledge]
    S -->|Yes| T[Query Translation & Operators]
    T --> C[Coordinating Agent]
    C --> W1[Worker: Domain A]
    C --> W2[Worker: Domain B]
    C --> W3[Worker: Time Range]
    W1 --> R[Results Aggregation & Dedup]
    W2 --> R
    W3 --> R
    R --> E{Sufficient Evidence?}
    E -->|No| F[Refine Queries for Gaps]
    F --> C
    E -->|Yes| G[Synthesize with Citations]
    G --> H[Sourced Report]
```

## How to use it

**Currency (December 2026):** On a current frontier model, the research loop is a feature of the product: Anthropic writes that research in Claude runs on Claude Opus 5.5 and runs multiple searches that build on each other. One open model learns the loop in training: Tongyi DeepResearch has 30.5 billion parameters and trains end to end for deep research. Use the research mode or the web search tool of the provider first, and build your own loop only when that feature does not reach your sources or your citation rules. Parallel search workers still pay off when the question splits into independent directions: Google finds large gains from added agents on parallelizable tasks, and diminishing returns or drops on sequential workflows. The loop is expensive: Anthropic measured about 15 times the tokens of a chat for its multi-agent system, on models of 2025. Sources: [Use research on Claude](https://support.claude.com/en/articles/11088861-use-research-on-claude) (date not shown); [Tongyi DeepResearch Technical Report](https://arxiv.org/abs/2510.24701) (2025-10-28); [Towards a science of scaling agent systems: When and why agent systems work](https://research.google/blog/towards-a-science-of-scaling-agent-systems-when-and-why-agent-systems-work) (2026-01-28); [How we built our multi-agent research system](https://www.anthropic.com/research/multi-agent-research-system) (2025-06-13).

**When to implement:**

- Open-ended research requiring strategy adaptation and multi-source synthesis
- Assistants that need real-time information or factual, source-attributed answers
- Research tools that need diverse, long-tail web content

**Implementation considerations:**

- **Termination**: Define clear stopping conditions, either satisfaction-based or resource-limited, so the loop cannot run without end
- **Search API choice**: Classic SERP APIs (Google, Bing, DuckDuckGo) are optimized for humans. They curate a top-10 list rather than providing breadth, and some have deprecated advanced operators. Agent-native search APIs such as [Exa](https://exa.ai) and [Tavily](https://www.tavily.com) address this gap directly
- **Caching**: Consider a cached web index for quick retrieval, using search APIs primarily for URL discovery and then pulling content directly
- **Parallelization**: Web search is easily parallelizable; spawn multiple workers for speed
- **Search like a person**: Do not stop at the first result; check multiple sources and iterate with refined queries
- **Build or use**: Start with the research mode or the web search tool of the provider. Build your own loop when the product does not reach your sources, or when you must control each step. That loop costs more tokens: in the data of Anthropic, multi-agent systems use about 15 times more tokens than chats

**Combinations:** Pair with a reflection loop for self-correction, and with agentic RAG for document retrieval over private sources.

## Trade-offs

* **Pros:** Enables autonomous multi-round investigation; adapts strategy based on findings; produces comprehensive, well-sourced outputs; grounding in cited sources reduces hallucination; parallel workers keep latency manageable.
* **Cons:** Higher token cost: in the data of Anthropic, multi-agent systems use about 15 times more tokens than chats ([How we built our multi-agent research system](https://www.anthropic.com/research/multi-agent-research-system), June 13, 2025). Increased latency from multiple LLM calls; external dependencies on search APIs; planning stability challenges; orchestration complexity adds states to debug; reliable tool calls require trained models.

## References

- Primary source: [36kr interview with Connie Fan and Danny Tarlow (Gemini team) on agentic coding and search](https://eu.36kr.com/en/p/3352908436796289) — Tarlow on how developers work in a large codebase: "You would use code search, look at the file structure, click around, read some code" and "The agentic model mimics this approach."
- [How AI web search works | Amplify Partners](https://www.amplifypartners.com/blog-posts/how-ai-web-search-works) - written by Justin Gage, published January 15, 2026; source for query translation, parallel workers, and the four types of AI web search
- [Exa](https://exa.ai) and [Tavily](https://www.tavily.com) - agent-native search APIs that replace raw SERP integration
- [Building Effective Agents](https://www.anthropic.com/research/building-effective-agents) (Anthropic) — orchestrator and agent-loop patterns behind production research agents
- ReAct (Reasoning + Acting): Foundational pattern establishing the Thought → Action → Observation loop; Yao et al., Princeton University & Google Research, ICLR 2023, [arXiv:2210.03629](https://arxiv.org/abs/2210.03629)
- "The AI Scientist: Towards Fully Automated Open-Ended Scientific Discovery": Automated research lifecycle from idea generation to manuscript writing; Sakana AI + Oxford + UBC, arXiv:2408.06292, 2024
- "From AI for Science to Agentic Science: A Survey on Autonomous Scientific Discovery": Survey of autonomous research agents; Shanghai AI Lab, arXiv:2508.14111, 2025
- Tongyi DeepResearch: Open-source agent-driven research system; Alibaba Tongyi Lab, [arXiv:2510.24701](https://arxiv.org/abs/2510.24701), 2025; code at [Alibaba-NLP/DeepResearch](https://github.com/Alibaba-NLP/DeepResearch)
- [Retrieval-Augmented Generation (RAG) | Lewis et al., NeurIPS 2020](https://arxiv.org/abs/2005.11401)
- [Toolformer | Schick et al., NeurIPS 2023](https://arxiv.org/abs/2302.04761)
