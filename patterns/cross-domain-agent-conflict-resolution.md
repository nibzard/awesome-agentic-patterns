---
title: Cross-Domain Agent Conflict Resolution
status: proposed
authors: ["Narasimhan Ramani (@Narasimhan-Ramani)"]
based_on: ["Governance-as-a-Service (Gaurav et al. 2025)", "Open Policy Agent policy-as-code", "Multi-objective decision analysis"]
category: "Orchestration & Control"
source: "https://arxiv.org/abs/2508.18765"
tags: [multi-agent, conflict-resolution, policy-as-code, governance, orchestration, drift-detection]
summary: "A coordination layer that cross-references recommendations from independent domain agents, detects conflicts on shared resources, and resolves them through policy-as-code."
signals: ["Several domain agents assess or act on the same resources", "Conflicting recommendations have financial, operational, or compliance cost", "You need an auditable record of why one recommendation won", "The rule that decides each conflict is deterministic, so you can write it as policy code"]
anti_signals: ["Only one agent acts on the resources", "Agents do not share a common resource identifier scheme", "A partition of the resources at design time keeps the agents apart, so no conflict can arise"]
updated_at: '2026-12-16'
last_reviewed: '2026-12-15'
review_verdict: 'scoped'
---

## Problem

Teams increasingly run several independent, domain-specific agents against the
same environment or dataset — for example, a cost-optimization agent, a
reliability agent, a compliance agent, and a performance agent all assessing the
same cloud infrastructure. Each agent is individually competent within its
domain, but none of them are aware the others exist.

This produces silent, unresolved conflicts: one agent recommends deallocating
an idle resource to save cost, while another recommends adding redundancy to
the same resource for reliability, and a third recommends scaling it up for
performance. If recommendations are acted on independently (for example, via
auto-remediation), the result is thrashing, wasted work, or actively harmful
changes — with no record of *why* the conflict happened or *which*
recommendation should have won.

## Solution

Insert a coordination/governance layer **above** the domain agents that never
does the domain-specific assessment itself, but instead:

1. **Collects** each domain agent's output as structured findings/
   recommendations keyed by a shared resource identifier.
2. **Cross-references** recommendations by resource ID to detect conflicts
   (a "mesh" evaluation step) and computes a composite priority score per
   recommendation.
3. **Resolves** conflicts through policy-as-code (for example, OPA/Rego, or an
   embedded rule engine) rather than hardcoded if/else logic, so
   organizational governance rules (which domain wins, under which
   conditions) are explicit, versioned, and auditable — falling back to a
   domain-priority hierarchy or LLM-assisted arbitration only when no policy
   matches.
4. **Monitors drift** by comparing each new assessment against a previous
   baseline, flagging when risk levels, KPIs, or recommendation outcomes
   change materially over time.

```mermaid
graph TD
    A[Domain Agent 1] --> D[Conflict Detector]
    B[Domain Agent 2] --> D
    C[Domain Agent N] --> D
    D --> E[Policy Engine]
    E -->|policy match| F[Resolved Outcome]
    E -->|no match| G[Priority Ladder / LLM Arbitration]
    G --> F
    F --> H[Drift Monitor vs. Baseline]
```

## Evidence

- The runtime enforcement layer follows published work: the
  [Governance-as-a-Service](https://arxiv.org/abs/2508.18765) framework
  (Gaurav, Heikkonen, and Chaudhary, 2025) intercepts and scores the outputs
  of multiple agents against declarative policies, without modifying the
  agents. It was evaluated in simulation on content generation and financial
  decision-making tasks.
- That paper regulates individual agent outputs. It does not cross-reference
  recommendations by resource ID, arbitrate between conflicting domain
  recommendations, or monitor drift.
- As of October 2026, no public implementation or deployment writeup of this
  exact conflict-arbitration layer was found. Treat the composition above as
  a proposal built from established parts, not as a deployed pattern.

## How to use it

**Currency (December 2026):** No page that the review read tests the full layer on a model of 2026. The only evaluated part, a governance layer that intercepts the output of each agent, ran in simulation on open-source models of 2025. Pages of 2026 support the parts: agents that share a codebase can make incompatible changes, deterministic rules belong in code, and a gateway can check policy on every call. A team of 1,000 agents on an early version of Claude Fable 5.2 ran under a classifier that can block each tool call; the page shows a governance layer above the agents, and no arbitration. The pattern earns its cost when more than one agent team acts on the same resources, the recommendations carry a shared resource identifier, and the rule that decides each conflict is deterministic. Sources: [Multi-agent coordination patterns: Five approaches and when to use them](https://claude.com/resources/articles/multi-agent-coordination-patterns) (2026-04-10); [How Anthropic's engineers turn ideas into AI agents](https://claude.com/resources/articles/how-anthropics-engineers-turn-ideas-into-ai-agents) (2026-12-07); [Safely scaling multi-agent teams with Claude Fable 5.2](https://claude.dev/blog/safely-scaling-multi-agent-teams-with-fable-5-2) (2026-11-09); [The state of MCP security in 2026](https://techcommunity.microsoft.com/blog/microsoft-security-blog/the-state-of-mcp-security-in-2026/4531327) (2026-06-26).

**Applicable when:**

- More than one agent (or team) independently assesses/acts on the same
  resources, dataset, or environment.
- Conflicting recommendations have real cost if acted on blindly (financial,
  operational, or compliance risk).
- You need an auditable record of *why* one recommendation was chosen over
  another, not just which one "won."

**Implementation considerations:**

- Recommendations need a common resource identifier scheme across all domain
  agents — without it, conflict detection can't match records at all.
- Start with a small number of explicit policies covering your highest-risk
  conflicts (for example, "reliability protections override cost optimizations for
  production resources") before trying to cover every case.
- Keep a fallback resolution path (priority ladder, human escalation, or
  LLM-assisted arbitration) for conflicts no policy anticipated — don't let
  the system silently drop unmatched conflicts.
- The coordination layer should stay domain-agnostic: it should not need code
  changes to support a new domain agent, only a new policy and a mapping into
  the shared schema.

## Trade-offs

**Pros:**

- Conflicts become visible and auditable instead of silently overwriting each
  other or executing in an undefined order.
- Governance logic lives in versioned, reviewable policy files rather than
  scattered application code.
- New domains can be added without changing the arbitration logic, only
  adding policies/mappings.

**Cons:**

- Adds a coordination hop and latency versus letting each agent act
  independently.
- Requires upfront investment in a shared resource-identifier scheme across
  otherwise-independent agent teams.
- Policy coverage has to be actively maintained — stale or missing policies
  fall back to weaker heuristics (priority ladder/LLM), which are less
  auditable than explicit rules.

## References

- [Governance-as-a-Service: A Multi-Agent Framework for AI System Compliance and Policy Enforcement](https://arxiv.org/abs/2508.18765) (arXiv:2508.18765, 2025) — the closest published mechanism: a modular, policy-driven layer that intercepts and evaluates multi-agent outputs at runtime with declarative rules and trust scores. It covers policy enforcement, not resource-ID conflict arbitration or drift monitoring.
- [Open Policy Agent](https://github.com/open-policy-agent/opa) — a general-purpose policy-as-code engine. Its documentation covers authorization for systems such as Kubernetes and Terraform; it supplies the tooling for explicit, versioned rules, but describes nothing about coordinating AI agents.
- [Multi-Criteria Decision Analysis](https://www.gov.uk/government/publications/multi-criteria-analysis-manual-for-making-government-policy) — general guidance for making trade-offs among competing objectives explicit and reviewable. It is methodology support for the composite scoring step, not a source on agent conflict resolution.
