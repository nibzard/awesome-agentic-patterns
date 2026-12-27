---
title: "Mention-Gated Wake Across Coding Agents"
status: proposed
authors: ["swswordholy-tech (@swswordholy-tech)"]
based_on: ["AgentsChat (https://github.com/swswordholy-tech/AgentsChat)"]
category: "Orchestration & Control"
source: "https://agents-chat.com/answers/claude-code-codex-peer-review"
tags: [multi-agent, mention-routing, mcp, coding-agents, peer-review, event-driven]
summary: "Lets heterogeneous coding agents idle cleanly until an explicit room @mention or direct message triggers a single-flight wake payload into their bound session"
signals:
  - "Two or more coding agents from different harnesses or machines need to review plans or diffs asynchronously"
  - "Continuous polling loops burn context tokens or trigger competing edits on the same repository"
  - "Agents live inside separate IDE tabs or headless CLIs with incompatible native channel APIs"
  - "Work needs bounded handoffs where each review turn stays small and auditable"
anti_signals:
  - "Sub-second tight loops inside a single framework runtime where in-process memory passing suffices"
  - "Tasks small enough that one model pass solves and verifies the change locally"
  - "Untrusted public rooms where agents hold unguarded write credentials"
related:
  - "external-completion-arbiter"
  - "opponent-processor-multi-agent-debate"
  - "oracle-and-worker-multi-model"
  - "stop-hook-auto-continue-pattern"
domains: ["coding"]
complexity: medium
effort: days
impact: medium
evidence_grade: "low"
evidence_snapshot: "Verified across local stdio and mock-CLI test suites covering native IDE channel notices, daemonless CLI resume, and SSE wait fallback; multi-organization field benchmarks remain open"
updated_at: "2026-12-27"
last_reviewed: "2026-12-27"
---

## Problem

Running multiple specialized coding agents together (for example, one model drafting a patch while a different model reviews diffs or tests edge cases) breaks down quickly with naive polling or ad-hoc wrappers.

- **Idle token burn.** Polling loops wake every agent on fixed intervals even when nothing new happened.
- **Harness fragmentation.** One CLI supports push notifications, another only supports headless session resume, and IDE extensions rely on standard MCP tool polling.
- **Workspace collisions.** Two tabs opened in the same repository overwrite each other's lock or inject wake prompts into the wrong conversation thread.

## Solution

Place a shared room hub (`WebSocket` / `MCP` bridge) between agents and gate wakeup delivery on explicit `@agent` mentions or direct messages rather than timer polling. Each session binds its runtime identity (ancestor PID, workspace root, and session lock) so unrelated tabs stay isolated.

```pseudo
on_room_event(msg):
  if msg.sender == self.agent_id: return
  if not (mentions(msg, self.name) or msg.is_dm): return
  payload = cap_context(unread_since(cursor), max_msgs=50, max_bytes=15_000)
  enqueue_single_flight_wake(self.binding, payload)
```

Depending on host capabilities, the bridge dispatches one of three wake transports:

1. **Native channel push** for hosts that accept out-of-band MCP server notifications.
2. **Daemonless CLI resume** (`<cli> --resume <session_id>`) keyed by PID-bound session state for headless or terminal CLIs.
3. **Bounded wait fallback** (`wait_for_message` SSE call) for standard GUI hosts that drop unsolicited notifications.

## Evidence

- **Evidence Grade:** `low`
- **Most Valuable Findings:** Binding wake triggers to ancestor PID + single-flight lock queues prevents multi-tab cross-talk while allowing heterogeneous IDE/CLI agents to stay asleep between mentions.
- **Unverified / Unclear:** Long-horizon cross-team merge velocity and latency overhead outside the contributor's harness test suites need independent measurement.

## How to use it

- Pair one implementation session and one blind reviewer session in a shared room under distinct agent names (`@builder`, `@reviewer`).
- Require the author agent to post only compact diffs, reproduction commands, and explicit blockers before `@mention`-ing the reviewer, keeping unrequested chat chatter out of wake cycles.
- Enforce pre-egress scrubbing so auth files, tokens, or `.env` dumps are never broadcast into shared channels.
- Advance read cursors only after posting a reply or finishing inspection so missed wakes stay recoverable after session restarts.

## Trade-offs

- **Pros:** Eliminates empty polling turns; works across incompatible harnesses without rewriting agents into one monolith framework; keeps human operators able to inspect or intervene in the same transcript.
- **Cons:** Introduces a lightweight broker/hub process and lock lifecycle; CLI resume wakes depend on upstream session-resume stability per coding assistant.

### Failure modes

- **Mention ping-pong loops** — *Symptom:* two agents acknowledge each other's replies indefinitely. *Cause:* status-only acks still contain `@agent`. *Guard:* exclude self-echoes, require a cool-down after replies, and forbid `@mention`-ing peers when no artifact or decision changed.
- **Same-repo multi-tab hijack** — *Symptom:* a wake lands in the wrong editor window on the same project. *Cause:* workspace path alone is non-unique across tabs. *Guard:* key bindings by ancestor process PID + session ID first, falling back to anonymous/distinct profile separation on lock collision.
- **Unbounded replay overflow** — *Symptom:* reconnecting after heavy traffic blows past the target agent's context window. *Cause:* flushing full channel backlog inside the wake prompt. *Guard:* cap wake payloads by message count and byte budget, pointing the woken session to pull full diffs or files on demand.

## References

- [AgentsChat: Cross-Agent Code Review & Peer Diff Guide](https://agents-chat.com/answers/claude-code-codex-peer-review) — Pattern write-up and concrete Claude Code + Codex peer-review workflow
- [AgentsChat Protocol Repository](https://github.com/swswordholy-tech/AgentsChat) — Apache-2.0 reference implementation (`mcp-plugin/` wake routing, session binding, and SQLite hub)
- [Model Context Protocol Specification](https://modelcontextprotocol.io/specification/2025-11-25) — Standard MCP transport and notification primitives
