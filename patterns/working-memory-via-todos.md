---
title: Working Memory via Task Tracking
status: emerging
authors: ["Nikola Balic (@nibzard)"]
based_on: ["Analysis of 88 Claude conversation sessions (author's own analysis, now offline)", "Anthropic context engineering guidance"]
category: Context & Memory
source: "https://www.anthropic.com/engineering/effective-context-engineering-for-ai-agents"
tags: [context, memory, working-memory, state, todo-tracking, dependencies, session-management]
summary: "Keeps an explicit task list with status, blockers, and next steps during the session so agent and user can track progress"
signals: ["A weaker or older model loses track of a multi-step task without a written plan", "An application logs task activity or renders a progress display from the task tool calls", "An unattended agent loop needs a checklist of the task parts that the model updates", "A stronger model repeats checks after an edit, and a plan of open steps lowers the cost"]
anti_signals: ["A newer model in Claude Code, when no application reads the task tool calls", "Simple single-step tasks", "Tasks that finish in seconds or quick questions"]
updated_at: "2026-12-16"
last_reviewed: "2026-12-12"
review_verdict: "scoped"
---

## Problem

During complex multi-step tasks, AI agents lose track of:
- What tasks are pending, in progress, or completed
- Which tasks are blocked by dependencies
- Verification steps that need to run
- Next actions after context switches

This leads to redundant work, forgotten tasks, and confused users.

## Solution

Use session task-tracking tools (in Claude Code: `TaskCreate`, `TaskGet`, `TaskUpdate`, and `TaskList`; earlier versions exposed a single `TodoWrite` tool) to maintain explicit working memory throughout the session. This serves as both agent and user visibility into session state.

**Theoretical foundation:** Externalizes working memory per Baddeley's episodic buffer model and Miller's 7±2 capacity limit—humans struggle to track more than a handful of items internally.

**What to track:**

1. **Task status**: pending, in_progress, completed
2. **Blocking relationships**: What blocks what
3. **Verification steps**: Tests or checks needed
4. **Next actions**: What to do next

**Usage patterns from the author's session analysis** (self-reported; the repository that hosted the analysis is no longer online, so treat the table as anecdotal):

| Project | Task-list uses | Session quality |
|---------|---------------|-----------------|
| nibzard-web | 52 | High (8 positive, 2 corrections) |
| awesome-agentic-patterns | 60 | Medium (1 positive, 5 corrections) |
| marginshot | 36 | No feedback captured |
| 2025-intro-swe | 0 | Simple work, no need |

**Key insights:**

- In that (unverifiable) analysis, task-list use accompanied smoother sessions; this is an observation, not a controlled result
- It serves as working memory for both agent and user
- Helpful for complex multi-step tasks on a model that needs a written plan
- Less critical for simple, straightforward work

**Current tooling note:** since Claude Code v2.1.268 (Agent SDK v0.3.268), newer models track multi-step work without a written todo list, so todo tools are opt-in (`CLAUDE_CODE_ENABLE_TODO_TOOLS=1`), mainly to render progress for the user; the legacy `TodoWrite` tool remains only as a fallback (`CLAUDE_CODE_ENABLE_TASKS=0`). The underlying practice — externalizing task state for long-horizon work — is still recommended in Anthropic's context engineering guidance.

```mermaid
stateDiagram-v2
    [*] --> Pending: Task identified
    Pending --> InProgress: Started
    InProgress --> Completed: Finished
    InProgress --> Blocked: Dependency wait
    Blocked --> InProgress: Dependency resolved
    Completed --> [*]

    note right of Pending
        Create via task tool
        with clear subject
    end note

    note right of InProgress
        Update status to
        track progress
    end note

    note right of Blocked
        Document blocking
        relationships
    end note
```

## How to use it

