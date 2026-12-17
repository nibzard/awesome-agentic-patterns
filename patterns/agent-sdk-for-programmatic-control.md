---
title: Agent SDK for Programmatic Control
status: production
authors: ["Nikola Balic (@nibzard)"]
based_on: ["Anthropic (Claude Agent SDK)"]
category: Tool Use & Environment
source: "https://github.com/anthropics/claude-agent-sdk-python"
tags: [sdk, automation, ci/cd, programmatic access, scripting, api, headless agent]
summary: "Exposes agent functions through an SDK and CLI so code can run the agent headless with set tools, permissions, and resource limits"
signals: ["Agent must run in CI/CD pipelines or scheduled jobs", "Batch processing across many files or projects", "Building custom apps or UIs on an agent backend"]
anti_signals: ["Microservices architecture that prefers REST or gRPC APIs", "High-frequency calls", "Task needs conversational clarification"]
related: ["cli-native-agent-orchestration", "surface-scoped-system-prompt", "failover-aware-model-fallback", "sandboxed-tool-authorization", "llm-observability"]
updated_at: "2026-12-16"
last_reviewed: "2026-12-11"
review_verdict: "confirmed"
---

## Problem

Interactive terminal or chat interfaces are suitable for many agent tasks, but not for all. Integrating agent capabilities into automated workflows (for example, CI/CD pipelines, scheduled jobs, batch processing) or building more complex applications on top of core agent functionalities requires a programmatic interface.

## Solution

Provide a Software Development Kit (SDK) that exposes the agent's core functionalities for programmatic access. This SDK allows developers to:

-   Invoke agent actions (for example, process a prompt, use a tool, access memory) from code (for example, Python, TypeScript).
-   Configure agent behavior and tool access in a non-interactive manner.
-   Integrate agent logic into larger software systems.
-   Automate repetitive tasks that involve the agent.
-   Build custom user interfaces or applications powered by the agent's backend.
-   Control resource limits (token budgets, execution time, cost caps).
-   Implement fine-grained permission management and authorization scopes.

The SDK typically includes libraries, command-line interfaces (CLIs) for scripting, and documentation for headless or embedded use of the agent.

As of 2026 this is mainstream vendor territory rather than a niche: Anthropic ships the Claude Agent SDK (renamed from "Claude Code SDK" in September 2025) with TypeScript and Python packages, and OpenAI (Agents SDK) and Google (Agent Development Kit) offer comparable programmatic agent control.

## Example (SDK integration)

```mermaid
flowchart TD
    A[Application/Script] --> B[Agent SDK]
    B --> C[Agent Core]

    B --> D[CLI Interface]
    B --> E[Python Library]
    B --> F[TypeScript Library]

    C --> G[Tool Access]
    C --> H[Memory Management]
    C --> I[Model Interface]

    G --> J[File System]
    G --> K[Web API]
    G --> L[Custom Tools]
```

## Example CLI Usage (Conceptual, from Claude Agent SDK info):

```bash
$ claude -p "what did i do this week?" \
  --allowedTools Bash(git log:*) \
  --output-format json
```

With Claude Code v2.1.302 or later, `claude -p` runs start in Manual mode when nothing sets a permission mode, and a call that needs approval is denied in that mode unless something approves it; pass `--permission-prompts none` when nobody is available to answer permission prompts, for example in a scheduled job.

## How to use it

**When to use:**

- CI/CD pipeline integration and automated workflows
- Batch processing across multiple files or projects
- Building custom applications or UIs powered by agent backends
- High-performance requirements where caching and reduced overhead matter
- External developer integration and standardization needs

**When to avoid:**

- Microservices architecture (prefer REST/gRPC APIs)
- Language and framework independence is critical
- High-frequency calls

**Implementation guidance:**

- Start with a narrow tool surface and explicit parameter validation
- Add observability around tool latency, failures, and fallback paths
- Implement sandbox isolation for code execution

## Trade-offs

* **Pros:** Enables automation and CI/CD integration; provides fine-grained control over permissions, resources, and observability; supports batch processing and custom UIs.
* **Cons:** Introduces integration coupling and environment-specific upkeep; loses conversational interactivity and clarification; requires programmatic error handling with careful retry and fallback logic.
* **Managed Agents:** A hosted agent harness that runs the agent loop, with sessions in an Anthropic-managed cloud sandbox or a self-hosted sandbox on your own infrastructure. You use it from the SDK for your language, the `ant` CLI, or the REST API, when you want Anthropic to host the agent.

## References

-   [Claude Agent SDK (Python)](https://github.com/anthropics/claude-agent-sdk-python) and [Claude Agent SDK (TypeScript)](https://github.com/anthropics/claude-agent-sdk-typescript) - official SDK packages; the SDK was renamed from "Claude Code SDK" in September 2025
-   [Run Claude Code programmatically](https://code.claude.com/docs/en/headless) - official documentation for non-interactive CLI usage and output formats
-   OpenAI Agents SDK: https://github.com/openai/openai-agents-python
-   Google Agent Development Kit (ADK): https://github.com/google/adk-python
-   Distinct from [CLI-Native Agent Orchestration](cli-native-agent-orchestration.md): that pattern scripts an existing interactive CLI from the outside, while this pattern embeds the agent engine as a library inside your application
-   Supplementary practitioner overview (author's cheatsheet, May 2025): https://www.nibzard.com/claude-code
