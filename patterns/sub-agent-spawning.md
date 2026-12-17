---
title: Sub-Agent Spawning
status: foundational
authors: ["Nikola Balic (@nibzard)"]
based_on: ["Quinn Slack", "Thorsten Ball", "Will Larson (lethain.com)"]
category: Orchestration & Control
source: "https://lethain.com/agents-subagents/"
tags: [orchestration, context, scalability, subagents, yaml-configuration, virtual-files, subject-hygiene, parallel-delegation]
summary: "Lets the main agent spawn sub-agents with fresh context and scoped tools to work on subtasks in parallel, then merges their results"
signals: ["Subtasks are independent and can run in parallel", "A single agent loop shows a measured loss of quality when its context fills", "The agent struggles to select its tools, or a task needs fewer tools than the main agent has"]
anti_signals: ["The main agent can finish the task in a handful of tool calls", "Subtasks depend on each other and need tight coordination", "The sub-agent would only protect the context window, or the plan requires delegation or fixed roles"]
related: ["curated-code-context-window", "agent-driven-research", "swarm-migration-pattern", "discrete-phase-separation", "sandboxed-tool-authorization"]
updated_at: "2026-12-10"
last_reviewed: "2026-12-10"
review_verdict: "scoped"
---

## Problem

Large multi-file tasks fill the context window of the main agent, and a full context degrades its work. You need a way to give independent work to agents with fresh contexts and fewer tools.

## Solution

Let the main agent **spawn focused sub-agents**, each with its own fresh context, to work in parallel on shardable subtasks. Aggregate their results when done.

**Critical requirement**: each subagent invocation must have a clear, specific task subject for traceability. Empty or generic subjects make parallel work untraceable and synthesis difficult. See [Subject Hygiene](subject-hygiene.md) for details.

### 1. Declarative YAML configuration

Define subagent types in configuration files with their own system prompts, allowed tools, and context windows:

```yaml
# agents.yaml: which subagents each agent may spawn
subagents:
  planning:
    file: subagents/planning.yaml
    allowed_in: [main_agent, research_agent]
  think:
    file: subagents/think.yaml
    allowed_in: [main_agent]

# subagents/planning.yaml: the subagent's own prompt and tools
name: planning
system_prompt: "Break down complex tasks into steps..."
tools: [list_files, read_file]   # or inherit: all (from the parent agent)

# subagents/think.yaml
name: think
system_prompt: "Analyze and refine reasoning..."
tools: [read_file, search]
```

The main agent invokes a subagent through a dedicated tool, `subagent(agent_name, prompt, files)`, which gives:

- **Virtual file isolation**: the subagent sees only the files explicitly passed to it
- **Tool scoping**: subagents can inherit all parent tools or use a subset
- **Specialized system prompts**: each subagent type has predefined behavior

### 2. Dynamic spawning for parallel work

Spawn subagents on demand for parallel task execution:

```pseudo
# Main agent creates a todo list
files = glob("**/*.md")
batches = chunk(files, 9)

# Spawn subagents for each batch IN PARALLEL
for batch in batches:
    spawn_subagent(
        task="Update YAML front-matter in markdown files",  # Clear, specific subject
        files=batch,
        context=instructions
    )
# All subagents run concurrently, not sequentially
```

**Parallel delegation best practices:**

- **Launch independent tasks simultaneously**: do not explore A, then B, then C sequentially
- **Use clear task subjects**: each subagent needs a traceable identity (see [Subject Hygiene](subject-hygiene.md))
- **Plan synthesis upfront**: define how the main agent will combine the subagent findings
- **Limit to 2-4 subagents**: the observed maximum in effective sessions; more adds coordination overhead

Recent developments show that improved agent [state externalization capabilities](proactive-agent-state-externalization.md) may make subagent delegation more practical, because they help agents better identify which tasks suit delegation and how to communicate the necessary context to subagents.

### Example: YAML front-matter refactor

```mermaid
sequenceDiagram
  MainAgent->>GlobTool: "*.md"
  MainAgent->>TaskTool: spawn 4 sub-agents with 9 files each

  par Parallel subagents (launched together)
      MainAgent->>SubAgent1: "Update front-matter: batch 1"
      MainAgent->>SubAgent2: "Update front-matter: batch 2"
      MainAgent->>SubAgent3: "Update front-matter: batch 3"
      MainAgent->>SubAgent4: "Update front-matter: batch 4"
  end

  par Each works independently
      SubAgent1->>Files: update batch 1
      SubAgent2->>Files: update batch 2
      SubAgent3->>Files: update batch 3
      SubAgent4->>Files: update batch 4
  end

  MainAgent->>Git: merge branches ➜ single PR
```

**Real-world example from nibzard-web:** four parallel subagents launched simultaneously:

- `"Newsletter component exploration"` → agent-a7911db
- `"Modal pattern discovery"` → agent-adeac17
- `"Search implementation research"` → agent-a03b9c9
- `"Log page analysis"` → agent-b84c3d1

The main agent synthesized the findings and implemented a unified approach.

## How to use it

