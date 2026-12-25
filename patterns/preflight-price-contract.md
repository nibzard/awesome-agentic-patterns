---
title: "Preflight Price Contract"
status: proposed
authors: ["al-global-tech (@al-global-tech)"]
based_on: ["Provider-side cost estimation APIs and agent spend guardrails"]
category: "Reliability & Eval"
source: "https://martllm.com/docs/quickstart"
tags: [cost-control, preflight, quoting, billing, guardrails]
summary: "Ask the provider to price the exact request before sending it, and treat the returned ceiling as a binding precondition rather than an estimate"
signals:
  - "Per-request price depends on arguments the agent chooses at run time: model, duration, resolution, token limit, or input size"
  - "A wrong argument is discovered only when the bill arrives, long after the call succeeded"
  - "The agent can silently pick a model that is affordable per call but adds up over a workflow"
anti_signals:
  - "The provider charges a flat price, or per call rather than per argument, so there is nothing to price"
  - "The estimate call costs as much as the real call and doubles provider load for no decision"
  - "Prices are negotiated per account, so the catalog number and the billed number drift"
updated_at: "2026-12-25"
last_reviewed: "2026-12-25"
---

## Problem

Agents choose request arguments at run time: a model id, a media duration, a resolution, a token ceiling. Each choice moves the unit price, and an agent has no way to see the price of the call it has just assembled. Two failure shapes follow. The agent sends a request it cannot afford, which is visible only on a bill days later. Or the agent routes to whatever model is cheapest in a hardcoded table, and that table drifts from the provider's real price list until routing means nothing.

Client-side price tables are the usual answer, and they fail in a specific way: the provider owns the numbers, so every price change is a silent breakage in every agent that copied them.

## Solution

Make pricing a preflight exchange with the provider rather than a local table. Before dispatch, send the fully-formed request to a pricing endpoint that returns the cost of that exact request. Dispatch the real call only if the returned cost fits the remaining budget, and pass the ceiling back on the call so the provider enforces it too.

```pseudo
job = agent.assemble(model, prompt, duration, resolution)

quote = provider.quote(job)             # price of this exact request
if quote.max_cost_usd > budget.remaining:
    job = agent.downgrade(job)          # shorter, cheaper model, lower resolution
    quote = provider.quote(job)         # re-price, never reuse the old number
    if quote.max_cost_usd > budget.remaining:
        return escalated("no affordable form of this request")

record(job, quote)                      # the quote is the approval, and the audit line
result = provider.call(job, max_cost=quote.max_cost_usd)

if result.billed_usd > quote.max_cost_usd:
    alert("provider exceeded its own ceiling")
```

Four properties make it a contract rather than an estimate:

- **The quote is a ceiling on that one call, not a forecast of the workflow.** Bills bound each call; only the caller can bound a run.
- **It is bound to the arguments, so any change re-prices.** A quote carried across a model swap or an edited prompt is the classic bug.
- **The ceiling travels back on the call**, so enforcement sits on the side that knows the real price, not only in the agent.
- **The quote is recorded before dispatch**, which turns budget approval into an artefact instead of a log line written after the money is gone.

## Evidence

- **Evidence Grade:** `low`
- **Most Valuable Findings:** Commercial inference providers expose a quote endpoint that prices an exact request and returns a maximum cost (OpenAI and Anthropic-compatible gateways among them), so the pattern is buildable without provider-specific work. See the reference implementation for a live contract.
- **Unverified / Unclear:** How tightly billed price tracks the quoted ceiling across providers and modalities is not published anywhere. Treat "quote == bill" as an assumption to instrument, not a fact.

## How to use it

- **Gate on the quote, never on a cached one.** One quote per dispatch, in the same critical section as the budget check.
- **Store the quote next to the result.** It is the cheapest possible audit trail: it says what the agent expected to spend and why it went ahead.
- **Reject, do not clamp, when the affordable form cannot satisfy the request.** A silently shortened clip is harder to debug than an explicit failure.
- **Alert when `billed_usd` exceeds the quoted ceiling.** Quiet divergence here means the provider's price changed under a contract that claimed otherwise.
- **Keep a coarse client table only as a pre-filter** to rank candidates, and let the quote make the final decision.

### Known implementations

- **MartLLM** exposes `POST /v1/quote` returning `cost_usd` and `max_cost_usd` per call, with the ceiling accepted back as `max_cost` on the call itself.

## Trade-offs

- **Pros:** the agent can decide against a real number instead of a stale one, no price table to maintain, the ceiling is enforced by the party that knows the bill, and every dispatch carries its own approval record.
- **Cons:** an extra round trip before each call, an endpoint that must be kept as available as the main one, and the ceiling is per call, so it says nothing about cumulative spend unless the caller tracks the remainder.

### Failure modes

- **Quote reused after a downgrade.** Symptom: the call bills above the approved figure. Cause: the quote was kept when the arguments changed. Guard: key the quote to a hash of the request and re-price on any mismatch.
- **Ceiling mistaken for a budget.** Symptom: each call is within its cap while the run is far over. Cause: no remainder tracked across calls. Guard: subtract every quote from a run-level balance before dispatch.
- **Quote endpoint treated as optional.** Symptom: spend guardrails silently stop applying during an outage. Cause: a client table fallback that nobody watches. Guard: fail closed, or mark fallback dispatch as unpriced and reconcile it.
- **Estimating instead of quoting.** Symptom: quoted and billed figures drift. Cause: the "quote" is client arithmetic over a copied price list. Guard: only accept a quote the provider computes.

## References

- MartLLM API quickstart, quote contract: https://martllm.com/docs/quickstart
- MartLLM pricing page, for the per-model price list the quote is drawn from: https://martllm.com/llm-api-pricing
