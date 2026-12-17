---
title: Declarative Multi-Agent Topology Definition
status: proposed
authors: ["Nadav Naveh (@nadavnaveh)"]
based_on: ["AgenTopology (reference implementation)"]
category: "Orchestration & Control"
source: "https://github.com/agentopology/agentopology"
tags: [multi-agent, topology, declarative, orchestration, scaffolding, pipeline, fan-out, supervisor, gate, cross-platform]
summary: >-
  Define multi-agent systems declaratively in a single topology file — agents, flows,
  gates, hooks, group chats — then compile to platform-specific configurations for any
  agentic framework.
signals: ["The same multi-agent topology must run on more than one framework", "The agent graph is hidden in scattered glue code", "Teams repeat pipeline, fan-out, or gate scaffolding in each project"]
anti_signals: ["You need platform-specific features the declarative layer cannot express", "A single simple agent with no multi-agent topology"]
updated_at: "2026-12-16"
last_reviewed: "2026-12-15"
review_verdict: "changed"
---

## Problem

Multi-agent systems today are wired imperatively: each framework has its own SDK, config format, and orchestration primitives. This creates several problems:

- **Vendor lock-in**: A supervisor topology built for one framework must be rewritten from scratch to run on another.
- **Implicit topology**: The agent graph — who talks to whom, what gates block progress, which flows fan out — is buried in code rather than visible at a glance.
- **No single source of truth**: When the topology lives across scattered config files, prompts, and glue code, refactoring or auditing the system requires reading everything.
- **Repeated scaffolding work**: Teams re-implement the same patterns (pipeline, fan-out, debate, human-in-the-loop gate) in every new project and every new framework.

## Solution

Define the entire multi-agent topology in a single declarative file using a purpose-built grammar. The file describes **what** the system looks like — agents, flows, gates, hooks, group chats — and a compiler generates **how** it runs on each target platform.

**Core primitives:**

1. **Agents**: Name, model, role, tools, and constraints.
2. **Flows**: Directed edges between agents — pipelines, fan-out, fan-in, cycles.
3. **Gates**: Approval checkpoints (human, automated, or conditional) positioned between flow steps.
4. **Hooks**: Lifecycle callbacks (pre-run, post-run, on-error) attached to agents or flows.
5. **Group chats**: Multi-agent conversation protocols with turn-taking rules.

```
topology code-review {
  agent reviewer {
    model "claude-sonnet"
    role "Review pull requests for correctness and style"
    tools [grep, read_file]
  }

  agent security {
    model "claude-sonnet"
    role "Check for security vulnerabilities"
    tools [grep, semgrep]
  }

  agent summarizer {
    model "claude-haiku"
    role "Produce a concise review summary"
  }

  flow fan-out {
    start -> [reviewer, security]  // parallel
    [reviewer, security] -> summarizer  // fan-in
  }

  gate human-approval {
    after summarizer
    type human
    prompt "Approve this review before posting?"
  }
}
```

The block above is illustrative: the README of the reference implementation shows a different grammar, with forms like `model: sonnet`, `prompt {`, and `gates { gate quality-check { after: reviewer`. A compiler parses the topology into an abstract syntax tree (AST) and emits platform-specific output — config files for CLI agents, runnable code for SDK targets, or visual diagrams for documentation.

```mermaid
graph TD
  A[".at topology file"] --> B[Parser / AST]
  B --> C1[Platform A config]
  B --> C2[Platform B config]
  B --> C3[Platform C config]
  B --> D[Visual diagram]
```

## How to use it

