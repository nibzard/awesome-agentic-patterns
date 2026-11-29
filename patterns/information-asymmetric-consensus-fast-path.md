---
title: "Information-Asymmetric Scouting with Deterministic Consensus Fast-Path"
status: validated-in-production
authors: ["Shaofeng Zhao (@Tomsabay)"]
based_on: ["Multi-agent root-cause localization across polyglot repositories", "Neuro-symbolic verification gates"]
category: "Orchestration & Control"
source: "https://github.com/Tomsabay/dialectic-agent-kit"
tags: [multi-agent, consensus, debate, verification, root-cause-analysis, anti-hallucination, orchestration]
summary: "Give parallel scout agents deliberately asymmetric prior contexts to prevent shared-anchor collapse, verify every source citation mechanically at 0 tokens, and bypass adversarial debate whenever independent scouts tightly converge."
signals:
  - "Multiple identical-backbone agents investigating a large codebase repeatedly fixate on the same superficial error or endpoint"
  - "Adding a critic or debate round frequently overturns correct first-pass answers into plausible-sounding hallucinations"
  - "Agents fabricate or drift line numbers when citing source files in final reports"
anti_signals:
  - "Trivial single-file tasks where one agent already solves the problem deterministically"
  - "Tasks with no verifiable ground-truth artifact (files, schemas, logs) to ground citations against"
updated_at: "2026-11-29"
---

## Problem

Naive multi-agent debugging and code-review systems fail in two opposite ways:

1. **Shared-Anchor Collapse:** Giving every parallel explorer the exact same static call graph or top error trace causes homogeneous LLM backbones to lock onto the same superficial symptom—turning 3 parallel agents into 3 redundant draws of the same wrong guess.
2. **Adversarial False-Overturn:** Always forcing a prosecutor/critic debate round—even when independent scouts already converged on the exact same root cause—pressures the critic to manufacture counter-arguments that overturn correct diagnoses.
3. **Citation Drift & Fabrication:** Prompting an LLM *"never invent line numbers"* still leaks fabricated file paths and misquoted lines into final reports.

## Solution

Separate **information diversity**, **deterministic grounding**, and **conditional debate** into a three-stage neuro-symbolic gate:

1. **Information-Asymmetric Parallel Scouts (Phase 1):** Run 3 blind, mutually invisible scouts with intentionally different information priors rather than only different persona prompts:
   - *Top-Down Trace Scout:* sees user flow, screenshots, and runtime logs, **withholding** the static cross-repo call graph.
   - *Bottom-Up State-Guard Scout:* focuses on abnormal state writes, cleanup hooks, and guards, **withholding** the call graph.
   - *Global Hypergraph Scout:* exclusively receives the pre-compiled static cross-repo route/RPC/MQ call graph and client-bridge index.
2. **0-Token Verbatim Citation Gate:** Before routing, mechanically verify every reported `file:line:quote` against real files on disk within a `±4`-line whitespace-normalized window (with path-traversal protection). Unverified scouts are excluded from consensus voting.
3. **Deterministic Consensus Fast-Path vs. Symmetric Debate:**
   - **Tight convergence (`≤25` lines in the same file across `≥2` verified scouts):** Route directly to a **green fast-path** that skips debate altogether—preserving accuracy and cutting token spend.
   - **Same file, divergent branches (`>25` lines):** Trigger focused symbolic dry-run verification on that file.
   - **Cross-file divergence:** Trigger symmetric parallel prosecutors attacking every candidate equally, paired with a stack-level majority lock (when `≥2` verified scouts isolate client/frontend code and logs show zero backend `5xx`/panic errors, block cross-stack blame shifting).

```pseudo
scouts = parallel_blind_run([
    trace_scout(logs, media, call_graph=NONE),
    state_scout(logs, media, call_graph=NONE),
    graph_scout(logs, call_graph=PRECOMPILED_HYPERGRAPH),
])

verified = [s for s in scouts if verify_verbatim_citation(repo, s.citation, window=4)]

if tight_convergence(verified, max_line_spread=25):
    return FAST_PATH_ARBITER(verified)           # Skip debate to prevent false overturns
elif same_file_divergent_branches(verified):
    return SYMBOLIC_BRANCH_VERIFIER(verified)
else:
    stack_lock = (client_votes(verified) >= 2 and not logs.has_backend_5xx)
    return SYMMETRIC_TOURNAMENT_DEBATE(verified, client_stack_locked=stack_lock)
```

## Trade-offs

- **Pros:** Breaks homogeneous-model anchor collapse; eliminates adversarial false-overturns on high-confidence tickets (over half of production incidents take the fast path); guarantees 100% verbatim-grounded citations at zero extra LLM token cost.
- **Cons:** Requires a fast static pre-compilation step (`ripgrep` / AST / route parser) for the graph scout; tight-convergence line thresholds (`25` lines) may need tuning for unusually dense or generated files.

## References

- [DIALECTIC Agent Kit (MIT zero-dependency Python reference implementation)](https://github.com/Tomsabay/dialectic-agent-kit) — implements the 0-token `±4`-line verbatim citation verifier, `≤25`-line consensus fast-path & client-stack lock router, and Git ancestry anti-leakage evaluator.
