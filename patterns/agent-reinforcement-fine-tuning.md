---
title: Agent Reinforcement Fine-Tuning (Agent RFT)
status: emerging
authors:
  - Nikola Balic (@nibzard)
based_on:
  - Theophile Sautory (OpenAI)
  - William Hang (OpenAI)
category: Learning & Adaptation
source: 'https://youtu.be/1s_7RMG4O4U'
tags:
  - reinforcement-learning
  - fine-tuning
  - tool-use
  - multi-step-rl
  - agent-training
  - exploration
slug: agent-reinforcement-fine-tuning
id: agent-reinforcement-fine-tuning-agent-rft
summary: "Trains model weights with reinforcement learning on real tool calls and custom graders to improve domain-specific tool use and multi-step reasoning"
signals: ["Agent still underperforms on domain tasks after prompt optimization", "Agent makes too many or wrong tool calls", "Task has agreed correct answers and non-zero baseline performance", "You train an open or small model that you host, with a framework such as verl, TRL, or Agent Lightning"]
anti_signals: ["Base model never solves the task, or no consensus on what a correct answer is", "Team cannot host tool and grader endpoints that mirror production", "You use a closed frontier model through an API that offers no reinforcement learning with tool calls"]
updated_at: '2026-12-16'
last_reviewed: '2026-12-14'
review_verdict: 'scoped'
---

## Problem

After optimizing prompts and task design, agents may still underperform on your specific business tasks because:

- **Domain shift**: Your tools and business context differ from what the base model was trained on
- **Inefficient tool use**: Agents make too many tool calls or use wrong tools, leading to high latency
- **Suboptimal reasoning**: The model doesn't reason well across your specific tool outputs
- **Sample scarcity**: Some domains (for example, new GPU hardware, specialized finance) lack training data

Traditional fine-tuning approaches don't work well because they can't train the agent end-to-end on multi-step tool interactions with your environment.

## Solution

**Agent Reinforcement Fine-Tuning (Agent RFT)** trains the model weights end-to-end on agentic tasks by allowing the model to:

1. **Explore via actual tool calls**: During training rollouts, the agent calls your real tool endpoints, learning from actual responses
2. **Receive custom reward signals**: You define what "good" looks like via flexible graders (model-based, endpoint-based, or string-based)
3. **Learn multi-step reasoning**: The agent learns to reason across tool outputs in the context window
4. **Optimize for your metrics**: Reduce tool calls, improve accuracy, or balance both based on your reward function

