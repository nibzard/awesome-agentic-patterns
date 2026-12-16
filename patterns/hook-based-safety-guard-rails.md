---
title: "Hook-Based Safety Guard Rails for Autonomous Code Agents"
status: foundational
authors: ["yurukusa (@yurukusa)"]
based_on: ["Claude Code Hooks (Anthropic)", "claude-code-ops-starter (https://github.com/yurukusa/claude-code-ops-starter)"]
category: "Security & Safety"
source: "https://code.claude.com/docs/en/hooks"
tags: [hooks, guard-rails, safety, autonomous-operation, destructive-command-blocking, context-monitoring, pre-tool-use, post-tool-use]
summary: "Runs small shell scripts on PreToolUse and PostToolUse hooks to block destructive commands, lint edits, and warn on context use outside the agent's reasoning"
signals: ["Code agents run unattended with shell and file write access", "A destructive command or a syntax error must stop the agent before the next step", "The agent framework supports pre- and post-tool-use hooks", "The rule is fixed, so a script can check it without a judgment of a model"]
anti_signals: ["The framework has no hook events", "You need complete protection, because pattern matching misses creative commands: add the sandbox and deny rules", "You want only a context monitor: on current Claude models, running out of context is rare"]
related: ["policy-gated-tool-proxy", "deterministic-threat-rule-scanning", "intelligent-bash-tool-execution", "sandboxed-tool-authorization", "egress-lockdown-no-exfiltration-channel"]
updated_at: "2026-12-16"
last_reviewed: "2026-12-10"
review_verdict: "scoped"
---

## Problem

Autonomous code agents running unattended can execute destructive commands (`rm -rf`, `git reset --hard`), exhaust their context window without saving state, leak secrets via `git push`, or silently produce syntax errors that cascade into later failures.

These failures share a pattern: the agent took an action that a simple automated check would have caught. The agent itself can't reliably self-police because it operates within the same context that produces the mistakes.

## Solution

Use the agent framework's hook system (PreToolUse / PostToolUse events) to inject safety checks that run outside the agent's reasoning loop. Each hook is a small shell script that inspects tool inputs or outputs and either warns, blocks, or logs.

**Four guard rails that cover the most common failure modes:**

1. **Dangerous command blocker** (PreToolUse: Bash) — Pattern-matches commands for `rm -rf`, `git reset --hard`, `DROP TABLE`, and so on. Blocks or warns before execution.

2. **Syntax checker** (PostToolUse: Edit/Write) — After every file edit, runs the appropriate linter (`python -m py_compile`, `bash -n`, `jq empty`). Catches errors immediately instead of 50 tool calls later.

3. **Context window monitor** (PostToolUse: all) — Counts tool calls as a proxy for context consumption. Issues graduated warnings (soft → hard → critical) and auto-generates a checkpoint file when context is dangerously low.

4. **Autonomous decision enforcer** (PreToolUse: AskUserQuestion) — Blocks the agent from asking "should I continue?" during unattended sessions. Forces the agent to decide and log uncertainty instead.

```bash
# Example: dangerous command blocker (simplified)
#!/bin/bash
INPUT="$(cat)"
CMD="$(echo "$INPUT" | jq -r '.tool_input.command // empty')"

if echo "$CMD" | grep -qE 'rm\s+-rf|git\s+reset\s+--hard|git\s+clean\s+-fd'; then
  echo "BLOCKED: Destructive command detected: $(echo "$CMD" | head -c 100)"
  exit 2  # 2 = block the tool call
fi
exit 0  # 0 = allow
```

## Evidence

- **Evidence Grade:** `high`
- **Academic Validation:** External governance layers are necessary — OpenAgentSafety (2025) measures unsafe behavior on 51.2% of safety-vulnerable tasks with Claude-Sonnet-3.7, rising to 72.7% with o3-mini
- **Runtime Governance:** MI9 framework (2025) validates that rule-based, telemetry-driven safety logic operating outside the agent's context can effectively constrain behavior
- **Pre-Execution Validation:** CaMeL demonstrates that defeating prompt injections by design, with formally analyzed information flow around untrusted data, outperforms prompt-level defenses (Debenedetti et al., 2025)

