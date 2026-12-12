---
title: "Factory over Assistant"
status: production
authors: ["Nikola Balic (@nibzard)"]
based_on: ["AMP (Thorsten Ball, Quinn Slack)", "Raising an Agent Podcast"]
category: "Orchestration & Control"
source: "https://www.youtube.com/watch?v=2wjnV6F2arc"
tags: [parallelism, autonomous-agents, factory, assistant, sidebar, orchestration, asynchronous-work]
summary: "Spawns several autonomous agents in parallel with automated feedback loops such as tests and builds, and checks on them later instead of watching one agent"
signals: ["Models can work autonomously for long periods", "Tests, builds, and linters can verify agent output without a human", "You have many independent tasks to run at once"]
anti_signals: ["Exploratory work where you do not yet know what you want", "Tasks need frequent human guidance or domain knowledge not written down", "Quick iterations where interactive feedback is faster"]
related: ["custom-sandboxed-background-agent", "seamless-background-to-foreground-handoff", "spectrum-of-control-blended-initiative", "agent-modes-by-model-personality", "llm-observability"]
updated_at: "2026-12-11"
last_reviewed: "2026-12-11"
review_verdict: "changed"
---

## Problem

The "assistant" model—working one-on-one with an agent in a sidebar, watching it work, ping-ponging back and forth—limits productivity and scalability. As models become more autonomous and capable, the human becomes the bottleneck as the feedback loop. You can only run one agent at a time when you're watching it in a sidebar.

## Solution

Shift from the **assistant model** to the **factory model**: spawn multiple autonomous agents that work in parallel, check on them periodically, and focus your time on higher-level orchestration rather than being the feedback loop.

**The factory mindset:**
- Send off multiple agents to work on different tasks
- Check in on them periodically (30-60 minutes later)
- Focus on setting up automated feedback loops (tests, builds, skills)
- Optimize for parallelism and autonomy

**The assistant model is dying because:**

1. **Limits parallelization**: You can only effectively run one agent when watching it
2. **Human as crutch**: You become the feedback loop when you should be setting up automated loops
3. **Wrong optimization**: Sidebar UX optimizes for watching, not for autonomous work
4. **Holds back progress**: Slower models work better in sidebar, better models work better autonomously

```mermaid
graph TD
    subgraph Assistant_Old["Assistant Model (Old)"]
        A1[Human] <-->|Sidebar ping-pong| B1[Agent]
        B1 -->|One task at a time| C1[Results]
    end

    subgraph Factory_New["Factory Model (New)"]
        A2[Human] -->|Spawn tasks| B2[Agent 1]
        A2 -->|Spawn tasks| B3[Agent 2]
        A2 -->|Spawn tasks| B4[Agent 3]
        B2 -->|Automated feedback loops| C2[Results]
        B3 -->|Automated feedback loops| C3[Results]
        B4 -->|Automated feedback loops| C4[Results]
        A2 -->|Check in periodically| C2
        A2 -->|Check in periodically| C3
        A2 -->|Check in periodically| C4
    end

    style B1 fill:#ffcdd2,stroke:#c62828
    style B2 fill:#c8e6c9,stroke:#2e7d32
    style B3 fill:#c8e6c9,stroke:#2e7d32
    style B4 fill:#c8e6c9,stroke:#2e7d32
```

**The evolution:**

| Stage | Model | Human Role | Agent Behavior |
|-------|-------|------------|----------------|
| **Past** | Assistant | Watch everything, provide feedback | Frequent check-ins, interactive |
| **Present** | Hybrid | Set up automated loops | Mixed interactive and autonomous |
| **Future** | Factory | Orchestrate and review | Fully autonomous, minimal human contact |

**Key insight:** With models like GPT-5.2 that can work autonomously for 45+ minutes, watching them in a sidebar is wasteful. You should be able to spawn 10 such agents and check on them all later.

**Academic context:** Multi-agent research (OpenDevin, AutoGen, CAMEL) studies parallel autonomous execution, though none of these papers directly compares factory versus assistant effectiveness.

## How to use it

