---
title: Harness Problem Report Tool
status: proposed
authors: ["Nikola Balic (@nibzard)"]
based_on: ["Lance Martin (Anthropic)", "Anthropic claude-api skill"]
category: Reliability & Eval
source: "https://claude.dev/blog/unhobbling-agent-harnesses/"
tags: [unattended-agents, harness, environment-problems, reporting, observability, batch-jobs, tool-design]
summary: "Gives an unattended agent one tool to report a broken task or environment, and returns a fixed acknowledgment that says the report was recorded and that nobody will answer during the run"
signals: ["Agents run unattended, in batch jobs, evaluations, or background runs", "The harness learns about a broken environment only when a run fails", "A tool fails without an error, or a file or a credential is missing"]
anti_signals: ["A person is present and answers the agent during the run", "Nobody reads the place where the reports go", "The task has one step, and a failure shows in its result"]
evidence_grade: low
evidence_snapshot: "One vendor recommends the tool and states its contract; no measured result and no independent implementation are documented"
related: ["denial-tracking-permission-escalation", "agent-circuit-breaker", "dead-mans-switch-for-scheduled-agent-jobs", "human-in-loop-approval-framework", "llm-observability"]
updated_at: "2026-12-10"
last_reviewed: "2026-12-15"
review_verdict: "confirmed"
---

## Problem

An unattended run has nobody to ask. Batch jobs, evaluations, and background agents start, work, and end without a person.

When a part of the task or of the environment is broken, the agent has no way to say so. Anthropic names three examples: a missing file, a credential that does not work, and a tool that fails without an error. The agent can then retry the same call and spend the run on it. It can work around the problem and return a result that looks complete. Or it can stop with a failure that does not name the cause.

The harness sees an exit code and a transcript. A check that counts failures cannot catch a tool that fails without an error, because there is no error to count. [Denial Tracking & Permission Escalation](denial-tracking-permission-escalation.md) and [Agent Circuit Breaker](agent-circuit-breaker.md) detect a blocker from the outside, through denials and failure rates. The report tool adds a signal from the inside.

## Solution

Give the agent one tool to call when the task or the environment looks broken. The tool has four parts:

1. **A description that sets the scope.** It says when to call the tool. It tells the agent to name what is broken. It forbids secret values and file contents.
2. **A route to a person.** The harness sends each report to a place where a person already reads, and it groups duplicates.
3. **A fixed acknowledgment.** The tool returns the same text every time. The text says that the report was recorded and that nobody will answer during the run.
4. **A kept record.** The report stays with the data of the run, so that a later audit can use it.

```text
report_problem
  Call this tool when the task or the environment looks broken: a file that
  the task needs is missing, a credential does not work, or a tool fails
  without an error. Name what is broken. Never include a secret value or
  file contents.
  Returns: "Report recorded. Nobody will answer during this run."
```

```pseudo
def report_problem(kind, what):
    reports.append({run: RUN_ID, kind, what, at: now()})
    return "Report recorded. Nobody will answer during this run."

# After the runs: one line per problem, with the number of reports.
group_reports(reports, by=(kind, what))
```

```mermaid
sequenceDiagram
    participant A as Agent
    participant T as report_problem
    participant R as Report store
    participant P as Person
    A->>T: report_problem("missing_file", "data/train.jsonl")
    T->>R: Append the report
    T-->>A: "Report recorded. Nobody will answer during this run."
    A->>A: Continue, or stop with the report as the reason
    R->>P: Grouped reports, where a person already reads
```

## Evidence

- **Evidence Grade:** `low`
- **Most Valuable Findings:**
  - Anthropic recommends the tool for unattended runs. The reports "can reveal harness problems you might otherwise miss".
  - The harness audit of the `claude-api` skill suggests the tool for each unattended harness that does not have it, and it states the scope, the route, and the fixed acknowledgment.
  - An audit uses the kept reports. The article says: "If your project keeps the reports, the audit uses them as evidence."
- **Unverified / Unclear:** No measured result is published for the tool. The rate of false reports and the cost of the calls are not published.

## How to use it

- **Add the tool to each unattended harness.** Batch jobs, evaluations, and background agents gain a channel that they lack. Leave it out where a person answers, because a question to that person carries more.
- **Write the description with its limits.** Name the kinds of problem to report. Forbid secret values and file contents in the report.
- **Route each report to a place that a person already reads.** Group duplicates, so that one missing file in 1,000 runs shows as one line with a count.
- **Return the same acknowledgment every time.** Do not return a reply that reads like a person. The Opus 5.5 prompting guide describes an agent that "stops to wait for an answer the user was not going to give".
- **State what happens after a report.** The system prompt says whether the agent continues with the work that does not depend on the problem, or stops and names the report as the reason.
- **Filter the reports before they leave the environment.** The description forbids secrets. A filter on the harness side catches a secret that the agent sends by mistake.
- **Keep the reports with the run data.** A harness audit reads them as evidence.

## Trade-offs

- **Pros:** A broken environment becomes visible from the side that found it. Problems that produce no error reach a person. Many runs turn into one short list. The reports are evidence for the next audit.
- **Cons:** The model decides when to call the tool, so it can report too little or too much. Each report costs one tool call. A report can hold internal names, so the route needs the same access control as the run logs.

### Failure modes

- **Reports that nobody reads.** Symptom: the tool is called, and nothing changes. Cause: the reports go to a store that no person reads. Guard: send them where the team already reads messages, and group duplicates.
- **An agent that waits.** Symptom: the run stops after the report. Cause: the acknowledgment reads like a person who will answer. Guard: return one fixed text that says that nobody will answer during the run.
- **A leaked secret.** Symptom: a token or the content of a file appears in the report store. Cause: the agent copied it into the report. Guard: the description forbids it, and the harness filters each report before it leaves the environment.
- **A report storm.** Symptom: dozens of reports for one problem. Cause: the agent reports at each step. Guard: accept one report per problem and per run, and group the rest.

## References

- Lance Martin (Anthropic), [Unhobbling agent harnesses](https://claude.dev/blog/unhobbling-agent-harnesses/) (December 8, 2026) - the paragraph on unattended runs that recommends the tool
- Anthropic, `claude-api` skill, [harness audit guide](https://github.com/anthropics/skills/blob/main/skills/claude-api/shared/harness-audit.md) - the section on a way for the agent to report a broken task or environment, which states the contract of the tool
- Anthropic, [Prompting Claude Opus 5.5: Unattended agentic runs](https://platform.claude.com/docs/en/build-with-claude/prompt-engineering/prompting-claude-opus-5-5#unattended-agentic-runs) - an unattended agent can stop to wait for an answer that will not come
- Related patterns: [Denial Tracking & Permission Escalation](denial-tracking-permission-escalation.md) and [Agent Circuit Breaker](agent-circuit-breaker.md) count a blocker from the harness side. [Dead-Man's Switch for Scheduled Agent Jobs](dead-mans-switch-for-scheduled-agent-jobs.md) reports that a job did not succeed, from the absence of a sentinel. This pattern adds the cause, from the agent. [Human-in-the-Loop Approval Framework](human-in-loop-approval-framework.md) has a person who answers. [LLM Observability](llm-observability.md) records traces from the outside. This pattern is the report from the agent, for runs where nobody answers.
