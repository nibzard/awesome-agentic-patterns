---
title: Context-Minimization Pattern
status: foundational
authors: ["Nikola Balic (@nibzard)"]
based_on: ["Luca Beurer-Kellner et al. (2025)"]
category: Context & Memory
source: "https://arxiv.org/abs/2506.08837"
tags: [context-hygiene, taint-removal, prompt-injection]
summary: "Removes untrusted user text and tool output from context after it becomes a safe structured artifact, so later steps see only trusted data"
signals: ["A later step must not depend on untrusted text, as when the agent turns a request into a database query", "Untrusted input may contain prompt injection, and the model does not resist it reliably", "Data-minimization rules such as HIPAA or GDPR apply"]
anti_signals: ["Later turns refer back to earlier user wording", "Conversational nuance matters more than injection risk", "A current frontier model that resists indirect prompt injection is enough for the risk, and no rule limits the data that you keep"]
related: ["lethal-trifecta-threat-model", "pii-tokenization", "dual-llm-pattern", "plan-then-execute-pattern", "context-window-auto-compaction"]
updated_at: "2026-12-10"
last_reviewed: "2026-12-10"
review_verdict: "scoped"
---

## Problem

In long agent sessions, raw user text and tool outputs often remain in-context long after they are needed. If those tokens include adversarial instructions, they can silently bias later reasoning steps, even when the current step is unrelated. This creates delayed prompt-injection risk and unnecessary context bloat.

## Solution

**Purge or redact** untrusted segments once they've served their purpose:

- After transforming input into a safe intermediate (query, structured object), strip the original prompt from context.
- Subsequent reasoning sees **only the structured artifact**. This step stops the injection in the text that you remove. An injection that the model copies into the artifact is still there.
- A **strong variant** also removes intermediate LLM outputs that may have been tainted.

Treat context as a staged pipeline: ingest untrusted text, transform it, then aggressively discard the original tainted material. Keep only signed-off structured artifacts that downstream steps are allowed to consume.

```pseudo
sql = LLM("to SQL", user_prompt)
remove(user_prompt)              # tainted tokens gone
rows = db.query(sql)
answer = LLM("summarize rows", rows)
```

## Example

```mermaid
flowchart LR
    A[User Prompt] --> B[Extract Intent]
    B --> C[Remove Original]
    C --> D[Trusted Data]
    D --> E[Execute Safely]
    A -.removed.-> C
```

## How to use it

**Currency (December 2026):** On a current frontier model, removal for security alone is no longer the first measure: Anthropic writes that Claude Opus 5.5 resists indirect prompt injection better than any earlier Opus model. The same page still calls the marking of pasted text one guardrail next to other prompt-injection defenses, and OpenAI writes that the system must constrain the impact of an attack that succeeds. The pattern still earns its cost when a later step must not depend on untrusted text, when a rule limits the data that you keep, or when the model does not resist injected instructions. Removal stops only the injection in the text that you remove: the model can copy an injection into the structured artifact, so combine the pattern with a sandbox for the actions of the agent and a confirmation by the user. Sources: [Prompting Claude Opus 5.5](https://platform.claude.com/docs/en/build-with-claude/prompt-engineering/prompting-claude-opus-5-5) (date not shown); [Designing AI agents to resist prompt injection](https://openai.com/index/designing-agents-to-resist-prompt-injection) (2026-03-11); [Design Patterns for Securing LLM Agents against Prompt Injections](https://arxiv.org/html/2506.08837v3) (2025-06-27).

Customer-service chat, medical Q&A, database query generation, any multi-turn flow where initial text shouldn't steer later steps.

## Trade-offs

* **Pros:** Simple; no extra models needed; helps prevent [context window anxiety](context-window-anxiety-management.md) by reducing overall context usage; provides compliance benefits (HIPAA/GDPR data minimization).
* **Cons:** Later turns lose conversational nuance; may hurt UX; overly aggressive minimization can remove useful context; risks broken referential coherence when earlier turns are referenced ("the function I mentioned before").

## References

* Beurer-Kellner et al., §3.1 (6) Context-Minimization.
* [Building Companies with Claude Code](https://claude.com/blog/building-companies-with-claude-code) - Emphasizes discrete phase separation and distilled handoffs to prevent context contamination.
* OpenAI, [Unrolling the Codex Agent Loop](https://openai.com/index/unrolling-the-codex-agent-loop/) - Documents context auto-compaction in production.