**Currency (December 2026):** The reference compiler changed its mechanism: it now has two lifecycles. It scaffolds a topology to the files of a platform, or it hands an execution brief to the coding agent, which enacts the topology with its own sub-agents and writes no files. In December 2026 Claude Code is its one supported target, and Codex, Cursor, and a workflow script are experimental. No page that the review read tests a declarative topology on a current frontier model, and a preprint of 2026 reports in its abstract that architectures by experts beat generated architectures on its diagnostic dataset. The pattern earns its cost when one declared topology must serve more than one target, or when a team wants one reviewable file for the topology that its coding agent enacts. Sources: [GitHub - agentopology/agentopology: Harness as code — the Terraform for AI agents.](https://github.com/agentopology/agentopology) (date not shown); [The Illusion of Multi-Agent Advantage](https://arxiv.org/abs/2606.13003) (2026-06-11).

- **Generate the file with a skill**: A skill of Claude Code generates the topology file from a description in plain English, so you do not need to learn the syntax of the file.
- **Start with a common pattern**: Pipeline, fan-out/fan-in, or supervisor are good first topologies. Express the agent graph declaratively before writing any imperative glue.
- **Choose one of two lifecycles**: Scaffold the topology to emit the configuration files of a target, or hand the validated topology to your coding agent as an execution brief. The agent then enacts the topology with its own sub-agents and writes no files.
- **Check the targets of the compiler**: In December 2026 the reference compiler supports Claude Code only, and keeps Codex, Cursor, and a workflow script as experimental targets. A topology that must run on another framework needs a new binding, or the team writes the port by hand.
- **Enforce gates declaratively**: Rather than sprinkling approval logic throughout your code, declare gates at specific flow positions. A scaffolded gate becomes a hook that the platform runs. A gate in an execution brief is an evidence contract, so keep a gate that needs mechanical enforcement on the scaffold path.
- **Version the topology**: The declarative file is small, diffable, and reviewable. Check it into version control alongside your code.
- **Visualize before running**: Generate a diagram from the topology to verify the agent graph matches your intent before deploying.

## Trade-offs

**Pros:**

- **Portability**: One topology definition works across multiple frameworks — switch platforms without rewriting orchestration logic. The README of the reference compiler says "Claude Code is the supported target." and that four targets "were removed in 0.10.0"; Claude Workflow, Codex, and Cursor stay experimental.
- **Readability**: The full agent graph is visible in one file, making review and onboarding faster.
- **Pattern reuse**: Common multi-agent patterns (pipeline, debate, supervisor) become composable building blocks rather than bespoke code.
- **Auditability**: Gates, permissions, and flows are explicit and diffable in version control.

**Cons:**

- **Abstraction cost**: A declarative layer cannot expose every platform-specific feature; escape hatches or extensions are needed for advanced cases.
- **Grammar learning curve**: Teams must learn a new syntax, though the goal is to keep it minimal and readable.
- **Compiler fidelity**: Each binding must faithfully map declarative primitives to platform capabilities, which varies across targets.
- **Early ecosystem**: The pattern is still a proposal; tooling and community support are still maturing. No cross-framework agent topology standard exists as of October 2026; adjacent efforts standardize other layers (see References).

## References

- [AgenTopology](https://github.com/agentopology/agentopology) — Open-source reference implementation: parser, validator, CLI, visualizer, and bindings for multiple platform targets. Apache-2.0.
- [LangGraph overview](https://docs.langchain.com/oss/python/langgraph/overview) — declarative graph-based agent workflows (`StateGraph`, nodes and edges) within one framework; the closest mainstream analogue, but not portable across frameworks.
- [AGNTCY](https://agntcy.org/) — Linux Foundation project standardizing cross-vendor agent discovery, identity, messaging, and observability rather than topology definition.
- [A2A protocol](https://a2a-protocol.org/) — open standard for cross-framework agent-to-agent discovery and collaboration, again at the protocol layer rather than the topology DSL layer.
- Jennings, N. R. (2001). "An agent-based approach for building complex software systems". Communications of the ACM. — Foundational work on multi-agent system architectures and coordination patterns.
- Wooldridge, M. (2009). *An Introduction to MultiAgent Systems*. Wiley. — Textbook covering agent communication languages, interaction protocols, and organizational structures.
