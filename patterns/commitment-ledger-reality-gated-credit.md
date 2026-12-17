---
title: "Commitment Ledger with Reality-Gated Credit"
status: proposed
authors: ["Max Baluev (@maxbaluev)"]
based_on: ["AccInt implementation example", "Reflexion-style episodic feedback", "SRE postmortem practice"]
category: "Learning & Adaptation"
source: "https://github.com/maxbaluev/accreted-intelligence"
tags: [commitment-ledger, outcome-feedback, agent-memory, credit-assignment, reality-gating]
summary: "Records agent promises and credits retrieved memory only after an externally verifiable outcome settles."
complexity: medium
effort: days
impact: medium
signals: ["Multi-step agent work with a clear success or failure signal", "The outcome arrives after the action, from a merge, a reply, a test run, or an incident metric", "The model writes memory notes that it has not confirmed", "Need for an auditable learning history"]
anti_signals: ["One-shot answers or work with no observable outcome", "A task with a check right after each answer, where a current Claude model marks a note as confirmed after the check", "Highly sensitive data without a retention policy"]
prerequisites: ["Persistent ledger", "Outcome verifier", "Memory retrieval provenance"]
related: ["episodic-memory-retrieval-injection", "memory-reinforcement-learning-memrl", "incident-to-eval-synthesis"]
tools: ["memory-store", "verifier", "ledger"]
domains: ["coding", "research", "operations"]
updated_at: "2026-12-16"
last_reviewed: "2026-12-12"
review_verdict: "scoped"
---

## Problem

Agents often write memories or update heuristics immediately after generating an answer. That creates weak learning signals:

- A plausible answer can be recorded as if it worked.
- Retrieved memories get credited even when the final action later fails.
- Human review, tests, production incidents, and real replies are disconnected from the memory records that influenced the action.
- Future agents cannot audit which past commitments were predictions, which were settled facts, and which were never verified.

The result is memory that compounds confidence faster than it compounds truth.

## Solution

Add a **commitment ledger** between retrieval and memory updates.

1. Before acting, record the goal, the retrieved memories or context IDs, the planned action, and the expected success condition.
2. Execute the action normally: code change, email, research answer, deployment, ticket update, or tool call.
3. Wait for a real outcome: passing tests, merged PR, user confirmation, incident resolution, benchmark result, support reply, or other external signal.
4. Settle the commitment with a provenance tier and update memory credit only from that settlement.

```pseudo
commitment = ledger.open({
  goal,
  retrieved_ids,
  planned_action,
  success_condition
})

result = act(planned_action)
outcome = verifier.wait_for_signal(result, success_condition)

ledger.close(commitment.id, outcome)
memory.credit(
  retrieved_ids,
  reward=outcome.score,
  provenance=outcome.provenance
)
```

Useful provenance tiers:

- **self-graded:** the agent believes it worked; weak prior only.
- **runtime:** a local tool, test, or evaluator produced a checkable result.
- **external:** the outside world answered, such as a merge, reply, production metric, or incident closure.
- **owner:** a responsible human explicitly accepted or rejected the result.

This separates "the agent predicted this would help" from "reality confirmed it helped."

## Evidence

