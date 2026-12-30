---
title: "Context-Cliff Compaction & Cache-Breakeven Guard"
status: emerging
authors: ["SuZhe AI Open Source (@xinyanghu7)"]
based_on: ["SuZhe AI Open Source (https://github.com/suzhe-ai/ai-pricing-mcp)"]
category: "Context & Memory"
source: "https://github.com/suzhe-ai/ai-pricing-mcp"
tags: [context-management, cost-control, prompt-caching, compaction, token-economics, coding-agents]
summary: "Monitors cumulative prompt tokens and cache hit ratios before each agent turn, triggering proactive compaction prior to non-linear long-context pricing cliffs and disabling caching when hit rates drop below breakeven"
signals: ["Multi-turn coding or research agents accumulate tool outputs past 150K+ tokens", "Model providers apply step-function full-request pricing multipliers above a context threshold (e.g., >272K input tokens)", "Agent loops toggle prompt caching across dynamic prefixes or pauses exceeding provider TTL windows"]
anti_signals: ["Single-turn or short-context requests well below tier thresholds", "Workloads running strictly on flat-rate local models with zero marginal token cost"]
updated_at: "2026-12-30"
last_reviewed: "2026-12-30"
---

## Problem

Long-running coding and research agents append test logs, diffs, and file reads to conversation state on every turn. Two non-linear provider billing mechanics turn unchecked context growth into sudden cost spikes:

1. **Full-request long-context pricing cliffs**: Crossing a provider input-token threshold (for example, `272,000` input tokens on frontier reasoning tiers) can double the per-token rate for the **entire** request rather than only the overflow tokens. Adding `5,000` tokens from `270K` to `275K` at a 70% cache hit rate with `2K` output can raise single-turn cost by more than 100%.
2. **Negative-ROI prompt caching**: When cache writes cost `1.25x` and reads cost `0.10x`, solving `1.25 * (1 - h) + 0.10 * h = 1.00` yields a breakeven hit rate of `h* = 5/23 ≈ 21.74%`. Dynamic system prefixes or inter-turn pauses longer than the provider TTL push effective hit rates below `h*`, making caching more expensive than uncached calls.

## Solution

Insert a lightweight pre-turn budget guard between the agent planner and model client that tracks two invariants on every turn:

- **Proactive compaction watermark**: Reserve a safety margin below the provider's step-function cliff (e.g., compact at `~88%` of the cliff, such as `240K` for a `272K` cliff) by summarizing resolved tool outputs and pinning only immutable constraints at the top of the prompt.
- **Dynamic cache-breakeven gate**: Estimate rolling prefix hit rate `h` and elapsed seconds since the previous turn; enable cache breakpoints only when `elapsed < ttl_seconds` and `h > (write_mult - 1.0) / (write_mult - read_mult)`.

```pseudo
function pre_turn_guard(state, provider_policy):
    cliff = provider_policy.long_context_cliff_tokens  # e.g., 272_000
    watermark = int(cliff * 0.88)                      # e.g., ~240_000

    if state.estimated_input_tokens >= watermark:
        state.history = compact_resolved_tool_outputs(state.history)

    h_breakeven = (provider_policy.cache_write_mult - 1.0) / (
        provider_policy.cache_write_mult - provider_policy.cache_read_mult
    )
    use_cache = (
        state.seconds_since_last_turn < provider_policy.cache_ttl_seconds
        and state.rolling_prefix_hit_rate > h_breakeven
    )
    return { history: state.history, enable_prompt_cache: use_cache }
```

## How to use it

- Pair the pre-turn guard with deterministic token estimation and model pricing metadata (for example, a read-only local MCP calculator such as [`suzhe-ai/ai-pricing-mcp`](https://github.com/suzhe-ai/ai-pricing-mcp)) so threshold updates do not require rewriting agent orchestration code.
- Keep static repository instructions and tool schemas in the prefix so compaction only mutates the tail of the message array, preserving cache hits on subsequent turns.

## Trade-offs

- **Pros**: Eliminates surprise 2x single-turn billing cliffs; prevents prompt caching from silently increasing spend on low-hit or idle sessions; deterministic and zero extra LLM calls to evaluate.
- **Cons**: Proactive compaction introduces a brief summarization turn before reaching maximum context; requires maintaining up-to-date provider threshold and multiplier tables.

## References

- [`suzhe-ai/ai-pricing-mcp`](https://github.com/suzhe-ai/ai-pricing-mcp) — Open-source MIT zero-dependency MCP server implementing `calculate_context_cache_roi` and `compare_ai_plans` for non-linear context-cliff and cache-breakeven modeling.
