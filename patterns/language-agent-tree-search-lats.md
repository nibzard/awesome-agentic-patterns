---
title: "Language Agent Tree Search (LATS)"
status: emerging
authors: ["Nikola Balic (@nibzard)"]
based_on: ["Zhou et al.", "University of Illinois"]
category: "Orchestration & Control"
source: "https://arxiv.org/abs/2310.04406"
tags: [search, monte-carlo, tree-search, reasoning, planning, reflection, evaluation]
summary: "Runs Monte Carlo Tree Search over reasoning steps, with the LLM generating candidate actions and scoring partial solutions to pick the best path"
signals: ["Task needs multi-step planning with many possible solution paths", "A test or a checker verifies each candidate solution", "Linear ReAct or reflection loops get stuck in dead ends", "The budget allows many LLM calls for one task"]
anti_signals: ["Task is simple or linear, or the application is cost-sensitive", "Real-time response is required", "Only the model itself can score a branch: for a Claude model, try a higher effort level first"]
updated_at: "2026-12-12"
last_reviewed: "2026-12-12"
review_verdict: "scoped"
---

## Problem

Current language agents often struggle with complex reasoning tasks that require exploration of multiple solution paths. Simple linear approaches like ReACT or basic reflection patterns can get stuck in local optima or fail to consider alternative strategies. This is particularly problematic for tasks requiring strategic planning, mathematical reasoning, or multi-step problem solving where early decisions significantly impact later outcomes.

## Solution

Language Agent Tree Search (LATS) combines Monte Carlo Tree Search (MCTS) with language model reflection and evaluation capabilities. The approach treats the problem-solving process as a tree where:

1. **Nodes** represent states (partial solutions or reasoning steps)
2. **Edges** represent actions (next steps in reasoning)
3. **Leaf nodes** are evaluated using the LLM's self-reflection capabilities
4. **Backpropagation** updates value estimates throughout the tree

The agent explores promising branches more deeply while maintaining breadth to avoid getting stuck. This creates a best-of-both-worlds approach combining systematic search with LLM reasoning.

**Selection uses the UCB (Upper Confidence Bound) formula:**

```
UCB(node) = Q(node) + c × √(ln(parent_visits) / node_visits)
```

Where Q(node) is the estimated value, c is the exploration constant (typically 1.4), and the logarithmic term balances exploration of less-visited nodes. This principled approach yields better sample efficiency than breadth-first or random exploration.

**Evaluation mechanisms** include: direct confidence scoring (0-1), critique-based evaluation, or multi-aspect scoring. The choice depends on task complexity and required precision.

## Example

```python
class LATSAgent:
    def __init__(self, llm, max_iterations=50, exploration_constant=1.4):
        self.llm = llm
        self.max_iterations = max_iterations
        self.c = exploration_constant  # UCB exploration parameter
        
    def search(self, initial_state, problem):
        root = Node(state=initial_state)
        
        for _ in range(self.max_iterations):
            # Selection: traverse tree using UCB
            node = self.select(root)
            
            # Expansion: generate possible actions
            if not node.is_terminal():
                actions = self.generate_actions(node.state, problem)
                for action in actions:
                    child_state = self.apply_action(node.state, action)
                    node.add_child(Node(state=child_state, action=action))
            
            # Simulation: evaluate the node
            value = self.evaluate(node, problem)
            
            # Backpropagation: update values up the tree
            self.backpropagate(node, value)
        
        return self.best_path(root)
    
    def select(self, node):
        """Select child using UCB (Upper Confidence Bound)"""
        while node.children:
            node = max(node.children, key=lambda n: self.ucb_score(n))
        return node
    
    def ucb_score(self, node):
        if node.visits == 0:
            return float('inf')
        exploitation = node.value / node.visits
        exploration = self.c * sqrt(log(node.parent.visits) / node.visits)
        return exploitation + exploration
    
    def evaluate(self, node, problem):
        """Use LLM to evaluate the quality of current state"""
        prompt = f"""
        Problem: {problem}
        Current solution state: {node.state}
        
        Evaluate this partial solution:
        1. Is this on the right track? (0-10)
        2. What are the strengths?
        3. What are potential issues?
        4. Estimated distance to complete solution?
        
        Overall value score (0-1):
        """
        evaluation = self.llm.generate(prompt)
        return self.parse_value_score(evaluation)
    
    def generate_actions(self, state, problem):
        """Use LLM to generate possible next steps"""
        prompt = f"""
        Problem: {problem}
        Current state: {state}
        
        Generate 3-5 possible next steps that could advance the solution.
        Each step should be different and explore various approaches.
        """
        return self.llm.generate(prompt).split('\n')
```

## Benefits