- **Evidence Grade:** `low`
- **Sourcing caveat:** the only implementation so far is the pattern author's own repository, whose implementing engine is closed-source ("the engine source is private" per its README), so the mechanism is self-reported and unverifiable, and this file is author-self-sourced.
- **Most Valuable Findings:**
  - Reflexion shows that explicit episodic feedback can improve repeated task performance without model weight updates.
  - SWE-bench-style evaluation demonstrates the value of real repository tests as settlement signals for coding agents.
  - SRE postmortem practice supports converting real outcomes into durable learning artifacts rather than relying on unaudited recollection.
  - Independent of that implementation, outcome-driven memory credit is an active technique: MemGuard keeps the output of a verifier as persistent lifecycle metadata, with descriptors that attach to every candidate memory before activation ([MemGuard: Persisting Verifier Signals for LLM-Agent Memory Governance](https://aclanthology.org/2026.emnlp-main.423/)), and MemRL identifies high-utility strategies from environmental feedback ([arXiv 2601.03192](https://arxiv.org/abs/2601.03192)).
- **Unverified / Unclear:** How to assign fractional credit across many retrieved memories remains implementation-specific; the reference implementation has no counterfactual harness yet.

## How to use it

**Currency (December 2026):** Current Claude models apply the rule of this pattern in a benchmark of Anthropic, where Claude Sonnet 5 marked each answer as confirmed after the grader had checked it. Claude Opus 5.5 and Claude Sonnet 5.5 also captured validated rules in memory, with only a memory folder and general guidance in the harness. The ledger earns its cost when the model stores notes that it has not confirmed, as Claude Sonnet 4.6 did. It also earns its cost when the outcome arrives late or from outside, or when the work needs an audit trail. The reference implementation is self-reported and its engine is private. Sources: [The components of agent memory](https://www.anthropic.com/research/components-of-agent-memory) (2026-11-06); [GitHub - maxbaluev/accreted-intelligence: AccInt - local-first MCP Work Model for coding agents that learns from real outcomes.](https://github.com/maxbaluev/accreted-intelligence) (date not shown).

Use this when an agent repeatedly works in the same environment and later reality can verify whether the action helped.

Implementation checklist:

- Define the smallest commitment record that preserves auditability: goal, retrieved context IDs, planned action, and expected outcome.
- Make unsettled commitments first-class. Do not let them silently become validated memories.
- Use weak credit for self-grades and stronger credit for runtime, external, or owner-verified outcomes.
- Store negative outcomes too. Failed commitments are useful counterexamples when future tasks look semantically similar.
- Periodically summarize settled commitments into higher-level guidance, but keep links back to the original evidence.

Common applications:

- Coding agents that retrieve past fixes, then settle credit from tests, CI, review, or merge status.
- Research agents that cite prior notes, then settle credit from human acceptance or downstream reuse.
- Operations agents that propose mitigations, then settle credit from incident metrics or postmortems.

## Trade-offs

**Pros:**

- Prevents unverified self-belief from becoming high-confidence memory.
- Creates an auditable chain from retrieved context to action to outcome.
- Makes failures reusable without erasing the evidence trail.
- Supports delayed learning when the real answer arrives minutes, days, or weeks later.

**Cons:**

- Requires durable storage for open commitments.
- Needs a verifier or human process that can map outcomes back to commitments.
- Adds latency to high-confidence learning because credit waits for settlement.
- Can overfit to easy-to-measure outcomes if qualitative review is never included.

## References

- AccInt uses this pattern as an implementation example: https://github.com/maxbaluev/accreted-intelligence (closed-source engine; self-reported results)
- Reflexion: Language Agents with Verbal Reinforcement Learning: https://arxiv.org/abs/2303.11366
- MemRL: Self-Evolving Agents via Runtime Reinforcement Learning on Episodic Memory: https://arxiv.org/abs/2601.03192 - independent evidence that reinforcement learning on episodic memory is an active technique: MemRL identifies high-utility strategies through environmental feedback. Distinct from [Memory Reinforcement Learning (MemRL)](memory-reinforcement-learning-memrl.md), which learns utility scores inside one memory system: this pattern's contribution is the commitment ledger and provenance tiers that gate when credit may be applied.
- MemGuard: Persisting Verifier Signals for LLM-Agent Memory Governance: https://aclanthology.org/2026.emnlp-main.423/ - independent implementation of verifier signals that stay attached to memory: MemGuard keeps the output of a verifier as persistent lifecycle metadata (October 2026)
- SWE-bench: Can Language Models Resolve Real-World GitHub Issues?: https://arxiv.org/abs/2310.06770
- Google SRE Book, Postmortem Culture: https://sre.google/sre-book/postmortem-culture/
