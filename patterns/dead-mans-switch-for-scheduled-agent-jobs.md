---
title: Dead-Man's Switch for Scheduled Agent Jobs
status: emerging
authors: ["James Ross (@jimy-r)"]
based_on: ["Healthchecks.io-style cron monitoring (inverted to success-sentinel checking)"]
category: "Reliability & Eval"
source: "https://github.com/jimy-r/agent-workspace-architecture/blob/main/PATTERNS.md"
tags: [scheduled-agents, silent-failure, watchdog, observability, automation]
summary: "Each scheduled job writes a success sentinel to its log, and a separate checker files a task when the sentinel is missing or stale"
signals: ["Two or more scheduled agent jobs run unattended", "Jobs can fail silently from expired tokens, scheduler errors, or permission changes", "Durable per-run logs exist"]
anti_signals: ["Jobs run but produce wrong output, which a sentinel does not detect", "Only on-demand jobs with no regular cadence"]
last_updated: "2026-06-10"
updated_at: "2026-12-15"
last_reviewed: "2026-12-15"
review_verdict: "changed"
---

## Problem

An agent workspace accumulates scheduled jobs: a morning digest, a background task manager, a weekly self-audit, a memory consolidation pass. These fail silently. A scheduler misconfiguration, an expired OAuth token, or a permission regression doesn't throw an error anywhere a human looks — the job's logs simply stop appearing. Nothing watches for absence, so a broken daily job can stay broken for weeks before anyone notices the output is missing.

## Solution

Invert the monitoring direction: alert on missing success instead of on errors.

- Every scheduled job writes an explicit success sentinel (for example `MORNING_BRIEF_OK`) into its per-run log as its final act.
- A freshness checker knows each tracked task, its cadence, and its staleness window. It scans the most recent log per task: sentinel present and recent means FRESH; missing, stale, or sentinel-less files a finding.
- Findings land in the agent's own task queue — the place the operator already reads — not a separate dashboard nobody opens.
- A per-task `manual` flag exempts on-demand jobs from staleness, so the watchdog doesn't cry wolf on tasks that legitimately run irregularly.
- The checker runs from a different cadence than the jobs it watches. In the source workspace, a daily task of the operating system runs it.

```pseudo
for task in tracked_tasks:
    log = latest_log(task)
    if task.manual and log is None:        status = MANUAL_OK
    elif log is None or age(log) > task.window: status = STALE
    elif task.sentinel not in log.text:    status = NO_SENTINEL
    else:                                  status = FRESH
    if status not in (FRESH, MANUAL_OK):
        file_finding(task, status)   # lands in the agent's task queue
```

## Evidence

- **Evidence Grade:** `medium`
- **Most Valuable Findings:** caught a multi-day silent failure in production (a permission regression left a daily job running read-only; config looked correct, the missing sentinel proved otherwise). The underlying inversion is long-established for human cron jobs (Healthchecks.io).
- **Unverified / Unclear:** the agent-specific variant is validated in one production workspace; it says nothing about jobs that run but produce wrong output (pair with synthetic canaries for that class).

## How to use it

**Currency (December 2026):** The pattern names no model, and its watchdog does not depend on one. The source changed the checker: it runs daily as a task of the operating system with a `RUNNING` state, and since 2026-09-24 it judges a task with an artifact by what it produces first. The source says that the scheduled-tasks feature of the agent app does not fire on some systems, so the scheduler of the operating system is the durable path. A post of April 2026 describes the silent failure of cron jobs that start agent workflows, and a service sells the same check-in for scheduled agents. The pattern earns its cost when each job writes a sentinel as its last act and a checker outside the job scans for it. Sources: [agent-workspace-architecture/META_ARCHITECTURE.md](https://github.com/jimy-r/agent-workspace-architecture/blob/main/META_ARCHITECTURE.md) (modified 2026-11-01); [Event-Driven Agent Scheduling: Why Cron + REST Calls Fail for Recurring AI Workloads](https://tianpan.co/blog/2026/04/17/event-driven-agent-scheduling-cron-failure-message-queue) (2026-04-17); [CronObserver – Know when your AI agents silently fail](https://cronobserver.com) (date not shown).

Worth adopting once a workspace has two or more scheduled agent jobs. Requirements: durable per-run logs, a success-sentinel convention written into every job's instructions, and a checker that a scheduler runs on its own cadence. In the source workspace, a daily task of the operating system runs the checker. On a system where the scheduled-tasks feature of the agent does not fire on its own, the scheduler of the operating system is the durable host. Tune staleness windows per task — a 2-hourly job and a weekly job need different definitions of "late."

## Trade-offs

- **Pros:** catches the failure class config inspection cannot ("configured" is not "running"); no external service; the sentinel convention costs one line per job.
- **Cons:** per-task configuration to keep current as jobs come and go; a job that runs but produces garbage still passes its sentinel; the checker needs a host cadence of its own.

## References

- [agent-workspace-architecture — PATTERNS.md](https://github.com/jimy-r/agent-workspace-architecture/blob/main/PATTERNS.md) — production implementation this pattern is extracted from (freshness-checker detail in META_ARCHITECTURE.md)
- [Healthchecks.io](https://healthchecks.io/) — the cron-monitoring service that established the missing-success inversion for human jobs
