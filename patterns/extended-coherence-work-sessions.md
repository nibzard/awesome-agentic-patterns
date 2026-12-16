---
title: Extended Coherence Work Sessions
status: emerging
authors: ["Nikola Balic (@nibzard)"]
based_on: ["Amjad Masad (observation)"]
category: Reliability & Eval
source: "https://www.nibzard.com/silent-revolution"
tags: [coherence, long-running tasks, agent capability, llm, complex projects]
summary: "Combines models with long coherence windows with context compaction, prompt caching, and persisted state so agents stay on task for hours"
signals: ["Tasks take hours, such as multi-hour coding or research sessions", "Agent output degrades with goal drift, contradictions, or loops in long sessions", "You can add context management and state persistence"]
anti_signals: ["Short tasks that finish in a few turns", "No prompt caching, so long sessions become too expensive", "No infrastructure for context compaction or state persistence"]
updated_at: "2026-12-16"
last_reviewed: "2026-12-15"
review_verdict: "changed"
---

## Problem

Early AI agents and models often suffered from a short "coherence window," meaning they could only maintain focus and context for a few minutes before their performance degraded significantly (for example, losing track of instructions, generating irrelevant output). This limited their utility for complex, multi-stage tasks that require sustained effort over hours.

## Solution

Utilize AI models and agent architectures that maintain coherence over extended periods (hours rather than minutes). This involves:

- **Model Selection**: METR, the organization that measures the time horizons of models, reports that the time horizon of autonomous task completion doubles roughly every 7 months since 2019 (arXiv:2503.14499); the Time Horizon 1.1 methodology (January 2026) and 2026 results refine that estimate, and some analyses now report faster growth.
- **Context Management**: Larger context windows alone don't guarantee coherence—combine with auto-compaction, prompt caching, and curated context to mitigate the "lost in the middle" effect where models struggle with information in middle positions (Liu et al., 2023).
- **Complementary Patterns**: Works synergistically with context auto-compaction, episodic memory, filesystem-based state, and planner-worker separation.

The goal is enabling agents to work on multi-hour tasks without degradation in output quality or relevance.

## Example (coherence over time)

```mermaid
gantt
    title Agent Coherence Capabilities Over Time
    dateFormat X
    axisFormat %s

    section Early Models
    Short coherence window (minutes) :done, early, 0, 300

    section Current Models
    Extended coherence (hours) :active, current, 300, 10800

    section Future Trend
    All-day coherence :future, 10800, 86400
```

METR notes that "Measurements above 16 hrs are unreliable with our current task suite" and that the 50%-time horizon is "a measure of the difficulty of a task, rather than the time an AI spends to complete the task."

## How to use it

**Currency (December 2026):** The supporting mechanisms are now defaults of the harnesses. Claude Code compacts the conversation as it grows, most current models have a 1M-token window, and Claude Code handles prompt caching for you unless you disable it. Compaction alone does not keep an agent on task across several context windows: the harness of Anthropic for long-running agents adds a progress file, a feature list, and git commits. The time horizon of METR measures the difficulty of a task in human-expert time, not the time that an agent stays coherent; the page of METR is no longer actively updated. The pattern earns its cost when a task spans more than one context window and you keep the state in files. Sources: [Best practices for Claude Code](https://code.claude.com/docs/en/best-practices) (modified 2026-12-11); [How Claude Code uses prompt caching](https://code.claude.com/docs/en/prompt-caching) (modified 2026-12-10); [Effective harnesses for long-running agents](https://www.anthropic.com/engineering/effective-harnesses-for-long-running-agents) (2025-11-26); [Task-Completion Time Horizons of Frontier AI Models](https://metr.org/time-horizons) (modified 2026-09-08).

- Use this for complex, multi-stage tasks that span more than one context window (multi-hour coding sessions, long-running research, autonomous workflows). The vendor says that Claude Opus 5.5 is built for long-running agentic coding and that its typical uses include multihour autonomous coding agents.
- Let the harness do the context management. Claude Code compacts the conversation as it grows, most current models have a 1M-token window, and Claude Code handles prompt caching for you unless you disable it. The OpenAI API has server-side compaction. Add context management of your own only when you build without a harness.
- Keep the state in files: a progress file, a list of features with their status, and a git commit with a descriptive message at the end of each session. Compaction alone is not sufficient for work across several context windows.
- Treat the time horizon of METR as a measure of the difficulty of a task in human-expert time, not as the time that an agent stays coherent.
- Monitor for coherence degradation indicators: contradictory statements, goal drift, or repetitive loops.

## Trade-offs

* **Pros:** Enables agents to complete complex, multi-hour tasks previously infeasible; foundational capability for autonomous workflows and planner-worker architectures.
* **Cons:** Requires supporting infrastructure (context management, state persistence, memory systems); extended sessions without prompt caching become prohibitively expensive.

## References

- Primary source for the trend: METR, "Measuring AI Ability to Complete Long Software Tasks" (arXiv:2503.14499, NeurIPS 2025; revised July 2026) — task time horizons double roughly every 7 months. See also the [time-horizons results page](https://metr.org/time-horizons) (updated September 2026) and the [Time Horizon 1.1 methodology](https://metr.org/blog/2026-1-29-time-horizon-1-1) (January 2026).
- Secondary color, quoted in a largely AI-generated blog post: "Every seven months, we're actually doubling the number of minutes that the AI can work and stay coherent... The latest models can maintain coherence for hours." Described as a "qualitative shift." [Source](https://www.nibzard.com/silent-revolution)
- Liu et al. (2023). "Lost in the Middle: How Language Models Use Long Contexts." arXiv:2307.03172—Establishes a U-shaped performance curve: information at the beginning and end of context is used more reliably than information in the middle.
- Packer et al. (2023). "MemGPT: Towards LLMs as Operating Systems." arXiv:2310.08560—Hierarchical memory architecture (primary context, secondary memory, archival) for extended sessions.
