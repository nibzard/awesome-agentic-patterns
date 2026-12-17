---
title: "Agent-First Tooling and Logging"
status: production
authors: ["Nikola Balic (@nibzard)"]
based_on: ["Thorsten Ball (Sourcegraph)", "Kenton Varda (Cloudflare)"]
category: "Tool Use & Environment"
source: "https://blog.cloudflare.com/code-mode/"
tags: [tool-design, logging, machine-readable, observability, agent-environment, mcp, structured-output, diagnostics]
summary: "Designs logs and tool output for agent consumption with one unified log stream, structured JSON, and agent-aware CLI flags"
signals: ["Agent parses human-oriented CLI or log output", "Logs are split across client, server, and database streams", "Agent wastes tokens interpreting ambiguous tool output"]
anti_signals: ["Humans are the main consumers of the tool output", "Team cannot maintain separate human and agent interfaces"]
related: ["dual-use-tool-design", "codebase-optimization-for-agents", "llm-friendly-api-design", "code-over-api-pattern", "llm-observability"]
updated_at: "2026-12-12"
last_reviewed: "2026-12-10"
review_verdict: "changed"
---

## Problem

Most developer tools, CLIs, and application logs are designed for human consumption. They use color-coded, multi-line, or summarized outputs that are easy for a person to scan but can be difficult for an AI agent to parse reliably. This "human-centric" design creates noise and ambiguity, forcing the agent to waste tokens and effort on interpreting output rather than acting on it.

The same problem shows up across streams: a request leaves traces in the client, the server, and the database, each in its own log. A human debugger knows where to look. An agent must reconcile all three before it can reason about what went wrong.

## Solution

Consciously design and adapt tooling and logging to be "agent-first," prioritizing machine-readability over human ergonomics. The environment should cater to the agent's need for clear, structured, and unambiguous information.

