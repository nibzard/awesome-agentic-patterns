---
title: Code-Then-Execute Pattern
status: emerging
authors: ["Nikola Balic (@nibzard)"]
based_on: ["DeepMind CaMeL (orig.)", "Luca Beurer-Kellner et al. (2025)"]
category: Security & Safety
source: "https://arxiv.org/abs/2506.08837"
tags: [dsl, sandbox, program-synthesis, auditability]
summary: "LLM writes a sandboxed program or DSL script, a static taint checker verifies data flows, and an interpreter runs it in a locked sandbox"
signals: ["Security-sensitive workflows where tainted input must not reach dangerous sinks", "Multi-step agents such as SQL copilots or workflow automators that need auditability", "You need formal verification or replay logs of agent actions"]
anti_signals: ["You cannot invest in DSL design and static-analysis infrastructure", "Simple tasks where sandbox execution overhead outweighs audit value"]
updated_at: "2026-12-16"
last_reviewed: "2026-12-15"
review_verdict: "changed"
---

## Problem

Free-form plan-and-act loops are difficult to audit because critical control decisions stay implicit in natural-language reasoning. In security-sensitive workflows, teams need verifiable guarantees that tainted inputs cannot flow into dangerous sinks (for example, external messages, payments, or destructive commands). Plain-text plans are too weak for formal validation.

## Solution

Have the LLM output a **sandboxed program or DSL script**:

1. LLM writes code that calls tools and untrusted-data processors.
2. Static checker/Taint engine verifies flows (for example, no tainted var to `send_email.recipient`).
3. Interpreter runs the code in a locked sandbox.

The key shift is to move from "reasoning about actions" to "compiling actions" into an inspectable artifact. Once actions are code, policy engines and static analyzers can enforce data-flow rules before execution.

Scope note: step 2 is an optional hardening layer, not part of the base pattern. The survey's Code-Then-Execute pattern (Beurer-Kellner et al., §3.1, pattern 5) defines no checker step and states it cannot stop injected content that arrives inside tool data. CaMeL (Debenedetti et al.) is the stronger variant that adds capabilities, which are metadata on each value, and a data flow graph on top.

This pattern also serves a complementary purpose: **token optimization**. When tool calls execute within the sandbox rather than through special tokens, only condensed results return to the LLM context. Published measurements: Anthropic reports 98.7% (150K → 2K tokens) for tool definitions loaded on demand, and Bifrost measures 58.2-92.8% input-token reductions for code-mode tool calling.

For token reduction alone, see [Code-Over-API Pattern](code-over-api-pattern.md). This pattern complements it with a security control: a static check separates control flow (which tool runs, with which fixed arguments) from untrusted data, so that a tainted value cannot reach a dangerous sink.

```dsl
x = calendar.read(today)
y = QuarantineLLM.format(x)
email.write(to="john@acme.com", body=y)
```

## Example

The calendar-to-email flow above illustrates the three steps separately:

**1. The DSL script (what the LLM writes):** three lines, each a tool call with explicit arguments; the recipient and body are visible as data flows, not buried in prose.

**2. The checker (optional CaMeL-style hardening):** a static pass over the script that rejects forbidden flows before anything runs:

```pseudo
tainted = {x}                       # calendar data is untrusted
policy: email.recipient must be untainted_constant
check(x -> y -> email.body)  = ok   # body may carry quaranted content
check(email.recipient == "john@acme.com")  = ok
# email.write(to=user_input) would be rejected at compile time
```

**3. The sandbox (where it runs):** an interpreter with no network egress except the two tool endpoints, a per-run time and write budget, and a replay log keyed by script hash, so any executed action can be re-verified after the fact.

## How to use it

**Currency (December 2026):** The base pattern is a feature of the platforms: programmatic tool calling lets Claude write code that calls tools in a container, on the current Claude models with tool version `code_execution_20260120` or later. Cloudflare and Bifrost ship code-mode MCP servers that run the code in a sandbox. The security form did not move: the pages of the platforms offer no checker of data flows, and the documentation says not to rely on `allowed_callers` as a security boundary. CaMeL, the variant with capabilities on each value, is a preprint of 2025 with no model of 2026, and Microsoft lists information flow control as one mitigation. Build a DSL and a static checker only when a policy on data flows must hold, and make the tool handler check each call. Sources: [Programmatic tool calling](https://platform.claude.com/docs/en/agents-and-tools/tool-use/programmatic-tool-calling) (date not shown); [Code Mode: give agents an entire API in 1,000 tokens](https://blog.cloudflare.com/code-mode-mcp) (2026-02-20); [Defend against indirect prompt injection attacks](https://learn.microsoft.com/en-us/security/zero-trust/sfi/defend-indirect-prompt-injection) (modified 2026-11-04).

Use this for complex multi-step agents such as SQL copilots, software-engineering bots, and workflow automators where auditability matters. For the token purpose, use the code execution container of the platform: programmatic tool calling on the Claude API, or a code-mode MCP server. For the security purpose, write a small DSL with explicit forbidden flows only when you must show that untrusted data cannot reach a sink, because the platforms offer no checker of data flows. Make the tool handler check each call, because the API does not treat `allowed_callers` as a security boundary. Expand the language features as the checks mature.

## Trade-offs

* **Pros:** Formal verifiability; replay logs; reduced token costs for data-heavy workflows.
* **Cons:** Requires DSL design and static-analysis infra; sandbox execution overhead.

## References

* Debenedetti et al., [CaMeL: Defeating Prompt Injections by Design](https://arxiv.org/abs/2503.18813) (Google DeepMind, 2025) - origin of the taint-tracked variant
* Beurer-Kellner et al., [Design Patterns for Securing LLM Agents against Prompt Injections](https://arxiv.org/abs/2506.08837) (2025) - names Code-Then-Execute as §3.1 pattern 5, without a checker step
* Anthropic Engineering, [Code Execution with MCP](https://www.anthropic.com/engineering/code-execution-with-mcp) (November 4, 2025) - 98.7% tool-definition token reduction
* Bifrost, [Code Mode benchmarks](https://docs.getbifrost.ai/mcp/code-mode) - 58.2-92.8% measured input-token reduction
* Distinct from [Plan-Then-Execute Pattern](plan-then-execute-pattern.md): that pattern structures reasoning before acting, while this pattern compiles actions into a verifiable program
* Distinct from [Code-Over-API Pattern](code-over-api-pattern.md): that pattern optimizes tokens for data processing, while this pattern prioritizes auditability and data-flow control

- Primary source: https://arxiv.org/abs/2506.08837
- Industry implementation: https://www.anthropic.com/engineering/code-execution-with-mcp
