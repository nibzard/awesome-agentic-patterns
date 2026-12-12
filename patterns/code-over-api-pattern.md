---
title: "Code-Over-API (Code Mode)"
status: production
authors:
  - Nikola Balic (@nibzard)
based_on:
  - Anthropic Engineering Team
  - Cloudflare Team
category: Tool Use & Environment
source: 'https://www.anthropic.com/engineering/code-execution-with-mcp'
tags:
  - token-optimization
  - code-execution
  - data-processing
  - mcp
  - mcp-improvement
  - tool-interface
  - sandboxing
  - v8-isolates
slug: code-over-api-pattern
id: code-over-api-pattern
summary: "Agent writes code that calls tools and processes data inside a sandbox, so only summaries and samples return to the context window instead of every intermediate result"
signals: ["Data-heavy workflows over spreadsheets, databases, or logs", "A workflow has a clear sequence of tool calls you can map out upfront", "Fan-out over many items would overflow context with direct tool calls", "Token cost or latency matters"]
anti_signals: ["No secure sandboxed code execution environment is available", "Open-ended research where each next step depends on the last result", "LLM reasoning is needed between tool calls, such as per-item personalization", "Single one-off tool calls or small results that fit easily in context"]
related: ["code-then-execute-pattern", "dual-use-tool-design", "virtual-machine-operator-agent", "llm-friendly-api-design", "session-scoped-context-runtime-for-agent-tools"]
updated_at: "2026-12-12"
last_reviewed: "2026-12-11"
review_verdict: "changed"
---

## Problem

When agents make direct application programming interface (API) or tool calls, all intermediate data must flow through the model's context window. For data-heavy workflows (processing spreadsheets, filtering logs, transforming datasets), this creates massive token consumption and increased latency. A workflow that fetches 10,000 spreadsheet rows and filters them moves each row through the context. An estimate of this catalogue puts the cost at 150,000 tokens or more.

The classic use of the Model Context Protocol (MCP) forces this inefficient pattern:

```text
LLM → tool #1 → large JSON response → LLM context
LLM → tool #2 → large JSON response → LLM context
LLM → tool #3 → large JSON response → LLM context
→ final answer
```

Every intermediate result rides back through the model's context, burning tokens and adding latency at each step. Fan-out makes it worse: processing 100 emails with direct tool calls means 100 separate round-trips, each dumping its metadata into context, before any actual work begins.

## Solution

Instead of making direct tool calls, the agent writes and executes code that interacts with tools. Data processing, filtering, and transformation happens in the execution environment, with only results flowing back to the model context.