- **Unified Logging:** Instead of multiple log streams (client, server, database), consolidate them into a single, unified log. This gives the agent a single source of truth to monitor.
- **Structured, Compact Output:** Prefer structured formats like JSON lines when the agent is the only reader. An agent can parse structured data far more effectively and is not constrained by screen space. But keep each response short and high in signal: the harness of GPT-5.6 caps the output of a tool at 10,000 tokens by default. Use schemas like Pydantic (Python) or Zod (TypeScript) for type-safe structured outputs.
- **Agent-Aware CLIs:** Design new tools or add flags to existing tools (`--for-agent`, `--json`) that modify their output to be more explicit and less ambiguous for an AI. Assume the agent, not a human, is the primary consumer. A post of Microsoft ([Don't rewrite your CLI for agents](https://developer.microsoft.com/blog/dont-rewrite-your-cli-for-agents), July 7, 2026) compared flat args with a JSON payload for the input: the three strongest models matched args with 5/5 correctness, but Claude Haiku 4.5 managed 2 out of 5 correct deployments in JSON mode and MAI-Code-1-Flash managed 3 out of 5.
- **Standardized Tool Protocol:** Use the Model Context Protocol (MCP) as the standard interface for agent-tool communication. Introduced in 2024 and donated to the Linux Foundation's Agentic AI Foundation in December 2025, MCP provides a universal "USB interface for agents."
- **Code-First Tool Interface:** For complex workflows, LLMs generate code that calls tools rather than invoking them directly. Measured input-token reductions for code-mode tool calling range from 58.2% to 92.8% in Bifrost's benchmarks, because intermediate results stay in the execution environment instead of model context. See [Code-Over-API Pattern](code-over-api-pattern.md) for the full treatment.

This shift in design philosophy acknowledges that as agents perform more development work, the tools they use must adapt to serve them directly. An agent-friendly environment is a prerequisite for reliable and efficient agent performance.

**Scope boundary.** This pattern governs what the environment *emits*: the log streams and structured diagnostics an agent reads to understand system state. The shared invocation interface, where humans and agents call the same command, is covered by [Dual-Use Tool Design](dual-use-tool-design.md).

## Example

```mermaid
sequenceDiagram
    participant Agent
    participant CLI as CLI Tool
    participant Logger as Unified Logger
    participant System as System Services

    Agent->>CLI: command [for-agent] [json]
    CLI->>System: Execute operation
    System->>Logger: Write structured log entry
    Logger->>Agent: JSON log stream
    Note over Agent: Parses structured data easily
    Agent->>CLI: Next command based on log analysis
```

## How to use it

**Currency (December 2026):** The pattern holds, with one limit. A post of Dremio says that an agent parses structured output more reliably than free text. Anthropic says that the best structure varies by task and agent. Keep each response compact: the harness of GPT-5.6 caps the output of a tool at 10,000 tokens by default, and Anthropic asks for responses that carry only high-signal information. The logging part moved to a standard: the revision of 2026-07-28 of MCP deprecates its Logging capability, and Claude Code exports metrics and events with OpenTelemetry. Sources: [Writing effective tools for AI agents](https://www.anthropic.com/engineering/writing-tools-for-agents) (2025-09-11); [How GPT-5.6 fuses frontier intelligence with frontier efficiency](https://openai.com/index/gpt-5-6-frontier-intelligence-efficiency) (2026-07-29); [Key Changes](https://modelcontextprotocol.io/specification/2026-07-28/changelog) (2026-07-28); [Monitoring](https://code.claude.com/docs/en/monitoring-usage) (modified 2026-12-10); [Why AI Agents Need a CLI, Not Just an MCP Server](https://www.dremio.com/blog/dremio-developer-cli-ai-agents) (2026-06-24).

1. **Audit Current Tools:** Identify tools that produce human-centric output and either find agent-friendly alternatives or add structured output flags
2. **Implement Unified Logging:** Send the logs, the metrics, and the traces of each service to one telemetry backend with OpenTelemetry, and give the agent access to that backend. The revision of 2026-07-28 of MCP deprecates the Logging capability and names stderr or OpenTelemetry as the replacement
3. **Create Agent-Aware APIs:** When building new tools, prioritize machine-readable output formats and clear, unambiguous responses
4. **Use Compact Structured Formats:** Default to JSON, YAML, or other structured formats instead of free-form text output when the agent is the only reader. Return only the fields that the task needs

## Trade-offs

- **Pros:**

  - Dramatically improves agent parsing accuracy and speed
  - Reduces token waste on output interpretation
  - Enables more reliable automation and decision-making
  - Single source of truth for system state

- **Cons/Considerations:**

  - May sacrifice human readability and debugging convenience
  - Requires investment in tooling modifications
  - Teams need to maintain both human and agent interfaces (dual-interface pattern)
  - Learning curve for developers used to human-centric tools
  - Code-first patterns require additional infrastructure (sandboxed execution)

## References

- Thorsten Ball's advocacy for agent-first tooling (one unified log stream instead of separate client, browser, and database logs, with JSON-line output the agent can parse) is the paraphrased source of the unified-logging bullet above; no verbatim, citable transcript of that passage could be located, so it is not quoted.

- From Kenton Varda, [Cloudflare Code Mode](https://blog.cloudflare.com/code-mode/) (September 26, 2025): "LLMs are better at writing code to call MCP, than at calling MCP directly."

- Model Context Protocol: https://modelcontextprotocol.io (de facto standard for agent-tool interface)

- [Linux Foundation announces the Agentic AI Foundation](https://www.linuxfoundation.org/press/linux-foundation-announces-the-formation-of-the-agentic-ai-foundation) (December 9, 2025) - MCP stewardship moved to the Agentic AI Foundation, anchored by MCP, goose, and AGENTS.md contributions

- Measured code-mode token savings: [Bifrost Code Mode benchmarks](https://docs.getbifrost.ai/mcp/code-mode) (58.2% to 92.8% input-token reduction)

- Distinct from [Dual-Use Tool Design](dual-use-tool-design.md) (one shared invocation interface for both audiences) and [LLM-Friendly API Design](llm-friendly-api-design.md) (API shape): this pattern is about tool output and logging being agent-consumable
