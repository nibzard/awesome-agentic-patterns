---
title: Compounding Engineering Pattern
status: emerging
authors:
  - Nikola Balic (@nibzard)
based_on:
  - Dan Shipper (Every)
  - Every Engineering Team
category: Learning & Adaptation
source: >-
  https://every.to/podcast/transcript-how-to-use-claude-code-like-the-people-who-built-it
tags:
  - learning
  - feedback-loops
  - codification
  - prompts
  - slash-commands
  - onboarding
  - knowledge-sharing
slug: compounding-engineering-pattern
id: compounding-engineering-pattern
summary: "After each feature, codifies agent mistakes and learnings into rules with their reasons, skills, hooks, tests, and auto memory, so the next feature is easier to build"
signals: ["The agent repeats the same mistakes across features", "Onboarding people or agents to the codebase is slow", "Your agent system supports skills, hooks, memory, or subagents"]
anti_signals: ["The team cannot spend time documenting after each feature", "System prompts are already bloated with too many rules"]
updated_at: '2026-12-16'
last_reviewed: '2026-12-10'
review_verdict: 'changed'
---

## Problem

Traditional software engineering has **diminishing returns**: each feature added increases complexity, making subsequent features harder to build. Technical debt accumulates, onboarding takes longer, and new team members struggle to be productive.

With AI coding agents, this problem is amplified—agents make the same mistakes repeatedly because learnings aren't systematically captured and codified.

## Solution

Flip the equation: make each feature **compound** by codifying all learnings into reusable agent instructions. When you complete a feature, document:

1. **What worked in the plan** and what needed adjustment
2. **Issues discovered during testing** that weren't caught earlier
3. **Common mistakes** the agent made
4. **Patterns and best practices** that should be reused

Then embed these insights into:

- **Claude MD / system prompts**: Global coding standards
- **Slash commands**: Repeatable workflows (for example, `/test-with-validation`)
- **Subagents**: Specialized validators (for example, security review agent)
- **Hooks**: Automated checks that prevent regressions

**Result**: Each feature makes the next easier because the codebase becomes increasingly "self-teaching." Distinct from [Iterative Prompt & Skill Refinement](iterative-prompt-skill-refinement.md), which is the organizational loop of monitoring and editing prompts/skills between runs, and from [Skill Library Evolution](skill-library-evolution.md), which accumulates executable skills: this pattern is the broader engineering habit of codifying every feature's learnings back into agent instructions.

```mermaid
graph LR
    A[Build Feature] --> B[Document Learnings]
    B --> C[Codify into Prompts/Commands]
    C --> D[Next Feature Uses Knowledge]
    D --> E[Easier & Faster Build]
    E --> A
```

## How to use it

