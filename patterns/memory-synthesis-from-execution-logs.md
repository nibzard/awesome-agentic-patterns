---
title: Memory Synthesis from Execution Logs
status: emerging
authors:
  - Nikola Balic (@nibzard)
based_on:
  - Anthropic Internal Users
  - Claude Code Team
category: Context & Memory
source: >-
  https://every.to/podcast/transcript-how-to-use-claude-code-like-the-people-who-built-it
tags:
  - memory
  - logs
  - diary
  - synthesis
  - pattern-detection
  - knowledge-extraction
  - learning
slug: memory-synthesis-from-execution-logs
id: memory-synthesis-from-execution-logs
summary: "Has the agent write a structured diary per task, then runs synthesis agents over many diaries to turn recurring patterns into rules, commands, and tests"
signals: ["Agent handles many similar tasks over time", "Lessons from single tasks are too specific to reuse directly", "Task logs can be stored and reviewed periodically"]
anti_signals: ["Too few task logs to find recurring patterns", "Logs contain sensitive data that cannot be kept"]
updated_at: '2026-12-14'
last_reviewed: '2026-12-14'
review_verdict: 'changed'
---

## Problem

Individual task execution transcripts contain valuable learnings, but:

- **Too specific**: "Make this button pink" isn't useful as general guidance
- **Unknown relevance**: Hard to predict which learnings apply to future tasks
- **Scattered knowledge**: Insights buried across hundreds of conversation logs
- **Abstraction challenge**: Difficult to know the right level of generality

Simply memorizing everything creates noise; ignoring everything loses valuable patterns.

## Solution

Implement a **two-tier memory system**:

1. **Task diaries**: Agent writes structured logs for each task (what it tried, what failed, why)
2. **Synthesis agents**: Periodically review multiple task logs to extract reusable patterns

The synthesis step identifies recurring themes across logs, surfacing insights that aren't obvious from any single execution. This approach is validated by academic research: Reflexion (NeurIPS 2023) achieved 91% pass@1 on HumanEval using episodic memory with self-reflection, and Stanford's Generative Agents paper demonstrates "reflection" mechanisms that synthesize higher-level insights from multiple memories.

```mermaid
graph TD
    A[Task 1: Diary Entry] --> D[Synthesis Agent]
    B[Task 2: Diary Entry] --> D
    C[Task 3: Diary Entry] --> D
    D --> E[Extract Patterns]
    E --> F[Update System Prompts]
    E --> G[Create Slash Commands]
    E --> H[Generate Observations]
```

**Example diary entry format:**

```markdown
## Task: Add authentication to checkout flow

Attempted approaches:
1. JWT tokens in localStorage - failed due to XSS concerns
2. HTTP-only cookies - worked but needed CORS config
3. Session tokens with Redis - chosen solution

What worked:

- Redis session store with 24hr expiry
- CORS whitelist in production config

Mistakes made:

- Forgot to handle token refresh initially
- Missed error handling for expired sessions

Patterns discovered:

- Auth changes always need CORS update
- Need both client and server-side expiry checks
```

Reflexion keeps the reflections of the agent in an episodic memory buffer, and Generative Agents "synthesize those memories over time into higher-level reflections". Both papers are from 2023. Neither source compares a structured diary with a raw transcript: the text of Reflexion has no occurrence of "blob" or "structured", and the abstract of ParamMem describes a parametric memory module.

Adjacent automated capabilities now cover part of this loop: Claude Code's auto memory has the agent write its own typed learning notes (user, feedback, project, reference), and the Claude API memory tool gives applications a file-based store-and-retrieve primitive. Claude Code loads the first 200 lines or 25KB of the file `MEMORY.md` at the start of a session, and Claude reads the other notes on demand. Claude Managed Agents also offers a synthesis pass over past sessions, named Dreams, as a research preview. On a harness without such a pass, you add the synthesis step that those features leave to you: review many entries and promote recurring ones into rules, commands, and tests.

Distinct from [Cross-Agent Lesson Sharing via Git](cross-agent-lesson-sharing.md), which spreads already-synthesized lessons between agents through a version-controlled file, and from [Episodic Memory Retrieval & Injection](episodic-memory-retrieval-injection.md), which retrieves past episodes as task hints rather than distilling them into new rules.

## How to use it