> Provider status (December 2026): OpenAI is winding down its fine-tuning platform. Its guide says: "Eligible existing customers can create new training jobs until December 15, 2026, provided the base model is still available." Its table of methods lists supervised fine-tuning and DPO (direct preference optimization) for gpt-4.1-2025-04-14 and gpt-4.1-mini-2025-04-14, and vision fine-tuning for gpt-4o-2024-08-06. The API reference still lists the `reinforcement` method, but it does not describe tool calls in a rollout. Treat the OpenAI flow below as the demoed path from the Build Hour; the platform stops new training jobs on December 15, 2026. For new work, use a framework that works with any provider. [TRL](https://github.com/huggingface/trl) is a library with trainers for group relative policy optimization (GRPO) and for DPO. [verl](https://github.com/verl-project/verl) is a framework with proximal policy optimization (PPO), GRPO, and other algorithms, with multi-turn tool calling. A trainer such as [Agent Lightning](https://github.com/microsoft/agent-lightning) uses your real harness.

This is the umbrella pattern for the loop; see the distinct-from note under References for how the four sibling patterns mined from the same video split it.

**Key Components:**

- **Tool Endpoints**: Host your tools (same as production) that the model calls during training
- **Grader Endpoint**: Define custom reward logic that evaluates final answers and/or tool call traces
- **Unique Rollout IDs**: Each training rollout gets a unique ID for state management across tool calls

**Grader Design Best Practices:**

- **Use gradient rewards**: Provide 0-1 floating point scores rather than binary 0/1 for clearer learning signals
- **Prevent reward hacking**: Evaluate reasoning process, not just final answers; detect "lucky guesses"
- **Align with domain knowledge**: Measure grader-human consistency (for example, Cohen's Kappa) before training
- **Multi-dimensional evaluation**: Consider correctness, format compliance, efficiency, and safety

Illustrative job setup (OpenAI demo path; see the provider status note above):

```python
tools = [{"name": "search",    "url": "https://your-tools.modal.run/search",    "headers": AUTH},
         {"name": "read_file", "url": "https://your-tools.modal.run/read_file", "headers": AUTH}]

grader = {                                    # model-based, or "endpoint" for custom grading logic
    "type": "model",
    "model": "gpt-4o",
    "response_format": {"type": "json_schema", "json_schema": {"name": "grader_response", "schema": {
        "type": "object",
        "properties": {"score": {"type": "number"}, "reasoning": {"type": "string"}},  # score: 0.0 to 1.0
    }}},
    "prompt": "Score the agent answer on (1) correctness vs ground truth and (2) completeness of reasoning.",
}

job = client.fine_tuning.jobs.create(
    training_file="file-abc123",
    model="gpt-4o-2024-08-06",
    method="rft",
    rft={"tools": tools, "grader": grader,
         "hyperparameters": {"n_epochs": 3, "batch_size": 16, "compute_multiplier": 1}},  # exploration factor
)
```

```mermaid
graph TD
    A[Training Sample] --> B[Model Generates Rollout]
    B --> C{Tool Call?}
    C -->|Yes| D[Call Your Tool Endpoint]
    D --> E[Tool Response]
    E --> F[Add to Context]
    F --> B
    C -->|No| G[Final Answer]
    G --> H[Call Your Grader]
    H --> I[Reward Signal]
    I --> J[Update Model Weights]
    J --> K[Next Sample]

    style D fill:#fff3e0,stroke:#f57c00,stroke-width:2px
    style H fill:#e3f2fd,stroke:#1976d2,stroke-width:2px
    style J fill:#e8f5e9,stroke:#388e3c,stroke-width:2px
```

## How to use it

**Currency (December 2026):** The hosted path of the pattern is at its end: the guide of OpenAI says that eligible existing customers can create new training jobs until December 15, 2026. The method lives on in open frameworks on models that you host: Agent Lightning v1.0 trained Qwen3.5-9B through its real harness and raised SWE-bench Verified from 41.8% to 56.4%, and verl supports multi-turn tool calling. The Gemini page for reinforcement fine-tuning scores each model response and describes no tool call in a rollout. So the review found no hosted path for a closed frontier model on the pages of OpenAI and Gemini. The pattern earns its cost when you train an open or small model, the task is well specified with a non-zero baseline, and you host tool and grader endpoints. Sources: [Model optimization](https://developers.openai.com/api/docs/guides/fine-tuning) (date not shown); [Agent Lightning v1.0: A 3,500-Line Lightweight Agentic RL Framework for Training Agents with Real Harnesses](https://www.microsoft.com/en-us/research/blog/agent-lightning-v1-0-a-3500-line-lightweight-agentic-rl-framework-for-training-agents-with-real-harnesses) (2026-10-07); [verl/HybridFlow: A Flexible and Efficient RL Post-Training Framework](https://github.com/verl-project/verl) (date not shown); [Reward functions for reinforcement learning fine-tuning](https://docs.cloud.google.com/gemini/platform/models/capabilities/tuning/reinforcement-tuning/reinforcement-tuning-job/reward-functions) (modified 2026-12-11).

**Prerequisites:**

- Well-specified, constrained task with consensus on correct answers
- Non-zero baseline performance (model sometimes gets it right)
- Quality training data (100-1000 samples, quality over quantity)
- Hosted tool endpoints that mirror production behavior

**Training process:**

1. **Baseline evaluation**: Run your base model multiple times per sample to measure variance
2. **Host tools**: Deploy tool endpoints (FastAPI, Modal, and so on) that handle bursty traffic
3. **Design grader**: Create reward function that's hard to game, provides gradient (not just binary)
4. **Monitor training**: Watch reward curves, tool call distributions, and reasoning token counts
5. **Evaluate results**: Compare fine-tuned model on validation set for accuracy and latency

**What Agent RFT optimizes:**

- **ML Performance**: Better final answer quality through improved reasoning and tool use
- **Latency**: Fewer tool calls and reasoning tokens (in the Build Hour demo: tool calls per rollout fell from 6.9 to 4.2 and latency dropped roughly 10%)
- **Sample Efficiency**: Can achieve strong results with as few as 100 quality samples

**Tool call optimization patterns** that models learn through exploration:

- **Parallelization**: Make independent tool calls simultaneously rather than sequentially
- **Early termination**: Stop exploration once sufficient information is gathered
- **Tool selection**: Learn which tools are most effective for specific task types

### Reported results from the Build Hour

- **Cognition (Devin)**: a file planning agent that identifies which files to edit, with `read_file` and `shell` (grep, find) tools. Planning back-and-forths fell from 8-10 to 4, the model learned to parallelize tool calls automatically, and the F1 score on file identification improved.
- **Ambience Healthcare**: ICD-10 medical coding from transcripts, with semantic search over 70K medical codes. F1 rose from 0.52 to 0.57 (significant given a 0.75 human ceiling), latency fell 18%, and samples exceeding the latency threshold fell 50%.
- **Rogo Finance**: financial reasoning and summarization from filings, with document retrieval and analysis tools. 21% ML performance improvement with reduced hallucinations and missing citations; the grader had to be hardened against reward hacking.
- **Modular (Mojo GPU kernels)**: writing performant GPU kernels for new hardware, with a compiler and a kernel execution environment. 72% improvement in correct + performant kernels, using only 100 PyTorch prompts and no code examples in the training data.

## Trade-offs

**Pros:**

- **End-to-end optimization**: Trains the entire agent loop, not just final outputs
- **Sample efficient**: Can work with 100-1000 samples vs millions for pre-training
- **Flexible rewards**: Support for complex, multi-criteria grading logic
- **Natural speedups**: Models learn to use fewer tokens and tool calls organically
- **Domain adaptation**: Closes distribution gap between base model and your business context

**Cons:**

- **Infrastructure complexity**: Must host reliable tool and grader endpoints
- **Bursty traffic**: Training sends 100s of simultaneous requests at training step boundaries
- **Grader design effort**: Requires careful reward engineering to avoid gaming
- **Training cost**: More expensive than supervised fine-tuning due to exploration
- **Debugging difficulty**: Hard to trace why model learned certain behaviors

## References

- [OpenAI Build Hour: Agent RFT (November 2025)](https://youtu.be/1s_7RMG4O4U) - presented by Theophile Sautory and William Hang
- [Model optimization | OpenAI API](https://developers.openai.com/api/docs/guides/fine-tuning) - the fine-tuning guide of OpenAI; documents the platform wind-down ("Eligible existing customers can create new training jobs until December 15, 2026, provided the base model is still available.")
- [Fine Tuning | OpenAI API Reference](https://developers.openai.com/api/docs/guides/reinforcement-fine-tuning) - the API reference of the method `reinforcement` and its hyperparameters
- [TRL (Transformers Reinforcement Learning)](https://github.com/huggingface/trl) - open-source SFT/GRPO/DPO trainers
- [verl](https://github.com/verl-project/verl) - open-source RL post-training framework with multi-turn tool rollout support
- [ReAct: Synergizing Reasoning and Acting in Language Models](https://arxiv.org/abs/2210.03629) (Yao et al., ICLR 2023)
- [Reflexion: Language Agents with Verbal Reinforcement Learning](https://arxiv.org/abs/2303.11366) (Shinn et al., NeurIPS 2023)
- [DeepSeekMath: GRPO for Mathematical Reasoning](https://arxiv.org/abs/2402.03300) (Shao et al., 2024)

Distinct from the four sibling patterns mined from the same video: [Tool Use Incentivization via Reward Shaping](tool-use-incentivization-via-reward-shaping.md) (dense per-tool rewards), [Parallel Tool Call Learning](parallel-tool-call-learning.md) (batching rewards), [Variance-Based RL Sample Selection](variance-based-rl-sample-selection.md) (choosing which samples to train on), and [Isolated VM per RL Rollout](isolated-vm-per-rl-rollout.md) (rollout infrastructure) each isolate one design decision of this loop.