**Currency (December 2026):** The habit holds, and the targets moved. In Claude Code, auto memory holds the learnings from your corrections by default in local sessions, and `CLAUDE.md` holds the instructions and rules. Put a procedure into a skill, and a rule that cannot bend into a hook, a deny rule, or a test. Keep the instruction file short: Anthropic removed over 80% of the system prompt of Claude Code for Claude Opus 5 and Claude Fable 5, with no measurable loss on its coding evaluations. OpenAI gives the same advice for Codex: give the agent a map, not a 1,000-page instruction manual. Sources: [How Claude remembers your project](https://code.claude.com/docs/en/memory) (modified 2026-12-08); [The new rules of context engineering for Claude 5 generation models](https://claude.dev/blog/the-new-rules-of-context-engineering-for-claude-5-generation-models) (2026-07-24); [Best practices for Claude Code](https://code.claude.com/docs/en/best-practices) (modified 2026-12-10); [Harness engineering: leveraging Codex in an agent-first world](https://openai.com/index/harness-engineering) (2026-02-11).

**During feature development:**

1. Track what the agent got wrong initially
2. Note which parts of the plan needed revision
3. Document edge cases discovered during testing
4. Identify questions you had to answer repeatedly

**After completion:**

1. Add a rule to `CLAUDE.md` only when the model cannot derive the rule from the code. Say when the rule applies and why.
2. Put a procedure that you repeat into a skill, and refer to the skill from `CLAUDE.md`. The skill loads only when the task needs it.
3. Let auto memory hold your corrections and preferences, when the harness has auto memory. In Claude Code, auto memory is on by default in local sessions, and its directory is outside the repository. Put a correction that you had to make twice already into `CLAUDE.md`.
4. Turn a rule that cannot bend into a hook, a deny rule, a test, or a lint rule. Prose is the last choice.
5. Ask for a fresh reviewer when the work needs an independent view. Do not spawn a sub-agent only to verify work that the agent already verified.

**Related patterns**: This approach works synergistically with Memory Synthesis from Execution Logs (identifies patterns across features), Coding Agent CI Feedback Loop (provides structured testing feedback), and Skill Library Evolution (codifies working solutions).

**Example from Every:**

> "And we have this engineering paradigm that we call compounding engineering where in normal engineering, every feature you add, it makes it harder to add the next feature. And in compounding engineering, your goal is to make the next feature easier to build from the feature that you just added. ... we try to codify all the learnings from everything that we've done to build the feature. ... And then we codify them back into all the prompts and all the subagents and all the slash commands so that the next time when someone does something like this, it catches it."

This allows non-experts to be productive immediately:

> "I can hop into one of our code bases and start being productive even though I don't know anything about how the code works because we have this built up memory system."

## Trade-offs

**Pros:**

- **Accelerating productivity**: Each feature genuinely makes the next faster
- **Knowledge preservation**: Learnings don't depend on individual memory
- **Better onboarding**: New team members (human or AI) leverage accumulated knowledge
- **Reduced repetition**: Agent stops making the same mistakes
- **Living documentation**: Instructions stay current because they're used daily

**Cons:**

- **Upfront time investment**: Requires discipline to document after each feature
- **Maintenance overhead**: Prompts and commands need updates as patterns change
- **Over-specification risk**: Too many rules can make agents inflexible
- **Requires tooling**: Needs extensible agent system (slash commands, hooks, and so on)
- **Prompt bloat**: System prompts can grow large over time

**Where each lesson goes (December 2026):** The originator and the vendors name different destinations. The guide of Every says: "Update the system. Add new patterns into CLAUDE.md, the file the agent reads at the start of every session". Will Larson expects that "many of the practices in compound engineering will get absorbed into the Claude Code and Cursor harnesses". The steps above follow the vendors: `CLAUDE.md` holds a rule with its reason, and a skill, a hook, a test, or auto memory holds the rest.

**When compounding stops and reverses:**

- Rules accumulate faster than they are pruned, and context-window cost per session grows with the instruction file; Anthropic's guidance reports that bloated instruction files cause agents to ignore the instructions that matter.
- A rule only earns its place if removing it would change agent behavior for the worse; delete everything else.
- If the agent keeps violating a rule that exists, the file has likely grown past the point where any single rule is still salient — cut it back instead of adding emphasis everywhere.
- Emphasis words (IMPORTANT, MUST, CRITICAL) are an uncalibrated effort signal, not a fix for a rule that the agent ignores. On Anthropic's support-desk benchmark, "be extra careful on every ticket" added a refund-history check on refund tickets and raised cost about 11% (1.59¢ → 1.77¢). If work looks shallow, raise `effort` before you add instructions. The article describes the benchmark as "toy".
- For each rule that you keep, say when it applies and why. A rule with its reason lets the model decide from the context: Claude Code replaced its rule to avoid comments by default with an instruction to match the surrounding code's "comment density, naming, and idiom".
- Prefer converting recurring violations into hooks or tests (deterministic checks) rather than more prose.

## References

* Dan Shipper: "in normal engineering, every feature you add, it makes it harder to add the next feature. And in compounding engineering, your goal is to make the next feature easier to build from the feature that you just added."
* Dan Shipper: "we try to codify all the learnings from everything that we've done to build the feature ... And then we codify them back into all the prompts and all the subagents and all the slash commands so that the next time when someone does something like this, it catches it."
* [AI & I Podcast: How to Use Claude Code Like the People Who Built It](https://every.to/podcast/transcript-how-to-use-claude-code-like-the-people-who-built-it) (October 2025)
* [Best practices for Claude Code](https://code.claude.com/docs/en/best-practices) - independent guidance on iterating and pruning CLAUDE.md, and moving one-off knowledge into skills
* [Equipping agents for the real world with Agent Skills](https://www.anthropic.com/engineering/equipping-agents-for-the-real-world-with-agent-skills) - the skills mechanism this pattern accumulates into
* [AGENTS.md](https://agents.md) - the cross-tool open format for the project-level instruction file
* Lance Martin (Anthropic), [Unhobbling agent harnesses](https://claude.dev/blog/unhobbling-agent-harnesses/) (December 8, 2026) - emphasis words add cost without a target, so control effort with the `effort` parameter, and state when a rule applies and why
* [Compound Engineering](https://every.to/guides/compound-engineering) - the guide of the originator; it still adds each new pattern to CLAUDE.md (date not shown)
* Will Larson, [Learning from Every's Compound Engineering](https://lethain.com/everyinc-compound-engineering/) (January 19, 2026) - expects that the harnesses of the coding agents absorb many of the practices