**Currency (December 2026):** Start with one agent loop. A sub-agent earns its cost in three cases: a measured loss of quality from a full context, fresh contexts for independent tasks in parallel, and a struggle to select tools. On current Claude models, do not spawn a sub-agent only to protect the context window or to get a better answer. Do not require delegation, and do not give fixed roles. Anthropic measured required delegation on a toy support-desk benchmark (an illustrative result): the cost per ticket rose by about 55%. Sources: [Building agents: When to fold subagents into your main agent loop](https://claude.com/resources/articles/building-agents-when-to-fold-subagents-into-your-main-agent-loop) (2026-10-22); [Best practices for Claude Code](https://code.claude.com/docs/en/best-practices) (modified 2026-12-10); [Unhobbling agent harnesses](https://claude.dev/blog/unhobbling-agent-harnesses/) (2026-12-08).

**Use cases for subagents:**

1. **Noise control**: send noisy work to a subagent, such as a wide search or a full test run, and get back a summary
2. **Concurrent work**: run several subagents in parallel and join on completion, which reduces clock-time for I/O-bound workflows because network API calls can happen simultaneously
3. **Code-driven LLM invocation**: a code workflow calls the subagent, the subagent makes an LLM-powered decision, and control returns to the code with the result
4. **Tool restriction**: give a subagent fewer tools than the main agent has, such as a reviewer that can read but not edit. The primary source says that isolation in a subagent adds friction at most. Do not rely on it as a security boundary.

**Virtual file passing:**

```pseudo
# Main agent
result = subagent(
    agent_name="planning",
    prompt="Analyze these files and create migration plan",
    files=["file1.ts", "file2.ts", "file3.ts"]
)
# Only these 3 files are visible to the planning subagent
```

**Recursive architecture:** some implementations treat every agent as a subagent, which enables flexible composition and consistent behavior across the system.

**Swarm migrations:** for massive parallelization (10+ subagents) and large-scale code migrations, see the [Swarm Migration Pattern](swarm-migration-pattern.md).

**Failure modes / gotchas:**

- **Generic subjects:** an empty or generic task subject makes parallel work untraceable and synthesis difficult. Give each subagent task a clear, specific subject.
- **Sequential launches:** exploring A, then B, then C removes the latency benefit. Launch independent tasks simultaneously.
- **Unplanned synthesis:** without a defined way to combine findings, the main agent must merge conflicting results ad hoc. Plan the synthesis before you spawn.
- **Too many subagents:** more than 2-4 subagents adds coordination overhead.
- **Subagents by default:** the source author reports, "I've frequently thought that we needed subagents, and then always found an alternative that felt more natural". Look for the simpler design first.
- **Mandatory delegation:** a rule that sends each fact-finding task to a specialist raised cost per ticket about 55% (1.63¢ → 2.52¢) against the same harness that offered the specialist and did not require it. "The specialist ran its own lookups, and Claude often looked up the same order anyway." Tell the agent when delegation is worthwhile, and avoid fixed roles. Anthropic also found that "a single agent using skills to manage its context often outperformed a pre-defined team of specialist sub-agents". The figures come from a support-desk benchmark that the article calls "toy".
- **Fixed roles for work that the model does itself:** a `think` sub-agent such as the one in the YAML example is a dedicated think tool. From Claude 4 models on, interleaved thinking lets the model reason between tool calls, and Anthropic reports that dedicated think tools became unnecessary in most cases. Test each fixed role on your current model before you keep it.

## Trade-offs

**Pros:**

- **Context isolation**: each subagent has a clean context window
- **Parallelization**: concurrent execution reduces workflow latency for independent work. A fresh subagent must first gather the context that the main conversation already has, so it can be slower
- **Specialization**: different subagent types for different tasks (planning, thinking, analysis). Test each fixed role on your current model (see "Failure modes / gotchas")
- **Virtual files**: precise control over what each subagent can see
- **Tool scoping**: give a subagent fewer tools, such as a reviewer that can read but not edit
- **Declarative config**: reusable subagent definitions through YAML

**Cons:**

- **Overhead**: spawning and coordinating subagents adds complexity
- **Cost**: running multiple agents simultaneously increases token usage
- **Coordination**: the main agent must track and aggregate subagent results
- **Not always necessary**: see the note "Subagents by default" above
- **Latency visibility**: user-facing latency is an "invisible feature" until it becomes problematic

**When subagents matter most:** independent work in parallel, such as I/O-bound workflows and large file processing. Other cases are code-driven workflows that need LLM delegation, a measured loss of quality when the context of the main agent fills, and massive parallelization (10+ concurrent agents).

## References

* Claude Code documentation, [Create custom subagents](https://code.claude.com/docs/en/subagents) - the official subagent configuration reference
* Vezhnevets, A., et al. (2017). [FeUdal Networks for Hierarchical Reinforcement Learning](https://arxiv.org/abs/1703.01161). ICML. - Manager-worker separation with goal-setting in latent space
* Raising An Agent - Episode 6: Claude 4 Sonnet edits 36 blog posts via four sub-agents.
* Boris Cherny (Anthropic) on swarm migrations for framework changes and lint rules
* [AI & I Podcast: How to Use Claude Code Like the People Who Built It](https://every.to/podcast/transcript-how-to-use-claude-code-like-the-people-who-built-it)
* [Cognition AI: Devin & Claude Sonnet 4.5](https://cognition.ai/blog/devin-sonnet-4-5-lessons-and-challenges) - discusses how improved model judgment about state externalization may make subagent delegation more practical
* [Building Companies with Claude Code](https://claude.com/blog/building-companies-with-claude-code) - Ambral's "robust research engine" uses dedicated sub-agents specialized for different data types, enabling parallel research across system areas
* [Building an internal agent: Subagent support](https://lethain.com/agents-subagents/) - Will Larson on YAML-configured subagents with virtual file isolation and code-driven LLM invocation
* [Cursor: Scaling long-running autonomous coding](https://cursor.com/blog/scaling-agents) - Hierarchical spawning with hundreds of concurrent agents validated in production
* Lance Martin (Anthropic), [Unhobbling agent harnesses](https://claude.dev/blog/unhobbling-agent-harnesses/) (December 8, 2026) - mandatory delegation raised cost per ticket about 55%, and dedicated think tools became unnecessary in most cases from Claude 4 models

[Author's session anecdote](https://www.nibzard.com/ampcode) - the four-parallel-subagent website refactor described above
