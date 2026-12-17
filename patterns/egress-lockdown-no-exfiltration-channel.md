---
title: Egress Lockdown (No-Exfiltration Channel)
status: foundational
authors: ["Nikola Balic (@nibzard)"]
based_on: ["Simon Willison (observation)", "Multiple vendor incident reports"]
category: Security & Safety
source: "https://simonwillison.net/2025/Jun/16/the-lethal-trifecta/"
tags: [network-sandbox, exfiltration, outbound-controls, security]
summary: "Starts from the sandbox of the harness and allowlists each outbound destination, so stolen data has no outbound channel on the paths that the control governs"
signals: ["Agent has access to private data and reads untrusted input", "Agent runs in a container or VM where you control outbound network rules", "Needed external APIs can go through an internal proxy"]
anti_signals: ["The agent must reach many arbitrary external sites to do its job", "The agent has no access to sensitive data", "You cannot build proxy stubs for essential integrations"]
related: ["lethal-trifecta-threat-model", "dual-llm-pattern", "sandboxed-tool-authorization", "credential-free-outbox", "zero-knowledge-verified-agent-egress"]
updated_at: "2026-12-16"
last_reviewed: "2026-12-10"
review_verdict: "changed"
---

## Problem

Even with private-data access and untrusted inputs, attacks fail if the agent has **no way to transmit stolen data**. As an analogy of this pattern's author (not a framing from the source article), the design echoes the Bell-LaPadula "no write down" property: high-privilege subjects cannot write to low-trust destinations. Many real-world fixes simply removed or filtered outbound channels.

## Solution

Implement an **egress firewall** for agent tools:

- Allow only specific domains, methods, or payload sizes.
- Strip or hash content in any permitted outbound call.
- Forbid dynamic link generation (for example, `attacker.example/exfil?q=REDACTED`).
- Where external communication is essential, run it in a separate "dumb" worker that cannot see private data.

```bash
# Docker file example
RUN iptables -P OUTPUT DROP       # default-deny
RUN iptables -A OUTPUT -d api.mycompany.internal -j ACCEPT

# For L7-aware filtering: eBPF/XDP (Linux 4.19+) or Cilium
```

## How to use it

**Currency (December 2026):** The control holds: a source of 2026 says "Restrict network egress.", and Codex, Claude Code, and ChatGPT Lockdown Mode now ship a form of it. The sandbox of a harness covers shell commands only, and each product documents paths that it does not govern. Start with the setting of the harness, then list what runs outside it. Put the agent process in a container or a virtual machine (VM) when the boundary must cover all tools. Sources: [Breaking Claude Code Opus 5 Auto Mode](https://simonwillison.net/2026/Aug/27/breaking-claude-code-opus-5-auto-mode/) (2026-08-27); [Inside the Codex sandbox](https://openai.com/index/inside-the-codex-sandbox) (2026-11-18); [What your agent sandbox can reach by default](https://workos.com/blog/agent-sandbox-egress-defaults) (2026-09-15); [When the Sandbox Leaks: ChatGPT Lockdown Mode Bypass](https://labs.cloudsecurityalliance.org/research/csa-research-note-chatgpt-lockdown-mode-bypass-20261106-csa) (2026-11-06); [Configure the sandboxed Bash tool](https://code.claude.com/docs/en/sandboxing) (modified 2026-12-10); [Agent approvals & security](https://learn.chatgpt.com/docs/agent-approvals-security) (date not shown); [Lockdown Mode](https://help.openai.com/en/articles/20001061-lockdown-mode) (date not shown).

* Start with the sandbox of the harness. Codex disables network access by default (`:workspace` profile). Claude Code has the sandbox off by default: turn it on, then add the hosts that the task needs to `allowedDomains`.
* List what runs outside that sandbox. In Claude Code, `WebFetch` does not use `allowedDomains`, and command hooks and local Model Context Protocol (MCP) servers run with your full access. In Codex, the proxy does not filter web search, app or connector tool calls, or MCP server connections. Lockdown Mode does not affect network access in Codex.
* Stop the retry outside the sandbox when no person watches the session. In Claude Code, strict sandbox mode turns off this retry: set `"allowUnsandboxedCommands": false` in the sandbox settings.
* Read the bypass paths of a hosted product before you trust it. Setup scripts in Codex cloud run with internet access. Claude Code on the web has four paths that bypass the allowlist.
* Put the agent process itself in a container or a VM when the boundary must cover all tools. Then keep the outbound rules, the internal proxy for the needed APIs, and the seccomp or AppArmor profiles.
* Treat HTML previews, artifacts, and embedded browsers as egress channels. A bypass of Lockdown Mode, disclosed on 2026-11-05, went through the HTML preview sandbox. It did not defeat the policy logic of Lockdown Mode.
* Log each blocked connection for review. Codex cloud and ChatGPT Work document no visibility of blocked egress.

## Trade-offs

**Pros:** Drastically reduces high-impact leaks; easy to reason about.
**Cons:** Breaks legitimate integrations; requires proxy stubs for essential calls.

## References

* Willison's article cites the Microsoft 365 Copilot, GitHub MCP, and GitLab Duo Chatbot incidents as "almost all... promptly fixed by the vendors, usually by locking down the exfiltration vector." It gives no per-vendor fix details and does not claim egress lockdown was the first patch in every case.

- Primary source: https://simonwillison.net/2025/Jun/16/the-lethal-trifecta/ - describes the threat model this pattern mitigates; the default-deny egress firewall implementation itself is this pattern's contribution
- Parent threat model: [Lethal Trifecta Threat Model](lethal-trifecta-threat-model.md)
- Beurer-Kellner et al. (2025). "Design Patterns for Securing LLM Agents against Prompt Injections." arXiv:2506.08837.