**Currency (December 2026):** In Claude Code, newer models track multi-step work without a written todo list, and the task tools are on by default only on Opus 4.7, Sonnet 4.6, Haiku 4.5, and earlier models. On a newer model in Claude Code, opt in only when your application reads those tool calls, to log task activity or to render a progress display. For unattended runs, the prompting guide of Claude Opus 5.5 still says to keep the parts of a task in a checklist that the model updates, such as a to-do tool or a file. One study found that a plan scaffold raised the success of weaker models and mainly saved cost for stronger models, with little change in accuracy. That study ran on Nemotron-3 30B, 120B, and 550B, and on Mistral-Medium-3.5-128B. Sources: [Track todos](https://code.claude.com/docs/en/agent-sdk/todo-tracking) (modified 2026-11-16); [Prompting Claude Opus 5.5](https://platform.claude.com/docs/en/build-with-claude/prompt-engineering/prompting-claude-opus-5-5) (date not shown); [An Empirical Study of Harness Design for Coding Agents](https://arxiv.org/abs/2609.20804) (2026-09-17).

**When to use:**

- A weaker model loses track of a multi-step task without a written plan, or a plan of open steps lowers the cost on a stronger model
- Need to track blocked tasks and dependencies
- Want to maintain session state across operations
- Your application logs task activity or renders its own progress display from the task tool calls
- An unattended agent loop needs a checklist of the task parts that the model updates

**Implementation approach:**

1. **Create tasks proactively**: When you identify work, create a task entry
2. **Update status as you go**: Mark tasks in_progress when starting
3. **Maintain single active task**: Exactly ONE task should be in_progress at a time
4. **Document dependencies**: Use `blocks`/`blockedBy` relationships
5. **Mark complete when done**: Only mark tasks completed when truly finished
6. **Keep descriptions clear**: Include enough context for future reference

**Example workflow:**

```
1. User: "Add OAuth login and fix the search bug"
2. Agent creates 2 tasks with the task-tracking tool
3. Agent marks OAuth task in_progress, starts work
4. Agent realizes OAuth needs database schema change
5. Agent blocks OAuth task, creates schema task
6. Agent completes schema, unblocks OAuth
7. Agent completes OAuth, moves to search bug
8. Agent completes search, marks all done
```

**Anti-pattern prevention:**

- Prevents context loss across context window switches
- Prevents redundant work (doing same task twice)
- Prevents forgotten tasks (user asks "what about X?")
- Prevents unclear session state

## Trade-offs

**Pros:**

- Explicit session state for agent and user
- Dependency tracking prevents blocked work
- Progress visibility builds confidence
- Survives context window switches
- Reduces "what about X?" questions from users

**Cons:**

- Overhead for simple tasks
- Requires discipline to maintain
- Can become cluttered if overused
- May feel bureaucratic for quick one-offs

**When NOT to use:**

- Simple, single-step tasks
- Tasks that complete in seconds
- When user just wants quick answers

## References

* [Effective context engineering for AI agents](https://www.anthropic.com/engineering/effective-context-engineering-for-ai-agents) (Anthropic) — recommends agentic memory such as notes and todo lists for long-horizon tasks, including Claude Code's to-do list
* [Track todos - Claude Code Docs](https://code.claude.com/docs/en/agent-sdk/todo-tracking) — current behavior: task-tracking tools by model, opt-in flags, and the `TodoWrite` legacy fallback (replaces the dead `docs.anthropic.com` task-lists page)
* Original evidence base: the author's 88-session Claude analysis (`github.com/nibzard/SKILLS-AGENTIC-LESSONS`) is no longer available (HTTP 404), so the usage table above cannot be independently verified
* Related patterns: [Proactive Agent State Externalization](proactive-agent-state-externalization.md), [Filesystem-Based Agent State](filesystem-based-agent-state.md)
* Baddeley, A. (2000). "The Episodic Buffer: A New Component of Working Memory?" *Trends in Cognitive Sciences*, 4(11), 417-423.
* Miller, G. A. (1956). "The Magical Number Seven, Plus or Minus Two." *Psychological Review*, 63(2), 81-97.
