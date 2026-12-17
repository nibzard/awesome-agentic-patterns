---
title: Background Agent with CI Feedback
status: production
authors:
  - Nikola Balic (@nibzard)
based_on:
  - Quinn Slack
category: Feedback Loops
source: 'https://ampcode.com/docs/orbs'
tags:
  - asynchronous
  - ci
  - feedback
slug: background-agent-ci
id: background-agent-with-ci-feedback
summary: "Runs the agent in the background on its own branch and uses CI results as feedback to patch failures until green or blocked"
signals: ["Long-running refactors or dependency upgrades", "Developers wait and poll for CI results", "CI gives objective pass or fail signals"]
anti_signals: ["No reliable CI suite exists", "Task needs frequent human decisions during the work"]
related: ["custom-sandboxed-background-agent", "stop-hook-auto-continue-pattern", "seamless-background-to-foreground-handoff", "agent-sdk-for-programmatic-control", "factory-over-assistant"]
updated_at: '2026-12-16'
last_reviewed: '2026-12-11'
review_verdict: 'changed'
---

## Problem

Long-running refactors and flaky-fix cycles force developers into synchronous supervision. When the agent must wait on tests, build jobs, and deployment checks, human attention gets wasted on polling instead of decision-making. This bottleneck is worse in distributed teams where CI feedback arrives minutes later and context-switch cost is high.

## Solution

Run the agent asynchronously in the background with CI as the objective feedback channel. The agent pushes a branch, waits for CI results, patches failures, and repeats until policy-defined stopping conditions are met. Users are only pulled back in for approvals, ambiguous failures, or final review.

Production implementations include GitHub Agentic Workflows, Cursor Cloud Agents (formerly Background Agents), and OpenHands. On the Amp side this shows up as Orbs: cloud machines per thread that keep working after you disconnect ([Amp Orbs docs](https://ampcode.com/docs/orbs)). This pattern is about running the whole retry loop unattended in the background, not about designing the agent and repo so CI output is usable feedback.

Key mechanics:
- Branch-per-task isolation (often via cloud-based execution or git worktrees).
- CI log ingestion into structured failure signals.
- Partial feedback: start patching from early failure subsets before the full suite finishes.
- Retry budget and stop rules to avoid infinite churn.
- Notification on terminal states (`green`, `blocked`, `needs-human`).

## Example (flow)

```mermaid
sequenceDiagram
  Dev->>Agent: "Upgrade to React 19"
  Agent->>Git: push branch react19-upgrade
  Agent-->>CI: trigger tests
  CI-->>Agent: 12 failures
  Agent->>Files: patch imports
  Agent-->>CI: re-run
  CI-->>Agent: ✅ all green
  Agent-->>Dev: PR ready
```

## How to use it

**Currency (December 2026):** The pattern holds, and its trigger is now a feature of the platforms. GitHub Agentic Workflows runs the agent inside GitHub Actions for tasks that include CI failure analysis, with read-only permissions by default. Cursor Automations starts when a GitHub check completes, and an Amp automation wakes the agent on deliveries such as GitHub CI results. Keep the human review of the outputs that the agent produces. The sources name no model version. Sources: [GitHub Agentic Workflows is now in public preview](https://github.blog/changelog/2026-06-11-github-agentic-workflows-is-now-in-public-preview) (2026-06-11); [Automations](https://cursor.com/docs/automations) (modified 2026-12-09); [Automations & Webhooks](https://ampcode.com/docs/orbs/automations) (date not shown); [GitHub Agentic Workflows](https://docs.github.com/en/copilot/concepts/agent-capabilities/agent-powered-workflows-and-operations/about-github-agentic-workflows) (date not shown).

- Start with deterministic tasks: dependency upgrades, lint migrations, flaky test triage.
- Use the CI trigger of your platform when it has one. Cursor Automations starts when a GitHub check completes, and a workflow of GitHub Agentic Workflows can start after a failed workflow run.
- Define retry budgets (`max_attempts`, `max_runtime`) and escalation triggers.
- Use safe defaults: read-only permissions where possible, draft PRs for AI-generated changes.
- Keep artifact links in notifications so humans can review failures quickly.
- Gate merge on CI plus at least one human approval for high-risk repos.
- Consider durable execution mechanisms (Temporal, LangGraph) for long-running tasks.

## Trade-offs

* **Pros:** Better developer focus, lower waiting time, and tighter CI-driven iteration loops.
* **Cons:** Requires reliable task lifecycle management, failure triage logic, and notification discipline.

## References

* [Raising An Agent - Episode 6 (May 2025)](https://ampcode.com/podcast/episode-6) - Background agents use existing CI as the feedback loop.
* [GitHub Agentic Workflows public preview (June 2026)](https://github.blog/changelog/2026-06-11-github-agentic-workflows-is-now-in-public-preview) - Agents run within GitHub Actions with safety controls, automating tasks such as issue triage and CI failure analysis. Technical preview announced [February 2026](https://github.blog/changelog/2026-02-13-github-agentic-workflows-are-now-in-technical-preview).
* [Amp Orbs](https://ampcode.com/docs/orbs) - Background execution model: one cloud machine per thread that keeps working after you disconnect.
* OpenHands - Open-source agent platform with background/cloud execution support.

[Source](https://ampcode.com/docs/orbs)
