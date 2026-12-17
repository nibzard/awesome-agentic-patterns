---
title: Policy-Gated Tool Proxy
status: emerging
authors:
  - SidClaw Team (@sidclawhq)
based_on:
  - MCP Gateway pattern (e2b-dev/awesome-mcp-gateways)
  - Design Patterns for Securing LLM Agents (Beurer-Kellner et al., ETH Zurich, 2025)
category: Security & Safety
source: "https://github.com/e2b-dev/awesome-mcp-gateways"
tags:
  - governance
  - policy-engine
  - mcp
  - audit-trail
  - tool-proxy
  - access-control
  - compliance
summary: >-
  Insert a transparent proxy between agents and tool servers that evaluates
  every tool call against a policy engine before forwarding, producing an
  immutable audit trail of all decisions.
signals: ["Several agents or clients need one policy and one audit trail for the same tool servers", "Regulated environment needs an audit trail of tool calls", "Some tool calls need human sign-off before they run", "Every tool call passes through an interceptable protocol such as MCP and the agent has no other path to the tool"]
anti_signals: ["Governance rules cannot be defined in advance", "Violations only show up across sequences of tool calls", "One user of one harness that already enforces tool rules and approvals needs no shared audit trail"]
updated_at: "2026-12-16"
last_reviewed: "2026-12-14"
review_verdict: "scoped"
---

## Problem

AI agents call external tools (databases, APIs, file systems) through protocols like MCP. Without rules on the client or on the server, the agent can invoke any tool of a tool server with any arguments. One harness can enforce rules for one user. A shared policy needs an enforcement layer between "the agent decided to call this tool" and "the tool executed." This creates three gaps:

1. **No access control** -- agents can call tools they shouldn't (for example, production DB delete when only reads are authorized).
2. **No audit trail** -- when something goes wrong, there's no record of what tool calls were made, by which agent, with what arguments.
3. **No policy enforcement** -- compliance rules (data residency, PII handling, rate limits) can't be enforced at the tool-call boundary.

## Solution

Place a transparent proxy between the agent and the tool server. The proxy intercepts every tool call, evaluates it against a policy engine, and either forwards the call, blocks it, or routes it through a human approval workflow. Every decision is logged to an append-only audit trail.

**Core components:**

- **Proxy layer**: sits between agent and tool server, speaks the same protocol on both sides (for example, MCP in, MCP out). The agent doesn't know it's talking to a proxy.
- **Policy engine**: evaluates each tool call against declarative rules. Rules can match on tool name, argument values, caller identity, time of day, rate limits, or custom predicates.
- **Decision outcomes**: allow, deny, require-approval (routes to human), transform (modify arguments before forwarding).
- **Audit log**: append-only record of every tool call, policy evaluation result, and execution outcome. Ideally hash-chained for tamper evidence.

```mermaid
sequenceDiagram
    participant Agent
    participant Proxy as Policy-Gated Proxy
    participant Policy as Policy Engine
    participant Human as Human (optional)
    participant Tool as Tool Server

    Agent->>Proxy: call_tool(name, args)
    Proxy->>Policy: evaluate(tool, args, caller)
    alt Allowed
        Policy->>Proxy: ALLOW
        Proxy->>Tool: forward call
        Tool->>Proxy: result
        Proxy->>Proxy: log(call, ALLOW, result)
        Proxy->>Agent: result
    else Denied
        Policy->>Proxy: DENY(reason)
        Proxy->>Proxy: log(call, DENY, reason)
        Proxy->>Agent: error(policy_violation)
    else Requires Approval
        Policy->>Proxy: REQUIRE_APPROVAL
        Proxy->>Human: approval request
        Human->>Proxy: approve/reject
        Proxy->>Proxy: log(call, APPROVAL_RESULT)
        Proxy->>Tool: forward if approved
        Tool->>Proxy: result
        Proxy->>Agent: result or rejection
    end
```

## How to use it

