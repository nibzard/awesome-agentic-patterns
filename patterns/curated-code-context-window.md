---
title: "Curated Code Context Window"
status: production
authors: ["Nikola Balic (@nibzard)"]
based_on: ["Anonymous Speaker (Open Source Agent RL Talk)", "Will Brown (Prime Intellect Talk)", "Thorsten Ball"]
category: "Context & Memory"
source: "https://www.youtube.com/watch?v=Xkwok_XXQgw"
tags: [context-management, code-agent, file-selection, noise-reduction]
summary: "A search subagent finds the few relevant files for a task and injects only top snippets or summaries into the main coding agent's context"
signals: ["Coding agent works in a large repository", "Search output and large files add noise to the main context"]
anti_signals: ["Small codebase that fits in context", "A frequently changing code index cannot be kept fresh"]
related: ["sub-agent-spawning", "agentic-search-over-vector-embeddings", "precomputed-code-graph-lookup", "context-window-auto-compaction", "agent-powered-codebase-qa-onboarding"]
updated_at: "2026-12-16"
last_reviewed: "2026-12-10"
review_verdict: "changed"
---

## Problem

Loading **all source files** or dumping entire repositories into the agent's context overwhelms the model, introduces noise, and slows inference. Coding agents need to focus on **only the most relevant modules** to efficiently reason about changes or generate new functionality.

- Including every file biases the agent with irrelevant code; it "loses coherence" over large contexts.
- Large contexts inflate token usage, slowing down multi-turn RL training.

## Solution

Maintain a **minimal, high-signal code context** (keeping the context "sterile") for the main coding agent by:

**1. Context Sterilization**
- Exclude unrelated modules (for example, test utilities when working on a UI component).
- Automatically identify relevant files via a lightweight **search agent** that returns top-K matches for a function or class name.

**2. Helper Subagent for Code Discovery**
- Spawn a **SearchSubagent** (a small LLM, vector-search index, or standard tools like `grep`/`ripgrep`) that takes a file path or query (for example, "find definitions of `UserModel`") and returns a ranked list of file snippets.
- Only top-3 snippets (each ≤ 150 tokens) are injected into the main agent's context.
- Use **progressive disclosure**: fetch file summaries first, then load full content only when needed.

**3. Context Update Cycle**
- **Main Agent:** "I need to refactor `UserService`."
- **SearchSubagent:** "Found `user_service.py`, `models/user.py`, `utils/auth.py`."
- **Context Injection:** Only those three files (or their summaries) enter the main agent's window.

## Example

```mermaid
sequenceDiagram
    MainAgent->>SearchSubagent: "Find files defining UserModel"
    SearchSubagent-->>MainAgent: List of 3 file paths/snippets
    MainAgent->>Context: Inject these three code snippets only
    MainAgent->>Tool: edit_file(UserService)
```

## How to use it

**Currency (December 2026):** A current coding harness supplies this mechanism: Claude Code delegates a broad code search to its built-in Explore agent, and the results stay out of the main conversation. Codex recommends parallel agents for exploration, because noisy output in the main thread makes the session less reliable. Let the model pull the context that it needs. A search helper with an index is for a custom harness, or for a model that cannot search on its own. Do not require the call: on a toy support-desk benchmark by Anthropic (an illustrative result), required delegation raised the cost per ticket by about 55%. Sources: [Create custom subagents](https://code.claude.com/docs/en/subagents) (modified 2026-12-10); [Subagents](https://learn.chatgpt.com/docs/agent-configuration/subagents) (date not shown); [Dynamic context discovery](https://cursor.com/blog/dynamic-context-discovery) (2026-01-06); [Unhobbling agent harnesses](https://claude.dev/blog/unhobbling-agent-harnesses/) (2026-12-08).

- **Use the explore agent of the harness first:** Claude Code delegates a broad code search to its built-in Explore agent. Build a search helper only for a custom harness, or for a model that cannot search on its own.
- **No offline index:** let the search helper scan the live tree with `ripgrep`, `find`, or the search tools of the harness. An index goes stale when the code changes.
- **Subagent Definition:** Define `SearchSubagent` as a function that searches the live tree with standard tools (`grep`, `find`, file traversal) and uses a small LLM to filter and rank matches. A search of the live tree always returns the current code, and it needs no index.
- **Loading strategy per file:** Load small files in full; load selected sections of medium, high-relevance files; load only summaries, function signatures, or class structure for large or peripheral files. (Ported from the retired Curated File Context Window entry; the size bands are practitioner guidance, not measured thresholds.)
- **Relevance gate before injection:** Prefer files that share symbols with the primary task files or sit within one or two dependency hops. Same provenance: heuristic guidance, not validated thresholds.
- **Context Management Library:** Create a wrapper (for example, `CuratedContextManager`) that automatically invokes `SearchSubagent` when the main agent asks for relevant code.
- **Offer, do not require:** keep the search helper a tool that the main agent calls when it needs it. Anthropic measured the other design: a rule that sends each fact-finding task to a specialist raised cost per ticket about 55% (1.63¢ → 2.52¢) against the same harness that offered the specialist and did not require it. In that run, "the specialist ran its own lookups, and Claude often looked up the same order anyway". The figures come from Anthropic's support-desk benchmark, which the article describes as "toy".

## Trade-offs

- **Pros:**
  - **Noise Reduction:** Keeps the context focused on pertinent code, and keeps large search output out of the main conversation.
  - **Token Efficiency:** Dramatically reduces tokens consumed per step, boosting RL throughput.
  - **Cleaner Deployment:** Agentic search using standard tools avoids vector embedding infrastructure and always reflects current code state.
- **Cons/Considerations:**
  - **Index freshness, only with an index:** If the search helper uses an index and the code changes frequently, the index must be updated to avoid stale results. A search of the live tree has no such cost.
  - **Complexity:** Adds an extra component (`SearchSubagent`, with an index only when the harness needs one) to the pipeline.
  - **Model Adaptation Required:** Different models may have varying tolerance for curated vs. full context approaches.

## References

- "Context is sacred" principle from the Open Source Agent RL talk (May 2025).
- Will Brown's commentary on "avoiding blowing up your context length" for long-horizon tasks.
- [Thorsten Ball's "Raising An Agent - Episode 3"](https://www.youtube.com/watch?v=5A7MkiWeOjk) - Amp's video series documenting a production coding agent built around a dedicated search agent.
- Sourcegraph (Amp) "Raising An Agent" series, the first-hand account of building enterprise coding agents: https://www.youtube.com/playlist?list=PL6zLuuRVa1_iUNbel-8MxxpqKIyesaubA (secondary summary: ["What Sourcegraph learned building AI coding agents"](https://www.nibzard.com/ampcode), May 2025).
- [Anthropic: Effective context engineering for AI agents](https://www.anthropic.com/engineering/effective-context-engineering-for-ai-agents) (September 2025) - statement of just-in-time context retrieval and of subagents that keep the main context clean.
- [Best practices for Claude Code](https://code.claude.com/docs/en/best-practices) - the page now lists "Use subagents to protect your context window" under "What you can stop doing". Current models rarely run out of context.
- Lance Martin (Anthropic), [Unhobbling agent harnesses](https://claude.dev/blog/unhobbling-agent-harnesses/) (December 8, 2026) - required delegation of fact-finding to a specialist raised cost per ticket about 55% over a harness that offered the same specialist