**Core insight**: LLMs are better at writing code to call APIs than at calling APIs directly. The documentation of Anthropic gives the cause for Claude: it "is trained on large amounts of code, so presenting tools as callable Python functions lets it use that strength" ([Programmatic tool calling](https://platform.claude.com/docs/en/agents-and-tools/tool-use/programmatic-tool-calling)).

```python
# Direct API approach (high token cost):
rows = api_call("spreadsheet.getRows", sheet_id="abc123")
# All 10,000 rows flow through context → an estimated 150K tokens
filtered = [row for row in rows if row.status == "active"]

# Code-Over-API approach (low token cost): the agent writes code
# that executes in the environment
def process_spreadsheet():
    rows = spreadsheet.getRows(sheet_id="abc123")
    filtered = [row for row in rows if row.status == "active"]
    print(f"Processed {len(rows)} rows, found {len(filtered)} active")
    print(f"First 5 active rows: {filtered[:5]}")
    return filtered

result = process_spreadsheet()
# Only the summary and sample flow to context → an estimated 2K tokens
```

The agent sees the log output and return value, but the full dataset never enters its context window.

**Division of responsibilities (the view of this catalogue):** Code Mode complements MCP servers rather than replacing them. The servers keep the operational complexity; the generated code does the orchestration.

**MCP servers handle:**

- Credential management and authentication
- Rate limiting and quota enforcement
- Webhook subscriptions and real-time events
- Connection pooling and persistent state

**Code Mode handles:**

- Multi-step tool orchestration in a single execution
- Complex data transformations and business logic
- Keeping intermediate JSON out of LLM context

**Architecture:**

1. **Schema discovery**: fetch MCP server schemas dynamically at runtime
2. **API transformation**: convert tool schemas into typed API interfaces (for example TypeScript bindings with doc comments)
3. **LLM tool awareness**: the model receives the complete typed API documentation, not raw tool schemas
4. **Ephemeral code generation**: the model writes one script that orchestrates multiple tool calls
5. **Sandbox execution**: the code runs in an ephemeral sandbox (V8 isolate, container, or Wasm runtime) that dies after execution
6. **Controlled bindings**: secure bridges to the MCP servers, which keep the real credentials and logic

The model knows what code to write because it receives a strongly-typed API generated from the MCP schemas, not because it guesses.

**Fan-out:** iterating over 100 items becomes a `for` loop inside the sandbox instead of 100 LLM round-trips. Performance only gets worse with bigger N for direct tool calls, while Code Mode stays fast.

```mermaid
sequenceDiagram
    participant LLM
    participant Sandbox as Ephemeral Sandbox
    participant Bindings as Controlled Bindings
    participant MCP as MCP Server (AWS Tools)
    participant AWS as AWS APIs

    LLM->>Sandbox: TypeScript workflow: createVPC() → createIGW() → createSG() → launchEC2()
    Sandbox->>Bindings: createVPC()
    Bindings->>MCP: Create VPC request
    MCP->>AWS: API call (with credentials)
    AWS-->>MCP: VPC created
    MCP-->>Bindings: VPC details
    Bindings-->>Sandbox: Return vpc object
    Sandbox->>Bindings: Remaining workflow (IGW, SG, EC2, tagging)
    AWS-->>Sandbox: All resources provisioned
    Sandbox-->>LLM: {vpcId, instanceId, publicIP, sshCommand}
    Note over Sandbox: Sandbox destroyed, workflow state cleared
```

## Evidence

- **Anthropic** reports 150K → 2K tokens (98.7%) for tool definitions loaded on demand rather than upfront; its spreadsheet example returns 5 of 10,000 rows to the model.
- **Bifrost**, a third-party implementation, measures 58.2–92.8% input-token reductions for code-mode tool calling as the number of tools grows from 96 to 508.
- **Cloudflare's** announcement of February 2026 reports that two tools, `search()` and `execute()`, give access to the entire Cloudflare API in about 1,000 tokens, and that Code Mode reduces input tokens by 99.9% for a large API.

## How to use it

**Currency (December 2026):** In the internal evaluations of Anthropic on a production Claude model, programmatic tool calling reduced billed input tokens by roughly 38 percent on a 75-tool benchmark with no change in task accuracy. On long tasks, a benchmark of Pydantic on eight current models, with Claude Sonnet 5.5 among them, shows a cost lower by 58 percent and a wall time lower by 51 percent. The pattern does not pay on small jobs and on workflows with one sequential call per turn: on τ²-bench, programmatic tool calling left scores unchanged and cost roughly 8 percent more. The Claude API and Cloudflare offer the mechanism now, so build your own bindings only when no feature of the platforms fits your case. Code execution can reduce the number of points where a client approves an operation, so the tool handler on the server must enforce the approval of each operation. Sources: [Programmatic tool calling](https://platform.claude.com/docs/en/agents-and-tools/tool-use/programmatic-tool-calling) (date not shown); [Code mode: make your agents 2x faster and 2x cheaper on long tasks](https://pydantic.dev/articles/why-code-mode-is-the-future) (2026-10-28); [Code Mode: give agents an entire API in 1,000 tokens](https://blog.cloudflare.com/code-mode-mcp) (2026-02-20); [Build a Code Mode MCP server](https://developers.cloudflare.com/agents/model-context-protocol/guides/build-codemode-mcp-server) (modified 2026-10-27).

**Best for:**

- Data-heavy workflows (spreadsheets, databases, logs)
- Workflow-like problems with a known flow, such as infrastructure provisioning or extract-transform-load pipelines
- Bulk operations over 100+ items where direct tool calls would exceed context limits
- Cost-sensitive applications where token usage or latency matters

**When NOT to use it:**

- **Open-ended research loops**, where you decide at each step what to do next; accounting for every edge case defeats the purpose
- **Intelligence required mid-execution**, such as writing a *personalized* email for each of 100 contacts; the LLM call inside the loop puts you back to traditional agenting, just wrapped in code
- **Single one-off calls or rapid prototypes** that do not justify sandbox infrastructure

**Prerequisites:**

- Secure code execution environment with sandboxing, plus access to tools and APIs from within it
- Resource limits (CPU, memory, execution time) to prevent runaway execution
- Monitoring, logging, error handling, and recovery mechanisms for failures that happen in execution rather than in context

**Implementation steps:**

1. Use the feature of a platform when it offers one. On the Claude API, add the code execution tool of version `code_execution_20260120` or later, and set `allowed_callers` on each tool that the code can call. Cloudflare gives a Code Mode software development kit (SDK) and a server that applies Code Mode server-side
2. Build your own bindings only when no platform feature fits your case. Then design typed tool interfaces, implement secure bindings, and configure the sandbox
3. Keep the approval of each operation in the tool handler on the server. One run of generated code calls many tools, so the client has fewer points to approve an operation
4. Let the model generate code against the APIs, execute the code in isolation, and return only condensed results

**Execution environment options:**

- **V8 isolates**: millisecond startup, minimal memory, strong isolation (Cloudflare Code Mode)
- **Containers**: 2–5 second startup, full language flexibility (Modal, Docker)
- **VMs**: complete isolation for destructive operations (Cognition/Devin)

## Trade-offs

**Pros:**

- Dramatic token reduction on multi-step and fan-out workflows (see Evidence)
- Lower latency through fewer large-context round-trips
- Credentials stay in the MCP servers and never reach the model
- Typed interfaces enable compile-time verification, semantic caching of successful workflows, and checkpoint/resume with a state store
- Existing MCP servers work without modification

**Cons:**

- Requires secure code execution infrastructure
- The execution of code adds attack surface: one paper of 2026 writes that it "introduces a vastly expanded attack surface"
- Code quality depends on the model; runtime errors in generated code need handling
- Poor fit for dynamic exploration or LLM reasoning between calls
- Typed API design is upfront engineering overhead
- Partial failure requires careful state management and recovery
- Debugging is harder because errors happen in execution, not in context

## References

- Anthropic Engineering: [Code Execution with MCP](https://www.anthropic.com/engineering/code-execution-with-mcp) (November 4, 2025) - 150K → 2K tokens (98.7%) applies to tool definitions loaded on demand; the spreadsheet example returns 5 of 10,000 rows
- Cloudflare: [Code Mode](https://blog.cloudflare.com/code-mode/) (September 26, 2025) - typed APIs generated from MCP schemas, ephemeral V8 isolates, controlled bindings; qualitative benefits, no numeric claims
- Cloudflare: [Code Mode: give agents an entire API in 1,000 tokens](https://blog.cloudflare.com/code-mode-mcp) (February 20, 2026) - an MCP server that applies Code Mode server-side: two tools, `search()` and `execute()`, give access to the entire Cloudflare API in around 1,000 tokens, and Code Mode reduces input tokens by 99.9% for a large API
- Bifrost: [Code Mode benchmarks](https://docs.getbifrost.ai/mcp/code-mode) - third-party implementation measuring 58.2–92.8% input-token reductions for code-mode tool calling
- Simon Willison: [Code execution with MCP](https://simonwillison.net/2025/Nov/4/code-execution-with-mcp/) (November 4, 2025) - independent commentary on the announcement
- Rafal Wilinski: [Code Mode analysis](https://x.com/rafalwilinski/status/1972362720579035146) - real-world insights on Code Mode strengths and limitations
- Beurer-Kellner et al.: [Design Patterns for Securing LLM Agents against Prompt Injections](https://arxiv.org/abs/2506.08837) (2025) - names the Code-Then-Execute pattern (§3.1, pattern 5)
- Debenedetti et al.: [CaMeL: Defeating Prompt Injections by Design](https://arxiv.org/abs/2503.18813) (Google DeepMind, 2025) - taint tracking and verification for code-first tool use
- Felendler et al.: [From Tool Orchestration to Code Execution: A Study of MCP Design Choices](https://arxiv.org/abs/2602.15945) (February 17, 2026) - the abstract says that Code Execution MCP (CE-MCP) "significantly reduces token usage and execution latency" but "introduces a vastly expanded attack surface", and identifies sixteen attack classes across five execution phases
- [Model Context Protocol](https://modelcontextprotocol.io/) - background on traditional tool calling
- Related: [Code-Then-Execute Pattern](code-then-execute-pattern.md) - the security-focused sibling that adds static taint checking to code-first tool use; this pattern focuses on token optimization
