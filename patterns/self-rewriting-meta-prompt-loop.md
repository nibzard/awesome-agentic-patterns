---
title: Self-Rewriting Meta-Prompt Loop
status: proposed
authors: ["Nikola Balic (@nibzard)"]
based_on: ["Noah D. Goodman (Meta-Prompt)"]
category: Orchestration & Control
source: "https://noahgoodman.substack.com/p/meta-prompt-a-simple-self-improving"
tags: [meta-prompting, self-improvement, system-prompt, reflection]
summary: "Has the agent reflect after each episode, draft edits to its own system prompt, validate them through guardrails, and save the new version"
signals: ["Low-risk, high-volume, well-defined workflows such as formatting or style", "Static system prompts go stale as new edge cases appear", "Version control and rollback for prompts are in place, and a gate on evidence from outside the agent approves each change"]
anti_signals: ["Safety-critical or regulated domain without human approval gates", "No gate on evidence from outside the agent, and no guardrail that stops drift, prompt bloat, or jailbreaks"]
updated_at: "2026-12-16"
last_reviewed: "2026-12-12"
review_verdict: "contested"
---

## Problem

Static system prompts become stale or overly brittle as an agent encounters new tasks and edge-cases. Manually editing them is slow and error-prone.

## Solution

Let the agent **rewrite its own system prompt** after each interaction:

1. **Reflect** on the latest dialogue or episode.  
2. Draft improvements to the instructions (add heuristics, refine tool advice, retire bad rules).  
3. **Validate** the draft (internal sanity-check or external gate).  
4. Replace the old system prompt with the revised version; persist in version control.  
5. Use the new prompt on the next episode, closing the self-improvement loop.

```python
# pseudo-code
dialogue = run_episode()
delta = LLM("Reflect on dialogue and propose prompt edits", dialogue)
if passes_guardrails(delta):
    system_prompt += delta
    save(system_prompt)
```

## Evidence

- **Evidence Grade:** `high` (academic), `low` (direct production implementation)
- **Key Findings:** Strong academic foundation from Reflexion, APE, Self-Refine, DSPy, and Constitutional AI. The 2025 automated-prompt-optimization line (GEPA, DSPy optimizers) productionizes prompt evolution at compile time instead of at runtime. No published 2025-2026 production example of a fully autonomous, runtime self-rewriting prompt loop was found; industry practice favors hybrid approaches with guardrails and human oversight.
- **Best Practice:** Pair with canary rollouts, multi-layer guardrails, and version control integration.

## How to use it

**Currency (December 2026):** Anthropic reports that Claude Opus 5.5 and Claude Sonnet 5.5 closed the loop on one benchmark task, CL-Bench 1.0, with Claude Managed Agents: they capture validated rules in memory. The same report says that a wrong or drifted note can be trusted later, and that a fixed rule on what to write reduced the gain for Claude Opus 5 and Claude Opus 4.7. Updates with no gate lowered the average math accuracy on the old domain from 83.9% to 81.6% in one study, and a gate on evidence kept it at 83.3%. Anthropic removed over 80% of the system prompt of Claude Code for Claude Opus 5 and Claude Fable 5 with no measurable loss on coding evaluations. The loop earns its cost for a repeated, low-risk task when a gate on evidence from outside the agent approves each change. Sources: [The components of agent memory](https://www.anthropic.com/research/components-of-agent-memory) (2026-11-06); [Does Recursive Self-Improvement Make AI Agents Forget?](https://dream.ischool.illinois.edu/blogs/recursive_self_improvement_agents_forget.html) (2026-10-14); [Unhobbling agent harnesses](https://claude.dev/blog/unhobbling-agent-harnesses/) (2026-12-08).

- Best for low-risk domains with high-volume, well-defined workflows (for example, formatting, style)
- Requires strong guardrails: structural validation, intent preservation checks, change magnitude limits
- Include version control integration and rollback capability
- Consider dual-agent architecture (executor + critic) for safer delta generation
- Avoid in safety-critical or high-regulation domains without human approval gates

## Trade-offs

**Pros:** Rapid adaptation; data-driven improvements; no training infrastructure required.

**Cons:** Risk of drift or jailbreak; prompt bloat; oscillation and instability.

- Counter-evidence of 2026. Anthropic reports that a memory note that is wrong or that drifts can be read and trusted in a later session. The same report says that a fixed rule on what to write reduced the gain from memory for Claude Opus 5 and Claude Opus 4.7 (2026-11-06). A laboratory of the University of Illinois Urbana-Champaign reports that updates with no gate lowered the average math accuracy on the old domain from 83.9% to 81.6%. A gate on evidence kept it at 83.3% (2026-10-14). So the gate of each change must rest on evidence from outside the agent, and not on the critique of the agent alone.

## References

* Goodman, *Meta-Prompt: A Simple Self-Improving Language Agent*. ([noahgoodman.substack.com](https://noahgoodman.substack.com/p/meta-prompt-a-simple-self-improving))
* Shinn et al., *Reflexion: Language Agents with Verbal Reinforcement Learning*. arXiv:2303.11366 (2023)
* Madaan et al., *Self-Refine: Iterative Refinement with Self-Feedback*. arXiv:2303.17651 (2023)
* Khattab et al., *DSPy: Compiling Declarative Language Model Calls into Self-Improving Pipelines*. ([github.com/stanfordnlp/dspy](https://github.com/stanfordnlp/dspy))
* GEPA: Reflective Prompt Evolution Can Outperform Reinforcement Learning (2025). [arXiv:2507.19457](https://arxiv.org/abs/2507.19457) / [gepa-ai/gepa](https://github.com/gepa-ai/gepa) — evolutionary prompt and agent optimization, active through 2026
