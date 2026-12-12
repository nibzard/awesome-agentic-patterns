---
title: "Inference-Time Scaling"
status: production
authors: ["Nikola Balic (@nibzard)"]
based_on: ["Snell et al. (compute-optimal test-time scaling)", "OpenAI (o1)", "Wei et al. (CoT)", "Wang et al. (Self-Consistency)", "Yao et al. (Tree-of-Thought)"]
category: "Orchestration & Control"
source: "https://arxiv.org/abs/2408.03314"
tags: [scaling, inference, compute, reasoning, performance, o1-model, test-time-compute, search, verification]
summary: "Spends extra compute at inference time with best-of-N sampling, longer reasoning, self-refinement, search, and verification to improve output quality"
signals: ["Complex reasoning tasks such as math or coding where more deliberation helps", "Output quality matters more than latency and cost", "You want a smaller model to match a larger one on hard tasks"]
anti_signals: ["Simple tasks that gain nothing from extra compute", "Latency-sensitive responses", "Inference budget cannot absorb higher per-request cost"]
related: ["recursive-best-of-n-delegation", "tree-of-thought-reasoning", "language-agent-tree-search-lats", "budget-aware-model-routing-with-hard-cost-caps", "agent-driven-research"]
updated_at: "2026-12-10"
last_reviewed: "2026-12-10"
review_verdict: "changed"
---

## Problem

Traditional language models are limited by their training-time capabilities. Once trained, their performance is essentially fixed, regardless of how much compute is available at inference time. This means that for particularly challenging problems, we cannot simply "think harder" by allocating more computational resources to find better solutions. This limitation becomes especially apparent in complex reasoning tasks where more deliberation could lead to better outcomes.

## Solution

Inference-Time Scaling allocates additional computational resources during inference to improve output quality. Instead of generating a single response, the system can:

1. **Generate multiple candidates** and select the best one (Best-of-N)
2. **Perform extended reasoning** chains before responding (Chain-of-Thought)
3. **Iterate and refine** outputs through multiple passes (Self-Refinement)
4. **Search through solution spaces** more thoroughly (Tree-of-Thought, MCTS)
5. **Verify and validate** answers before returning them (Self-Consistency)

This approach trades compute time for solution quality, allowing smaller models with inference-time scaling to outperform larger models using standard inference.

Sketch of an agent that picks strategies by compute budget:

```python
class InferenceTimeScalingAgent:
    def solve_with_scaling(self, problem, max_compute_budget=100):
        if self.scaling_strategy == 'adaptive':
            difficulty = self.estimate_difficulty(problem)             # spend by difficulty, not a fixed N
            compute_budget = min(difficulty * 10, max_compute_budget)
        else:
            compute_budget = max_compute_budget

        solutions = []
        if compute_budget >= 10:                                       # 1. multiple attempts, varied prompting
            solutions.extend(self.multiple_attempts(problem, n=5))
        if compute_budget >= 30:                                       # 2. extended reasoning with self-critique
            solutions.append(self.deep_reasoning(problem))
        if compute_budget >= 50:                                       # 3. search over the solution space
            solutions.append(self.solution_search(problem))
        return self.select_best_solution(solutions, problem)

    def multiple_attempts(self, problem, n=5):
        strategies = ["Think step by step", "Consider edge cases", "Work backwards from the goal",
                      "Break into subproblems", "Use analogical reasoning"]
        solutions = []
        for i in range(n):
            strategy = strategies[i % len(strategies)]
            solution = self.base_model.generate(f"{strategy}: {problem}")
            solutions.append({'solution': solution, 'strategy': strategy,
                              'confidence': self.evaluate_confidence(solution)})
        return solutions

    def deep_reasoning(self, problem):
        # Reason first (understand, pick an approach, solve, verify), then critique
        # (errors? assumptions? could the approach be improved?), then refine
        initial = self.base_model.generate(cot_prompt(problem))
        critique = self.base_model.generate(critique_prompt(problem, initial))
        refined = self.base_model.generate(refine_prompt(problem, initial, critique))
        return {'solution': refined, 'strategy': 'deep_reasoning', 'iterations': 3,
                'confidence': self.evaluate_confidence(refined)}

    def solution_search(self, problem, max_iterations=10):
        candidates = PriorityQueue()                 # highest-scoring partial solution first
        for sol in self.generate_initial_solutions(problem, n=3):
            candidates.put((-self.score_solution(sol), sol))
        best, iterations = None, 0
        while not candidates.empty() and iterations < max_iterations:
            score, current = candidates.get()
            if self.is_complete_solution(current, problem) and (best is None or score < best[0]):
                best = (score, current)
            variations = self.generate_variations(current, problem)    # explore, score, re-queue
            for var in variations:
                candidates.put((-self.score_solution(var), var))
            iterations += 1
        return {'solution': best[1] if best else current, 'strategy': 'solution_search',
                'iterations': iterations, 'candidates_explored': iterations * len(variations)}
```

