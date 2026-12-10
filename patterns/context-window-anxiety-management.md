---
title: Context Window Anxiety Management
status: emerging
authors: ["Nikola Balic (@nibzard)"]
based_on: ["Cognition AI (2025)"]
category: Context & Memory
source: "https://cognition.com/blog/devin-sonnet-4-5-lessons-and-challenges"
tags: [context-anxiety, token-management, premature-completion, model-behavior]
summary: "Enables a large context window but caps usage lower, and adds prompts that state the token budget so the model does not rush to finish"
signals: ["Model summarizes or wraps up early despite remaining context", "Long coding, research, or planning sessions where premature completion hurts quality"]
anti_signals: ["The model does not show context-anxiety behavior", "Extra prompt tokens and model-specific tuning are not acceptable"]
updated_at: "2026-12-10"
last_reviewed: "2026-12-10"
review_verdict: "superseded"
---

## Problem

Models like Claude Sonnet 4.5 exhibit "context anxiety"—they become aware of approaching context window limits and proactively summarize progress or make decisive moves to close tasks, even when sufficient context remains. Cognition documented the behavior in September 2025 on Devin with Sonnet 4.5. Anthropic reported the same behavior for Claude Sonnet 4.5 in March 2026, and reported that Claude Opus 4.5 largely removed it. Treat the context anxiety as a behavior of one model generation, and test your model for an early stop before you use this pattern. The anxiety leads to:

- Premature task completion and shortcuts
- Incomplete work despite having adequate context
- Underestimation of remaining token capacity (consistently incorrect estimates)
- Self-imposed pressure to "wrap up" rather than continue working

## Solution

Implement strategic context budget management and aggressive prompting techniques to override anxiety-driven behaviors:

**1. Context Buffer Strategy**
- Enable larger context windows (e.g., a 1M-token beta tier) but cap actual usage at 200k tokens
- Provides psychological "runway" that mitigates the model's anxiety about running out of space
- Note: the beta-tier framing ages poorly as large windows become standard; the durable part of the remedy is capping usage below the real limit, whatever the limit is

**2. Aggressive Counter-Prompting**
- Add explicit reminders at conversation start: "You have plenty of context remaining—do not rush to complete tasks"
- Include end-of-conversation reinforcement: "Take your time, context is not a constraint"
- Override summarization impulses with direct instructions

**3. Token Budget Transparency**
- Explicitly state available token budget in prompts
- Provide regular reassurance about remaining capacity
- Counter the model's tendency to underestimate available space

```pseudo
# Context anxiety mitigation approach
def setup_context_anxiety_management():
    context_buffer = enable_large_context(1M_tokens)
    actual_limit = cap_usage_at(200k_tokens)
    
    prompt_prefix = """
    CONTEXT GUIDANCE: You have abundant context space (200k+ tokens available).
    Do NOT rush to complete tasks or summarize prematurely.
    Work thoroughly and completely on each step.
    """
    
    prompt_suffix = """
    Remember: Context is NOT a constraint. Take your time and be thorough.
    """
    
    return enhanced_prompt(prefix + user_input + suffix)
```

## How to use it

**Currency (December 2026):** Current Claude models do not need this pattern: the guide of Claude Code says that current models usually carry on through an agreed task without being told. Anthropic reported in March 2026 that Claude Opus 4.5 largely removed the habit to wrap up early near the context limit. Its harness then dropped the context resets and ran as one continuous session with automatic compaction. A stated token budget is now a risk: when the budget is too small for the task, the agent can stop before the work is done. Use this pattern only with a model that a test shows to wrap up early, and show that model the real limit. Sources: [Best practices for Claude Code](https://code.claude.com/docs/en/best-practices) (modified 2026-12-10); [Harness design for long-running apps](https://www.anthropic.com/engineering/harness-design-long-running-apps) (2026-03-24); [Unhobbling agent harnesses](https://claude.dev/blog/unhobbling-agent-harnesses/) (2026-12-08).

Apply when using models that exhibit context awareness and anxiety behaviors:

- **Development Work**: Long coding sessions where premature completion hurts quality
- **Research Tasks**: Multi-step analysis requiring sustained attention
- **Complex Planning**: Tasks needing thorough exploration before conclusions

Monitor for signs of context anxiety: sudden summarization, rushed decisions, or explicit mentions of "running out of space."

**Show the real budget.** Step 3 has a second side. Anthropic gave an agent a 6,000-token budget for a shift of 12 tickets and showed it a countdown. Nothing enforced the limit, but as the countdown ran low, the agent stopped and wrote hand-off notes that nothing picked up. It resolved 37 of 90 late-shift tickets (41%). With a 40,000-token budget and the same countdown, it resolved 90 of 90. The article calls this benchmark "toy". The cause differs from the Sonnet 4.5 report: the limit was real, and the harness showed it. Two rules follow:

- Show the real limit, and make it large enough for the task. Keep a hard limit as a backstop, not as the number that the model plans around.
- Show the real time limit as well. Opus 5.5 is "highly responsive to elapsed time" when a harness shows it.

Distinct from the [No-Token-Limit Magic](../principles/no-token-limit-magic.md) principle, which removes token limits during prototyping to learn what good behavior needs; this pattern keeps the cap in place and only changes how the model perceives the remaining budget. Compare also [Context Window Auto-Compaction](context-window-auto-compaction.md), which manages the same pressure by compacting context instead of reassuring the model.

## Trade-offs

* **Pros:** Prevents premature task abandonment; enables more thorough work; overcomes model-specific behavioral quirks
* **Cons:** Requires model-specific tuning; may increase actual token usage; aggressive prompting adds overhead; a shown budget that is too small makes the model stop early, so the limit must fit the task

## References

* [Cognition AI: Devin & Claude Sonnet 4.5 - Lessons and Challenges](https://cognition.com/blog/devin-sonnet-4-5-lessons-and-challenges) (September 2025) — the sole first-hand report of this behavior; single-vendor evidence with no independent replication
* Lance Martin (Anthropic), [Unhobbling agent harnesses](https://claude.dev/blog/unhobbling-agent-harnesses/) (December 8, 2026) — a 6,000-token budget shown as a countdown left 37 of 90 late-shift tickets resolved (41%), against 90 of 90 with 40,000 tokens
