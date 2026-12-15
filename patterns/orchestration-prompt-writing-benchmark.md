---
title: "Orchestration Prompt-Writing Benchmark"
status: proposed
authors: ["Contributor (@WhymustIhaveaname)"]
based_on: ["Sun et al. (2026)"]
category: "Reliability & Eval"
source: "https://arxiv.org/abs/2606.08878"
tags: [multi-agent, orchestration, benchmark, evaluation, prompt-engineering, role-assignment, communication-topology, sub-agent-prompting]
summary: "Scores an orchestrator on whether its sub-agent prompts give the right information fragments to the right roles, separate from end-task success"
maturity: "early"
complexity: "medium"
effort: days
impact: "medium"
signals: ["Building a multi-agent system with a fixed communication topology, where an orchestrator writes the prompt of each sub-agent", "Orchestrator failures are hard to attribute to a specific sub-agent vs. a bad hand-off prompt", "You already have end-to-end evals and want a separate score for the text of the hand-off prompts"]
anti_signals: ["Single-agent system with no delegation", "Topology is trivial (one sub-agent, one round-trip)", "You want to score the behavior or the output of the sub-agents, not the text of the prompts that they receive"]
related: ["declarative-multi-agent-topology-definition", "subject-hygiene", "workflow-evals-with-mocked-tools", "sub-agent-spawning"]
domains: ["multi-agent-systems", "evaluation", "orchestration"]
updated_at: "2026-12-15"
last_reviewed: "2026-12-15"
review_verdict: "scoped"
---

## Problem

Multi-agent systems depend on an orchestrator correctly splitting a task's information among sub-agent roles: which fragment goes to which role, what each sub-agent is and is not told, and how that translates into the literal prompt text each sub-agent receives. End-to-end evals (execution success, tool-call correctness) and topology definitions (who talks to whom) both assume this hand-off step is done correctly, but neither tests it directly. A sub-agent can still stumble through a task with an incomplete or wrongly-scoped prompt, masking an orchestration bug until the system is scaled to harder tasks or unfamiliar topologies, where mis-assigned information becomes the dominant failure mode.

## Solution

Treat "writing correct sub-agent prompts" as a skill to benchmark on its own, separate from whether the end task ultimately succeeds. For each of a set of scenarios spanning distinct communication topologies:

1. Define the ground-truth information fragments required for the task and the role that legitimately needs each fragment.
2. Ask the orchestrator LLM to decompose the task and write the actual prompt text for every sub-agent role in that topology.
3. Score each generated sub-agent prompt against the ground truth: did it receive every fragment its role needs (recall), does it withhold fragments that role should not see (leakage), and is each fragment routed to the correct role rather than a neighboring one (assignment accuracy)?
4. Aggregate scores per topology and per number of roles to see where orchestration quality degrades. In the paper of the benchmark, scenarios with more roles tend to be harder; measure your own topologies before you rank them.

```mermaid
graph TD
    A[Task + Topology Spec] --> B[Orchestrator LLM]
    B --> C1[Sub-agent Prompt: Role 1]
    B --> C2[Sub-agent Prompt: Role 2]
    B --> C3[Sub-agent Prompt: Role N]
    C1 --> D[Fragment Assignment Scorer]
    C2 --> D
    C3 --> D
    D --> E[Per-topology accuracy / leakage report]
```

This is deliberately orthogonal to [Workflow Evals with Mocked Tools](workflow-evals-with-mocked-tools.md) (scores whether the right *tools* get called) and to [Declarative Multi-Agent Topology Definition](declarative-multi-agent-topology-definition.md) (specifies the agent graph but not whether prompts populate it correctly). It is closer to a unit test for the hand-off step itself.

## Evidence

- **Evidence Grade:** `low`. This is a single benchmark paper at time of writing, with no independent replication yet.
- **Most Valuable Finding:** building the eval around topology variation, rather than one fixed topology, surfaces a failure mode a fixed-topology eval suite would miss: fragment-assignment quality varies unevenly across topologies.
- **Unverified / Unclear:** how well benchmark performance predicts end-to-end task success in production systems; generalization beyond the paper's reported scenarios and topologies has not been independently confirmed. Verify current figures against the source before citing them.

## How to use it

**Currency (December 2026):** No page that the review read reports a run of this benchmark on a frontier model of December 2026. Version 2 of the paper (2026-07-12) scores 33 commercial models: GPT-5.5 leads with 62.0%, gpt-5.6-terra and gpt-5.6-sol follow at 42.7% and 35.7%, and the average is 17.2%. The paper reports that scenarios with more roles tend to be harder, and it scores the text of the sub-agent prompts, not the behavior of the sub-agents. Evaluation frameworks such as OpenCompass and EvalScope merged the tasks, but the review found no independent rerun of the numbers, so run the benchmark on your own orchestrator model before you cite a score. Sources: [PerspectiveGap: A Benchmark for Multi-Agent Orchestration Prompting](https://arxiv.org/abs/2606.08878) (2026-07-12); [WhymustIhaveaname/PerspectiveGap: The first benchmark for multi-agent orchestration prompt writing.](https://github.com/WhymustIhaveaname/PerspectiveGap) (date not shown).

- Use when you are building or hardening a multi-agent system and want a regression suite for the orchestrator's *delegation quality*, not just final output quality.
- Write a handful of scenarios per topology you actually use (chain, star, tree, fan-out/fan-in, debate, mesh); you do not need every topology to get value.
- Score three things per generated sub-agent prompt: required-fragment recall, forbidden-fragment leakage, and role-assignment accuracy.
- Run this alongside — not instead of — end-to-end workflow evals; it catches a different class of bug (mis-delegation) than tool-call or output-format evals do.
- Re-run whenever you change the topology or swap the orchestrator model.

## Trade-offs

**Pros:**

- Isolates delegation-quality bugs that end-to-end evals otherwise blame on the wrong sub-agent.
- Topology-indexed scoring shows where orchestration degrades; in the paper of the benchmark, scenarios with more roles tend to be harder.
- Cheap to extend: new scenarios are just (topology, fragments, ground-truth assignment) tuples.

**Cons:**

- Requires hand-authoring ground-truth fragment/role assignments per scenario, which does not scale automatically to a new domain.
- A single benchmark; treat absolute scores as directional until independently replicated.
- Does not replace end-to-end evals — a system can score well here and still fail downstream for unrelated reasons (bad tools, bad models).

## References

- Sun, Y. et al. *PerspectiveGap: A Benchmark for Multi-Agent Orchestration Prompting*. arXiv:2606.08878. Code: https://github.com/WhymustIhaveaname/PerspectiveGap.
- Related: [Declarative Multi-Agent Topology Definition](declarative-multi-agent-topology-definition.md) — defines the agent graph this pattern tests prompt hand-offs against.
- Related: [Subject Hygiene for Task Delegation](subject-hygiene.md) — traceability of task subjects; this pattern instead tests information-content correctness of the delegation itself.
- Related: [Workflow Evals with Mocked Tools](workflow-evals-with-mocked-tools.md) — complementary eval angle (tool-call correctness vs. delegation-prompt correctness).
- Related: [Sub-Agent Spawning](sub-agent-spawning.md) — describes how the main agent creates the sub-agent invocations this pattern scores; this pattern checks whether those invocations actually carry the right information.
- FIPA. "FIPA ACL Communicative Act Library Specification." 2002 — theoretical foundation for structured inter-agent communication that this benchmark operationalizes as a measurable score.