**Currency (December 2026):** In Claude Code, parallel sessions are now a feature: a session starts in a new worktree with `claude -w`, the desktop app runs several side by side, and cloud sessions run in the cloud. Cursor writes that you can run as many cloud agents as you want in parallel. The pattern still earns its cost when tests, builds, and linters can verify the output and you have more independent tasks than you can watch. OpenAI writes that Codex removed Enzyme at Asana from a five-sentence prompt, with up to four agents in parallel and an engineer who reviewed every proposed change. Watch the first runs of anything new before you trust it without supervision. Sources: [Best practices for Claude Code](https://code.claude.com/docs/en/best-practices) (modified 2026-12-11); [Cloud Agents](https://cursor.com/docs/background-agent) (modified 2026-12-09); [Asana completed a years-long code migration in 2 weeks with Codex](https://openai.com/index/asana) (2026-08-18).

**Transitioning from assistant to factory:**

**1. Shift your time investment:**

```yaml
# Assistant model (old)
time_distribution:
  watching_agent_work: 80%
  actual_development: 20%

# Factory model (new)
time_distribution:
  setting_up_automated_loops: 30%
  spawning_and_orchestrating: 20%
  review_and_integration: 50%
```

**2. Build automated feedback loops:**

Instead of being the feedback loop yourself, set up:
- Test commands that agents run automatically
- Build commands that verify correctness
- Skills that encapsulate common operations
- Linters and formatters that agents use

**3. Set the conditions for a run without supervision:**

- **What done looks like**: Give the agent a goal condition, a spec file, or a failing test that it must turn green
- **A limit and a sign-off**: Set what stops the run, where the result goes, and who approves the merge
- **The first runs**: Watch the first few runs of anything new before you trust the agent without supervision

**4. Embrace asynchronous workflows:**

```pseudo
# Old workflow (assistant)
user → agent → user → agent → user → agent → result

# New workflow (factory)
user → spawn(agent1) + spawn(agent2) + spawn(agent3)
→ do something else
→ check back later
→ integrate results
```

**Practical example from AMP:**

AMP announced on 2026-02-19 that it will end its editor extensions for VS Code and Cursor, because it believes:

- The 1% of developers on the frontier only need to do 20% of their work in an editor
- They aim to get that to 10% or 1%
- The sidebar is dead for frontier development
- Factory model enables more effective use of autonomous models

**Other production implementations:**

- **Anthropic Claude Code**: parallel agent sessions in isolated git worktrees via the `--worktree` flag
- **GitHub Agentic Workflows**: Agents run in CI/CD with branch-per-task isolation
- **Cursor Background Agent**: Cloud-based autonomous development with automatic PR creation

Distinct from [Background Agent with CI Feedback](background-agent-ci.md): that pattern runs a single background agent verified by a CI loop, while this pattern is about spawning many agents in parallel and changing the human's role. Distinct from [Rich Feedback Loops](rich-feedback-loops.md): that pattern designs the feedback channel itself; this pattern assumes such loops exist and changes who runs how many agents.

## Trade-offs

**Pros:**

- **Massive parallelization**: Run multiple agents simultaneously
- **Better use of human time**: Focus on orchestration, not watching
- **Scales with model capability**: More autonomous models = more effective factory
- **Reduced latency**: Don't wait for agent to finish each step
- **Higher throughput**: Multiple tasks completed in parallel

**Cons:**

- **Loss of control**: Can't steer agent in real-time
- **Delayed feedback**: Might not see issues for 30-60 minutes
- **Setup overhead**: Requires robust automated feedback loops
- **Harder to debug**: When things go wrong, less visibility into process
- **Tooling requirements**: Need good monitoring and check-in mechanisms

**When factory doesn't work:**

- Exploratory work where you don't know what you want
- Tasks requiring frequent human guidance
- Complex domain knowledge not captured in skills/docs
- Quick iterations where interactive feedback is faster

**The "last 20%" principle:**

> "For the 1% of developers that want to be most ahead... they only need to do the last 20% of their work in the editor. And we think we can get that to 10% or 1% or something."

The factory model doesn't eliminate the editor—it reduces it to the final integration work.

**Related to "Sidebar is Dead":**

The factory model is why AMP is killing their VS Code extension. The extension optimized for the assistant model (sidebar), but the future is the factory model (CLI, spawning, autonomous work).

## References

* [Raising an Agent Episode 9: The Assistant is Dead, Long Live the Factory](https://www.youtube.com/watch?v=2wjnV6F2arc) - AMP (Thorsten Ball, Quinn Slack, 2026-01-22); also at [ampcode.com/podcast/episode-9](https://ampcode.com/podcast/episode-9)
* [Raising an Agent Episode 10](https://ampcode.com/podcast/episode-10) - AMP, 2026-02-05: announces that the editor extension will soon self-destruct ("We think the sidebar is dead.")
* [The Coding Agent Is Dead](https://ampcode.com/news/the-coding-agent-is-dead) - AMP, 2026-02-19: written announcement that Amp for VS Code and Amp for JetBrains are being sunset
* [OpenDevin: An Open Platform for AI Software Developers](https://arxiv.org/abs/2407.16741) - Wang et al., 2024 (later renamed OpenHands)
* [AutoGen: Enabling Next-Gen LLM Applications via Multi-Agent Conversation](https://arxiv.org/abs/2308.08155) - Wu et al. (Microsoft Research), 2023
* [CAMEL: Communicative Agents for Mind Exploration](https://arxiv.org/abs/2303.17760) - Li et al., 2023
* Related: [Agent Modes by Model Personality](agent-modes-by-model-personality.md), [Rich Feedback Loops](rich-feedback-loops.md)
