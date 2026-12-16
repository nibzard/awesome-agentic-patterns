---
title: "Agent Modes by Model Personality"
status: emerging
authors: ["Nikola Balic (@nibzard)"]
based_on: ["AMP (Thorsten Ball, Quinn Slack)"]
category: "Orchestration & Control"
source: "https://www.youtube.com/watch?v=4rx36wc9ugw"
tags: [model-personality, interaction-modes, multi-model, ux-design, agent-behavior, opus, gpt-52]
summary: "Offers separate working modes, each with its own prompts, tools, UI, and expectations, tuned to one model's working style"
signals: ["Product uses several models with different working styles", "Some tasks need fast interaction and others need long autonomous research"]
anti_signals: ["Product uses one model for all tasks", "Users only want to pick the best model", "Team cannot test and maintain several modes"]
updated_at: "2026-12-16"
last_reviewed: "2026-12-15"
review_verdict: "changed"
---

## Problem

Different AI models have fundamentally different personalities and working styles. Treating all models the same—expecting them to work identically—leads to suboptimal outcomes. Users expect a consistent interface, but models like Opus 4.5 are "trigger happy" and want to run commands immediately, while models like GPT-5.2 are "lazy" and prefer thorough research before acting. The specific model names below are the ones AMP happened to run at the time of the episode; personalities shift with every model release, so re-test them as models change.

## Solution

Design **different agent modes** optimized for each model's personality rather than forcing all models into a single interaction pattern. Each mode should have its own:
- UI/UX patterns (font, prompt length guidance)
- Tool configurations
- Expectation setting
- Working style

**Key insight:** It's not about model selection—it's about **different ways of working**.

**Model personalities identified** (as observed in the AMP episode; re-test for each new model version):

| Model | Personality | Working Style | Best For |
|-------|-------------|---------------|----------|
| **Claude Opus 4.5** | Trigger happy, interactive | Runs commands, asks questions, rapid feedback loops | Quick back-and-forth, interactive tasks |
| **GPT-5.2** | Lazy, thorough, deep researcher | Goes off for 45+ minutes, researches extensively, comes back with comprehensive results | Well-scoped problems, big tasks, finding information |

```mermaid
graph LR
    A[User Request] --> B{Select Mode}
    B -->|Smart Mode| C[Opus 4.5]
    B -->|Deep Mode| D[GPT-5.2]
    C --> E[Interactive: Fast feedback, rapid iteration]
    D --> F[Autonomous: Send off, check back later]
    E --> G[Results in minutes]
    F --> H[Results in 45-60 minutes]
```

**Implementation mechanisms:**

- **System prompts**: Define personality-specific instructions per mode
- **Temperature/sampling**: Low (0.1-0.3) for consistent, controlled modes; medium (0.4-0.7) for balanced creativity; high (0.7-1.0+) for creative modes
- **Tool configuration**: Mode-specific permission sets and constraints

**Mode differentiation strategies:**

1. **Visual/UI differentiation**
   - Different fonts for different modes
   - Different prompt length guidance (100+ words minimum for Deep mode)
   - Make it "feel like text message vs writing a letter"

2. **Tool configuration**
   - Smart mode: Tools optimized for rapid execution
   - Deep mode: Tools optimized for thorough research (for example, no user feedback question tools)

3. **Expectation setting**
   - Smart mode: "Watch the agent work"
   - Deep mode: "Send off and check in 60 minutes later"

**Example from AMP:**

AMP created three distinct modes:
- **Smart Mode**: Opus 4.5 for interactive assistant work
- **Rush Mode**: Haiku for fast, less smart tasks
- **Deep Mode**: GPT-5.2 for thorough research and autonomous work

The team explicitly avoids a "model selector" dropdown and instead presents these as different working modes.

## Evidence

- **Evidence Grade:** `medium`
- **Most Valuable Findings:**
  - Two vendors expose the depth of work as a parameter of one model: `reasoning_effort` on GPT-5 and the effort parameter on Claude Opus 5.5
  - Multi-agent frameworks (AutoGen, CrewAI) support role-based personality configuration through `system_message` and backstory parameters
- **Unverified:** Long-term stability of personality-based modes as models evolve

