---
title: Tree-of-Thought Reasoning
status: emerging
authors:
  - Nikola Balic (@nibzard)
based_on:
  - Yao et al. (2023)
category: Orchestration & Control
source: 'https://arxiv.org/abs/2305.10601'
tags:
  - branching
  - deliberate-reasoning
  - search
slug: tree-of-thought-reasoning
id: tree-of-thought-reasoning
summary: "Expands a tree of candidate reasoning steps, scores partial states, prunes weak branches, and picks the best path instead of one linear chain"
signals: ["Complex planning, math, or code tasks where the first path often fails", "A good evaluation function or external verifier exists", "Task needs explicit backtracking"]
anti_signals: ["Simple linear tasks", "Tight latency or token budget (explicit trees cost substantially more tokens than chain-of-thought)"]
updated_at: '2026-12-12'
last_reviewed: '2026-12-12'
review_verdict: 'contested'
---

## Problem

Linear reasoning commits early to one path and can fail silently when intermediate assumptions are wrong. On complex planning or synthesis tasks, this causes premature convergence, weak recovery from mistakes, and missed alternatives that a broader search would discover.

## Solution

Explore a search tree of intermediate thoughts instead of a single chain. Generate multiple candidate continuations, score partial states, prune weak branches, and continue expanding the most promising paths until a stopping condition is met.

This turns reasoning into guided search: backtracking is explicit, branch quality is measurable, and the final answer can be chosen from competing candidates rather than the first trajectory.

The quality of the evaluation function significantly impacts performance—external verifiers (code execution, tests) outperform self-reflection scoring.

```pseudo
queue = [root_problem]
while queue:
    thought = queue.pop()
    for step in expand(thought):
        score = evaluate(step)
        queue.push((score, step))
    prune_weak_branches(queue)
select_best(queue)
```

## How to use it

**Currency (December 2026):** No page that this review opened tests ToT on a model of 2026, and OpenAI writes that o1 "learns to try a different approach when the current one isn’t working" at inference time. A survey of 2026 calls tree search "most effective when the task admits reliable terminal verification or high-fidelity discrimination" and names "numeric checkers or unit tests" as the setting. On four open-weight models, a method of 2026 that samples, refines, and votes beat token-level beam search and lookahead decoding on math benchmarks. A benchmark of ten leading agents found no consistent gain from additional test-time compute in realistic environments. The pattern earns its cost when a test or a checker can verify the result, on a model that does not search well on its own, and with a budget for a tree. Sources: [Tree of Thoughts: Deliberate Problem Solving with Large Language Models](https://arxiv.org/abs/2305.10601) (2023-05-17); [Learning to reason with LLMs](https://openai.com/index/learning-to-reason-with-llms/) (2024-09-12); [When LLM Meets Tree Search: A Systematic View of Inference as Search in Large Language Models](https://arxiv.org/html/2608.30395v1) (2026-08-31); [Refining Over Resampling: Test-Time Self-Correction for LLM Reasoning](https://arxiv.org/abs/2608.05643) (2026-08-06); [Refining Over Resampling: Test-Time Self-Correction for LLM Reasoning](https://arxiv.org/html/2608.05643v1) (2026-08-06); [Evaluating Test-Time Scaling of General LLM Agents](https://arxiv.org/html/2602.18998v2) (modified 2026-09-29).

Apply when tasks benefit from exploring many potential strategies—puzzles, code generation, or planning. Use heuristics or a value function to prune unpromising branches.

Algorithm variants: BFS for exhaustive exploration, DFS for deep paths with limited memory, Beam search for memory-constrained scenarios with good heuristics.

Related patterns: [Language Agent Tree Search (LATS)](language-agent-tree-search-lats.md) runs the search in an agent loop with environment feedback, and [Inference-Time Scaling](inference-time-scaling.md) covers more compute at answer time in general.

## Trade-offs

* **Pros:** Covers more possibilities; improves reliability on hard search tasks (on Game of 24, the paper reports 4% accuracy for chain-of-thought prompting versus 74% for ToT); enables explicit backtracking from failed paths.
* **Cons:** Higher compute cost (substantially more tokens than chain-of-thought; the paper estimates 5 to 100 times more generated tokens than chain-of-thought); needs a good evaluation function to guide search; inherently slower latency. Best for complex planning, mathematical reasoning, and code generation—overkill for simple linear tasks.
* **Counter-evidence of 2026:** On math benchmarks, a method that samples several attempts, refines each one, and votes improved over token-level beam search and lookahead decoding across four open-weight models (2026-08-06). A benchmark of ten leading agents found no consistent gain from additional test-time compute in realistic environments (modified 2026-09-29). No page that this review opened tests ToT itself on a model of 2026.

## References

* [Tree of Thoughts: Deliberate Problem Solving with Large Language Models](https://arxiv.org/abs/2305.10601) (Yao et al., 2023)
* [Self-Consistency Improves Chain of Thought Reasoning](https://arxiv.org/abs/2203.11171) (Wang et al., 2022) — foundational multi-path exploration method that ToT extends
* [Language Agent Tree Search](https://arxiv.org/abs/2310.04406) (Zhou et al., 2023) — extends ToT with MCTS and value backpropagation
* [Graph of Thoughts](https://arxiv.org/abs/2308.09687) (Besta et al., 2024) — generalizes ToT to arbitrary graph structures with thought aggregation
