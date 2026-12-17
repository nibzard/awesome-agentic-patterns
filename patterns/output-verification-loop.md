---
title: Output Verification Loop
status: emerging
authors: ["John Weston (@JohnnyTarrr)"]
based_on: ["VeroQ Shield (veroq-ai)", "FActScore (Min et al., EMNLP 2023)"]
category: "Reliability & Eval"
source: "https://aclanthology.org/2023.emnlp-main.741/"
tags:
  - verification
  - hallucination-detection
  - trust-scores
  - fact-checking
  - multi-agent
summary: >-
  Verify LLM outputs by extracting individual claims, checking each against
  evidence sources, and returning per-claim trust scores before acting on
  the result.
complexity: low
effort: hours
impact: high
signals: ["Agent output feeds into decisions or downstream agents", "Hallucination risk is non-trivial", "Compliance requires an audit trail"]
anti_signals: ["Output is purely creative with no factual claims", "Latency budget under 500ms"]
related: ["reflection", "self-critique-evaluator-loop"]
updated_at: "2026-12-14"
last_reviewed: "2026-12-14"
review_verdict: "changed"
---

## Problem

LLM agents confidently produce outputs that contain factual errors, hallucinated citations, or unsupported claims. In multi-agent pipelines the problem compounds: one agent's hallucination becomes another agent's input. Standard reflection loops catch stylistic issues but lack grounding against external evidence, so factual errors pass through unchallenged.

## Solution

Insert a verification step between generation and action. The step works in three phases:

1. **Claim extraction** -- decompose the LLM output into individual, atomic claims.
2. **Evidence retrieval** -- for each claim, retrieve supporting or contradicting evidence from authoritative sources (APIs, knowledge bases, RAG stores).
3. **Scoring** -- assign a per-claim trust score based on evidence alignment and return an aggregate confidence for the full output.

The agent (or orchestrator) uses the scores to decide whether to proceed, retry with a corrected prompt, or escalate to a human.

```pseudo
output = agent.generate(prompt)
result = verify(output, context)

if result.trust_score >= threshold:
    proceed(output)
else:
    retry_with_feedback(result.flagged_claims)
```

In multi-agent systems, verify the finished output of an agent when other agents depend on it, so errors do not propagate through the pipeline. Do not add a grader at each hand-off: the currency block below gives the reason. Verification receipts (a permanent record of each check) provide an audit trail for compliance.

## How to use it

**Currency (December 2026):** A separate grader that checks each claim against fetched evidence still pays off on current Claude models when it checks finished work. Claude Managed Agents (beta) provides this grader: with Outcomes, the platform provisions a grader in its own context window that fetches every cited page and checks each quote against a rubric, on `claude-sonnet-5-5`. The rule to verify at each agent boundary does not hold. Anthropic now advises against intermediate review steps, because a reviewer on each tool call raised the cost and did not improve the accuracy on a toy support-desk benchmark. Sources: [Outcomes: agents that verify their own work](https://platform.claude.com/cookbook/managed-agents-cma-verify-with-outcome-grader) (2026-05-03); [Unhobbling agent harnesses](https://claude.dev/blog/unhobbling-agent-harnesses/) (2026-12-08); [How the Claude Code team thinks about verification](https://claude.dev/blog/how-the-claude-code-team-thinks-about-verification) (2026-11-16).

- Verify finished work that others will depend on, such as a cited brief or a final answer. Do not add a grader after each tool call or each intermediate step.
- Use a grader that runs in its own context window and does not see the reasoning of the writer. On Claude Managed Agents (beta), you write the rubric of an outcome, and the platform provisions the grader with the same model and tools as the writer.
- Write the rubric so that the grader must fetch the evidence and find the quote on the cited page. The default failure mode is a grader that approves everything.
- Ask the writer for a citation with a short verbatim quote for each factual claim, so that the grader can search for the quote on the cited page.
- Cap the number of revisions. The field `max_iterations` of Claude Managed Agents defaults to 3 and has a maximum of 20.
- When you build the grader yourself, grade with code when a check can run as code. Use a model that is different from the model that produced the output.
- Set a trust-score threshold appropriate to the domain (higher for medical/financial, lower for exploratory research).
- Keep the verification receipts when you need a compliance audit trail.

### Known implementations

- [VeroQ Shield](https://github.com/veroq-ai/shield) -- claim-level verification against real-time evidence from the API of the vendor, with Python and TypeScript SDKs and a trust score from 0 to 1. The README names no self-hosted option. An early-stage vendor project (5 commits, no releases, paid tiers from $24 to $399 per month); no affiliation between the pattern author and veroq-ai is disclosed.
- [OpenFactCheck](https://arxiv.org/abs/2405.05583) -- open-source library for the same claim-decomposition plus evidence-retrieval pipeline.

## Trade-offs

- **Pros:** Catches factual errors that reflection loops miss; provides quantified confidence rather than binary pass/fail; audit trail via receipts; composable across multi-agent pipelines.
- **Cons:** Adds latency per verification call; evidence quality bounds verification quality; requires an evidence source relevant to the domain.

## References

- [VeroQ Shield -- LLM output verification](https://github.com/veroq-ai/shield)
- [FActScore: Fine-grained Atomic Evaluation of Factual Precision in Long Form Text Generation](https://aclanthology.org/2023.emnlp-main.741/) (Min et al., EMNLP 2023) -- established the decomposition-into-atomic-claims plus evidence-check lineage this pattern follows
- [OpenFactCheck: Building, Benchmarking Customized Fact-Checking Systems and Evaluating the Factuality of Claims and LLMs](https://arxiv.org/abs/2405.05583) (2024) -- open-source, maintained implementation of the pipeline
- [Self-Refine: Iterative Refinement with Self-Feedback](https://arxiv.org/abs/2303.17651) (Madaan et al., 2023) -- related but lacks external evidence grounding
- [FacTool: Factuality Detection in Generative AI](https://arxiv.org/abs/2307.13528) -- academic approach to claim-level verification
