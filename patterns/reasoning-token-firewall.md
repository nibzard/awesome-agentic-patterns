---
title: "Reasoning-Token Firewall"
status: proposed
authors: ["aaronjmars (@aaronjmars)"]
based_on: ["Aeon harness-adapter (aeonfun/diel-cloud)"]
category: "Reliability & Eval"
source: "https://github.com/aeonfun/diel-cloud/tree/main/harness-adapter"
tags: [reasoning, chain-of-thought, streaming, output-hygiene, safety, harness]
summary: "Assemble an agent's result only from answer-typed stream events, never by string-stripping interleaved reasoning tokens."
complexity: "low"
effort: "hours"
impact: "high"
signals: ["The harness streams reasoning and answer tokens in one response", "The agent's output is committed, stored in memory, or forwarded to users or other agents"]
anti_signals: ["The model returns a single non-streamed answer with no separate reasoning channel", "The provider does not label reasoning and answer chunks reliably"]
related: ["chain-of-thought-monitoring-interruption", "verbose-reasoning-transparency", "structured-output-specification"]
updated_at: "2026-12-16"
last_reviewed: "2026-12-14"
review_verdict: "changed"
---

## Problem

Reasoning models emit two kinds of tokens in one response: reasoning and the final answer. At DeepSeek the reasoning is the raw chain of thought; at OpenAI, xAI, and Anthropic the API returns a summary or no readable text. When a harness builds its "result" from the whole stream and then tries to remove the reasoning afterward with string heuristics, it eventually leaks. Reasoning has no stable delimiter, the shape differs per model and per version, and a single missed case commits raw chain-of-thought into a file, a memory store, a notification, or the context of the next agent in the chain.

That leak is not just cosmetic. Chain-of-thought routinely contains half-formed conclusions, discarded plans, and sensitive scratch data. Once it lands in a durable artifact it is indistinguishable from the intended answer, it inflates memory and context, and it can surface content the model never meant to publish.

## Solution

Treat the response as **typed events and select, do not strip**. The provider already labels which chunks are reasoning and which are the answer (`type: "thought"` vs `type: "text"`, `reasoning_content` vs `content`, thinking blocks vs text blocks). Assemble the result **only** by concatenating the answer-typed events. The reasoning-typed events are never read into the result path at all, so the firewall is structural at assembly time, not a post-hoc filter over mixed text.

```pseudo
result = ""
for event in stream:
    if event.type == ANSWER:      # for example, "text" / content / text-block
        result += event.data
    # reasoning events ("thought" / reasoning_content) are never read here
emit(result)
```

Design points:

- The selection is a **whitelist of answer-typed events**, not a blacklist of reasoning markers. A blacklist fails open on the first unrecognized marker; a whitelist fails closed.
- Enforce it at the **single choke point** where the artifact is assembled, so every downstream consumer (file write, memory, notification, next agent) inherits the guarantee for free.
- **Normalize across harnesses.** Each labels its channels differently; map them all to one internal "answer vs reasoning" distinction inside the adapter so no skill or agent downstream can reintroduce the leak.

```mermaid
graph LR
  S[Model stream] -->|type = answer| R[Result buffer]
  S -.type = reasoning.-> X[Dropped: never read]
  R --> A[Artifact: file / memory / notify / next agent]
```

## Evidence

- **Evidence Grade:** medium
- **Most valuable findings:**
  - In a public multi-harness adapter (`aeonfun/diel-cloud`), the xAI path builds `.result` only from `type=="text"` chunks and never reads `type=="thought"`; the Mistral-Vibe path takes the assistant `content` and never `reasoning_content`; the Codex path takes the final `agent_message`, not reasoning. One firewall contract across ten coding-agent harnesses; the repo documents six of them round-tripped on real CLIs.
  - That project's run history leaked chain-of-thought precisely when the result was built from the whole stream. Switching to structural answer-only selection removed the leak as a class rather than case by case.
- **Unverified / Unclear:** prevalence of this leak across other frameworks, and whether every provider guarantees a clean type label in every mode (streaming vs non-streaming, tool calls, refusals).

## How to use it

