---
title: Proactive Trigger Vocabulary
status: proposed
authors:
  - Lucas Carlson
based_on:
  - Anthropic (Agent Skills)
category: UX & Collaboration
source: 'https://agentskills.io'
tags:
  - ux
  - triggers
  - intent-detection
  - skill-routing
  - natural-language
slug: proactive-trigger-vocabulary
id: proactive-trigger-vocabulary
summary: "Gives each skill an explicit, documented list of trigger phrases and patterns so input routes to skills predictably, with optional proactive activation"
signals: ["Users need a predictable route for a high-frequency command: the user types the skill name as a command", "A skill must not activate without an explicit request: `disable-model-invocation: true` turns off the invocation by the model", "Users need to know which phrases activate which skill: the trigger words go in the description or in `when_to_use`"]
anti_signals: ["Users phrase requests in many ways that a fixed list cannot cover: the model routes them from the description", "Team cannot maintain trigger lists as vocabulary changes", "A deterministic matcher of phrases is needed: the Agent Skills standard has no trigger field, and Claude Code routes a skill by the description or by the command `/name`"]
updated_at: '2026-12-15'
last_reviewed: '2026-12-15'
review_verdict: 'scoped'
---

## Problem

Agents with many skills face a routing problem: given a user's natural language input, which skill should handle it? The recognized mechanism in current skill systems is model judgment over descriptions: each skill declares a name and description, and the agent decides from those whether to load the full skill (the Agent Skills standard calls this progressive disclosure). That mechanism is flexible but probabilistic—users cannot predict exactly which phrasing activates which capability.

Additionally, agents may have skills that should activate *proactively* (without explicit request) when certain topics arise, but without explicit trigger lists, the agent may miss opportunities or activate inappropriately.

## Solution

Define an explicit **trigger vocabulary** for each skill: a list of phrases, keywords, and patterns that should activate that skill. Document these triggers visibly so both humans and agents know the activation criteria.

Treat trigger lists as a **complement to description-based routing**, not a replacement. Use them for deterministic, high-frequency commands where predictability matters ("sup", "check mail"), and let model judgment over skill descriptions handle paraphrase and long-tail input. Exact-match triggers short-circuit the probabilistic layer; they do not replace it.

```yaml
# Skill definition with explicit triggers
skill: priority-report
description: Generate prioritized task report

triggers:
  exact: ["sup", "priority report", "standup prep"]
  contains: ["what should I work on", "what's pending", "my tasks"]
  patterns: ["what.*on my plate", "action items"]

proactive: true  # Activate without explicit request when triggers match
```

```mermaid
graph TD
    A[User Input] --> B{Match Triggers?}
    B -->|"sup"| C[priority-report skill]
    B -->|"search hn"| D[hn-search skill]
    B -->|"check servers"| E[salt-monitoring skill]
    B -->|No match| F[General response]
```

**Key components:**

1. **Trigger lists**: Explicit phrases per skill, documented in skill definitions
2. **Proactive flag**: Whether skill should auto-activate on trigger match
3. **Priority ordering**: When multiple skills match, which takes precedence
4. **User visibility**: Triggers documented so users learn the vocabulary

**Proactive activation categories:**

- **Information offering**: Providing relevant information unprompted
- **Suggestion**: Recommending actions or content
- **Clarification**: Asking for missing information
- **Correction**: Fixing user errors or misunderstandings

User acceptance of proactive activation depends on relevance (contextually appropriate), timing (not interrupting flow), and transparency (explaining why the action was taken).

## How to use it

**Currency (December 2026):** On Claude models in Claude Code, the skill name is a deterministic command, the description drives the invocation by the model, and `disable-model-invocation: true` turns that invocation off. The Agent Skills standard has no trigger field: it asks for specific keywords in the description. Claude Code has a `when_to_use` field for trigger phrases and example requests, and it adds that text to the description. No source of 2026 that the review read measures a trigger list against description routing on a named model. The pattern earns its cost for predictable commands, for skills that must wait for a request, and for trigger words in the description. Sources: [Extend Claude with skills - Claude Code Docs](https://code.claude.com/docs/en/skills) (modified 2026-12-14); [Specification - Agent Skills](https://agentskills.io/specification) (modified 2026-08-04); [How to write better agent skills](https://www.skillfully.sh/blog/how-to-write-better-agent-skills) (2026-04-25).

**Skill documentation format:**

```markdown
## Priority Report

Use the `priority-report` skill when user asks about:

- What they need to work on next
- Priority tasks or action items
- Outstanding reviews, PRs, or issues

**Proactive triggers:** "sup", "priority report", "what should I work on",
"task overview", "standup prep", "my tasks", "what's pending"

**Script:** `~/.claude/skills/priority-report/scripts/priority-report.sh`
```

**Implementation approaches:**

1. **Documentation-based** (simplest): List triggers in CLAUDE.md or skill docs; agent reads and matches
2. **Config-based**: YAML/JSON trigger definitions loaded at startup
3. **Hybrid**: LLM matches against documented triggers, falls back to semantic similarity

**Trigger design guidelines:**

- **Short phrases**: "sup", "check mail", "my tasks" (1-3 words)
- **Question patterns**: "what should I...", "where did..."
- **Domain keywords**: Platform names, technical terms
- **Casual variants**: "sup" alongside "priority report"
- **Avoid overlap**: Don't reuse triggers across skills

**Example trigger vocabulary:**

| Skill | Triggers |
|-------|----------|
| priority-report | "sup", "my tasks", "standup prep", "what's pending" |
| hn-search | "search hn", "hacker news", "find on hn" |
| magic-cafe | "magic trick", "what's hot in magic", "magic forum" |
| email-triage | "triage inbox", "urgent emails", "prioritize mail" |

## Trade-offs

**Pros:**

- **Transparent**: Users can learn trigger phrases, feel in control
- **Predictable**: Same input always routes to same skill
- **Debuggable**: Easy to see why a skill activated (or didn't)
- **Fast**: String matching faster than embedding lookup
- **Documentable**: Triggers become part of user-facing docs
- **Proactive**: Agent can jump in when relevant topics arise

**Cons:**

- **Rigid**: Misses paraphrases not in trigger list
- **Maintenance**: Must update triggers as vocabulary evolves
- **Conflicts**: Multiple skills may want same triggers
- **Cultural/language bias**: Triggers may not translate
- **Discovery**: Users must learn the vocabulary (or read docs)

**Hybrid approach:**

Combine explicit triggers with semantic fallback:
1. Check explicit trigger matches first (fast, predictable)
2. If no match, use embedding similarity or model judgment over skill descriptions (flexible, slower)
3. Log unmatched inputs to discover new trigger candidates

This hybrid keeps routing predictable for known phrases while the description-matching layer covers paraphrases.

## References

- [Agent Skills](https://agentskills.io) — the open standard for skill definitions. Documents the description-based activation model this pattern complements: agents load only skill names and descriptions at startup and read full instructions when a task matches a description.
- [Extend Claude with skills (Claude Code docs)](https://code.claude.com/docs/en/skills) — shipping implementation of description-driven activation with progressive disclosure; also shows the control flags (`disable-model-invocation`, `user-invocable`) that govern proactive behavior.
- [Skill Activation as Precision and Recall (this catalogue)](skill-activation-as-precision-recall.md) — measure routing quality with labeled prompts and CI thresholds, whether routing uses triggers, descriptions, or both.
- Background: intent classification in conversational AI; chatbot trigger/response pattern matching; Slack workflow triggers.
