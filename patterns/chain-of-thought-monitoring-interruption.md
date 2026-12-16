---
title: Chain-of-Thought Monitoring & Interruption
status: emerging
authors:
  - Nikola Balic (@nibzard)
based_on:
  - Tanner Jones (Vulcan)
category: UX & Collaboration
source: 'https://claude.com/blog/building-companies-with-claude-code'
tags:
  - monitoring
  - intervention
  - debugging
  - reasoning
  - ux
slug: chain-of-thought-monitoring-interruption
id: chain-of-thought-monitoring-interruption
summary: "Streams agent reasoning and tool calls in real time so a human can interrupt and redirect early when the approach is wrong"
signals: ["Complex refactoring where wrong file choices are costly", "High-stakes operations such as database migrations or API changes", "Requirements are ambiguous and the agent may misread them"]
anti_signals: ["Agent runs fully unattended with no human watching", "Routine tasks where monitoring adds more load than it saves"]
updated_at: '2026-12-16'
last_reviewed: '2026-12-15'
review_verdict: 'changed'
---

## Problem

AI agents can pursue misguided reasoning paths for extended periods before producing final outputs. By the time developers realize the approach is wrong, significant time and tokens have been wasted on a fundamentally flawed direction. Traditional "fire and forget" agent execution provides no opportunity for early course correction.

## Solution

Implement active surveillance of the agent's intermediate reasoning steps with the capability to interrupt and redirect before completing full execution sequences. Monitor chain-of-thought outputs, tool calls, and intermediate results in real-time, maintaining a "finger on the trigger" to catch wrong directions early.

**Key mechanisms:**

**Real-time reasoning visibility:**

- Expose agent's thinking process as it unfolds
- Display tool use decisions and intermediate results
- Show planning steps before code execution

**Low-friction interruption:**

- Enable quick halt capability (keyboard shortcuts, UI controls)
- Preserve partial work when interrupting (KV cache checkpointing)
- Allow mid-execution context injection

**Interruption triggers:**

- Manual intervention (user-initiated)
- Confidence thresholds (early exit when model is confident)
- Budget limits (token/time constraints)
- Safety violations (detected harmful reasoning)

**Early detection signals:**

- Wrong file selections
- Flawed assumptions in initial tool calls
- Misunderstanding of requirements evident in first reasoning steps

```mermaid
sequenceDiagram
    participant Dev as Developer
    participant Agent as AI Agent
    participant Tools as Tool Execution

    Agent->>Dev: Display reasoning: "I'll modify auth.ts..."
    Agent->>Tools: Start file read
    Dev->>Agent: INTERRUPT! (Wrong file)
    Dev->>Agent: "Use oauth.ts instead"
    Agent->>Tools: Read oauth.ts
    Agent->>Dev: Display updated reasoning
    Note over Dev,Agent: Correction caught within<br/>first tool call
```

## How to use it