**Currency (December 2026):** The synthesis step now has a vendor implementation. Anthropic calls it dreaming: a background pass that reads past transcripts and notes and improves the memory that later sessions read, and Claude Managed Agents offers it as a research preview named Dreams. A cookbook of November 2026 runs the pass on Claude Sonnet 5.5 and Claude Haiku 5.5; over fifty long transcripts, a dream cost about $8 at list price, and no review runs by default. With Claude Opus 5 agents, the score on 25 questions grew from 13% to 48% of graded criteria as the wiki grew over 128 sessions; on another task, the wiki gave no clear gain. The pattern earns its cost when many similar tasks leave transcripts and a rule needs evidence from several; the memory page of Claude Code documents no such pass, so there you build it yourself. Sources: [Dreaming with a dynamic workflow](https://platform.claude.com/cookbook/managed-agents-cma-dreaming-with-a-dynamic-workflow) (2026-11-02); [The components of agent memory](https://www.anthropic.com/research/components-of-agent-memory) (2026-11-06); [How Claude remembers your project](https://code.claude.com/docs/en/memory) (modified 2026-12-11).

**Implementation approach:**

### Phase 1: Structured logging

One recipe of Anthropic uses the finished sessions of the harness as its diaries: you export them as transcript files, one file per session. To keep diaries of your own, configure agents to write task diaries in consistent format:

- What was attempted and why
- What failed and the error messages
- What succeeded and why it worked
- Edge cases discovered
- Patterns that might generalize

### Phase 2: Periodic synthesis

Run a background pass over the finished sessions (weekly, after N tasks). One recipe of Anthropic uses a lead agent, one analyzer agent for each transcript that writes small linked memory files, and an organizer agent that tidies the store. The recipe has no review by default, so read the store before a session mounts it: a bad transcript can reach the next session. A prompt for one synthesis agent of your own:

```pseudo
synthesis_agent.prompt = """
Review these 50 task diaries.
Identify patterns that appear in 3+ tasks.
For each pattern, suggest:

- A general rule to add to CLAUDE.md
- A potential slash command
- A test case to prevent regression
"""
```

### Phase 3: Knowledge integration

Feed synthesized insights back into:

- System prompts (CLAUDE.md)
- Reusable commands
- Automated checks/hooks
- Test suites
- A memory store that later sessions mount read-only, as in the recipe of the cookbook

**Real usage at Anthropic (from transcript):**

> "There are some people at Anthropic where for every task they do, they tell Claude Code to write a diary entry in a specific format... they even have these agents that look over the past memory and synthesize it into observations."

## Trade-offs

**Pros:**

- **Pattern detection**: Finds recurring issues humans might miss
- **Right abstraction level**: Synthesis across multiple tasks reveals what's general
- **Automatic knowledge extraction**: Don't rely on humans remembering to document
- **Evolving memory**: System learns and improves over time
- **Evidence-based**: Patterns backed by multiple occurrences, not speculation

**Cons:**

- **Storage overhead**: Must persist all task logs
- **Synthesis complexity**: Requires sophisticated agents to extract good patterns
- **False patterns**: May identify coincidental correlations
- **Maintenance burden**: Synthesized rules need periodic review
- **Privacy concerns**: Logs may contain sensitive information
- **Token costs**: Synthesis over many logs is expensive
- **Cold start problem**: Insufficient data for reliable pattern extraction initially

**Open questions:**

- How many occurrences validate a pattern?
- How to prune outdated or wrong patterns?
- What's the right synthesis frequency?
- How to handle conflicting patterns across logs?

## References

* Cat Wu: "Some people at Anthropic where for every task they do, they tell Claude Code to write a diary entry in a specific format. What did it try? Why didn't it work? And then they even have these agents that look over the past memory and synthesize it into observations."
* Cat Wu: "if I say make the button pink, I don’t want you to remember to make all buttons pink in the future. And so I think synthesizing the memory from a lot of logs is a way to find these patterns more consistently."
* [AI & I Podcast: How to Use Claude Code Like the People Who Built It](https://every.to/podcast/transcript-how-to-use-claude-code-like-the-people-who-built-it)
* Shinn et al. [Reflexion: Language Agents with Verbal Reinforcement Learning](https://arxiv.org/abs/2303.11366) (NeurIPS 2023) - episodic memory with self-reflection achieving 91% pass@1 on HumanEval
* Yao et al. [ParamMem](https://arxiv.org/abs/2602.23320) (2026) - a parametric memory module that encodes cross-sample reflection patterns into model parameters
* Park et al. [Generative Agents: Interactive Simulacra of Human Behavior](https://arxiv.org/abs/2304.03442) (Stanford 2023) - reflection synthesis from multiple memories
* Claude Code auto memory (agent-written learnings loaded into every session): https://code.claude.com/docs/en/memory
* Claude memory tool (API store-and-retrieve primitive for cross-conversation memory): https://platform.claude.com/docs/en/agents-and-tools/tool-use/memory-tool
* Related: [Cross-Agent Lesson Sharing via Git](cross-agent-lesson-sharing.md), [Episodic Memory Retrieval & Injection](episodic-memory-retrieval-injection.md)
