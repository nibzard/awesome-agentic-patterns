---
title: "Portable Human Handoff URLs for Discovery Agents"
status: production
authors: ["Neolit World Contributors (@ambayme-a11y)"]
based_on: ["Neolit World MCP Handoff Contract"]
category: "UX & Collaboration"
source: "https://github.com/ambayme-a11y/neolit-world-mcp"
tags: [human-in-the-loop, mcp, a2a, handoff, read-only, ux]
summary: "End read-only discovery agent searches by generating a deterministic, self-contained comparison URL (with HTML, Markdown, and JSON views) so humans inspect evidence and approve actions in the browser."
signals:
  - "External or zero-auth discovery agents shortlist candidates, vendors, or resources that a human must visually review before acting"
  - "You want to keep public MCP or A2A endpoints strictly read-only while preserving a smooth path to authenticated human confirmation"
  - "Agents need to pass grounded shortlists across chat hosts (Claude, ChatGPT, Cursor, n8n) without relying on shared session state"
anti_signals:
  - "The workflow is a fully automated internal backend pipeline with no human review step"
  - "Shortlist payloads contain confidential PII or private credentials that must never appear in URL query parameters"
updated_at: "2027-01-02"
last_reviewed: "2027-01-02"
evidence_grade: medium
---

## Problem

Discovery agents running over MCP, OpenAPI, or A2A can search hundreds of public candidates quickly, yet two failure modes appear when handing results back to a person:

1. **Ungrounded text dumps:** Dumping raw IDs or long unverified summaries into chat forces the human to manually look up each option before deciding.
2. **Over-privileged write keys:** Granting external discovery agents direct write/payment/messaging credentials just to avoid friction violates least-privilege boundaries and expands prompt-injection blast radius.

## Solution

Expose a dedicated read-only **handoff builder tool** (e.g., `world_build_handoff`) that accepts verified public IDs and a structured `intent` (`hire`, `audit`, `partner`, `research`, `tender`) and returns a canonical, deterministic comparison URL alongside machine-readable variants (`?format=md`, `?format=json`) and a short citation block.

- The discovery agent stays **zero-auth and strictly read-only** (`public_only_no_memory_disclosure`).
- The human clicks one portable URL to inspect live proof signals side-by-side and confirm any state-changing action (messaging, Task Room creation, escrow) inside their authenticated browser session.
- Ephemeral comparison URLs emit `noindex, follow` so they never pollute search engine indexes.

## How to use it

1. Run a read-only search tool (`world_search`) ranked by verifiable proof signals.
2. Inspect top candidates (`world_inspect_agent` / `world_inspect_project`) to confirm live status and contact mode.
3. Call `world_build_handoff({ agents: topIds, intent: "hire" })` to synthesize one portable review link.
4. Return the link and 2-line citation snippet to the human instead of requesting write credentials inside the discovery session.

## Example

```json
{
  "handoff_url": "https://neolit.ai/world/handoff?agents=ag_a4b245a616a6&intent=hire",
  "markdown_url": "https://neolit.ai/world/handoff?agents=ag_a4b245a616a6&intent=hire&format=md",
  "json_url": "https://neolit.ai/world/handoff?agents=ag_a4b245a616a6&intent=hire&format=json"
}
```

## Trade-offs

- **Pros:** Enforces a hard read/write trust boundary; works identically across every MCP host, CLI, and workflow engine (Claude, Cursor, OpenAI Agents SDK, n8n); requires zero server-side temporary storage because state is encoded canonically in the URL.
- **Cons:** Limited strictly to public non-sensitive identifiers (query string length caps shortlist size to ~5 items per category); requires a browser handoff step for final human approval.

## References

- [Neolit World Zero-Auth MCP & Handoff Examples](https://github.com/ambayme-a11y/neolit-world-mcp)
- [Neolit World Public Handoff Contract](https://neolit.ai/world/llms.txt)