**Currency (December 2026):** The mechanism is now a default of the harnesses, and the chain-of-thought that you see is not the raw reasoning. Claude Code, which runs Claude Opus 5.5 by default, says to watch the first minute and to press Esc when Claude drifts, because Esc keeps the work done so far. The Codex app server has `turn/steer` and `turn/interrupt` for the same two moves. On Claude Opus 5.5 the thinking blocks that hold the text between tool calls have an empty thinking field at the default display setting; the vendor says to read summarized thinking blocks. The pattern earns its cost when a wrong first step is expensive and a person can watch the first tool calls; build your own stream and triggers only when you need programmatic triggers. Sources: [Best practices for Claude Code](https://code.claude.com/docs/en/best-practices) (modified 2026-12-11); [Interactive mode](https://code.claude.com/docs/en/interactive-mode) (modified 2026-12-11); [Codex App Server](https://learn.chatgpt.com/docs/app-server) (date not shown); [What's new in Claude Opus 5.5](https://platform.claude.com/docs/en/models/opus-5-5/whats-new-opus-5-5) (date not shown); [Prompting Claude Opus 5.5](https://platform.claude.com/docs/en/build-with-claude/prompt-engineering/prompting-claude-opus-5-5) (date not shown).

**When to apply:**

- Complex refactoring where wrong file choices are costly
- Tasks requiring deep codebase understanding
- High-stakes operations (database migrations, API changes)
- When agent might misinterpret ambiguous requirements
- Development workflows where iteration speed matters

**Implementation approaches:**

**Framework-level:**

- **LangGraph:** `interrupt()` function with checkpointing via `MemorySaver`; supports static breakpoints (`interrupt_before`/`interrupt_after`) and dynamic event-driven interruption; the documentation of December 2026 recommends `interrupt()` over the static breakpoints
- **LlamaIndex:** Event logging with `AgentRunStepStartEvent`/`AgentRunStepEndEvent` for step boundaries
- **AgentScope:** Safe interruption with context preservation and graceful cancellation

**UI-level implementation:**

- Show streaming agent reasoning in real-time
- Provide prominent interrupt/stop controls
- Display tool use before execution when possible
- Allow inline corrections without restarting

**CLI-level implementation:**

- Stream verbose output showing reasoning
- Ctrl+C to interrupt with context preservation
- Ability to redirect with additional context
- Resume capability after corrections

**Shipped natively by harnesses:**

Agent harnesses build in mid-run steering, which absorbs most of the advice above, so build your own stream and triggers only when you need programmatic triggers. In Claude Code, Esc stops the current response or tool call mid-turn so that you can redirect, and Claude keeps the work done so far; the best-practices page says to watch the first minute and to press Esc when Claude drifts. The Codex app server has `turn/steer` to append input to a running turn and `turn/interrupt` to cancel it. What you see is not the raw chain-of-thought: on Claude Opus 5.5, the thinking blocks that hold the text between tool calls have an empty thinking field at the default display setting, and the vendor says to read the reasoning from summarized thinking blocks. So watch the first tool calls and the intermediate results more than the reasoning text.

**Best practices:**

1. **Monitor first tool calls closely** - First actions reveal understanding
2. **Watch for assumption declarations** - "Based on X, I'll do Y" statements
3. **Interrupt early** - Don't wait for completion of flawed sequences
4. **Provide specific corrections** - Help agent understand what went wrong
5. **Use clarifying questions** - Sometimes better to pause and clarify than redirect

## Trade-offs

**Pros:**

- Prevents wasted time on fundamentally wrong approaches
- Maximizes value from expensive model calls
- Enables collaborative human-AI problem solving
- Reduces frustration from watching preventable mistakes
- Catches misunderstandings within initial tool calls

**Cons:**

- Requires active human attention (not fully autonomous)
- Can interrupt productive exploration if triggered prematurely
- May create dependency on human oversight for routine tasks
- Adds cognitive load to monitor agent reasoning
- Risk of over-correcting and preventing valid creative approaches
- **Low faithfulness:** Current models' chain of thought (CoT) frequently doesn't reflect true reasoning (Claude 3.7: ~25%, DeepSeek R1: ~39%, per Chen et al., [Reasoning Models Don't Always Say What They Think](https://arxiv.org/abs/2505.05410))

## References

- [Building Companies with Claude Code](https://claude.com/blog/building-companies-with-claude-code) - Tanner Jones (Vulcan) advises: "Have your finger on the trigger to escape and interrupt any bad behavior."
- [Effectively Controlling Reasoning Models through Thinking Intervention](https://arxiv.org/pdf/2503.24370) (Princeton et al., March 2025) - "Thinking intervention" for strategically inserting/modifying thinking tokens during generation
- [Dynamic Early Exit in Reasoning Models](https://arxiv.org/abs/2504.15895) (arXiv:2504.15895, April 2025) - Confidence-based early stopping; ~75% of samples contain early exit opportunities
- [Detecting misbehavior in frontier reasoning models](https://openai.com/index/chain-of-thought-monitoring) (2025) - the major chain-of-thought-monitoring reference, including the caveat that penalizing "bad thoughts" makes the models hide their intent
- [Reasoning Models Don't Always Say What They Think](https://arxiv.org/abs/2505.05410) (Chen et al., 2025) - measured CoT faithfulness rates behind the percentages above
- [OpenTelemetry GenAI Semantic Conventions](https://opentelemetry.io/) - Standard attributes for AI agent tracing
- Related patterns: [Spectrum of Control / Blended Initiative](spectrum-of-control-blended-initiative.md), [Verbose Reasoning Transparency](verbose-reasoning-transparency.md)
