---
title: Artifact-Driven Analysis Pipeline Orchestration
status: proposed
authors: ["shmlkv (@shmlkv)"]
based_on: ["Anthropic Claude Code"]
category: "Orchestration & Control"
source: "https://github.com/shmlkv/dna-claude-analysis"
tags: [pipeline, multi-step, orchestration, report-generation, data-analysis, claude-code]
summary: "Has an agent run independent analysis scripts, read their structured reports, and merge them into one final report or visualization"
signals: ["Several scripts analyze the same input from different angles", "Intermediate outputs are markdown, JSON, or CSV", "Final deliverable is one unified report or visualization"]
anti_signals: ["Pipeline has thousands of steps", "Final output must be identical between runs"]
updated_at: "2026-12-16"
last_reviewed: "2026-12-15"
review_verdict: "changed"
---

## Problem

Complex data analysis tasks often require running many sequential or parallel processing steps, each producing intermediate artifacts that feed into subsequent stages. Manually coordinating these steps — ensuring correct ordering, aggregating outputs, and producing a final unified result — is tedious and error-prone. Traditional scripting approaches hardcode the pipeline, making it inflexible when steps need to be added, reordered, or debugged.

## Solution

Use an LLM agent as the orchestration layer for an artifact-driven analysis pipeline. The distinctive move is that each step emits a structured intermediate artifact that the agent can inspect semantically, not just pass through mechanically. This makes the agent useful not only for scheduling steps, but also for integrating report content across steps before producing the final output.

The agent:

1. **Manages a collection of independent analysis scripts** — each script handles one domain and produces a structured intermediate report (for example, markdown).
2. **Coordinates execution order** — runs scripts sequentially or in parallel as appropriate, handling failures gracefully.
3. **Aggregates intermediate outputs** — reads all generated reports and synthesizes them into a unified artifact.
4. **Produces final visualization** — generates a single self-contained output (for example, an HTML page) from the aggregated data.

```
┌─────────────┐     ┌──────────────┐     ┌──────────────┐
│ Raw Data     │────▶│ N Analysis   │────▶│ N Markdown   │
│ (input file) │     │ Scripts      │     │ Reports      │
└─────────────┘     └──────────────┘     └──────┬───────┘
                                                │
                                         ┌──────▼───────┐
                                         │ Agent merges  │
                                         │ + visualizes  │
                                         └──────┬───────┘
                                                │
                                         ┌──────▼───────┐
                                         │ Single HTML   │
                                         │ output        │
                                         └──────────────┘
```

The agent acts as both the scheduler (deciding what to run and when) and the integrator (combining outputs into a coherent whole). Unlike general workflow automation patterns that emphasize execution, recovery, and checkpointing, this pattern centers on semantic aggregation of structured intermediate reports. Because the agent understands the content of each report, it can apply domain-specific formatting, highlight anomalies, and produce richer output than a static template could.

## How to use it

**Currency (December 2026):** In Claude Code, the harness of Anthropic, the first plain prompt in a fresh session usually does the right thing without setup. The documentation of Claude Code says to keep CLAUDE.md short and to put a procedure in a skill, so the pipeline procedure goes into a skill. A tutorial for a chemistry package shows the same steps with Codex and Claude Code: the agent runs the calculation, writes a script that analyzes the results, and reports in markdown or HTML. Anthropic recommends code where deterministic rules are enough, so the schedule of a fixed set of scripts can be code. The agent earns its cost when it reads the intermediate reports and merges them into one output. Sources: [Best practices for Claude Code](https://code.claude.com/docs/en/best-practices) (modified 2026-12-11); [Extend Claude with skills](https://code.claude.com/docs/en/skills) (modified 2026-12-14); [Run Jobs with AI Agents: Codex and Claude Code](https://www.scm.com/doc/Tutorials/GettingStarted/ai-agents/ai-agents.html) (date not shown); [How Anthropic's engineers turn ideas into AI agents](https://claude.com/resources/articles/how-anthropics-engineers-turn-ideas-into-ai-agents) (2026-12-07).

**When to apply:**

- You have a collection of analysis scripts that each process the same input data from different angles
- Intermediate outputs are structured text (markdown, JSON, CSV) that an LLM can parse
- The final deliverable is a unified report or visualization

**Implementation approach:**

1. Structure each analysis step as an independent script with a consistent interface (same input path, predictable output location)
2. Put the pipeline procedure in a skill. Keep `CLAUDE.md` short, and hold in it only what the agent cannot work out from the code itself, such as an order of steps that no script encodes
3. Let the agent execute each script, monitor for errors, and collect outputs
4. Have the agent read all intermediate reports and generate the final artifact

**Example — Multi-report compliance analysis:**

- Separate scripts analyze logging, access-control, encryption, and retention evidence from the same system snapshot
- Each script produces a markdown or JSON report in `reports/`
- The agent reads all reports, cross-references inconsistencies, and generates a single review dashboard with flagged gaps

## Trade-offs

**Pros:**

- **Flexible orchestration** — adding or removing pipeline steps requires no code changes to the coordinator
- **Content-aware aggregation** — the agent can summarize, highlight, and cross-reference findings across steps
- **Low setup cost** — no need for dedicated workflow engines like Airflow or Prefect for moderate-scale pipelines
- **Interactive debugging** — the agent can inspect failures, fix scripts, and re-run specific steps

**Cons:**

- **Cost scales with output volume** — the agent must read all intermediate reports, consuming tokens proportional to total output size
- **Reproducibility concerns** — LLM-generated final outputs may vary between runs unless carefully prompted
- **Not suited for massive scale** — works best with tens of steps, not thousands; dedicated workflow engines are better for large DAGs
- **Requires structured intermediates** — scripts must produce outputs the agent can parse reliably

## Known Implementations

- [dna-claude-analysis](https://github.com/shmlkv/dna-claude-analysis) — contributor example of a multi-step analysis pipeline with agent-generated final reporting

## References

- [Building Effective Agents — Anthropic](https://www.anthropic.com/engineering/building-effective-agents) (2024)
- [Multi-Model Orchestration for Complex Edits](multi-model-orchestration-for-complex-edits.md) — related pattern for staged orchestration across specialized steps
- [Autonomous Workflow Agent Architecture](autonomous-workflow-agent-architecture.md) — related pattern focused on workflow execution, monitoring, and recovery
