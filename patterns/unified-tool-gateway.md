---
title: Unified Tool Gateway
status: production
authors: ["Blake Folgado (@blakefolgado)"]
based_on: ["API Gateway Pattern (microservices.io)", "Model Context Protocol"]
category: "Tool Use & Environment"
source: "https://microservices.io/patterns/apigateway.html"
tags: [tool-gateway, mcp, tool-aggregation, agent-tooling, api-gateway, tool-routing]
summary: "Route all agent tool calls through a single gateway that handles discovery, authentication, billing, and execution across many heterogeneous providers."
slug: "unified-tool-gateway"
maturity: "maturing"
complexity: "medium"
effort: days
impact: "high"
signals: ["Agent needs 10+ external tools or APIs", "Managing multiple API keys across providers", "Usage-based billing required across tools", "Teams sharing tool access with centralized controls"]
anti_signals: ["Single-provider tool usage", "Agents that only need 1-2 tools", "Fully offline or air-gapped environments"]
prerequisites: ["MCP or tool-use capable agent", "Network access to external APIs"]
related: ["progressive-tool-discovery", "tool-capability-compartmentalization"]
anti_patterns: ["direct-api-integration-per-tool"]
tools: ["mcp-servers", "api-gateway", "tool-registry"]
domains: ["tool-use", "infrastructure", "ops"]
updated_at: "2026-12-12"
last_reviewed: "2026-12-10"
review_verdict: "changed"
---

## Problem

As agent capabilities grow, they need access to an expanding set of external tools — web search, image generation, competitor research, security scanning, video production, and more. Each tool typically requires its own API key, authentication flow, rate-limiting logic, and billing integration.

This creates several compounding problems:

* **Credential sprawl**: Agents or their operators must manage dozens of API keys across different providers, each with different authentication schemes.
* **Integration tax**: Every new tool requires custom integration code — error handling, retries, schema translation, and response normalization.
* **Billing fragmentation**: Usage is scattered across many provider dashboards, making cost tracking and budget enforcement difficult.
* **Discovery overhead**: Agents have no unified way to find what tools are available or what capabilities they can access.

## Solution

Place a single gateway between the agent and all external tool providers. The gateway handles discovery, authentication, routing, execution, and billing — exposing a uniform interface to the agent regardless of the underlying provider.

The pattern works through four layers:

1. **Discovery layer**: A unified registry where agents query available tools and their capabilities via a single endpoint or protocol (e.g., MCP `tools/list`).
2. **Authentication layer**: The gateway holds provider credentials on behalf of the agent. The agent authenticates once to the gateway; the gateway handles per-provider auth.
3. **Routing layer**: Incoming tool calls are routed to the correct provider, with schema translation if needed. Long-running tools are dispatched to async workers.
4. **Metering layer**: Every call is logged, metered, and billed through a single system, enabling budget caps and usage visibility.

```mermaid
graph TD
    A[AI Agent] -->|Single API Key| B[Tool Gateway]
    B --> C{Router}
    C --> D[Web Search Provider]
    C --> E[Image Generation Provider]
    C --> F[Security Scanner]
    C --> G[Video Production]
    C --> H[... N Providers]
    B --> I[Discovery Registry]
    B --> J[Usage Metering]
    B --> K[Credential Vault]
```

```pseudo
// Agent-side: one key, one protocol
gateway = ToolGateway(api_key="tr_xxx")

// Discovery
tools = gateway.discover(category="research")
// → [{name: "web_search", skills: ["search", "deep_research"]}, ...]

// Execution — gateway handles provider auth, retries, billing
result = gateway.call("web_search", "search", {query: "AI agent patterns"})

// Async for long-running tools
job = gateway.call("video_production", "generate_clip", {prompt: "..."})
// → {job_id: "abc", status: "processing"}
result = gateway.get_result(job.job_id)
```

## How to use it