## How to use it

**Currency (December 2026):** Hooks still earn their cost for a fixed rule, and the documentation of Claude Code recommends a command, HTTP, or Model Context Protocol (MCP) tool hook for real enforcement. The pattern is valid under two conditions. The handler is deterministic, because "A prompt or agent hook asks another model to decide, so it isn't deterministic either". And the hook stands next to the sandbox and the deny rules, because command hooks run outside the sandbox "with your full user permissions". A `PostToolUse` hook still cannot block after the tool ran, and the context monitor has little value, because "Running out of context is rarely the problem anymore." Sources: [Best practices for Claude Code](https://code.claude.com/docs/en/best-practices) (modified 2026-12-10); [Hooks reference](https://code.claude.com/docs/en/hooks) (modified 2026-12-10); [Configure the sandboxed Bash tool](https://code.claude.com/docs/en/sandboxing) (modified 2026-12-10); [Configure permissions](https://code.claude.com/docs/en/permissions) (modified 2026-12-10).

- Register hooks in the agent's settings file (for example, `settings.json` for Claude Code).
- Each hook is a standalone shell script — no dependencies on the agent's internal state.
- PreToolUse hooks receive the tool name and input as JSON on stdin. Return exit code 2 to block.
- PostToolUse hooks receive the tool name, input, and output. Return exit code 0 (hooks can only warn, not block after execution).
- Shell scripts are the simplest handler, not the only one: Claude Code hooks also support HTTP endpoints, MCP tool calls, single-turn model prompts, and experimental subagent handlers, across 30+ events (PreCompact, SubagentStop, PermissionRequest, and others) beyond the tool-use pair shown here.
- Start with the dangerous command blocker (highest impact, lowest effort).

## Trade-offs

- **Pros:**
  - Runs outside the agent's reasoning — a command hook does not depend on what the model remembers or decides
  - Language-agnostic (shell scripts work with any agent framework that supports hooks)
  - Each hook is independently deployable — add one at a time
  - Zero performance overhead for the agent (hooks run in milliseconds)

- **Cons/Considerations:**
  - Pattern matching is inherently incomplete — creative destructive commands may slip through
  - Context monitoring via tool-call counting is a proxy, not exact measurement
  - Hooks can't prevent the agent from reasoning about dangerous actions, only from executing them
  - Requires the agent framework to support PreToolUse/PostToolUse events

## References

- [Claude Code Hooks documentation](https://code.claude.com/docs/en/hooks) — Official hook system for Claude Code: five handler types (command, HTTP, MCP tool, prompt, agent) and 30+ hook events
- [claude-code-ops-starter](https://github.com/yurukusa/claude-code-ops-starter) — Open-source repository (MIT license) that holds the four hooks of this pattern among its 16 hooks, with a risk-score scan script. The readme also offers a paid "Ops Kit" with the same hooks pre-configured
- [MI9: Runtime Governance Framework](https://arxiv.org/html/2508.03858v3) (2025) — Validating external governance layers for agentic AI
- [OpenAgentSafety](https://arxiv.org/abs/2507.06134) (2025) — Measures unsafe behavior on 51.2% (Claude-Sonnet-3.7) to 72.7% (o3-mini) of safety-vulnerable tasks
- [CaMeL: Defeating Prompt Injections by Design](https://arxiv.org/abs/2503.18813) (Debenedetti et al., 2025) — System-design defenses with formally analyzed information flow
- [Design Patterns for Securing LLM Agents against Prompt Injections](https://arxiv.org/abs/2506.08837) (Beurer-Kellner et al., 2025) — A catalogue of architectural security patterns for agents
