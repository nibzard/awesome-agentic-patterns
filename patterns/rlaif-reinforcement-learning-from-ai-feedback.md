---
title: "RLAIF (Reinforcement Learning from AI Feedback)"
status: production
authors: ["Nikola Balic (@nibzard)"]
based_on: ["Anthropic", "Google DeepMind"]
category: "Reliability & Eval"
source: "https://arxiv.org/abs/2212.08073"
tags: [rlhf, rlaif, constitutional-ai, synthetic-data, feedback, alignment, evaluation]
summary: "Uses an AI model guided by written principles to critique outputs and label preferences, which train a reward model that optimizes the policy"
signals: ["You train the policy or the reward model yourself", "Human preference labels are too expensive or slow to scale, or experts for the domain are scarce", "The domain has no programmatic verifier that can serve as the reward", "Evaluation criteria can be written as explicit principles or a rubric"]
anti_signals: ["You only call a model through an API and you do not train it", "The task has a programmatic check: use the check as the reward", "No capable, well-aligned supervisory model for the target domain, or the outputs need a human validation that AI labels cannot replace"]
related: ["self-critique-evaluator-loop", "anti-reward-hacking-grader-design", "inference-healed-code-review-reward", "variance-based-rl-sample-selection"]
updated_at: "2026-12-12"
last_reviewed: "2026-12-11"
review_verdict: "scoped"
---

## Problem

Traditional Reinforcement Learning from Human Feedback (RLHF) requires extensive human annotation for preference data, which is expensive (the RLAIF paper estimates that labeling by an LLM is over 10 times cheaper than human annotation), time-consuming, and difficult to scale. This creates a bottleneck in training aligned AI systems, especially when dealing with complex or specialized domains where human expertise is scarce or costly.

## Solution

RLAIF replaces human annotators with a supervisory AI model that generates preference labels, which train a reward model that optimizes the policy via PPO (or similar RL algorithms). DPO-family optimizers can also consume the AI-labeled preference pairs directly, with no separate reward model (Rafailov et al., arXiv:2305.18290). The approach involves:

1. **AI-Generated Critiques**: Use a language model to evaluate outputs based on a set of principles or constitution
2. **Preference Data Generation**: Have the AI model compare pairs of responses and select the better one according to specified criteria
3. **Synthetic Training Data**: Generate high-quality training examples using the AI's own capabilities
4. **Constitutional Principles**: Guide the feedback process with explicit rules rather than implicit human preferences

This technique forms the foundation of Constitutional AI.

## Example

```python
class RLAIFAgent:
    def __init__(self, base_model, critic_model, constitution):
        self.base_model = base_model
        self.critic_model = critic_model
        self.constitution = constitution  # List of principles
    
    def generate_critique(self, prompt, response):
        critique_prompt = f"""
        Evaluate the following response according to these principles:
        {self.constitution}
        
        Prompt: {prompt}
        Response: {response}
        
        Provide specific feedback on:
        1. Adherence to principles
        2. Quality of response
        3. Suggested improvements
        """
        return self.critic_model.generate(critique_prompt)
    
    def generate_preference_data(self, prompt, response_a, response_b):
        comparison_prompt = f"""
        Given these principles: {self.constitution}
        
        Which response is better for the prompt: "{prompt}"
        
        Response A: {response_a}
        Response B: {response_b}
        
        Choose A or B and explain why according to the principles.
        """
        preference = self.critic_model.generate(comparison_prompt)
        return self.parse_preference(preference)
    
    def improve_response(self, prompt, initial_response, critique):
        improvement_prompt = f"""
        Original prompt: {prompt}
        Initial response: {initial_response}
        Critique: {critique}
        
        Generate an improved response addressing the critique.
        """
        return self.base_model.generate(improvement_prompt)
```

## How to use it

**Currency (December 2026):** In the public training reports, a check that you can execute now sits at the center of reinforcement learning, and some reports add a reward that comes from a model (a judge or a critic). Anthropic still uses its constitution at various stages of the training process of Claude, and Claude builds rankings of responses from it. The pattern earns its cost when you train the policy or the reward model yourself, and the domain has no programmatic verifier. Sources: [How frontier models train on outcomes in 2026](https://huggingface.co/blog/sergiopaniego/agentic-rl-2026) (2026-08-10); [Claude's new constitution](https://www.anthropic.com/news/claude-new-constitution) (2026-01-22).

- Use this when you need scalable feedback for alignment training beyond human annotation capacity
- Start with a well-aligned supervisory model capable of evaluating your target domain
- Implement hybrid RLAIF/RLHF for critical applications where human validation is important
- Use constitutional principles for explicit control over evaluation criteria

## Trade-offs

**Pros:**

- **Cost Efficiency**: Shifts labeling spend from human annotation to inference; the RLAIF paper reports alignment performance comparable to RLHF using AI-generated preferences
- **Scalability**: Can generate unlimited feedback data without human bottlenecks
- **Consistency**: The same LLM labels each batch. For summarization, the RLAIF paper reports that its LLM labeler agrees with human preferences at 78%, near the agreement of 73% to 77% between human annotators
- **Speed**: Near-instantaneous feedback generation

**Cons:**

- **Bias Amplification**: May reinforce existing model biases
- **Alignment Dependency**: Inherits alignment properties of the supervisory model
- **Chicken-and-Egg Problem**: Requires a capable supervisory model to train frontier models
- **Principle Design**: Requires careful crafting of constitutional principles

**Where AI feedback still fits:** reinforcement learning from verifiable rewards (RLVR) covers domains with checkable answers, such as math and code. One report (Kimi K2) uses feedback from a self-critic for work that a check cannot reach, and it anchors that critic to the verifiable side.

## References

- [Constitutional AI: Harmlessness from AI Feedback (Anthropic, 2022)](https://arxiv.org/abs/2212.08073)
- [RLAIF vs. RLHF: Scaling Reinforcement Learning from Human Feedback with AI Feedback (Google DeepMind, 2023)](https://arxiv.org/abs/2309.00267)
- [Direct Preference Optimization: Your Language Model is Secretly a Reward Model (Rafailov et al., 2023)](https://arxiv.org/abs/2305.18290)
- [The RLHF Book](https://rlhfbook.com/) — a book that details every optimization stage in using RLHF, from instruction tuning to the training of a reward model and then rejection sampling, reinforcement learning, on-policy distillation, and direct alignment algorithms
- [Self-Taught Evaluators (Meta AI, 2024)](https://arxiv.org/abs/2408.02666)
- [OpenAI's CriticGPT announcement (June 2024)](https://openai.com/index/finding-gpt4s-mistakes-with-gpt-4/)
