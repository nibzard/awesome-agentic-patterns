---
title: Opponent Processor / Multi-Agent Debate Pattern
status: emerging
authors:
  - Nikola Balic (@nibzard)
based_on:
  - Dan Shipper (Every)
  - Reddit Community
category: Orchestration & Control
source: >-
  https://every.to/podcast/transcript-how-to-use-claude-code-like-the-people-who-built-it
tags:
  - multi-agent
  - debate
  - adversarial
  - bias-reduction
  - uncorrelated-context
  - validation
slug: opponent-processor-multi-agent-debate
id: opponent-processor-multi-agent-debate-pattern
summary: "Spawns agents with opposing roles on the same context, lets them critique each other, then synthesizes their positions to expose bias and blind spots"
signals: ["A high-stakes decision has explicit criteria and competing interests, so an independent opposing view in a fresh context adds information", "A person or a third agent resolves the positions, and the debate has a maximum number of rounds", "The opposing roles start from different viewpoints or incentives"]
anti_signals: ["You want a better answer to the same task or a check of routine work: on current Claude models, the model checks its own work and a subagent does not make the answer better", "The agents are copies of one small model without structured roles: on models of 7B and 8B parameters, that debate costs 2.1 to 3.4 times the tokens of self-correction for equal or lower accuracy", "A simple decision, or a budget that cannot cover two or more times the token cost"]
updated_at: '2026-12-12'
last_reviewed: '2026-12-12'
review_verdict: 'scoped'
---

## Problem

Single-agent decision making can suffer from:

- **Confirmation bias**: Agent finds evidence supporting initial hypothesis
- **Limited perspectives**: One context window misses alternative approaches
- **Insufficient scrutiny**: No adversarial pressure to defend decisions
- **Unexamined assumptions**: Agent doesn't challenge its own reasoning

## Solution

Spawn **opposing agents** with different goals or perspectives to debate each other's positions. The conflict between agents surfaces blind spots, biases, and unconsidered alternatives.

**Key mechanism**: Create agents with opposing incentives or roles, let them critique each other's work, then synthesize results.

```mermaid
graph TD
    A[Main Task] --> B[Agent 1: Advocate]
    A --> C[Agent 2: Critic/Auditor]
    B --> D[Proposes Solution]
    C --> E[Challenges Solution]
    D --> F[Debate / Iteration]
    E --> F
    F --> G[Synthesized Decision]
```

**Example configurations:**

- **Pro vs. Con**: One agent argues for acceptance, another for rejection
- **Optimistic vs. Conservative**: Different risk tolerances
- **User advocate vs. Company auditor**: Competing interests
- **Frontend dev vs. Backend dev**: Different technical perspectives

## How to use it

**Currency (December 2026):** On the current Claude models, the pattern earns its cost only as an independent opposing view on a decision with explicit criteria and competing interests. Claude Opus 5 checks its own work, and Anthropic says not to use subagents to verify or double-check it, but a fresh reviewer helps because it has not seen the reasoning. The documentation of Claude Code gives the example of a team where one teammate plays devil's advocate and Claude synthesizes the findings. This review found no source of 2026 that measures this form on a named frontier model. On models of 7B and 8B parameters, debate without structured roles costs 2.1 to 3.4 times the tokens of self-correction for equal or lower accuracy. Sources: [Best practices for Claude Code](https://code.claude.com/docs/en/best-practices) (modified 2026-12-11); [Prompting Claude Opus 5](https://platform.claude.com/docs/en/build-with-claude/prompt-engineering/prompting-claude-opus-5) (date not shown); [Orchestrate teams of Claude Code sessions](https://code.claude.com/docs/en/agent-teams) (modified 2026-12-03); [The Cost of Consensus: Isolated Self-Correction Prevails Over Unguided Homogeneous Multi-Agent Debate](https://arxiv.org/abs/2605.00914) (2026-04-29).

**Implementation pattern:**

1. Define opposing roles with clear incentives
2. Spawn both agents with same context but different system prompts
3. Have them work independently (uncorrelated context windows)
4. Collect their outputs
5. Either synthesize automatically or review differences manually

**Resolution mechanisms:**

- **Automatic synthesis**: Third agent evaluates and integrates opposing views
- **Weighted aggregation**: Combine outputs with confidence-based weights
- **Human-in-the-loop**: Present trade-offs for manual decision
- **Set limits**: Use max_rounds and deadlock detection to prevent infinite debate

**Concrete example from transcript (expense filing):**

> "I have two subagents, one that represents me and one that represents the company. And they do battle to figure out what's the proper actual set of expenses. It's like an auditor subagent and a pro-Dan subagent."

**Other use cases:**

- **Code review**: Author-defender vs. Security-auditor
- **Architecture decisions**: Simplicity advocate vs. Future-proofing advocate
- **Content moderation**: Free speech vs. Safety
- **Resource allocation**: Different department representatives

**Historical inspiration (from transcript):**

An early Reddit thread showed subagents as a front end dev, a back end dev, a designer, a testing dev, and a PM subagent. The transcript does not say that they debated. Boris Cherny says that the value is the uncorrelated context windows.

## Trade-offs

**Pros:**

- **Reduces bias**: Opposing views surface blind spots
- **Better decisions**: Adversarial pressure improves quality
- **Uncorrelated context**: Independent reasoning prevents groupthink
- **Explicit trade-offs**: Forces articulation of competing values
- **Checks and balances**: No single agent has unchallenged authority

**Cons:**

- **2x+ token cost**: Multiple agents processing same information
- **Slower execution**: Debate takes time compared to single decision
- **Mixed empirical support**: Smit et al. find that debate does not consistently beat cheaper self-consistency baselines across tasks and models ([Should we be going MAD?](https://arxiv.org/abs/2311.17371))
- **May produce conflict**: Agents might deadlock without resolution mechanism
- **Requires synthesis**: Need method to reconcile opposing views
- **Over-engineering for simple tasks**: Not every decision needs debate

## References

* Dan Shipper: "one of my non-technical Claude Code use cases is expense filing... I have two subagents, one that represents me and one that represents the company. And they do battle to figure out what’s the proper actual set of expenses."
* Boris Cherny: "there’s a Reddit thread a while back where someone made subagents for—there was a front end dev and a back end dev, and like a—I think it was like a designer, testing dev— ... There was a PM subagent. ... I think the value is actually the uncorrelated context windows where you have these two context windows that don’t know about each other. And this is kind of interesting. And you tend to get better results this way."
* [AI & I Podcast: How to Use Claude Code Like the People Who Built It](https://every.to/podcast/transcript-how-to-use-claude-code-like-the-people-who-built-it)

**Academic foundations:**
* Du et al. (2023), "Improving Factuality and Reasoning in Language Models through Multiagent Debate" — https://arxiv.org/abs/2305.19118
* Motger et al. (2026), "Multi-Agent Debate Strategies: Survey, Taxonomy, and Challenges" — https://arxiv.org/abs/2607.26212
* Smit et al., "Should we be going MAD? A Look at Multi-Agent Debate Strategies for LLMs" — https://arxiv.org/abs/2311.17371

**Industry implementations:**
* Microsoft AutoGen — Multi-agent conversations with critic/reviewer agents

* Related patterns: [Iterative Multi-Agent Brainstorming](iterative-multi-agent-brainstorming.md) spawns parallel role agents to generate divergent options, while this pattern pits two agents against each other adversarially; [Cross-Cycle Consensus Relay](cross-cycle-consensus-relay.md) coordinates sequential cycles through a shared relay document rather than resolving a single adversarial exchange.
