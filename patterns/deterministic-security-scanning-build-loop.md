---
title: Deterministic Security Scanning Build Loop
status: proposed
authors: ["Nikola Balic (@nibzard)"]
based_on: ["Geoffrey Huntley"]
category: "Security & Safety"
source: "https://ghuntley.com/secure-codegen/"
tags: [security, deterministic, build-loop, backpressure, static-analysis, supply-chain]
summary: "Adds SAST, SCA, and secret scanners to the build target that the agent must run after each change, so scanner failures force the agent to fix the code"
signals: ["Coding agents generate code that must meet security rules", "Prompt rules or MCP security tools are the only security control", "You already have security scanning tools for CI"]
anti_signals: ["Security scanners are too slow for a per-change inner loop", "No capacity to review false positives from scanners"]
updated_at: "2026-12-16"
last_reviewed: "2026-12-15"
review_verdict: "changed"
---

## Problem

Non-deterministic approaches to security in AI code generation (Cursor rules, MCP security tools) are fundamentally flawed because security requires absolute determinism - code is either secure or not secure, with no grey area. These approaches are merely suggestions to the LLM that may or may not be followed consistently.

## Solution

Implement **deterministic security validation** through the build loop using a two-phase approach:

1. **Generation Phase** (non-deterministic): Agent generates code based on suggestions and context
2. **Backpressure Phase** (deterministic): Security scanning tools validate the generated code

The key is integrating existing security scanning tools (SAST, DAST, SCA) directly into the build target that agents must execute after every code change. This approach is grounded in supply chain security frameworks like SLSA and reproducible builds research.

```makefile
.PHONY: all build test security-scan

all: build test security-scan

build:
    @echo "Build completed successfully"
    @exit 0

test:
    @echo "Tests completed successfully" 
    @exit 0

security-scan:
    # Use your existing security scanning tools
    semgrep --config=auto src/
    bandit -r src/
    trivy fs .
    gitleaks detect --source .
```

Configure agent instructions to require the build. Note that harnesses treat such instructions as advisory: a model can skip them, so they are a request rather than a guarantee. State the rule plainly and give the reason. Emphasis words such as MUST and IMPORTANT do not make the rule hold, and on newer models they are a secondary, uncalibrated effort signal.

```markdown
# Agent Instructions

## Code Quality

After every code change:

1. Run `make all` to verify that the code builds successfully and tests pass.
2. Resolve the security issues that the build reports before you continue, so that a failure does not reach the next change.
```

For deterministic enforcement, gate the stop of the turn instead of the prompt. A Claude Code `Stop` hook runs your script each time Claude tries to end its turn, and sends Claude back to work when the script exits with code 2. The guidance of December 2026 sorts each instruction in two kinds: a line in `CLAUDE.md` is non-deterministic, and the model can decide not to follow it; a hook is deterministic, and the harness runs it every time. Wiring `make security-scan` into a Stop hook means that the model cannot skip the scanner. The harness ends the turn after eight blocked stops in a row with no tool call between them, so raise `CLAUDE_CODE_STOP_HOOK_BLOCK_CAP` or let a person review a turn that stays blocked:

```json
{
  "hooks": {
    "Stop": [
      {
        "hooks": [
          { "type": "command", "command": "make security-scan" }
        ]
      }
    ]
  }
}
```

```mermaid
graph TD
    A[Agent Generates Code] --> B[Run Build Target]
    B --> C{Security Scan Passes?}
    C -->|No| D[Security Tool Output in Context]
    D --> E[Agent Sees Error & Regenerates]
    E --> A
    C -->|Yes| F[Code Generation Complete]
```

## How to use it

**Currency (December 2026):** The deterministic loop still earns its cost in Claude Code: the guidance says that Claude stops when the work looks done unless it has a check to run. The guidance of 2026-12-11 sorts a hook as a deterministic instruction that the harness executes every time, and a line in CLAUDE.md as a guideline with no guarantee. A Stop hook that exits with code 2 sends Claude back to work, but the harness ends the turn after eight blocked stops in a row with no tool call between them. Claude Code now ships an opt-in security-guidance plugin: its per-edit check is a deterministic string match, its other reviews use a model, and no layer blocks a write. The vendor says to pair the plugin with a hook that blocks or a CI check, so your scanners in the Stop hook stay the deterministic control. Sources: [Best practices for Claude Code](https://code.claude.com/docs/en/best-practices) (modified 2026-12-11); [Hooks reference](https://code.claude.com/docs/en/hooks) (modified 2026-12-11); [Catch security issues as Claude writes code](https://code.claude.com/docs/en/security-guidance) (modified 2026-12-10).

1. **Inner Loop (Development)**:
   
- Integrate existing security scanning tools into your build target
   - Enforce the build with a `Stop` hook that exits with code 2 when the build fails; the instruction to run the build stays a guideline
   - Let the agent see security tool output and iterate

2. **Outer Loop (CI/CD)**:
   
- Use the same security tools in your pull request checks
   - Maintain one unified rules database across both loops

3. **Implementation Steps**:
   
- Add security scanning tools to Makefile/package.json/build script
   - Add the `Stop` hook to `.claude/settings.json` in Claude Code, or to the hook mechanism of your harness; a rule in AGENTS.md or Cursor rules is a request that the model can skip
   - Ensure security tools exit with non-zero codes on violations

## Trade-offs

**Pros:** 
- Leverages deterministic, battle-tested security tools
- Reuses existing security infrastructure and rules
- Works with any harness that runs the build target; the `Stop` hook is of Claude Code
- Provides consistent security validation

**Cons:** 
- Increases build time and CI resource usage
- May produce false positives requiring human review
- Requires fast security tools for good developer experience

## References

* [Geoffrey Huntley's blog post on secure code generation](https://ghuntley.com/secure-codegen/) (2025-09-03) - primary source; full content is behind a subscription paywall, so the specific build-loop advice cannot be verified publicly
* [Best practices for Claude Code](https://code.claude.com/docs/en/best-practices) (modified 2026-12-11) - public corroboration of the gating mechanism: "Give Claude something it can run that comes back pass or fail" and "a Stop hook runs your script whenever Claude tries to end its turn, and sends Claude back to work if the script exits with code 2"; the page sorts a hook as a "Deterministic" instruction and a line in CLAUDE.md as "Non-deterministic"
* Lance Martin (Anthropic), [Unhobbling agent harnesses](https://claude.dev/blog/unhobbling-agent-harnesses/) (December 8, 2026) - avoid boosters such as IMPORTANT, MUST, and CRITICAL, which are a secondary, uncalibrated effort signal on newer models
* [SLSA (Supply-chain Levels for Software Artifacts)](https://slsa.dev) - Framework for supply chain security
* [Build Systems à la Carte (Mokhov, Mitchell, Peyton Jones, ICFP 2018)](https://dl.acm.org/doi/10.1145/3236774) - Formal build system theory including incremental recomputation and dependencies
* [Reproducible Builds Project](https://reproducible-builds.org) - Community initiative for verifiable builds
* Related pattern: [Background Agent with CI Feedback](background-agent-ci.md) - the outer loop; this pattern is the per-change inner loop that runs in the agent's own workspace, while CI feedback covers the slower pipeline after the branch is pushed
* Related pattern: [Deterministic Threat Rule Scanning](deterministic-threat-rule-scanning.md) - the same deterministic-control idea applied to scanning agent tool traffic for injected threats, rather than scanning generated code
* This generalizes beyond security to any code quality or pattern enforcement
