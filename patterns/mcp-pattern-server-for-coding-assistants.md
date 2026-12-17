---
title: MCP Pattern Server for Coding Assistants
status: emerging
authors: ["Rajath Bharadwaj (@Rajathbharadwaj)"]
based_on: ["Claude Desktop MCP", "Cursor MCP Integration"]
category: Tool Use & Environment
source: "https://github.com/Rajathbharadwaj/langgraph-patterns-mcp"
tags: [mcp, code-patterns, tool-injection, context-enhancement, langgraph]
summary: "Runs an MCP server that exposes framework best-practice patterns as tools, so the coding assistant fetches current patterns on demand"
signals: ["Team uses a fast-moving framework that model training data covers poorly", "A maintained pattern library must serve several MCP clients", "Patterns hold knowledge that the model cannot find on its own, such as the conventions of a team", "Coding assistant supports MCP"]
anti_signals: ["Framework is stable and well covered by training data", "No one can maintain the pattern library", "One assistant with skills: a skill is a file, and Claude Code reads its body only when the task calls for it"]
updated_at: "2026-12-16"
last_reviewed: "2026-12-12"
review_verdict: "scoped"
---

## Problem

AI coding assistants lack domain-specific knowledge about framework best practices. When building LangGraph agents, developers must repeatedly explain patterns, copy-paste from docs, or watch the AI reinvent suboptimal solutions. The assistant's training data is often outdated relative to fast-moving frameworks.

## Solution

Use **MCP (Model Context Protocol) servers** to inject production patterns directly into the AI assistant's context:

1. Create an MCP server that exposes domain patterns as tools and resources
2. Structure patterns with clear signatures, descriptions, and code snippets  
3. Configure Claude Desktop or Cursor to connect to the MCP server
4. The AI can now "call" patterns on-demand, getting current best practices

```typescript
// Example: MCP tool that returns a LangGraph pattern
server.tool("get_pattern", { name: z.string() }, async ({ name }) => {
  const pattern = PATTERNS[name];
  return {
    content: [{
      type: "text",
      text: `## ${pattern.title}\n\n${pattern.description}\n\n\`\`\`python\n${pattern.code}\n\`\`\``
    }]
  };
});
```

The key insight: MCP servers act as **live documentation** that the AI can query, rather than static context that burns tokens.

The technique is production-scale in its docs-serving form: Context7 (Upstash) serves current, version-specific library documentation to coding agents over MCP. The pattern-library variant documented here rests on a small personal reference implementation, so the status is emerging rather than production.

## How to use it

**Currency (December 2026):** On current Claude models in Claude Code, the definitions of MCP tools load on demand, so a pattern server with a few tools costs little context. The same harness reads the body of a skill only when the task calls for it, and its guide says that a more capable model knows engineering, but not the conventions of a team. The pattern earns its cost only for knowledge that the model cannot find on its own, or for a maintained library that serves several MCP clients. No source of 2026 that the review read measures a pattern server on a named model. A server can return poisoned text, and the agent treats that text as trusted operational context. Sources: [Connect Claude Code to tools via MCP](https://code.claude.com/docs/en/mcp) (modified 2026-12-11); [Best practices for Claude Code](https://code.claude.com/docs/en/best-practices) (modified 2026-12-11); [Extend Claude with skills](https://code.claude.com/docs/en/skills) (modified 2026-12-11); [MCP Tool Poisoning: Adversarial Hijacking of AI Agent Workflows](https://labs.cloudsecurityalliance.org/research/csa-research-note-mcp-tool-poisoning-ai-agent-exfiltration-2) (2026-07-02).

- Build MCP servers for any framework your team uses heavily (LangGraph, FastAPI, React patterns)
- Keep patterns small and focused—one pattern per tool call
- Include "when to use" and "when NOT to use" guidance in pattern descriptions
- Version your patterns alongside your codebase
- Use `npx` for easy distribution: `npx your-patterns-mcp`

## Trade-offs

**Pros:** Always up-to-date patterns; on-demand retrieval saves context space; patterns are structured and tested.  
**Cons:** Requires MCP server setup; adds latency for tool calls; patterns must be maintained.

## References

- Model Context Protocol: https://modelcontextprotocol.io/
- LangGraph Patterns MCP (reference impl): https://github.com/Rajathbharadwaj/langgraph-patterns-mcp
- Context7: https://github.com/upstash/context7 - production-scale MCP server delivering current, version-specific documentation on demand
- Anthropic Engineering, Code Execution with MCP: https://www.anthropic.com/engineering/code-execution-with-mcp - vendor guidance on MCP tool design and on-demand tool definition loading
- Claude Code MCP integration: https://code.claude.com/docs/en/mcp
- Model context protocol (MCP), documentation of Grok Build: https://docs.grok.com/build/agents-window/mcp
