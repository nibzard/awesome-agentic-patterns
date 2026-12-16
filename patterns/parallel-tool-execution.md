---
title: Conditional Parallel Tool Execution
status: foundational
authors: ["Nikola Balic (@nibzard)"]
based_on: ["Gerred Dillon ('Building an Agentic System')"]
category: "Orchestration & Control"
source: "https://gerred.github.io/building-an-agentic-system/parallel-tool-execution.html"
tags: [parallel execution, tool orchestration, read-only tools, stateful tools, agent efficiency, agent safety, concurrency control, task scheduling]
summary: "Runs a batch of tool calls in parallel when all are read-only and in sequence when any modifies state, then returns results in request order"
signals: ["Agent often requests several tools in one step", "Most tool calls only read files or state", "Each tool can declare whether it is read-only"]
anti_signals: ["Most batches include state-modifying tools", "Tools cannot be classified reliably"]
related: ["parallel-tool-call-learning", "tool-capability-compartmentalization", "code-over-api-pattern", "sub-agent-spawning", "sandboxed-tool-authorization"]
updated_at: "2026-12-16"
last_reviewed: "2026-12-11"
review_verdict: "changed"
---

## Problem

When an AI agent decides to use multiple tools in a single reasoning step, executing them strictly sequentially can lead to significant delays, especially if many tools are read-only and could be run concurrently. Conversely, executing all tools in parallel without consideration can cause race conditions, data corruption, or unpredictable behavior if some tools modify state (for example, write to files, change system settings).

## Solution

Implement a conditional execution strategy for batches of tools based on their operational nature:

1.  **Tool Classification**: Each tool available to the agent must declare whether it is:
    *   **Read-Only**: The tool only inspects data or system state without making changes (for example, `FileRead`, `GrepTool`, `GlobTool`).
    *   **State-Modifying (Write)**: The tool makes changes to files, system state, or has other side effects (for example, `FileEditTool`, `FileWriteTool`, `BashTool` for certain commands).

2.  **Execution Orchestration**: When the agent requests a batch of tools to be executed:
    *   The orchestrator inspects the classification of all tools in the current batch.
    *   **If all tools in the batch are Read-Only**: Execute all tools concurrently (in parallel) to maximize speed.
    *   **If any tool in the batch is State-Modifying**: Execute all tools in the batch sequentially, in the order requested by the agent, to ensure safety and predictability.

3.  **Result Aggregation**: After execution, collect all tool results. If tools were run in parallel, ensure the results are presented back to the agent (or for further processing) in a consistent order, typically matching the agent's original request sequence.

This strategy balances the need for performance (through parallelism for safe operations) with the need for safety and correctness (through serialization for state-modifying operations). More advanced implementations may use dependency graph analysis to identify which tools can safely execute in parallel based on resource access patterns.

```mermaid
flowchart TD
    A[Agent Requests Multiple Tools Simultaneously] --> B{Inspect Tool Types in Batch}
    B --> C{All Tools Read-Only?}
    C -- Yes --> D[Execute All Tools Concurrently]
    C -- No --> E["Execute All Tools Sequentially (in order)"]
    D --> F[Collect & Order Results]
    E --> F
    F --> G[Return Aggregate Results to Agent]
```

## How to use it

