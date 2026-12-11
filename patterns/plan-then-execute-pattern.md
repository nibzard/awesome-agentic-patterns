---
title: Plan-Then-Execute Pattern
status: production
authors: ["Nikola Balic (@nibzard)"]
based_on: ["Luca Beurer-Kellner et al. (2025)", "He et al. (2025)"]
category: Orchestration & Control
source: "https://arxiv.org/abs/2506.08837"
tags: [planning, control-flow-integrity, prompt-injection]
summary: "Has the LLM fix the full sequence of tool calls before it reads untrusted data, then runs that sequence so tool outputs change only parameters"
signals: ["Tool outputs contain untrusted content that can carry prompt injections", "The set of actions is known up front but parameters vary", "The order or the completeness of the steps matters, or a person must approve the plan before the work starts"]
anti_signals: ["The next action depends on what earlier tool results reveal", "Poisoned output content, such as a bad email body, is the main risk", "A capable model plans the task internally, and no step needs the approval of a person"]
related: ["action-selector-pattern", "code-then-execute-pattern", "dual-llm-pattern", "context-minimization-pattern", "discrete-phase-separation"]
updated_at: "2026-12-10"
last_reviewed: "2026-12-10"
review_verdict: "scoped"
---

## Problem

When planning and execution are interleaved in one loop, untrusted tool outputs can influence which action is selected next. That makes the control flow itself attackable: a malicious intermediate result can redirect the agent into unsafe tools or unauthorized operations.

## Solution

Split reasoning into two phases:

1. **Plan phase** – LLM generates a *fixed* sequence of tool calls **before** it sees any untrusted data.  
2. **Execution phase** – Controller runs that exact sequence. Tool outputs may shape *parameters*, but **cannot change which tools run**.

This separates strategic decisions from data-dependent execution. The planner commits to a bounded action graph up front, and the executor enforces that graph deterministically, which preserves flexibility on arguments while protecting control-flow integrity.

**Benefits**: Fixing the action sequence up front keeps untrusted tool output out of control-flow decisions. He et al. (2025) study plan-then-execute daily-assistant agents empirically (N = 248) across tasks with different risk levels.

```pseudo
plan = LLM.make_plan(prompt)      # frozen list of calls
for call in plan:
    result = tools.run(call)
    stash(result)                 # outputs isolated from planner
```

## How to use it

**Currency (December 2026):** The security form holds: a fixed list of tool calls keeps untrusted tool output out of the control flow, and Microsoft still lists checks of plan flow and verification of risky actions. The workflow form is narrower on current Claude models: Anthropic says to avoid prescribed steps unless their order or completeness matters. Plan mode in Claude Code is a plan that a person approves, not a fixed list of tool calls. Use a reviewed plan when a person must approve the work or when the agent works on a larger task on its own. When tool outputs are untrusted, use the security form with its fixed list of allowed tool calls. Sources: [Unhobbling agent harnesses](https://claude.dev/blog/unhobbling-agent-harnesses/) (2026-12-08); [Choose a permission mode](https://code.claude.com/docs/en/permission-modes) (modified 2026-12-10); [Expanding our long-running agents research preview](https://cursor.com/blog/long-running-agents) (2026-02-12); [Design Patterns for Securing LLM Agents against Prompt Injections](https://arxiv.org/html/2506.08837v3) (2025-06-27); [Defend against indirect prompt injection attacks](https://learn.microsoft.com/en-us/security/zero-trust/sfi/defend-indirect-prompt-injection) (modified 2026-11-04).

Great for email-and-calendar bots, SQL assistants, code-review helpers—any task where the action set is known but parameters vary.

### Claude Code Plan Mode

Claude Code offers the workflow form of this pattern through "plan mode": Claude researches and writes a plan, a person approves the plan, and Claude then runs the normal agent loop. Plan mode does not fix the sequence of tool calls, so it does not give the protection of a fixed list of tool calls against prompt injection in tool outputs:

1. **User shifts to plan mode**: Explicitly request planning (e.g., shift+tab in Claude Code CLI)
2. **Agent generates detailed plan**: Writes a step-by-step plan. Edits through the file tools of Claude are usually blocked until you approve the edit or the plan, but a shell command that runs during planning can change files
3. **Human reviews and approves**: Can modify plan before execution
4. **Execution phase**: Agent follows the approved plan

**Effectiveness:**

- In October 2025, Boris Cherny of Anthropic said in an interview that plan mode "can like two, three X success rates pretty easily if you align on the plan first". The statement names no measurement and no model
- Prevents wasted work from wrong assumptions
- Allows human expertise to guide agent execution

**Dynamic boundary:**

The threshold of what requires planning changes with each model generation:

> "So the boundary of what you need plan mode for got pushed out a little bit. Like before you used to need to plan, now you don't." —Boris Cherny (Anthropic, October 2025)

In the same interview, Cherny said that Claude Code will probably remove plan mode when Claude recognizes by itself that you want a plan first.

### LangGraph Plan-and-Execute

The archived `langchain.experimental.plan_and_execute` package has been superseded by LangGraph, which implements this pattern with separate planner and executor nodes over a shared state graph. See the [LangGraph plan-and-execute tutorial](https://langchain-ai.github.io/langgraph/tutorials/plan-and-execute/plan-and-execute/).

## Trade-offs

* **Pros:** Strong control-flow integrity; moderate flexibility.
* **Cons:** Content of outputs can still be poisoned (e.g., bad email body).

## References

* Beurer-Kellner et al. (2025), §3.1 (2) Plan-Then-Execute.
* He et al. (2025), "Plan-Then-Execute: An Empirical Study of User Trust and Team Performance When Using LLM Agents As A Daily Assistant" – https://arxiv.org/abs/2502.01390
* LangGraph plan-and-execute tutorial: https://langchain-ai.github.io/langgraph/tutorials/plan-and-execute/plan-and-execute/
* Boris Cherny (Anthropic, October 2025): "And so you kind of have to understand the limits and you have to understand where you get in the loop. And so something like plan mode, it can like two, three X success rates pretty easily if you align on the plan first."
* Boris Cherny (Anthropic, October 2025): "So the boundary of what you need plan mode for got pushed out a little bit. Like before you used to need to plan, now you don't."
* [AI & I Podcast: How to Use Claude Code Like the People Who Built It](https://every.to/podcast/transcript-how-to-use-claude-code-like-the-people-who-built-it)
* Related patterns: [Discrete Phase Separation](discrete-phase-separation.md) splits one task into separate research, planning, and implementation conversations with fresh context; this pattern freezes a single plan before untrusted tool output arrives.
