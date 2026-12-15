---
title: Budget-Aware Model Routing with Hard Cost Caps
status: emerging
authors: ["Codex (@openai)"]
based_on: ["Multi-model routing practices from production LLM systems"]
category: "Orchestration & Control"
source: "https://arxiv.org/abs/2305.05176"
tags: [routing, cost-control, multi-model, orchestration, reliability]
summary: "Routes each request to the cheapest model that meets its needs under hard cost caps, and escalates only when quality gates fail"
signals: ["Model bills grow faster than product value", "Every request goes to the strongest model by default", "High-volume workflows with measurable quality targets"]
anti_signals: ["Task complexity cannot be classified reliably", "Team cannot maintain an extra routing control plane"]
updated_at: "2026-12-14"
last_reviewed: "2026-12-12"
review_verdict: "contested"
---

## Problem

Agent systems often route every request to the strongest model by default, which quietly inflates cost and reduces throughput under load. Soft budget guidance in prompts is not enough because model selection happens in control code, not language outputs. Teams need deterministic guardrails that preserve quality for hard tasks while preventing runaway token spend for routine work.

## Solution

Introduce a routing layer with explicit budget contracts and hard caps per request, user, and workflow lane.

Key elements:
- A tiered model catalog (`small`, `medium`, `frontier`) with capability metadata.
- A policy engine that computes a maximum allowable spend before each call.
- Deterministic fallback rules when the selected model would exceed budget.
- Quality override paths for safety-critical or high-value workflows.

Typical flow:
1. Classify task complexity and risk.
2. Assign an expected token envelope and max dollar budget.
3. Select the cheapest model that satisfies required capabilities.
4. Enforce a hard cap before each model/tool step.
5. Escalate only when objective signals justify the extra cost.

**Cascade routing**: Try the cheapest adequate model first; if quality gates fail, escalate to stronger models. Learned routing policies trained on human preference data can improve selection accuracy while respecting budget constraints.

```pseudo
budget = policy.max_cost(task_type, user_tier)
candidate = router.pick_model(task_features, budget)

if estimate_cost(candidate, context) > budget:
    candidate = router.next_cheaper(candidate)

result = call_model(candidate, context)
if quality_gate.failed(result) and policy.can_escalate(task_type):
    result = call_model(router.next_stronger(candidate), context)
```

## How to use it

**Currency (December 2026):** Several providers now offer hard caps. Claude Code has `--max-budget-usd` to stop a run in print mode, OpenAI returns a 429 error for requests that pass a hard spend limit, and Google Cloud added spend caps in 2026. On current Claude models, the best practices of Claude Code say that Sonnet costs less on routine work, and that Haiku is a good fit for subagents with simple jobs. Two studies of 2026 (abstract only) find that learned routers and commercial routers often do not beat a simple baseline. Start with fixed rules by task type and with the caps of the provider, and add a router only when it beats that baseline on your own tasks. Sources: [CLI reference](https://code.claude.com/docs/en/cli-reference) (modified 2026-12-11); [Rate limits](https://developers.openai.com/api/docs/guides/rate-limits) (date not shown); [We’re going to need default hard budget caps on pretty much everything](https://simonwillison.net/2026/oct/3/default-hard-budget-caps) (2026-10-03); [Best practices for Claude Code](https://code.claude.com/docs/en/best-practices) (modified 2026-12-11); [LLMRouterBench: A Massive Benchmark and Unified Framework for LLM Routing](https://arxiv.org/abs/2601.07206) (2026-01-12); [Most of the LLM Routing Gap Is Task Type](https://arxiv.org/abs/2608.23023) (2026-08-24).

- Use it when model bills are growing faster than product value.
- Start with high-volume workflows where quality targets are measurable.
- Add routing telemetry: selected model, estimated cost, actual cost, escalation reason.
- Define hard-fail behavior for cap breaches (defer, partial answer, or human handoff).
- Check provider-native caps before building your own: for example Claude Code's `--max-budget-usd` flag stops a run once estimated API spend reaches a set amount.

## Trade-offs

* **Pros:** Predictable spending, better capacity planning, and clear escalation policy.
* **Cons:** More control-plane complexity and risk of under-powering hard requests if classification is weak.
* **Counter-evidence of 2026.** Two studies find that many routers do not beat a simple baseline. LLMRouterBench covers 33 models and 10 routing baselines, and it reports that "several recent approaches, including commercial routers, fail to reliably outperform a simple baseline" (2026-01-12). A second study reports that "Learned routers often fail to beat simply always calling the strongest model" (2026-08-24). The same study reports that its static table, with one model for each task type, answered 262 of 294 questions at $3.33 per run, against 245 at $7.69 for the best single model. The study fitted and scored the table on the same 294 questions, with no holdout. The two results come from the abstracts of the papers.

## References

- https://arxiv.org/abs/2305.05176 - FrugalGPT (Stanford, 2023): learned query cascades; the hard-cap layer on top is this pattern's addition, not the paper's
- https://arxiv.org/abs/2406.18665 - RouteLLM (ICLR 2025)
- https://arxiv.org/html/2510.08439v1 - xRouter (2025)
- https://arxiv.org/abs/2601.07206 - LLMRouterBench (2026): benchmark covering both performance-oriented and performance-cost routing
- https://arxiv.org/abs/2609.37902 - Market-Aware Routing for Open-Weight LLM Inference (Sep 2026): routing must also pick the serving provider, not just the model
- https://code.claude.com/docs/en/cli-reference - Claude Code CLI reference: `--max-budget-usd` as an example of a provider-native hard spend cap
- https://developers.openai.com/api/docs/guides/rate-limits - OpenAI rate and spend limits: requests that exceed a project or organization budget cap fail hard with 429