**Currency (December 2026):** A preprint of 2026 reports that more parallel tool calls improved the performance on deep research benchmarks and reduced the number of turns; it names GPT-5-Medium for its result on BrowseComp (abstract only). The application programming interface (API) of Anthropic gives the rule of this pattern as advice: independent, read-only operations are usually safe to run in parallel, and tools with side effects might be better run sequentially. That API leaves the execution order to the harness, and Claude 4 and later models make parallel tool calls by default. The Tools pages of the Model Context Protocol (MCP) of 2025-06-18 and of 2026-07-28 name no read-only hint, so the classification of each tool stays in the harness. The gain is smaller when a model requests few tools in one turn; Claude Fable 5.1 may issue fewer parallel tool calls in long agent loops. Sources: [Parallel tool use](https://platform.claude.com/docs/en/agents-and-tools/tool-use/parallel-tool-use) (date not shown); [W&D:Scaling Parallel Tool Calling for Efficient Deep Research Agents](https://arxiv.org/abs/2602.07359) (2026-02-07); [Tools](https://modelcontextprotocol.io/specification/2025-06-18/server/tools) (2025-06-18); [Tools](https://modelcontextprotocol.io/specification/2026-07-28/server/tools) (2026-07-28).

-   Ensure each tool in your agent's toolkit has a clearly defined property indicating if it's `isReadOnly` or state-modifying.
-   The agent's core execution loop, when processing a `tool_use` request involving multiple tools, should implement the conditional logic described above.
-   With the application programming interface (API) of Anthropic, return one `tool_result` for each `tool_use` block, all together in the next user message. Put every `tool_result` block before any text content in that message. When you do not run a call, still return a `tool_result` for it with `is_error: true`.
-   With that API, run the calls of a batch action of the computer use tool or the browser use tool in sequence, and stop at the first failure.
-   Consider a default concurrency limit for parallel execution to avoid overwhelming system resources.
-   When tools are executed in parallel, their individual results (which may arrive out of order) should be collected and then re-sorted to match the agent's original requested order before being passed back to the LLM or for further processing. This maintains predictability for the LLM.

## Trade-offs

-   **Pros:**
    -   Significantly improves performance for sequences of read-only tool calls; the source chapter reports that combining parallel reads "can turn minutes of waiting into seconds of processing" in large codebases.
    -   Maintains safety and prevents race conditions by serializing operations that modify state.
    -   Simpler to implement than full dependency graph analysis for tool execution, while still offering substantial benefits.
    -   **Model Behavior Alignment:** Some models naturally exhibit parallel tool execution behavior (Claude Sonnet 4.5 did so in 2025), making this pattern feel more natural and efficient.
-   **Cons/Considerations:**
    -   If a batch of tools contains mostly read-only operations but includes a single state-modifying operation early in the sequence, the entire batch might still be executed sequentially, limiting potential parallelism.
    -   The effectiveness relies on the accurate classification of tools as read-only or state-modifying. An incorrectly classified tool could lead to safety issues or missed optimization opportunities.
    -   **Context Consumption:** Parallel execution uses the context faster, because several results return in one turn. Most current Claude models have a 1M-token window and [compaction happens on its own](context-window-auto-compaction.md), so running out is rare. Claude Opus 4.5 largely removed the context anxiety that Claude Sonnet 4.5 showed.

## References

-   The APIs of Anthropic and OpenAI accept several tool calls in one turn. The API of Anthropic "doesn't prescribe an execution order", so the harness applies the conditional pattern.
-   This pattern is detailed in the book ["Building an Agentic System"](https://gerred.github.io/building-an-agentic-system/) by Gerred Dillon, particularly in the "Parallel Tool Execution" section and the "Tool Execution Strategy" part of the "Core Architecture" section.
-   The book describes this pattern in the context of the `anon-kode` / `Claude Code` agentic system: *"The system solves this by classifying operations as read-only or stateful, applying different execution strategies to each."* (from `src/parallel-tool-execution.md`) and *"Read vs. Write Classification... Smart Concurrency Control: Parallel for read operations... Sequential for write operations"* (from `src/core-architecture.md`).
-   The concept is based on the idea that read operations are generally idempotent and free of side-effects when run concurrently, while write operations require careful sequencing.
-   The Tools page of the Model Context Protocol (MCP) of 2026-07-28 keeps tool annotations as optional properties, names no read-only hint, and tells clients to consider annotations untrusted unless they come from trusted servers. So classify each tool in the harness.
-   [Cognition AI: Devin & Claude Sonnet 4.5](https://cognition.ai/blog/devin-sonnet-4-5-lessons-and-challenges) observes that Sonnet 4.5 naturally maximizes actions per context window through parallel tool execution.