- **Better Performance**: Outperforms ReACT, Reflexion, and Tree of Thoughts on complex reasoning tasks
- **Strategic Exploration**: Balances exploration of new paths with exploitation of promising ones
- **Self-Improving**: Uses reflection to learn which paths are more promising
- **Robust**: Less likely to get stuck in dead ends compared to linear approaches

## How to use it

**Currency (December 2026):** No page that this review opened tests LATS on a model of 2026; the results of the paper are from 2023 on GPT-3.5 and GPT-4. Tree search still earns its cost when a test or a checker verifies each candidate solution. A method of 2026 adds a memory to MCTS and a judge model for the scores: it "significantly outperforms both stateless MCTS strategies", such as LATS, on ARC-AGI-2, with gpt-oss-120b, DeepSeek-V3.1-Terminus, and Gemini 3 Pro. A benchmark of ten agents names "the verification gap that undermines parallel scaling" and finds no consistent gain from additional test-time compute in realistic environments. For Claude Opus 5.5, Anthropic says to avoid scripted reasoning and to try a higher effort before you add instructions. Sources: [Language Agent Tree Search Unifies Reasoning Acting and Planning in Language Models](https://arxiv.org/abs/2310.04406) (2023-10-06); [When LLM Meets Tree Search: A Systematic View of Inference as Search in Large Language Models](https://arxiv.org/html/2608.30395v1) (2026-08-31); [Empirical-MCTS: Continuous Agent Evolution via Dual-Experience Monte Carlo Tree Search](https://arxiv.org/html/2602.04248v1) (2026-02-04); [Evaluating Test-Time Scaling of General LLM Agents](https://arxiv.org/html/2602.18998v2) (modified 2026-09-29); [Unhobbling agent harnesses](https://claude.dev/blog/unhobbling-agent-harnesses/) (2026-12-08).

**When to use LATS:**
- Complex reasoning tasks requiring strategic planning and multi-step decision making
- Problems with multiple valid solution paths where exploration matters
- Mathematical reasoning, algorithm design, or debugging with multiple potential causes
- Budgets allow for higher computational cost (5-20x more LLM calls than simpler approaches)

**When to use alternatives:**
- Simple or linear tasks: use ReAct or Chain-of-Thought
- Real-time response requirements: use single-pass with Reflection Loop
- Cost-sensitive applications: use Tree-of-Thoughts with limited branching
- Reasoning models with internalized search: frontier reasoning models already spend test-time compute on internal exploration, which competes with what LATS externalizes. Prefer LATS when you need the search tree to be inspectable and steerable (you can see and prune the branches), when the task benefits from explicit backtracking after feedback, or when adaptive branching clearly beats repeated sampling for your domain. Prefer a reasoning model when a single call is fast enough and you do not need the trace.

**Implementation guidance:**
- Start with fixed iterations (10-25) before tuning exploration constant c
- Use lower temperature (0.1-0.3) for evaluation, higher (0.7-1.0) for expansion
- Consider LangGraph for graph infrastructure supporting MCTS-like workflows

## Trade-offs

**Pros:**
- Significantly better performance on complex reasoning tasks
- Systematic exploration prevents getting stuck
- Naturally handles problems with multiple valid approaches
- Provides interpretable reasoning traces

**Cons:**
- Higher computational cost (5-20x more LLM calls than simpler approaches)
- Inherently sequential—unsuitable for real-time applications
- Implementation complexity requires correct MCTS and tree state management
- May be overkill for simple tasks where ReAct or ToT suffice

## References

- [Language Agent Tree Search (LATS) Paper](https://arxiv.org/abs/2310.04406) - Zhou et al., 2023
- [Wider or Deeper? Scaling LLM Inference-Time Compute with Adaptive Branching Tree Search (AB-MCTS)](https://arxiv.org/abs/2503.04412) - Inoue et al., 2025: adaptive branching tree search versus repeated sampling for frontier reasoning models
- [A Survey of Monte Carlo Tree Search Methods](https://doi.org/10.1109/TCIAIG.2012.2186810) - Browne et al., 2012 (foundational MCTS theory)
- [Tree of Thoughts: Deliberate Problem Solving](https://arxiv.org/abs/2305.10601) - Yao et al., NeurIPS 2023
- [Reflexion: Language Agents with Verbal RL](https://arxiv.org/abs/2303.11366) - Shinn et al., 2023
- Related siblings: [Tree-of-Thought Reasoning](tree-of-thought-reasoning.md) (search over reasoning steps without the agentic tool-use loop) and [Inference-Time Scaling](inference-time-scaling.md) (spending more compute at answer time in general). Distinct from Tree-of-Thought: LATS embeds the search in an agent loop with environment feedback and self-reflection.