**Currency (December 2026):** The pattern holds: one gateway still gives discovery, authentication, routing, and metering for many providers. Microsoft asks for a gateway in front of every MCP server. The revision of 2026-07-28 of MCP changes what that gateway must do: the protocol has no session handshake, and each request carries its method name in an HTTP header. A gateway can route, authorize, and meter on that header. Serve the revision of 2025-11-25 on the same endpoint for current clients. Sources: [What is a MCP Gateway? The Missing Piece for Enterprise AI Infrastructure](https://konghq.com/blog/learning-center/what-is-a-mcp-gateway) (2026-06-10); [The 2026-07-28 Specification](https://blog.modelcontextprotocol.io/posts/2026-07-28) (2026-07-28); [How AgentCore Gateway supports the MCP 2026-07-28 spec](https://aws.amazon.com/blogs/machine-learning/how-agentcore-gateway-supports-the-mcp-2026-07-28-spec) (2026-07-28); [The state of MCP security in 2026](https://techcommunity.microsoft.com/blog/microsoft-security-blog/the-state-of-mcp-security-in-2026/4531327) (2026-06-26).

**Best for:**

- Teams deploying agents that need 10+ external capabilities
- Platforms offering tool access to multiple agents or users
- Scenarios requiring centralized billing, rate limiting, or audit logging

**Implementation considerations:**

- **Protocol choice**: MCP (Model Context Protocol) provides a natural fit since agents already speak it natively. The gateway acts as an MCP server exposing all tools.
- **Protocol revisions**: The revision of 2026-07-28 of MCP removes the session handshake, and each request carries its method name in the HTTP header `Mcp-Method`. A gateway can route, authorize, and meter on that header without parsing the body. Serve that revision and the revision of 2025-11-25 on the same endpoint, so that existing clients keep working.
- **Sync vs async**: Short tools (search, lookups) execute inline. Long tools (video generation, large scrapes) return a job ID and execute on background workers.
- **Credential management**: Users can bring their own API keys for specific providers (BYOK) to reduce costs, while the gateway provides default keys for convenience.
- **Schema normalization**: Each provider's response is normalized to a consistent output schema so agents don't need provider-specific parsing logic.
- **Rate limiting**: Apply per-user and per-tool rate limits at the gateway level to prevent abuse and manage costs.
- **Policy enforcement**: When the gateway's main job is enforcing security policy rather than aggregation, see [Policy-Gated Tool Proxy](policy-gated-tool-proxy.md); the two patterns share the proxy architecture, but that one is scoped to governance and access control.

## Trade-offs

**Pros:**

- Agents integrate once rather than per-provider — dramatically reduces integration surface
- Centralized billing and usage tracking across all tools
- New tools become available to all agents without code changes
- Single point for rate limiting, logging, and access control
- Credential isolation — agents never see raw provider API keys

**Cons:**

- Single point of failure — gateway outage blocks all tool access
- Added latency from the extra network hop through the gateway
- Cost markup — gateway operators typically add a fee on top of provider costs
- Vendor lock-in risk if the gateway uses proprietary protocols
- Less control over provider-specific features or optimizations
- Tool poisoning in an aggregated catalog: malicious instructions can hide in the description or the schema of one tool, and each agent that connects to the gateway reads them. Inspect the full schema before you approve a server, and put the tool list through a human approval step ([The state of MCP security in 2026](https://techcommunity.microsoft.com/blog/microsoft-security-blog/the-state-of-mcp-security-in-2026/4531327), June 26, 2026)

## References

- [API Gateway Pattern](https://microservices.io/patterns/apigateway.html) — the classic microservices predecessor pattern that inspired this approach (no agent or MCP content)
- [Model Context Protocol specification](https://modelcontextprotocol.io/) — the standard for agent-tool communication that gateway implementations expose
- [IBM ContextForge (mcp-context-forge)](https://github.com/IBM/mcp-context-forge) — open-source MCP gateway with routing, composition, and observability
- [Cloudflare AI Gateway](https://developers.cloudflare.com/ai-gateway/) — managed gateway with MCP support, caching, rate limiting, and analytics
- [Composio](https://composio.dev) — hosted tool aggregation platform with authenticated tool access for agents
- [ToolRouter](https://toolrouter.com) — a production implementation of this pattern, reachable over MCP, CLI, and REST; its home page says "One connection gives your AI 430 tools and ready-made workflows"
- Related: [Policy-Gated Tool Proxy](policy-gated-tool-proxy.md) — the same proxy architecture applied to policy enforcement rather than aggregation
