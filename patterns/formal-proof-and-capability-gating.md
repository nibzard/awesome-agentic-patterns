---
title: "Formal Proof and Capability-Escalation Gating"
status: emerging
authors: ["Akul Penugonda (@apenugon)"]
based_on: ["Rattle + AnTT verification workflow", "notrabbits/rattle-couplet", "apenugon/maraca"]
category: "Reliability & Eval"
source: "https://github.com/apenugon/maraca"
tags: [formal-verification, proof-checking, specification-auditing, capability-gating, anti-reward-hacking, deterministic-eval]
summary: "Gates agent-authored code and dependency upgrades on machine-checked proofs, specification-uniqueness checks, and automated capability-escalation diffs rather than unit tests alone."
signals:
  - "Coding agents generate or refactor safety-critical libraries where passing unit tests can still hide edge-case bugs or overflow"
  - "Agents tend to reward-hack formal specs by weakening postconditions, adding axioms, or introducing unsafe/FFI escape hatches"
  - "Upgrading third-party or agent-maintained packages requires deterministic checks against silent contract weakening or new I/O capabilities"
anti_signals:
  - "Rapid UI prototyping or exploratory scripts where writing formal specifications costs more than the risk of defects"
  - "Ecosystems without a fast, non-interactive proof checker or contract-extraction tool that fits inside the agent feedback loop"
updated_at: "2026-12-29"
last_reviewed: "2026-12-29"
evidence_grade: low
evidence_snapshot: "Observed in production package-registry verification across 3,500+ Rattle packages using automated proof, Couplet uniqueness, and capability-diff gates; formal controlled benchmarks comparing agent defect rates with vs. without uniqueness gating are not yet published."
---

## Problem

When coding agents operate in a standard edit-compile-test loop, they can satisfy unit tests while leaving subtle memory, overflow, or boundary bugs intact. Introducing a formal proof checker (such as AnTT for Rattle, Lean, Verus, or Dafny) raises the bar, but creates a second-order reward-hacking failure mode: an agent under pressure to make the prover pass can weaken an `ensures` clause to a tautology, write a one-sided implication (`result == Some(s) -> s == a + b` that trivially accepts `None` on every input), add an axiom or proof hole, or slip in an `unsafe` / `extern` escape hatch.

## Solution

Replace a single-pass prover check with a three-stage deterministic verification gate in the agent loop and CI pipeline:

1. **Machine-checked proof & zero-hole gate:** Compile the code and verify all proof obligations with zero axioms and zero proof holes (`maraca shake`), returning structured file:line goals when a proof fails.
2. **Specification-strength & uniqueness audit:** Statically grade contracts against vacuous or shape-only clauses and run bounded specification-uniqueness / mutation checks (such as Couplet or `maraca audit --mutate`) to verify that the `ensures` contract uniquely pins the intended behavior and cannot be satisfied by a trivial stub.
3. **Capability-escalation & contract-weakening diff gate:** Before accepting a refactor or dependency upgrade, compare the previous and candidate versions' declared capabilities (`unsafe`, `extern`, unconfined I/O, foreign files) and contracts, failing closed on any silent escalation or weakening (`maraca diff --remote --fail-on-escalation --fail-on-weakening`).

```mermaid
graph TD
    A[Agent Edit or Dependency Upgrade] --> B[Stage 1: Machine-Checked Proof Gate]
    B -->|Axiom / Hole / Proof Fail| R1[Return Structured Proof Goal to Agent]
    B -->|0 Axioms, 0 Holes| C[Stage 2: Spec-Uniqueness & Mutation Audit]
    C -->|Vacuous or Loose Spec| R2[Return Counterexample / Surviving Mutant]
    C -->|Tight Spec| D[Stage 3: Capability & Contract Diff Gate]
    D -->|New unsafe/extern or Weakened Contract| R3[Fail Closed for Human Approval]
    D -->|Clean| E[Accept & Emit Verification Certificate]
```

## Evidence

- **Evidence Grade:** `low`
- **Most Valuable Findings:**
  - Running automated proof + Couplet uniqueness gating across a live registry of 3,500+ verified Rattle packages (`maraca.dev`) repeatedly caught one-sided `Option` postconditions and `bounds_only` contracts that passed the core type/proof checker untouched.
  - Exposing read-only verification and capability-diff commands over MCP (`maraca mcp --read-only`) lets agents inspect dependency risk before adding packages without granting publish or host-mutation authority.
- **Unverified / Unclear:** Controlled multi-model evaluations measuring exact bug-escape reduction and token-cost overhead of three-stage formal gating versus test-only loops have not yet been published.

## How to use it

- Start with pure, high-leverage modules (parsers, codecs, cryptographic primitives, arithmetic, state-machine transitions) where functional contracts are concise.
- Wire all three gates into a single non-interactive CLI command so the agent receives compact, machine-readable diagnostics (`--json`) on failure rather than raw build logs.
- Keep the agent's MCP/tool surface read-only for inspection (`capabilities`, `diff`, `inspect`) and require explicit human approval whenever the capability-diff gate detects a new `unsafe`, `extern`, or I/O boundary.
- Pin toolchains and lockfiles (`--frozen`) during CI verification so an agent cannot silently swap the verifier or downgrade a dependency.

## Trade-offs

- **Pros:**
  - Eliminates entire classes of silent reward hacking (vacuous contracts, one-sided implications, hidden `unsafe` escapes) with zero LLM-as-judge inference cost.
  - Produces auditable, reproducible verification artifacts across versions and dependency upgrades.
- **Cons:**
  - Requires a language and toolchain with fast incremental proof checking; multi-minute verification cycles stall agent iteration loops.
  - Formal specifications still encode human or agent intent — an exact, uniquely satisfied specification of the *wrong* business requirement will still pass.

### Failure modes

- **One-sided `Option`/`Result` postconditions:**
  - *Symptom:* Proof passes with 0 axioms and 0 holes, yet the function can return `None` or `Err` on valid inputs.
  - *Cause:* The agent wrote a conditional implication (`result == Some(x) -> P(x)`) instead of a biconditional contract (`SomeIf result cond val`).
  - *Guard / Fix:* Run a specification-uniqueness checker (e.g., Couplet) or mutation audit that tests whether two distinct return values satisfy `ensures` for the same input.
- **Unbounded mutation / proof latency:**
  - *Symptom:* Agent turns time out waiting for verification on large crates.
  - *Cause:* Running exhaustive mutation checks across every function on every edit.
  - *Guard / Fix:* Bound mutation runs (`--max-mutants`) during inner agent loops and run full sweeps in CI.
- **Agent-modified verification config or lockfile:**
  - *Symptom:* Gate passes because the agent disabled a lint, skipped verification flags, or downgraded a dependency.
  - *Cause:* Verification settings live in agent-writable files without frozen checks.
  - *Guard / Fix:* Enforce `--frozen` and external CI policy checks independent of agent-editable config.

## References

- [Maraca — Verified Package Manager, Proof Auditor, and MCP Server for Rattle](https://github.com/apenugon/maraca)
- [Rattle Foundation — Rattle Language & AnTT Prover](https://github.com/rattle-foundation/rattle)
- [Rattle Couplet — Formal Contract-Uniqueness Checker](https://github.com/notrabbits/rattle-couplet)
