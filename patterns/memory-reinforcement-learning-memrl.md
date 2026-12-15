---
title: Memory Reinforcement Learning (MemRL)
status: proposed
authors:
  - Nikola Balic (@nibzard)
based_on:
  - >-
    Shengtao Zhang, Jiaqian Wang, et al. (Shanghai Jiao Tong University, Xidian
    University, MemTensor)
category: Learning & Adaptation
source: 'https://arxiv.org/abs/2601.03192'
tags:
  - reinforcement-learning
  - episodic-memory
  - self-evolution
  - value-aware-retrieval
  - runtime-learning
  - stability-plasticity
slug: memory-reinforcement-learning-memrl
id: memory-reinforcement-learning-memrl
summary: "Stores memories with learned utility scores, retrieves by similarity then re-ranks by utility, and updates scores from outcomes while the LLM stays frozen"
signals: ["Multi-step tasks with clear success or failure signals", "Similar past solutions retrieved by RAG often fail", "The same task distribution repeats over many episodes, so that the memory bank can learn from rewards", "Fine-tuning is too expensive"]
anti_signals: ["Single-turn queries, or a task that occurs only once", "No clear reward signal", "Tasks are highly diverse with no repeating patterns"]
updated_at: '2026-12-14'
last_reviewed: '2026-12-14'
review_verdict: 'scoped'
---

## Problem

LLMs struggle with **runtime self-evolution** due to the stability-plasticity dilemma:

- **Fine-tuning**: Computationally expensive and prone to catastrophic forgetting
- **RAG/memory systems**: Rely on semantic similarity that retrieves noise
- **No utility learning**: Can't distinguish high-value strategies from semantically similar but ineffective ones

Standard retrieval assumes "similar implies useful," but that's often wrong. A semantically relevant past solution might actually be a bad approach for the current task.

## Solution

**MemRL** transfers reinforcement learning from parameter space to context space: instead of updating model weights, it learns utility scores on episodic memories. The LLM stays frozen; only memory utilities evolve.

**Core idea:** Instead of just retrieving by similarity, rank memories by how well they've worked in the past.

**Memory triplet structure:**

- **Intent**: What the user asked for (embedded)
- **Experience**: What the agent tried (solution trace)
- **Utility**: How well it worked (learned score, updated over time)

**Two-phase retrieval:**

1. **Phase A - Semantic filter**: Find semantically similar memories
2. **Phase B - Utility ranking**: Re-rank by learned utility scores

This filters out "distractor" memories that look relevant but historically lead to poor outcomes.

```mermaid
graph LR
    A[Query] --> B[Find Similar Memories]
    B --> C[Rank by Utility Scores]
    C --> D[Use Top Memories]
    D --> E[Get Result]
    E --> F[Update Utilities]
    F --> G[Store New Experience]

    style C fill:#e8f5e9,stroke:#388e3c,stroke-width:2px
    style F fill:#e3f2fd,stroke:#1976d2,stroke-width:2px
```

## Evidence

- **Evidence Grade:** `medium` - Strong theoretical foundation, limited production validation
- **Key Finding:** MemRL solves the stability-plasticity dilemma by avoiding weight updates entirely (Kirkpatrick et al., 2017)
- **Related Validation:** Reflexion achieved 91% vs 80% baseline on HumanEval using verbal RL with episodic memory (Shinn et al., 2023)
- **Unclear:** Production deployment data and long-term utility convergence

## How to use it

**Currency (December 2026):** The only source of results is the preprint of the authors of the method, in version 2 of 2026-02-12. After 10 epochs of runtime learning, it reports gains over the strongest memory baseline on GPT-4o, GPT-4o-mini, GPT-5-mini, and Gemini-3-pro. A memory bank trained by Gemini-3-pro raised the success rate of GPT-5.2(High) on HLE from 0.354 to 0.571; the paper attributes the gain on HLE to memorization of specific solutions. The listing of arXiv for "episodic memory" and "reinforcement learning" (47 results) and the web searches of the review show no report of a deployment in production. The pattern earns its cost when one task distribution repeats with a reward signal; the paper says that an industrial deployment may need a high task density. Sources: [MemRL: Self-Evolving Agents via Runtime Reinforcement Learning on Episodic Memory](https://arxiv.org/html/2601.03192v2) (2026-02-12).

**Basic implementation:**

1. **Store experiences with utility scores**

   ```python
   memory_bank.append({
       "intent": embed(query),
       "experience": solution_trace,
       "utility": 0.5  # initial score, learned over time
   })
   ```

2. **Retrieve with utility ranking**

   ```python
   # First: filter by similarity
   candidates = similar_memories(query, threshold=0.7)

   # Then: re-rank by utility
   ranked = sorted(candidates, key=lambda m: m.utility, reverse=True)
   context = ranked[:k]
   ```

3. **Update utilities based on outcomes**

   ```python
   reward = 1 if success else 0
   for mem in retrieved_contexts:
       mem.utility += learning_rate * (reward - mem.utility)
   ```

**Why this works:**
- Successful memories get higher scores, retrieved more often
- Failed memories get downranked, even if semantically similar
- Frozen LLM stays stable; only memory utilities evolve
- Agent self-improves through runtime experience

## Trade-offs

**Pros:**

- No catastrophic forgetting (frozen LLM)
- Self-improves from experience
- Filters out "look-alike" bad solutions
- No retraining needed

**Cons:**

- Need reliable success/failure signals
- Memory overhead grows over time
- Cold start: needs episodes to learn
- More complex than basic RAG

**When to use:**
- Multi-step tasks with clear success signals
- Reusable problem-solving patterns
- Can't afford fine-tuning

**When NOT to use:**
- Single-turn queries
- No clear reward signals
- Highly diverse tasks (no patterns)

## References

* [MemRL: Self-Evolving Agents via Runtime Reinforcement Learning on Episodic Memory](https://arxiv.org/abs/2601.03192) - Shengtao Zhang, Jiaqian Wang, et al. (v1 January 2026; [v2](https://arxiv.org/abs/2601.03192v2) February 2026 is the current revision)
* [Neural Episodic Control](https://arxiv.org/abs/1703.01988) - Pritzel et al. (2017) - Foundation for episodic memory in RL
* [Reflexion: Language Agents with Verbal Reinforcement Learning](https://arxiv.org/abs/2303.11366) - Shinn et al. (2023) - Demonstrates episodic memory value (91% vs 80% on HumanEval)

Distinct from [Episodic Memory Retrieval & Injection](episodic-memory-retrieval-injection.md), which filters by scope and ranks by similarity, recency, and a utility score set by hand: MemRL adds learned utility scores that reorder what gets retrieved, with the LLM frozen. Related patterns: Memory Synthesis from Execution Logs (complements), Agent Reinforcement Fine-Tuning (alternative to).
