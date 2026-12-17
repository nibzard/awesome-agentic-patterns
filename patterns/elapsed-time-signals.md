---
title: Elapsed-Time Signals
status: proposed
authors: ["Nikola Balic (@nibzard)"]
based_on: ["Lance Martin (Anthropic)", "Anthropic Claude Opus 5.5 prompting guide"]
category: Orchestration & Control
source: "https://platform.claude.com/docs/en/build-with-claude/prompt-engineering/prompting-claude-opus-5-5#time-signals-for-multiagent-harnesses"
tags: [time-awareness, time-budget, pacing, sub-agents, parallelism, unattended-agents, harness]
summary: "Shows the agent its elapsed time against a time budget in each message that the harness sends, so that the agent paces its work and keeps more sub-agents working in parallel"
signals: ["A run has a timeout, but the agent cannot see how long it has worked", "A lead agent could run more sub-agents in parallel", "The agent starts work that it cannot finish in time, or it stops while it still has time"]
anti_signals: ["The task takes one short turn", "No time limit exists and latency does not matter", "The harness cannot add a line to the messages that it sends to the model"]
evidence_grade: low
evidence_snapshot: "One vendor documents the mechanism and reports that small agent teams finish sooner with comparable answer quality; no figure is published and no independent replication is documented"
related: ["context-window-auto-compaction", "sub-agent-spawning", "progressive-autonomy-with-model-evolution"]
updated_at: "2026-12-16"
last_reviewed: "2026-12-15"
review_verdict: "confirmed"
---

## Problem

An agent cannot see time pass. A tool call can take a second or an hour, and the next request looks the same in both cases. A harness that limits a run with a timeout adds a deadline that the agent cannot see.

Two failures follow. The agent starts work that it cannot finish before the timeout. Or it stops while it still has time to check its work. A lead agent also loses speed, because Anthropic uses the same signal to speed up a team through better parallelization.

A prompt does not supply the missing fact. A sentence such as "take your time" states an attitude, not the seconds that remain. [Context Window Auto-Compaction](context-window-auto-compaction.md) makes the same point for tokens: the budget that the agent sees must be the real one.

## Solution

The harness measures the time and shows it to the model in each request:

1. Record the start time once, when the run starts. Count every agent from that start time.
2. Add one short line at the end of each message that the harness sends to the model. The line gives the elapsed time in seconds and, for a task with a known length, the budget: `elapsed 340s / 1200s`.
3. When you cannot predict a sensible budget, show the elapsed time alone. Add one sentence to the system prompt: "Time matters here: do not spend time that can be avoided, and the earlier a correct result is obtained, the better."
4. Keep the timeout of the harness. The shown budget is advisory, and nothing stops the model at the limit.

The model paces its work to finish inside the budget, and it can finish well before it. With a budget, a lead agent keeps more sub-agents working in parallel.

```pseudo
run_started = now()

def send_to_model(messages, budget_s=None):
    elapsed = int(now() - run_started)
    clock = f"elapsed {elapsed}s / {budget_s}s" if budget_s else f"elapsed {elapsed}s"
    return model(messages_with_harness_line(messages, clock))
```

```mermaid
sequenceDiagram
    participant H as Harness
    participant L as Lead agent
    participant S as Sub-agents
    H->>L: Task, "elapsed 0s / 1200s"
    L->>H: Start 3 sub-agents in parallel
    H->>S: Part of the task, "elapsed 40s / 1200s"
    S-->>H: Results at different times
    H->>L: Each result, "elapsed 340s / 1200s"
    L->>H: Answer, "elapsed 900s / 1200s"
```

## Evidence

- **Evidence Grade:** `low`
- **Most Valuable Findings:**
  - Anthropic reports that Claude Opus 5.5 is "highly responsive to information about elapsed time".
  - In Anthropic's evaluations of small agent teams on research tasks, both signals made teams finish sooner than a single agent without them. Teams with a budget "kept answer quality comparable to the single agent's while finishing considerably sooner".
  - A tighter budget differs from a lower `effort` setting. A lower effort setting reduces the work itself. A budget mostly keeps more agents working in parallel.