**Currency (December 2026):** The providers still label reasoning and answer as different types, and the guide of Claude Opus 5.5 tells harness authors to select content blocks by their type field. On Claude Opus 5.5, on OpenAI reasoning models, and on grok-4.7, that channel holds a summary or no readable text; DeepSeek returns the chain of thought itself in `reasoning_content`. Extended thinking is a legacy feature of the Anthropic API, and Claude 4.7 and later models reject it with a 400 error. The response shape of Claude Opus 5.5 changed: its progress notes between tool calls come back in thinking blocks, so a firewall that reads only text blocks needs a separate channel for them. The pattern still earns its cost where a harness assembles a result from a raw stream, such as an adapter for coding-agent CLIs; one public adapter now covers ten harnesses. Sources: [What's new in Claude Opus 5.5 - Claude Platform Docs](https://platform.claude.com/docs/en/models/opus-5-5/whats-new-opus-5-5) (date not shown); [Reasoning models | OpenAI API](https://developers.openai.com/api/docs/guides/reasoning) (date not shown); [Reasoning | SpaceXSI Docs](https://docs.x.ai/docs/guides/reasoning) (2026-12-09); [Thinking Mode | DeepSeek API Docs](https://api-docs.deepseek.com/guides/thinking_mode) (date not shown); [Extended thinking - Claude Platform Docs](https://platform.claude.com/docs/en/build-with-claude/extended-thinking) (date not shown); [diel-cloud/harness-adapter at main · aeonfun/diel-cloud · GitHub](https://github.com/aeonfun/diel-cloud/tree/main/harness-adapter) (date not shown).

- Reach for it whenever a harness exposes reasoning as a distinct stream channel (OpenAI reasoning models, Anthropic thinking blocks, DeepSeek `reasoning_content`, xAI thought chunks) **and** the answer is persisted or forwarded. Extended thinking is a legacy feature of the Anthropic API, and Claude 4.7 and later models reject it with a 400 error.
- Select the answer-typed events only, as before. On Claude Opus 5.5, on OpenAI reasoning models, and on grok-4.7, the reasoning channel holds a summary or no readable text. DeepSeek returns the chain of thought itself.
- Send progress updates through a separate opt-in channel, not through the result. Claude Opus 5.5 writes its short notes between tool calls in thinking blocks, so a harness that reads only text blocks gets no progress text.
- Apply the firewall to the result path only. Pass thinking blocks and `reasoning_content` back to the API unchanged in tool-use loops. Anthropic rejects a modified thinking block with a 400 error. DeepSeek returns a 400 error when a request with tools does not pass `reasoning_content` back.
- Prerequisites: a streaming or JSON mode that types its events, and one assembly function per harness.
- Put the firewall in the adapter that normalizes each harness to your internal envelope. Downstream skills then cannot reintroduce the leak even by accident.
- Add a regression test that feeds a stream containing reasoning chunks and asserts none of that text appears in the emitted result.

## Trade-offs

- **Pros:**
  - Eliminates a whole class of chain-of-thought-leak bugs instead of patching leaks one at a time.
  - Resilient to model and version changes, because it relies on the provider's event type rather than fragile reasoning delimiters.
  - Single point of enforcement; keeps memory and artifacts clean and smaller.
- **Cons:**
  - Depends on the provider labeling channels correctly; a mislabeled chunk defeats it.
  - If you actually want the reasoning (debugging, transparency), you need a separate opt-in channel; see `verbose-reasoning-transparency`.
  - Responses that mix reasoning and answer in one untyped field cannot use structural selection and fall back to weaker heuristics. A response without streaming that has typed fields, such as the JSON response of DeepSeek, still permits the selection.

## References

- Aeon harness-adapter, a ten-harness implementation of the firewall: https://github.com/aeonfun/diel-cloud/tree/main/harness-adapter
- DeepSeek Thinking Mode, which returns `reasoning_content` separately from `content`: https://api-docs.deepseek.com/guides/thinking_mode
- Anthropic thinking, where thinking blocks are a distinct block type from text blocks: https://platform.claude.com/docs/en/build-with-claude/thinking
- Related and complementary: `chain-of-thought-monitoring-interruption` (watches CoT for safety mid-run; different intent, same channel).
