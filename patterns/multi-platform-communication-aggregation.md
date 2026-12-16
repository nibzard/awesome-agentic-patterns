---
title: Multi-Platform Communication Aggregation
status: proposed
authors:
  - Lucas Carlson
based_on:
  - Lucas Carlson (practitioner-contributed skill setup)
category: Tool Use & Environment
source: 'https://github.com/anthropics/claude-code'
tags:
  - search
  - aggregation
  - parallel
  - communication
  - unified-interface
slug: multi-platform-communication-aggregation
id: multi-platform-communication-aggregation
summary: "Queries every communication platform in parallel through adapters that share one schema, then merges, deduplicates, and ranks the results"
signals: ["Users search for messages without knowing which platform holds them", "A platform has no connector, so you write an adapter with search support for it", "Cross-platform audit or compliance searches, where you want a merge that you can reproduce"]
anti_signals: ["All communication is on one platform", "Privacy rules do not allow aggregating data across platforms", "Your platforms have connectors in claude.ai, and Enterprise Search (Team and Enterprise plans) can search them for you"]
updated_at: '2026-12-16'
last_reviewed: '2026-12-15'
review_verdict: 'changed'
---

## Problem

Users communicate across multiple platforms (email, Slack, iMessage, and so on) and need to search for information that might exist in any of them. Searching each platform manually is slow and error-prone. An agent tasked with "find what X said about Y" must know which platform to check—or check all of them.

## Solution

Create a unified search interface that queries all communication platforms in parallel and aggregates results into a single, consistent format. Also known academically as **Federated Search** or **Mediator-Based Integration**.

```mermaid
graph TD
    A["User Query: find messages about project deadline"] --> B[Aggregator Agent]
    B --> C[iMessage Search]
    B --> D[Slack Search]
    B --> E[Email Search]
    B --> F[Other Platforms...]
    C --> G[Result Collector]
    D --> G
    E --> G
    F --> G
    G --> H[Unified Results Table]
```

**Key components:**

1. **Platform Adapters**: Each platform has a CLI/API wrapper with consistent interface
2. **Parallel Dispatcher**: Spawns searches concurrently (sub-agent pattern or background jobs)
3. **Result Normalizer**: Converts platform-specific formats to unified schema
4. **Aggregator**: Combines, deduplicates, and ranks results

```bash
# Example: Unified search skill implementation
search_all() {
    query="$1"

    # Spawn parallel searches
    messages search "$query" > /tmp/messages.json &
    slack-messages search "$query" > /tmp/slack.json &
    fastmail.sh search "$query" > /tmp/fastmail.json &
    gmail.sh search "$query" > /tmp/gmail.json &

    wait  # All complete

    # Aggregate and normalize
    aggregate_results /tmp/*.json
}
```

**Architectural variants:**

- **Adapter Pattern**: Platform abstraction layer with unified API (single codebase, easy platform addition)
- **Gateway/Bridge Pattern**: Bidirectional message synchronization between platforms
- **Unified Inbox Pattern**: Customer-centric aggregation for support/engagement workflows
- **Event-Driven Architecture**: Async message brokering for scalability

## How to use it

**Currency (December 2026):** The adapters are now connectors of the platform. The Model Context Protocol (MCP) server of Slack is a plugin of Claude Code with a tool to search messages and files, and the Gmail connector of Claude searches emails. The connectors of claude.ai are available in Claude Code automatically when you sign in with a claude.ai account. Enterprise Search (Team and Enterprise plans) makes Claude search across the connected tools and synthesize a unified response, so the model does the merge. This review recommends a custom aggregator only for a platform without a connector, such as Apple Messages, and for a merge that an audit must reproduce. Sources: [Connect Claude Code to tools via MCP](https://code.claude.com/docs/en/mcp) (modified 2026-12-14); [Overview | Slack Developer Docs guide](https://docs.slack.dev/ai/slack-mcp-server/) (date not shown); [Connect to Claude | Slack Developer Docs guide](https://docs.slack.dev/ai/slack-mcp-server/connect-to-claude) (date not shown); [Use Google Workspace connectors | Claude Help Center](https://support.claude.com/en/articles/10166901-use-google-workspace-connectors) (date not shown); [Enterprise search · Claude 101 · Claude Academy](https://academy.claude.com/courses/claude-101/enterprise-search) (date not shown).

**When to apply:**

- User asks "where did someone mention X"
- User needs to find a conversation but doesn't remember the platform
- Cross-platform audit or compliance searches
- Building unified inbox or communication hub features

**Implementation steps:**

1. Use a connector or an MCP server for each platform that has one, such as the Slack MCP server and the Gmail connector in Claude Code. Write a CLI wrapper with JSON output only for a platform without a connector.
2. Define a common schema: `{platform, sender, timestamp, content, url}`
3. Build parallel dispatch mechanism (bash background jobs, sub-agents, or async)
4. Implement result ranking (by recency, relevance, or platform priority)
5. Present in unified table format with platform badges

**Skill definition example:**

```markdown
## Unified Communication Search

**Proactive triggers:** "search everywhere", "find across all", "where did someone say"

Searches in parallel:

- Apple Messages
- Slack
- Fastmail
- Gmail

Results presented in unified table, grouped by platform.
```

## Trade-offs

**Pros:**

- Single query searches all platforms—no context switching
- Parallel execution minimizes latency (total time ≈ slowest platform)
- Unified format makes comparison and filtering easy
- Extensible: add new platforms without changing interface
- Reduces "which platform was that on?" friction

**Cons:**

- Requires maintaining adapters for each platform
- Rate limits may apply across platforms simultaneously
- Result ranking across platforms is subjective (is a Slack message more relevant than an email?)
- Privacy/security: aggregating data across platforms increases exposure
- Some platforms have poor search APIs (result quality varies)

## References

* [Sub-Agent Spawning](sub-agent-spawning.md) pattern for parallel execution
* [LLM Map-Reduce Pattern](llm-map-reduce-pattern.md) for result aggregation
* **Academic**: Shokouhi, M., & Si, L. (2011). *Federated Search*. Foundations and Trends in Information Retrieval 5(1), 1-102 - the standard survey of federated search; the earlier "Callan (2020)" citation in this file could not be found in any index and has been removed
* Practitioner-contributed: the aggregation design and the `/search-all` skill example come from the author's personal Claude Code skill setup; Anthropic documents no such built-in skill, and the source repository below is the CLI the skill runs in, not a description of this pattern

- Primary source: https://github.com/anthropics/claude-code
