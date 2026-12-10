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
summary: "After each feature, codifies agent mistakes and learnings into CLAUDE.md, slash commands, subagents, and hooks so the next feature is easier to build"
signals: ["The agent repeats the same mistakes across features", "Onboarding people or agents to the codebase is slow", "Your agent system supports slash commands, subagents, or hooks"]
anti_signals: ["The team cannot spend time documenting after each feature", "System prompts are already bloated with too many rules"]
updated_at: '2026-12-10'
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
- **Slash commands**: Repeatable workflows (e.g., `/test-with-validation`)
- **Subagents**: Specialized validators (e.g., security review agent)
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

**During feature development:**

1. Track what the agent got wrong initially
2. Note which parts of the plan needed revision
3. Document edge cases discovered during testing
4. Identify questions you had to answer repeatedly

**After completion:**

1. Update `CLAUDE.md` with new coding standards or patterns
2. Create slash commands for workflows you'll repeat
3. Build subagents for specialized validation tasks
4. Add hooks to prevent common mistakes automatically
5. Write tests that encode requirements

**Related patterns**: This approach works synergistically with Memory Synthesis from Execution Logs (identifies patterns across features), Coding Agent CI Feedback Loop (provides structured testing feedback), and Skill Library Evolution (codifies working solutions).

**Example from Every:**

> "We have this engineering paradigm called compounding engineering where your goal is to make the next feature easier to build... We codify all the learnings from everything we've done. When we started testing, what issues did we find? What things did we miss? And we codify them back into all the prompts and subagents and slash commands."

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
- **Requires tooling**: Needs extensible agent system (slash commands, hooks, etc.)
- **Prompt bloat**: System prompts can grow large over time

**When compounding stops and reverses:**

- Rules accumulate faster than they are pruned, and context-window cost per session grows with the instruction file; Anthropic's guidance reports that bloated instruction files cause agents to ignore the instructions that matter.
- A rule only earns its place if removing it would change agent behavior for the worse; delete everything else.
- If the agent keeps violating a rule that exists, the file has likely grown past the point where any single rule is still salient — cut it back instead of adding emphasis everywhere.
- Emphasis words (IMPORTANT, MUST, CRITICAL) are an uncalibrated effort signal, not a fix for a rule that the agent ignores. On Anthropic's support-desk benchmark, "be extra careful on every ticket" added a refund-history check on refund tickets and raised cost about 11% (1.59¢ → 1.77¢). If work looks shallow, raise `effort` before you add instructions. The article describes the benchmark as "toy".
- For each rule that you keep, say when it applies and why. A rule with its reason lets the model decide from the context: Claude Code replaced its rule to avoid comments by default with an instruction to match the surrounding code's "comment density, naming, and idiom".
- Prefer converting recurring violations into hooks or tests (deterministic checks) rather than more prose.

## References

* Dan Shipper: "In normal engineering, every feature you add, it makes it harder to add the next feature. In compounding engineering, your goal is to make the next feature easier to build from the feature that you just added."
* Dan Shipper: "We codify all the learnings... how did we make the plan, what parts needed to be changed, when we started testing it what issues did we find, what are the things that we missed, and then we codify them back into all the prompts and all the subagents and all the slash commands."
* [AI & I Podcast: How to Use Claude Code Like the People Who Built It](https://every.to/podcast/transcript-how-to-use-claude-code-like-the-people-who-built-it) (October 2025)
* [Best practices for Claude Code](https://code.claude.com/docs/en/best-practices) - independent guidance on iterating and pruning CLAUDE.md, and moving one-off knowledge into skills
* [Equipping agents for the real world with Agent Skills](https://www.anthropic.com/engineering/equipping-agents-for-the-real-world-with-agent-skills) - the skills mechanism this pattern accumulates into
* [AGENTS.md](https://agents.md) - the cross-tool open format for the project-level instruction file
* Lance Martin (Anthropic), [Unhobbling agent harnesses](https://claude.dev/blog/unhobbling-agent-harnesses/) (December 8, 2026) - emphasis words add cost without a target, so control effort with the `effort` parameter, and state when a rule applies and why