- **Unverified / Unclear:** Anthropic publishes no figure. Two preprints of 2026 report related results on other models: timing information from the harness improves the budget adherence of Qwen3.6-27B, and remaining-time updates raise the deal closure of GPT-5.1-chat-latest. No report replicates the result of Anthropic on research teams of agents.

## How to use it

- **Estimate the length of the task.** When you can, give a budget. Set it somewhat above the time that you want spent, then tune it on a sample of your tasks.
- **No estimate.** Show the elapsed time alone, with the system-prompt sentence above. Say also whether the agent should finish quickly or use the time that is available.
- **Show the real limit.** The time that the agent sees is the limit that it should plan around. Keep a separate hard timeout as a backstop, because the model does not stop at the shown budget.
- **Add the line to every request.** The first request has `elapsed 0s`. A request without the line leaves the agent to guess.
- **Write the line as a fact.** In Claude Code, a `PostToolUse` hook can return the line as `additionalContext`, and Claude Code inserts it next to the tool result. A `SubagentStart` hook can add the line at the start of a sub-agent. The hooks reference advises factual text for such context.
- **Check the quality of the answer.** Under time pressure, the model might search and verify a little less.

## Trade-offs

- **Pros:** The work finishes sooner, with an answer of comparable quality. A budget increases parallel work, where a lower effort setting would reduce the work. The cost is one short line per message, with no extra model call.
- **Cons:** The evidence comes from one vendor and has no figure. The harness must change, because the model cannot measure time itself. The budget is advisory, so the hard timeout stays necessary. The model can verify less under time pressure.

### Failure modes

- **A budget that is too tight.** Symptom: the agent finishes early and verifies less. Cause: the model paces its work to the budget. Guard: set the budget above the time that you want, and check the quality on your tasks.
- **Clocks with different start times.** Symptom: sub-agents act as if they have more time than the lead agent has. Cause: each agent counts from its own start. Guard: count every agent from the start time of the run.
- **A shown limit that is not the real one.** Symptom: the agent plans around a number that is false. Cause: the prompt states a budget that differs from the limit of the harness. Guard: take the shown value from the configuration of the harness.
- **A request without the line.** Symptom: the agent guesses the time in that step. Cause: a code path builds a request without the clock. Guard: add the line in the function that builds each request.

## References

- Anthropic, [Prompting Claude Opus 5.5: Time signals for multiagent harnesses](https://platform.claude.com/docs/en/build-with-claude/prompt-engineering/prompting-claude-opus-5-5#time-signals-for-multiagent-harnesses) - the mechanism, the two signals, and the report that teams finish sooner
- Lance Martin (Anthropic), [Unhobbling agent harnesses](https://claude.dev/blog/unhobbling-agent-harnesses/) (December 8, 2026) - the section "No sense of time", and the guidance to show the real time and token limits and to keep hard limits as backstops
- Anthropic, `claude-api` skill, [harness audit guide](https://github.com/anthropics/skills/blob/main/skills/claude-api/shared/harness-audit.md) - show each agent, the lead and every sub-agent, the seconds from one start time
- [Claude Code hooks reference](https://code.claude.com/docs/en/hooks) - `additionalContext` from `PostToolUse` and `SubagentStart` hooks, inserted next to the tool result or before the first prompt
- Related patterns: [Context Window Auto-Compaction](context-window-auto-compaction.md) shows the token budget, which the agent estimates badly. This pattern shows the time, which the agent cannot measure at all. [Sub-Agent Spawning](sub-agent-spawning.md) supplies the parallel work that a budget uses. [Progressive Autonomy with Model Evolution](progressive-autonomy-with-model-evolution.md) is the audit that re-tests the shown values after each model release.
