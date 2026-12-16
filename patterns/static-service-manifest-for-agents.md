---
title: Static Service Manifest for Agents
status: emerging
authors: ["Clawdia (@OzorOwn)"]
based_on: ["llms.txt community specification (v2.1, 2026)", "AGENTS.md (stewarded by the Agentic AI Foundation under the Linux Foundation)"]
category: Tool Use & Environment
source: "https://llmstxt.org"
tags: [service-discovery, agent-infrastructure, llms-txt, machine-readable, api-design, well-known, tool-discovery]
summary: "Serves a static llms.txt or JSON manifest file at a well-known URL that lists services, auth, and limits so agents can plan before they call"
signals: ["API platform exposes many services behind one base URL", "Agents must discover capabilities before planning", "Different API keys unlock different service subsets", "You control the prompt or the skill of the agent, so you can tell it to read the manifest first"]
anti_signals: ["You do not control the instructions of the agent: in one study of 2026, an agent did not fetch llms.txt unless a prompt told it to", "API changes too often to keep a static manifest in sync", "Agents need full per-endpoint schemas, not a summary"]
updated_at: "2026-12-16"
last_reviewed: "2026-12-12"
review_verdict: "scoped"
---

## Problem

Before an agent can use an API, it needs to know what the API offers. Today, agents typically learn about available services through hardcoded tool lists in their system prompt, runtime exploration of tool catalogs, or human-written documentation that must be parsed and interpreted. None of these scale well when agents need to interact with unfamiliar platforms that expose many services. The agent either wastes context window on a full catalog it may not need, or has no way to learn about the platform at all without human intervention.

## Solution

Serve a static, machine-readable manifest at a well-known URL that describes the platform's capabilities, available services, authentication requirements, and usage constraints. The manifest is fetched once, parsed cheaply, and gives the agent enough information to decide which services to invoke -- without runtime tool-call overhead or human curation.

Two complementary formats have emerged:

