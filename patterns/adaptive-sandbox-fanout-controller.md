---
title: "Adaptive Sandbox Fan-Out Controller"
status: proposed
authors: ["Nikola Balic (@nibzard)"]
based_on: ["Labruno (GitHub)", "Swarm Migration Pattern"]
category: "Reliability & Eval"
source: "https://github.com/zeynepyorulmaz/openclaw-orchestrator"
tags: [fan-out, adaptive, parallel-sandboxes, early-stopping, controller, variance, prompt-refinement]
summary: "Starts a small batch of parallel sandboxes, then scales up, stops early, or refines the prompt based on early success, variance, and error signals"
signals: ["Running best-of-N code generation in parallel sandboxes on a small or open model, where adaptive stopping has a measured gain", "One success is enough, as the metric pass@k measures", "Cheap objective checks such as unit tests exist", "A fixed N wastes cost and latency"]
anti_signals: ["No objective check or reliable scoring function for results", "One run per task is enough", "You cannot measure the gain on your own tasks: on up to 12 frontier models of 2026, the value of parallel attempts varies by benchmark"]
updated_at: "2026-12-16"
last_reviewed: "2026-12-12"
review_verdict: "scoped"
---

## Problem

Parallel sandboxes are intoxicating: you can spawn 10... 100... 1000 runs. But two things break quickly:

1. **Diminishing returns:** After some N, you're mostly paying for redundant failures or near-duplicate solutions
2. **Prompt fragility:** If the prompt is underspecified, scaling N just scales errors (lots of sandboxes fail fast)
3. **Resource risk:** Unbounded fan-out can overwhelm budgets, rate limits, or queues
4. **Oscillation risk:** Poorly tuned thresholds can cause scale-up/scale-down thrashing as the controller oscillates between decisions

Static "N=10 always" policies don't adapt to task difficulty, model variance, or observed failure rates. Most implementations use static caps rather than true signal-driven adaptation.

## Solution

Add a controller that *adapts fan-out in real time* based on observed signals from early runs.

**Distinct from** [Recursive Best-of-N Delegation](recursive-best-of-n-delegation.md) (parallel candidates plus a judge, with N fixed per level) and [Inference-Time Scaling](inference-time-scaling.md) (spending more compute per query): this pattern is the runtime controller that decides N from early success, variance, and error signals.

**Core loop:**

1. **Start small:** Launch a small batch (for example, N=3-5) in parallel
2. **Early signal sampling:** As soon as the first X runs finish (or after T seconds), compute:

   - success rate (exit code / test pass)
   - diversity score (are solutions meaningfully different?)
   - judge confidence / winner margin
   - error clustering (same error everywhere vs varied errors)

3. **Decide next action:**

   - **Scale up** if: success rate is good but quality variance is high (you want a better winner)
   - **Stop early** if: judge is confident + tests pass + solutions converge
   - **Refine prompt / spec** if: error clustering is high (everyone fails the same way)
   - **Switch strategy** if: repeated failure suggests decomposition is needed (spawn investigative sub-agent)

4. **Budget guardrails:** Enforce max sandboxes, max runtime, and "no-progress" stop conditions

5. **Hysteresis for stability:** Use different thresholds for scale-up vs. stop (for example, scale up if confidence < 0.65, stop only if > 0.75) to prevent oscillation

```mermaid
flowchart TD
    A[Task] --> B[Launch small batch N=3-5]
    B --> C[Collect early results]
    C --> D{Signals}
    D -->|Good success + high variance| E[Increase N]
    D -->|Good success + high confidence| F[Stop early + return winner]
    D -->|Clustered failures| G[Prompt/spec refinement step]
    D -->|Ambiguous / large task| H[Decompose + sub-agent investigation]
    E --> C
    G --> B
    H --> B
```

## How to use it

**Currency (December 2026):** A study of 2026 on up to 12 frontier models finds that repeated submission broadly improves performance, but the value of parallel attempts varies by benchmark. Its models run to April 2026, its feedback condition stops a trajectory at the first correct submission, and it tests no adaptive branching. So no page that the review read supports the full controller on a current frontier model. A measured gain of the early stop comes from BEACON, in Findings of EMNLP 2026: it reduces average sampling by up to 80% on three math benchmarks with Qwen2.5-7B-Instruct and Grok-3-mini. The pattern earns its cost with a cheap objective check, when one success is enough, and after you measure the gain on your own model and tasks. Sources: [How Inference Compute Shapes Frontier LLM Evaluation](https://arxiv.org/abs/2606.17930) (2026-06-16); [BEACON: Bayesian Optimal Stopping for Efficient LLM Sampling](https://aclanthology.org/2026.findings-emnlp.105/) (date not shown); [Demystifying evals for AI agents](https://www.anthropic.com/research/demystifying-evals-for-ai-agents) (2026-01-09).

Use when:

- You're doing "best-of-N codegen + execution" in sandboxes
- You have cheap objective checks (unit tests, static analysis, schema validation)
- Latency and cost matter: you want the *minimum N* that achieves reliability

Concrete heuristics (example):

- Start N=3
- If >=2 succeed but disagree and judge confidence < 0.65 -> add +3 more
- If 0 succeed and top error signature covers >70% runs -> run a "spec clarifier" step, then restart
- **Hysteresis:** Stop only if confidence > 0.75 (higher threshold than scale-up) to prevent thrash
- Hard cap: N_max (for example, 50), runtime cap, and "two refinement attempts then decompose"

## Trade-offs

**Pros:**

- Prevents "scale errors" when prompts are bad
- Lowers spend by stopping early when a clear winner appears
- Makes sandbox swarms production-safe via budgets and no-progress stopping

**Cons:**

- Requires instrumentation (collecting failure signatures, confidence, diversity)
- Needs careful defaults and hysteresis to avoid oscillation (scale up/down thrash)
- Bad scoring functions can cause premature stopping
- Few verified implementations; most systems use static caps instead of true signal-driven adaptation

## References

* [Labruno: Scaling number of parallel sandboxes + judging winners (video)](https://www.youtube.com/watch?v=zuhHQ9aMHV0) — **Note: Uses static `MAX_SANDBOXES` rather than true signal-driven adaptation**
* [Labruno (GitHub)](https://github.com/nibzard/labruno-agent) — Parallel execution with post-hoc judging, not adaptive fanout
* [OpenClaw Orchestrator](https://github.com/zeynepyorulmaz/openclaw-orchestrator) — Closest verified implementation; LLM decides next steps based on accumulated results
* [BEACON: Bayesian Optimal Stopping for Efficient LLM Sampling](https://aclanthology.org/2026.findings-emnlp.105/) (Findings of EMNLP 2026; arXiv version of October 2025) — decides when to stop sampling instead of running a fixed N
* [Optimal Stopping vs Best-of-N for Inference Time Optimization](https://arxiv.org/abs/2510.01394) (Kalayci et al., October 2025) — reports 15-35% fewer generations on average for adaptive best-of-N over fixed best-of-N
* Related patterns: [Swarm Migration Pattern](swarm-migration-pattern.md) (batch tuning, resource caps), [Sub-Agent Spawning](sub-agent-spawning.md) (switch to decomposition when needed)