```mermaid
flowchart TD
    A[Input Problem] --> B{Assess Difficulty}

    B -->|Low| C[Standard Inference]
    B -->|Medium| D[Multiple Attempts]
    B -->|High| E[Deep Reasoning]
    B -->|Very High| F[Solution Search]

    D --> G[Generate N Solutions]
    G --> H[Score Each]

    E --> I[Initial CoT]
    I --> J[Self-Critique]
    J --> K[Refinement]

    F --> L[Generate Candidates]
    L --> M[Explore Space]
    M --> N[Iterative Improvement]

    H --> O[Select Best]
    K --> O
    N --> O
    C --> O

    O --> P[Final Answer]

    style B fill:#fff3e0,stroke:#f57c00,stroke-width:2px
    style O fill:#e8f5e9,stroke:#388e3c,stroke-width:2px
```

## Evidence

- **Academic Foundation**: Wei et al. (2022) established chain-of-thought prompting; Wang et al. (2022) demonstrated self-consistency gains via multiple sampling
- **Compute-Optimal Scaling**: Snell et al. (2024) show that adapting test-time compute per prompt makes scaling markedly more efficient than uniform best-of-N, and can let a smaller model outperform a much larger one in FLOPs-matched settings
- **Search-Based Methods**: Yao et al. (2023) showed Tree-of-Thought improves complex problem-solving through search over reasoning paths
- **Production Models**: OpenAI o1 (September 2024) and Anthropic Claude Extended Thinking implement inference-time scaling natively, with improved reasoning on math and coding tasks
- **Self-Refinement**: Madaan et al. (2023) Self-Refine shows models can improve outputs through iterative self-critique (GPT-3.5, ChatGPT, and GPT-4)

## How to use it

**Currency (December 2026):** A current reasoning model does the extended reasoning on its own: adaptive thinking is always on in Claude Opus 5.5, and the effort parameter controls how long it thinks. Use effort as the first control, sweep its levels on your own evaluations, and reserve the highest levels for a measured gain. Prompt text such as "think step by step" is not the control for thinking, and explicit verification instructions can cause over-verification on Claude Opus 5. Sampling and search still earn their cost when a verifier can score each attempt (result from an abstract, with a 27B model). Sources: [Claude Opus 5.5](https://platform.claude.com/docs/en/models/opus-5-5/overview) (date not shown); [Prompting Claude Opus 5.5](https://platform.claude.com/docs/en/build-with-claude/prompt-engineering/prompting-claude-opus-5-5) (date not shown); [Unhobbling agent harnesses](https://claude.dev/blog/unhobbling-agent-harnesses/) (2026-12-08); [Prompting Claude Opus 5](https://platform.claude.com/docs/en/build-with-claude/prompt-engineering/prompting-claude-opus-5) (date not shown); [Best practices for Claude Code](https://code.claude.com/docs/en/best-practices) (modified 2026-12-10); [Test-Time Compute Scales Better with Parallel Agent Teams](https://arxiv.org/abs/2611.09798) (2026-11-06).

- Set a compute or latency ceiling per request before you scale, then measure quality per dollar at each budget step. Stop where returns flatten.
- Use the effort parameter as the control for the budget. Thinking is always on in Claude Opus 5.5, and effort sets how long the model thinks. Sweep the effort levels on your own evaluations, and do not carry a setting over from an older model.
- Reserve the highest effort levels for work where you measured a quality gain. To lower cost and latency, lower the effort before you add instructions.
- Do not use prompt text as the control for thinking. A phrase such as "think step by step" is ordinary prompt text that nudges the model within its effort setting. Claude Opus 5 verifies its own work without being told to, and explicit verification instructions in the prompt can cause over-verification on that model.
- Add sampling or search only when a verifier can score each attempt. The review of December 2026 adds this advice: add them only when a higher effort does not reach the quality target. Adapt the budget to the difficulty of the prompt. Best-of-N saturates quickly. With a 27B model and a budget of 100 agents, parallel teams of ten beat parallel agents on 10 of 12 tasks (result from the abstract). See [recursive-best-of-n-delegation.md](recursive-best-of-n-delegation.md) and [tree-of-thought-reasoning.md](tree-of-thought-reasoning.md) for when building it yourself still pays off.

## Trade-offs

**Pros:**

- Can dramatically improve performance on complex tasks
- More cost-effective than training larger models
- Allows dynamic resource allocation based on task difficulty
- Enables "System 2" thinking in AI systems

**Cons:**

- Increased latency for responses
- Higher inference costs for complex problems
- Diminishing returns beyond certain compute thresholds
- Not beneficial for simple tasks
- Requires careful tuning of scaling strategies

## References

- [Scaling LLM Test-Time Compute Optimally can be More Effective than Scaling Model Parameters (Snell et al., 2024)](https://arxiv.org/abs/2408.03314) — the compute-optimal reference: adaptive per-prompt allocation of test-time compute versus best-of-N and parameter scaling
- [Chain-of-Thought Prompting Elicits Reasoning (Wei et al., 2022)](https://arxiv.org/abs/2201.11903)
- [Self-Consistency Improves CoT Reasoning (Wang et al., 2022)](https://arxiv.org/abs/2203.11171)
- [Tree of Thoughts (Yao et al., 2023)](https://arxiv.org/abs/2305.10601)
- [Reflexion: Language Agents with Verbal Reinforcement Learning (Shinn et al., 2023)](https://arxiv.org/abs/2303.11366)
- [Self-Refine: Iterative Refinement with Self-Feedback (Madaan et al., 2023)](https://arxiv.org/abs/2303.17651)
- [OpenAI Learning to Reason with LLMs](https://openai.com/index/learning-to-reason-with-llms/)