## How to use it

**Currency (December 2026):** The source product still has no model selector, but its agent modes are now the depth levels `low`, `medium`, `high`, and `ultra`, and each mode combines several models, prompts, and tools. A mode that serves one model only no longer holds: the harness stays tuned to a specific model, and two vendors expose the fast-versus-deep axis as a parameter of one model. GPT-5 has `reasoning_effort` and Claude Opus 5.5 has an effort parameter; a playbook on claude.dev says to try a higher effort before you add instructions. The episode named Opus 4.5, GPT-5.2 Codex, and Haiku, and the page of Amp now lists Opus 5.5 as the model that runs long tasks. The pattern earns its cost when a product offers modes by depth of work, each with its own prompts, tools, and expectations, and tests each mapping again when a model changes. Sources: [Model Selector](https://ampcode.com/model-selector) (date not shown); [Models](https://learn.chatgpt.com/docs/models) (date not shown); [Building with the GPT-5 Model Series: A Practical Guide](https://openai.com/business/guides-and-resources/a-practical-guide-to-building-with-ai) (2026-01-15); [Unhobbling agent harnesses](https://claude.dev/blog/unhobbling-agent-harnesses/) (2026-12-08).

**Implementation checklist:**

- [ ] **Test each model at each effort level** in your stack through internal testing, and note its working style
- [ ] **Create mode names** that describe the working style, not the model
- [ ] **Differentiate UX** - make each mode feel distinct
- [ ] **Configure tools per mode** - optimize for the model's strength
- [ ] **Set user expectations** - explain when to use each mode

**When to use each mode:**

**Smart mode (low effort):**
- Quick configuration tasks
- Debugging with rapid iteration
- Tasks requiring frequent human feedback
- "Set up my .zshrc and reload it" style tasks

**Deep mode (high effort):**
- Well-scoped problems
- Big tasks with clear requirements
- Research and information gathering
- "Go investigate this deployment issue" tasks

**Prompting differences:**

```yaml
# Smart mode prompt
style: conversational
length: short to medium
feedback: rapid, interactive

# Deep mode prompt
style: detailed specification
length: long (100+ words recommended)
feedback: minimal, batched at end
```

## Trade-offs

**Pros:**

- **Optimized for each model's strengths**: Better outcomes than one-size-fits-all
- **Clear user expectations**: Users know how to interact with each mode
- **Reduced frustration**: Users don't fight against model's natural tendencies
- **Better outcomes**: Different models get to equally good results via different paths

**Cons:**

- **Increased complexity**: Multiple modes to maintain and document
- **User confusion**: Some users just want "the best model"
- **Model evolution risk**: Personalities change with new versions
- **Testing overhead**: Need to validate each mode independently

**Challenge: Conveying expectations in a text box**

> "It's all text boxes and it's really hard to convey like expectations in a text box when it's all just a text box."

The fundamental challenge: Different modes require fundamentally different user expectations, but the UI (a text box) looks identical. Solutions:
- Visual differentiation (fonts, colors)
- Explicit instructions ("minimum 100 words for Deep mode")
- Mode-specific guidance in the UI

**Key quote:**

> "They both might get to the same results. And I can't even say that deep mode is always better or always writes the better code, but they get to equally good results, but different like Opus is trigger happy. It wants to run stuff. It wants to get back to you and ask. And Deep mode just goes off and does something."

## References

* [Raising an Agent, Season 1, Episode 10](https://www.youtube.com/watch?v=4rx36wc9ugw) - AMP (Thorsten Ball, Quinn Slack). The episode itself is untitled; "the assistant is dead, long live the factory" is the theme of the preceding episode in the series.
* [Anthropic: Building effective AI agents](https://www.anthropic.com/research/building-effective-agents) - Building blocks, workflows, and agents (2024)
* [OpenAI: Prompt engineering](https://platform.openai.com/docs/guides/prompt-engineering) - Writing effective instructions for a model, and message formatting with Markdown and XML
* Related: [Oracle and Worker Multi-Model Approach](oracle-and-worker-multi-model.md), [Progressive Autonomy with Model Evolution](progressive-autonomy-with-model-evolution.md)
