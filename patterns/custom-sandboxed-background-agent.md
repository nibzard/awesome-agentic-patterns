---
title: Custom Sandboxed Background Agent
status: emerging
authors: ["Nikola Balic (@nibzard)"]
based_on: ["Ramp (Inspect Agent)", "Zach Bruggeman, Jason Quense, Rahul Sengottuvelu (Ramp)"]
category: Orchestration & Control
source: "https://engineering.ramp.com/post/why-we-built-our-background-agent"
tags: [background-agent, sandboxed, model-agnostic, real-time, websocket, custom-infra, iterative]
summary: "Builds an in-house background coding agent that runs in sandboxed dev environments, streams progress over WebSocket, and iterates on compiler and test feedback"
signals: ["A vendor agent on a runner that you operate, or its SDK in your service, still cannot reach your internal tools or workflows", "You need to switch between model vendors, which the agent SDK of one vendor does not offer", "You need a real-time progress view and feedback loops of your own, not those of the vendor"]
anti_signals: ["A vendor agent on your own infrastructure, or its SDK in your service, already covers your tasks", "No devops capacity to build and maintain sandbox and streaming infrastructure", "You need only a sandbox for shell commands, which the vendor harness already includes"]
updated_at: "2026-12-16"
last_reviewed: "2026-12-15"
review_verdict: "scoped"
---

## Problem

Off-the-shelf coding agents (for example, Devin, Claude Code, Cursor) are either:

- **Too generic** - Not deeply integrated with company-specific dev environments, tools, and workflows
- **Vendor-locked** - Tightly coupled to one model provider, limiting flexibility and creating dependency
- **Limited context** - Cannot access internal infrastructure, private repos, or company-specific tooling, unless you run the agent on your own infrastructure or embed its loop in your service

Companies need coding agents that:

- Work within their specific development environment
- Can iterate with closed feedback loops (compiler, linter, tests)
- Provide real-time visibility into agent progress
- Are model-agnostic to switch providers as needed

## Solution

Build a **custom background agent** that runs in a sandboxed environment identical to developers, with:

**1. Sandboxed Execution Environment**
- Use infrastructure like Modal for ephemeral, sandboxed dev environments
- Agent runs with same context: codebase, dependencies, dev tools
- Isolated from production but mirroring development setup

**2. Real-Time Communication Layer**
- WebSocket connection streams the output of the agent to the client in real time
- User sees agent progress in real-time (not polling)
- Two-way communication for prompts and status updates

**3. Closed Feedback Loop**
- Agent iterates autonomously with machine-readable feedback
- Compiler errors, linter warnings, test failures guide iterations
- Not 1-shot implementation - but iterative refinement

**4. Model-Agnostic Architecture**
- Support multiple frontier models via pluggable interface
- Switch between providers without rewriting infrastructure
- Leverage best model for specific task type

**5. Company-Specific Integration**
- Deep integration with internal tooling, scripts, and workflows
- Access to private repos, internal APIs, documentation
- Customized to team's specific development practices

**6. Security Best Practices**
- Network isolation with egress lockdown (default-deny outbound rules)
- Tool authorization with pattern-based allow/deny lists
- Execution limits: timeouts, resource caps, privilege restrictions
- Comprehensive audit logging for all agent actions

## Example

```mermaid
flowchart TD
    subgraph Client["Developer's Machine"]
        UI[Web UI / CLI]
    end

    subgraph Infrastructure["Company Infrastructure"]
        Svc[Agent Service]
        Sandbox[Sandboxed Dev Environment<br/>Modal / OpenCode]
        VCS[Git / Version Control]
    end

    UI -->|"WebSocket: Send Prompt"| Svc
    UI <-->|"WebSocket: Real-time Stream<br/>stdout/stderr"| Svc
    Svc -->|"Spin up sandbox"| Sandbox
    Sandbox <-->|"Read/Write Files"| VCS

    Sandbox -->|"Iterate on compiler/linter/test feedback"| Sandbox

    Sandbox -->|"Final PR/Result"| Svc
    Svc -->|"Notification"| UI
```

