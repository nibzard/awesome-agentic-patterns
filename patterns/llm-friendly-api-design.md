---
title: LLM-Friendly API Design
status: emerging
authors: ["Nikola Balic (@nibzard)"]
based_on: ["Lukas Möller (Cursor)"]
category: Tool Use & Environment
source: "https://www.youtube.com/watch?v=BGgsoIgbT_Y"
tags: [api-design, llm-interaction, tool-use, system-design, code-structure, agent-compatibility]
summary: "Designs APIs with visible versions, self-descriptive names and schemas, simple calls, actionable errors, and few indirection levels so LLMs call them correctly"
signals: ["Agents call internal APIs or libraries as tools", "LLM often calls an API with the wrong version or parameters", "Error responses do not help the agent self-correct"]
anti_signals: ["API is consumed only by humans", "Agent already uses a small, stable tool surface without errors"]
updated_at: "2026-12-16"
last_reviewed: "2026-12-15"
review_verdict: "contested"
---

## Problem

For AI agents to reliably and effectively use tools, especially APIs or internal libraries, the design of these interfaces matters. APIs designed solely for human consumption might be ambiguous or overly complex for an LLM to use correctly without extensive fine-tuning or elaborate prompting.

## Solution

Design or adapt software APIs (including internal libraries and modules) with explicit consideration for LLM consumption. This involves:

-   **Explicit Versioning:** Making API version information clearly visible and understandable to the LLM, so it can request or adapt to specific versions.
-   **Self-Descriptive Functionality:** Ensuring function names, parameter names, type schemas (JSON Schema/OpenAPI), and documentation clearly describe what the API does and how to use it.
-   **Simplified Interaction Patterns:** Favoring simpler, more direct API calls over highly nested or complex interaction sequences where possible, to reduce the chances of the LLM making errors.
-   **Clear Error Messaging:** Designing error responses that are informative and actionable for an LLM, helping it to self-correct or understand why a call failed.
-   **Reduced Indirection:** Structuring code and libraries to minimize layers of indirection (target: 2 levels instead of n-levels), making it easier for the model to reason about the codebase.

The aim is to create interfaces that are reliable and intuitive for LLMs to interact with, thereby improving the reliability and effectiveness of agent tool use.

The idea has since been embodied in ecosystem conventions: AGENTS.md gives agents a standard, visible entry point per repository (now stewarded by the Linux Foundation's Agentic AI Foundation), and llms.txt does the same for websites. Both exist because agents resolve versions and endpoints from what the interface itself exposes.

## How to use it

**Currency (December 2026):** What an agent reads still changes the result on five models of OpenAI: a preprint of 2026 says that error messages written for developers hurt capable agents most. The loss grew from 18 points for GPT-5.5 to 69 for GPT-6 Astra; on expired credentials, a step that names a server tool raised recovery to 84%. On the other side, five models called a complex CLI with flat arguments correctly in 5 of 5 runs, so no rewrite for agents was needed. A paper of ETH Zurich says that AGENTS.md files may often hinder coding agents. The pattern earns its cost on what the agent reads, such as errors, names, descriptions, and versions, and not on a separate interface for agents. Sources: [MCP Error Messages Written for Developers Hurt the Most Capable Agents Most](https://arxiv.org/abs/2609.35381) (2026-09-28); [Don’t rewrite your CLI for agents](https://developer.microsoft.com/blog/dont-rewrite-your-cli-for-agents) (2026-07-07); [New Research Reassesses the Value of AGENTS.md Files for AI Coding](https://www.infoq.com/news/2026/03/agents-context-file-value-review/) (2026-03-06); [How Next.js supports AI coding agents](https://nextjs.org/docs/app/guides/ai-agents) (modified 2026-12-15).

- Use this when agent success depends on reliable tool invocation and environment setup.
- Start with a narrow tool surface and explicit parameter validation.
- Publish machine-readable API context (OpenAPI schemas, an AGENTS.md file, or llms.txt) so agents resolve the right version and endpoint from the interface itself instead of guessing.

## Trade-offs

* **Pros:** Improves execution success and lowers tool-call failure rates.
* **Cons:** Introduces integration coupling and environment-specific upkeep.
* **Counter-evidence (2026):** Microsoft measured five models on a complex CLI, among them Claude Sonnet 5, Claude Haiku 4.5, and GPT-5.3-Codex. Flat arguments gave a correct deployment in 5 of 5 runs for each model, and a single JSON payload for agents cost 4x to 11x more per task. A paper of ETH Zurich that InfoQ reports says that AGENTS.md files may often hinder coding agents. On these models, a rewrite of an interface only for agents does not pay.

## References

- Lukas Möller (Cursor) at 0:16:00: "API design is already adjusting such that LLMs are more comfortable with that. For example, changing not only the the version number internally but making it like very visible to the model that this is a new version of some software just to make sure that the the API is used correctly." And at 0:16:20: "...structuring the code in a way where one doesn't have to go through like n level of indirection but maybe just through two levels of indirection makes, yeah, LLM models better at at working with that code base."

- Primary source: https://www.youtube.com/watch?v=BGgsoIgbT_Y

- ReAct: Synergizing Reasoning and Acting in Language Models (Yao et al., ICLR 2023): https://arxiv.org/abs/2210.03629

- Gorilla: Large Language Model Connected with Massive APIs (Berkeley, 2023): https://arxiv.org/abs/2305.15334

- Model Context Protocol (Anthropic): Standardized tool schemas for LLM consumption: https://modelcontextprotocol.io

- AGENTS.md: https://agents.md - standard repository context file for agents; an Agentic AI Foundation project since December 2025

- llms.txt: https://llmstxt.org - proposed standard for making website content legible to LLMs

- InfoQ, [AGENTS.md research debate](https://www.infoq.com/news/2026/03/agents-context-file-value-review/) (March 2026) - ongoing evaluation of how much agent-facing context files help

- Context7: https://github.com/upstash/context7 - serves version-specific, current documentation to coding agents, a direct consequence of this design principle
