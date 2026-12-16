---
title: Seamless Background-to-Foreground Handoff
status: emerging
authors: ["Nikola Balic (@nibzard)"]
based_on: ["Aman Sanger (Cursor)"]
category: UX & Collaboration
source: "https://www.youtube.com/watch?v=BGgsoIgbT_Y"
tags: [background-agent, human-in-the-loop, task-handoff, interactive-refinement, agent-collaboration, developer-workflow]
summary: "Lets a user take over a background agent's unfinished work in the foreground, with the agent's branch, PR, and summaries carried over as context"
signals: ["Background agents finish most of a task but not all of it", "Remaining work needs human judgment or finesse", "Agent output lands in durable artifacts such as branches or draft PRs"]
anti_signals: ["Background agent output is usually fully correct", "No infrastructure to preserve context or show progress at the handoff"]
updated_at: "2026-12-16"
last_reviewed: "2026-12-15"
review_verdict: "changed"
---

## Problem

While background agents can handle long-running, complex tasks autonomously, they might not achieve 100% correctness or perfectly match the user's nuanced intent. If an agent completes 90% of a task in the background but the remaining 10% requires human finesse, a clunky handoff process can negate the benefits of automation.

## Solution

Design the agent system to allow for a smooth transition from background (autonomous) agent work to foreground (human-in-the-loop or direct human control) work. This means:

1.  The background agent performs its task (for example, generating a PR).
2.  The user reviews the agent's work.
3.  If the work is not entirely satisfactory (for example, 90% correct), the user can easily "take control" or bring the task into their active foreground environment.
4.  The user can then utilize the same (or related) interactive AI tools and direct editing capabilities used in the foreground to refine, correct, or complete the remaining parts of the task.
5.  The context from the background agent's work should ideally be available to inform the foreground interaction.

**Core mechanisms for a smooth handoff:**

- **Context preservation**: Background agents generate distilled summaries and artifacts (PRs, branches, decision logs) rather than transferring the full conversation history by design.
- **Progress visibility**: A live view of what the background agent is doing (activity feeds, running updates, open draft PRs) lets users spot the right moment to take over and keeps trust intact during autonomous execution.
- **Artifact-based coordination**: Git-based workflows with branch-per-task and draft PRs provide durable handoff points that survive process boundaries.
- **Tool parity**: Background agents use the same tools as developers (IDE terminals, codebase annotations), ensuring workspace-native execution and eliminating context translation.

This pattern ensures that developers can leverage the power of autonomous background processing while retaining the ability to easily intervene and apply their expertise for the final touches, without losing context or efficiency.

**Distinct from** [Spectrum of Control / Blended Initiative](spectrum-of-control-blended-initiative.md), which is about choosing among autonomy levels: this pattern is about the mechanics of picking up a background agent's unfinished work in the foreground.

## Example

```mermaid
flowchart TD
    A[User: Refactor X in background] --> B[Background Agent: Works on X]
    B --> C[Agent Proposes PR for X]
    C --> D{User Reviews PR}
    D -->|90% Correct| E[User: Take over & refine]
    E --> F[User uses Foreground Agent Tools & IDE to complete X]
    F --> G[Finalized PR]
    D -->|100% Correct| G
```

## How to use it

**Currency (December 2026):** The handoff is now a feature of the harnesses. Claude Code moves a cloud session into your terminal with `claude --teleport` or `/teleport`, and loads the conversation into your terminal; from the command line the handoff is one-way. Cursor Cloud Agents, formerly Background Agents, work on a separate branch and push the changes to your repository for handoff. A long session can be compacted before the handoff, and the foreground session then continues from the summary, so keep the decisions that the finishing work needs in durable files. The pattern earns its cost when you build your own background agent: land the output in a branch, a draft pull request, and a summary, and keep tool parity. Sources: [Use Claude Code in the cloud](https://code.claude.com/docs/en/claude-code-on-the-web) (modified 2026-12-15); [Cloud Agents](https://cursor.com/docs/cloud-agent) (modified 2026-12-09).

- Check the harness before you build. Claude Code moves a cloud session into your terminal with `claude --teleport <session-id>` or `/teleport`, and loads the conversation into your terminal. From the command line, the handoff is one-way: you can pull a cloud session into your terminal, but you cannot push a terminal session to the cloud. Cloud sessions persist even if you close your laptop, and you can monitor them from anywhere.
- Cursor Cloud Agents, formerly Background Agents, clone your repository, work on a separate branch, and push the changes to your repository for handoff. The takeover then starts from the branch and the pull request.
- A long session can be compacted before the handoff. After compaction, the earlier messages are not copied, and the foreground session continues from the summary. Put the decisions that the finishing work needs in files that the pull request carries.
- Build your own only for a harness without such a feature. Then make the background output land in durable artifacts (branch, draft pull request, written summary), keep tool parity between background and foreground, and show progress while the agent works, so that the user can decide early whether to wait or take over.

## Trade-offs

* **Pros:** Creates clearer human-agent handoffs and better operational trust; enables 90% automation while preserving 10% human expertise; better than pure autonomy when tasks require nuanced judgment.
* **Cons:** Needs explicit process design and coordination; context preservation at handoff boundaries adds implementation complexity; requires real-time progress visibility infrastructure.

## References

- Aman Sanger (Cursor) at 0:06:52: "...if it's only 90% of the way there, you want to go in and then take control and and do the rest of it. And then you want to use, you know, the features of Cursor in order to do that. So really being able to quickly move between the background and the foreground is really important."

- Primary source: https://www.youtube.com/watch?v=BGgsoIgbT_Y

- Allen, J. R., & Guinn, C. I. (2000). Mixed-Initiative Systems: A Survey and Framework. AI Magazine. (Foundational theory for control transfer)

- Zou, H. P., Huang, W.-C., Wu, Y., et al. (2025). LLM-Based Human-Agent Collaboration and Interaction Systems: A Survey. arXiv:2505.00753 (Validates human-in-the-loop as primary paradigm over full autonomy)

- Cursor's background agents are now documented as [Cloud Agents](https://cursor.com/docs/cloud-agent), the current product name for this background-to-foreground workflow.