## How to use it

**Currency (December 2026):** Most of the parts that this pattern tells you to build are now options of the vendor harness, and no page that the review read measures a custom build against them on a named model. Claude Code runs cloud sessions on infrastructure that you operate through self-hosted environments, which are in public beta and off by default. Its Agent SDK embeds the same agent loop in a Python or TypeScript service, and Managed Agents run the loop in an Anthropic-managed cloud sandbox or a self-hosted sandbox. The Bash sandbox of Claude Code is off until you turn it on and is not a security boundary, so a sandbox of your own still earns its cost when you need that boundary. The Agent SDK of Anthropic names no other model provider on its overview page, so a path to switch between vendors still needs your own abstraction. Sources: [Self-hosted environments](https://code.claude.com/docs/en/self-hosted-environments) (modified 2026-11-12); [Agent SDK overview](https://platform.claude.com/docs/en/api/agent-sdk/overview) (modified 2026-12-02); [Bash sandboxing overview](https://code.claude.com/docs/en/sandboxing) (modified 2026-12-14).

**Architecture Components:**
- **Sandbox provider**: Modal, sprites.dev, or custom container orchestration
- **WebSocket server**: For real-time bidirectional communication
- **Model abstraction layer**: Interface supporting multiple LLM providers
- **Feedback loop integrations**: Parser for compiler/linter/test output

**Implementation Steps:**
1. Create a sandbox service that spins up isolated dev environments
2. Build WebSocket layer for prompt submission and progress streaming
3. Implement model-agnostic agent interface
4. Add feedback loop integrations (test parsing, error ingestion)
5. Connect to version control for branch/PR creation

**Security Considerations:**
- Configure egress firewall rules (allow-list required destinations only)
- Implement deny-by-default tool authorization with policy inheritance
- Set execution timeouts with SIGTERM → SIGKILL progression
- Enforce per-sandbox resource quotas (CPU, memory, concurrent executions)

**Why Custom vs. Off-the-Shelf:**
- Off-the-shelf agents (Devin, Cursor) work great for generic tasks
- But by default they cannot deeply integrate with your company's specific infrastructure, unless you run them on your own infrastructure or embed their loop in your service
- Building custom lets you optimize for your workflows, tools, and security requirements

**When off-the-shelf suffices:** before you build, check whether a vendor agent on a runner that you operate gives you the sandbox control and the internal access that you need. Build custom when you also need a real-time progress view of your own, switching between model vendors, and feedback loops of your own.

**Sourced adoption evidence:** Ramp reports that roughly 30% of all pull requests merged to their frontend and backend repos are written by their in-house agent Inspect.

Distinct from [Background Agent with CI Feedback](background-agent-ci.md): that pattern uses CI as the feedback channel on vendor-managed execution, while this pattern is about building and operating your own sandbox, streaming, and feedback infrastructure.

## Trade-offs

* **Pros:**
  - **Deep integration** with company-specific tools and workflows
  - **Model flexibility** - not locked into one provider
  - **Real-time visibility** into agent progress and intermediate steps
  - **Same context as developers** - agent works in identical environment
  - **Custom feedback loops** tailored to your stack

* **Cons:**
  - **Engineering overhead** - requires building and maintaining infrastructure
  - **Security considerations** - agent needs access to repos, credentials
  - **Ongoing maintenance** - unlike SaaS solutions, you own the ops burden
  - **Requires devops expertise** - sandbox management, websocket scaling

## References

* [Why We Built Our Own Background Agent - Ramp Engineering](https://engineering.ramp.com/post/why-we-built-our-background-agent)
* [E2B - Sandboxed Environments for AI Agents](https://e2b.dev)
* [Modal - Serverless Infrastructure for AI Workloads](https://modal.com)
* [Hacker News Discussion](https://news.ycombinator.com/item?id=46589842)