**Currency (December 2026):** The mechanism holds, and sources of 2026 name it as the control: Microsoft asks for an identity-aware gateway in front of every server, and a guide of 2026-12-03 repeats the need. The proxy sees only the calls that pass through it, so the agent must have no other path to the tool. Two harnesses carry an approval layer for one client: Claude Code enforces its own rules for each MCP tool, and Codex routes approval requests to the user or to a reviewer agent. The pattern earns its cost when several agents or clients must share one policy and one audit trail, or when the client is not trusted. One guide says that its gateway binds an approval to a specific action and arguments, and an open issue of 2026-04-20 on another gateway asks for human confirmation before a critical call. Sources: [The state of MCP security in 2026](https://techcommunity.microsoft.com/blog/microsoft-security-blog/the-state-of-mcp-security-in-2026/4531327) (2026-06-26); [MCP Gateways: Security and Governance Controls for AI Agents](https://paclabs.substack.com/p/mcp-gateways-security-and-governance) (2026-12-03); [Configure permissions - Claude Code Docs](https://code.claude.com/docs/en/permissions) (modified 2026-12-11); [Agent approvals & security](https://learn.chatgpt.com/docs/agent-approvals-security) (date not shown); [Human-in-the-Loop for MCP Tool Calls · Issue #2073 · theagentrouter/agent-router · GitHub](https://github.com/theagentrouter/agent-router/issues/2073) (2026-04-20).

**When to apply:**

- Multi-agent systems where different agents need different tool permissions
- Regulated environments (finance, healthcare) requiring audit trails
- Production deployments where certain tool calls need human sign-off
- Any setup where "the agent has MCP access" is too coarse-grained

**Implementation approaches:**

1. **Standalone proxy process**: runs as a separate service. Agent connects to proxy, proxy connects to tool server. Works with any agent framework.
2. **Middleware/wrapper**: wraps the tool server SDK. Less infrastructure, but coupled to a specific language or framework.
3. **Gateway pattern**: a single proxy fronts multiple tool servers, providing unified policy and audit across all tools.

**Policy rule examples:**

```yaml
rules:
  - match: { tool: "database_query", args.query: "DELETE *" }
    action: deny
    reason: "Bulk deletes require manual execution"

  - match: { tool: "send_email", rate: "> 10/hour" }
    action: deny
    reason: "Email rate limit exceeded"

  - match: { tool: "deploy_production" }
    action: require_approval
    channel: slack
```

**Prerequisites:**

- Tool calls must go through a protocol with interceptable boundaries (MCP, REST, gRPC)
- Policy rules must be definable in advance (not all governance can be pre-specified)
- For human approval flows, a notification channel and reasonable response latency

## Trade-offs

**Pros:**

- Transparent to both agent and tool server -- no code changes on either side
- Policies are declarative and auditable, not buried in agent prompts
- Hash-chained audit logs provide tamper-evident compliance records
- Can enforce rate limits, data residency, and PII rules at the boundary
- Composable with other patterns (human-in-the-loop, observability)

**Cons:**

- Adds latency to every tool call (policy evaluation + logging)
- Policy rules require maintenance as tools and requirements evolve
- Human approval flows introduce blocking waits and availability dependencies
- Cannot catch policy violations that span multiple tool calls (need higher-level orchestration for that). One vendor lists rules on sequences of tool calls. No page that the review read tests them.
- Proxy must be as available as the tool servers it fronts

## References

- [Awesome MCP Gateways](https://github.com/e2b-dev/awesome-mcp-gateways) -- catalog of proxy/gateway implementations for MCP
- [Design Patterns for Securing LLM Agents](https://arxiv.org/abs/2506.08837) (Beurer-Kellner et al., ETH Zurich, 2025) -- formalizes separation of proposal and execution in agent security, though it does not describe a policy-gated proxy itself
- [SidClaw](https://github.com/sidclawhq/platform) -- implementation of this pattern for MCP servers with hash-chain audit trails (disclosed: authored by this pattern's authors). The SDK and the MCP proxy have the Apache 2.0 license. The platform has the Functional Source License 1.1, a source-available license.
- Related pattern: [Unified Tool Gateway](unified-tool-gateway.md) -- routes every tool call through one interposition point too, but for integration concerns (discovery, authentication, billing, execution); this pattern governs the same chokepoint with a policy engine, approval routing, and an audit trail
- Related pattern: [Human-in-the-Loop Approval Framework](human-in-loop-approval-framework.md)
- Related pattern: [Sandboxed Tool Authorization](sandboxed-tool-authorization.md)
