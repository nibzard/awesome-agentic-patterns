---
title: Virtual Machine Operator Agent
status: production
authors: ["Nikola Balic (@nibzard)"]
based_on: ["Amjad Masad"]
category: Tool Use & Environment
source: "https://www.nibzard.com/silent-revolution"
tags: [computer operation, virtual machine, execution environment, agent capability]
summary: "Gives the agent a dedicated virtual machine where it can run code, install packages, use the file system, and operate CLI tools"
signals: ["Tasks need code execution, package installs, or system tools", "Agent must work as a general-purpose computer operator", "Isolation from the host system is required"]
anti_signals: ["Tasks are only text or code generation with no execution", "Cold-start latency of VMs or containers is not acceptable"]
related: ["code-over-api-pattern", "intelligent-bash-tool-execution", "egress-lockdown-no-exfiltration-channel", "one-os-user-per-agent", "custom-sandboxed-background-agent"]
updated_at: "2026-12-12"
last_reviewed: "2026-12-11"
review_verdict: "changed"
---

## Problem

AI agents need to perform complex tasks beyond simple code generation or text manipulation. They require the ability to interact with a full computer environment to execute code, manage system resources, install software, and operate various applications.

## Solution

Equip the AI agent with access to a dedicated virtual machine (VM) environment. The agent is designed to understand how to operate within this VM, treating it as its direct workspace. This allows the agent to:

- Execute arbitrary code and scripts.
- Install and manage software packages.
- Read from and write to the file system.
- Utilize other command-line tools and applications available within the VM.

This pattern transforms the agent from a specialized tool into a more general-purpose digital operator.

Common implementation approaches include:

- **Full virtual machines** (EC2, GCP) - Maximum isolation, higher overhead
- **MicroVMs** (Firecracker, E2B) - Balanced isolation with fast startup
- **Container isolation** (Docker, Kubernetes, Modal) - Faster startup, shared kernel risk
- **Tool-mediated execution** - Minimal overhead, capability-scoped

## Example (flow)

```mermaid
sequenceDiagram
    participant User
    participant Agent
    participant VM as Virtual Machine

    User->>Agent: Complex Task Request
    Agent->>VM: Execute Code/Scripts
    Agent->>VM: Install Packages
    Agent->>VM: File System Operations
    Agent->>VM: Use CLI Tools/Apps
    VM-->>Agent: Execution Results
    Agent->>Agent: Process & Analyze Results
    Agent-->>User: Task Completion Report
```

## How to use it

**Currency (December 2026):** The isolated machine is now a part of the platforms, so a team that uses one of them does not build it. Claude Managed Agents runs each session in a fresh Linux container, and the code execution tool of the Messages API runs code in a sandboxed container with no internet access. Codex, Claude Code, and Gemini CLI have a sandbox for the commands of the agent; OpenAI described the sandbox of Codex in a post of November 2026. Claude Managed Agents is in beta, and the user turns Bash sandboxing in Claude Code on with `/sandbox`. The platforms use containers and limits of the operating system for their sandboxes; a microVM platform, such as AWS Lambda MicroVMs, remains an option when you need stronger isolation. Sources: [Choosing an agent environment](https://platform.claude.com/docs/en/managed-agents/choosing-an-environment) (date not shown); [Code execution tool](https://platform.claude.com/docs/en/agents-and-tools/tool-use/code-execution-tool) (date not shown); [Inside the Codex sandbox](https://openai.com/index/inside-the-codex-sandbox) (2026-11-18); [Running self-hosted AI agent sandboxes with AWS Lambda MicroVMs](https://aws.amazon.com/blogs/compute/running-self-hosted-ai-agent-sandboxes-with-aws-lambda-microvms) (2026-09-18).

- Start with the sandbox that your platform ships: a managed agent platform, an API with a code execution tool, or a coding harness with a sandbox. Turn the sandbox on when the harness does not start it for you.
- Build your own machine only when you write your own harness, or when the tools must run on infrastructure that you control. Then pick the isolation level to match the workload: full VMs for untrusted or long-lived work, microVMs or containers for fast per-task sandboxes.
- Give the agent a scoped entry point (shell, file API, or screen) rather than raw host access, and snapshot or reset the filesystem between sessions.
- Budget for cold starts: keep warm pools or reuse a session for multi-step tasks instead of provisioning per call.
- Log everything that runs inside the machine so results and failures can be audited after the fact.
- Enforce hard execution limits (CPU, wall-clock, network egress) outside the VM, not by trusting the agent to stop.

## Trade-offs

* **Pros:** Gives the agent a full general-purpose environment (code execution, package installs, CLI tools) with strong isolation from the host; failures stay inside the disposable machine.
* **Cons:** Cold-start latency and per-hour compute cost; environment upkeep (images, dependencies); screen- or shell-mediated operation is slower and more error-prone than purpose-built tools.

## References

- Amjad Masad (Replit), speaking at a Village Global event: "People think of computer use as something like an operator, but actually it is more like you give the model a virtual machine, and it knows how to execute code on it, install packages, write scripts, use apps, do as much as possible with the computer." Quoted as recounted in [How AI Agents Are Reshaping Creation](https://www.nibzard.com/silent-revolution), a secondary summary that states over 90% of its text was AI-generated; Amjad Masad: https://x.com/amasad

- Anthropic computer use tool documentation - production API for agents that operate a computer (screenshots, cursor, keyboard): https://platform.claude.com/docs/en/agents-and-tools/tool-use/computer-use-tool

- E2B - sandbox microVM provider for running agent-generated code: https://e2b.dev

- Modal - sandboxed cloud containers for agent code execution: https://modal.com

- Beurer-Kellner et al. (2025). "Design Patterns for Securing LLM Agents against Prompt Injections." arXiv:2506.08837 - Comprehensive framework for secure LLM agent execution including Action Selector and Code-Then-Execute patterns.

- Yao et al. (2022). "ReAct: Synergizing Reasoning and Acting in Language Models." arXiv:2210.03629 - Foundational reasoning-acting paradigm (Thought → Action → Observation).