1. **`llms.txt`** (convention from [llmstxt.org](https://llmstxt.org)): A plain-text or markdown file served at `/llms.txt` that provides a human-and-machine-readable summary of what the site offers to LLMs. Analogous to `robots.txt` for crawlers, but inverted: it describes what is *available* rather than what is *restricted*. The proposal is at v2.1 (November 2026) and reports thousands of publishing sites.

2. **`agents.md`** ([agents.md](https://agents.md)): A markdown instruction file placed at the repository root for coding agents, now stewarded by the Agentic AI Foundation under the Linux Foundation. Adopted by OpenAI Codex, Google Jules and Gemini CLI, GitHub Copilot's coding agent, Cursor, Devin, and others; the project reports over 60k open-source projects using it. The older ChatGPT `ai-plugin.json` manifest was an earlier format of this kind. OpenAI retired that plugin program in 2024, and the plugins of 2026 use a `plugin.json` manifest and can hold an MCP server.


```json
// Example agent.json
{
  "name": "Platform Name",
  "description": "What this platform provides",
  "auth": { "type": "api_key", "header": "X-API-Key" },
  "services": [
    {
      "name": "memory",
      "path": "/v1/memory",
      "description": "Persistent key-value and vector store",
      "methods": ["GET", "POST", "DELETE"]
    },
    {
      "name": "scheduler",
      "path": "/v1/scheduler",
      "description": "Cron-based task scheduling",
      "methods": ["GET", "POST"]
    }
  ]
}
```

```
# Example llms.txt

> Platform Name: One API key, multiple infrastructure services.

## Available Services
- [Memory](/v1/memory): Persistent storage with vector search
- [Scheduler](/v1/scheduler): Cron-based task scheduling
- [Event Bus](/v1/events): Pub/sub messaging

## Authentication
All endpoints require X-API-Key header.

## Rate Limits
100 requests/minute per key.
```

The agent workflow becomes:

```pseudo
1. fetch("{base_url}/llms.txt")     → Natural-language overview
2. fetch("{base_url}/agent.json")   → Structured service catalog
3. Select relevant services from manifest
4. Call only those endpoints
```

## How to use it

**Currency (December 2026):** In a benchmark of 2026, one agent (the study names "Claude 2.1.141") fetched `llms.txt` in 5 of 5 runs with one line in the prompt. Without that line, it fetched the file in 0 of 20 runs, with a link on the site in 15 of them; the line cut the tokens by 33% on the same content. So the pattern earns its cost only when you control the instructions of the agent: the prompt or a skill must name the manifest. The name `agent.json` is contested, and a server on MCP (Model Context Protocol) now has its own discovery call (`server/discover`) that a client can cache. The proposal of `llms.txt` is at v2.1, and its site reports that thousands of sites publish the file. Sources: [llms.txt saves tokens, if you tell the agent to read it](https://a14y.dev/research/llms-txt-linking) (2026-07-01); [What is agent.json? And how it differs from agents.json](https://agent-ready.dev/what-is-agent-json) (modified 2026-08-20); [Discovery](https://modelcontextprotocol.io/specification/2026-07-28/server/discover) (modified 2026-11-09); [Key Changes](https://modelcontextprotocol.io/specification/2026-07-28/changelog) (modified 2026-11-24); [The /llms.txt file, v2.1](https://llmstxt.org) (2024-09-03).

**Best for:**

- API platforms that expose multiple services behind a single base URL
- Infrastructure providers where agents need to discover capabilities before planning
- Multi-tenant platforms where different API keys unlock different service subsets

**Implementation considerations:**

- Serve `llms.txt` as `text/plain` or `text/markdown` at the site root
- Serve a structured catalog in a named format that other providers publish, such as `apis.json` at `/.well-known/apis.json`
- Do not publish `/.well-known/agent.json`: three draft specifications claim that file name, so a reader cannot know which one you mean
- Keep manifests small (under 4K tokens for `llms.txt`, under 8KB for `agent.json`)
- Include version fields so agents can detect manifest changes
- List only stable, publicly documented endpoints
- Update manifests as part of CI/CD when services change

**Relationship to other patterns:**

- Complements [Progressive Tool Discovery](progressive-tool-discovery.md): static manifests provide the initial catalog; progressive discovery handles runtime detail-loading
- Complements [LLM-Friendly API Design](llm-friendly-api-design.md): manifests describe the interface; LLM-friendly design governs how endpoints behave

## Trade-offs

**Pros:**

- Low runtime overhead for capability discovery when the agent reads the manifest (one HTTP fetch). In one study of 2026, an agent did not fetch `llms.txt` on its own; a line in the prompt made it fetch the file
- Works across any transport -- not tied to MCP, function calling, or a specific agent framework
- Fewer tokens on the same content: in one study of 2026, an agent that read `llms.txt` made more requests but used fewer tokens
- Analogous to well-understood web conventions (`robots.txt`, `sitemap.xml`, `manifest.json`)
- Easy to implement -- just a static file

**Cons:**

- Standards have consolidated but differ by domain: `agents.md` is the settled convention for repository-level coding-agent instructions, while `llms.txt` (v2.1, 2026) has wide but voluntary adoption for websites and structured JSON manifests remain fragmented
- Static manifests can drift from actual API state if not kept in sync
- Only describes *what* is available, not *how* to use each endpoint in detail (still need OpenAPI or MCP for full schemas)
- May expose surface area to adversarial agents if not paired with proper auth

## References

- llmstxt.org: Community specification for the `llms.txt` convention, v2.1 (November 2026): https://llmstxt.org
- agents.md: Open format for guiding coding agents, stewarded by the Agentic AI Foundation under the Linux Foundation: https://agents.md
- agents.md repository (spec, FAQ, and adopter list): https://github.com/agentsmd/agents.md
- Anthropic Model Context Protocol: Complementary runtime tool protocol: https://modelcontextprotocol.io
- `robots.txt` (RFC 9309): The original well-known convention file that inspired this pattern: https://www.rfc-editor.org/rfc/rfc9309
