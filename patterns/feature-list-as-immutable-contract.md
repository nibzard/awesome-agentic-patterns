---
title: Feature List as Immutable Contract
status: emerging
authors:
  - Nikola Balic (@nibzard)
based_on:
  - Anthropic Engineering Team
category: Orchestration & Control
source: >-
  https://www.anthropic.com/engineering/effective-harnesses-for-long-running-agents
tags:
  - scope-control
  - acceptance-criteria
  - anti-scope-creep
  - long-running-agents
  - task-management
slug: feature-list-as-immutable-contract
id: feature-list-as-immutable-contract
summary: "Defines every feature up front in a JSON list with acceptance steps; the agent may only flip a feature to passing after it verifies it"
signals: ["Long-running agents build complete applications with known requirements", "Agents declare done early or delete tests to pass", "Work spans many sessions and progress must stay measurable"]
anti_signals: ["Exploratory prototyping or research with unclear scope", "Small, single-session tasks", "Requirements change rapidly during implementation"]
updated_at: '2026-12-16'
last_reviewed: '2026-12-12'
review_verdict: 'contested'
---

## Problem

Long-running agents exhibit several failure modes when tasked with building complete applications:

- **Premature victory declaration**: Agent declares "done" after implementing a fraction of requirements
- **Scope creep via test deletion**: Agent "passes" tests by deleting or weakening them rather than fixing code
- **Hallucinated completeness**: Agent loses track of what was actually implemented versus planned
- **Feature drift**: Without a fixed specification, agents may substitute easier features for harder ones
- **Progress amnesia**: Across sessions, agents forget what's done vs. pending

## Solution

Define all features upfront in a structured, immutable format that agents can read but cannot meaningfully game:

**1. Comprehensive Feature Specification**

Create a JSON file with ALL required features before any implementation begins:

```json
{
  "features": [
    {
      "id": "auth-001",
      "category": "functional",
      "description": "New chat button creates fresh conversation",
      "steps": [
        "Click 'New Chat' button in sidebar",
        "Verify URL changes to new conversation ID",
        "Verify message input is empty and focused",
        "Verify no previous messages are displayed"
      ],
      "passes": false
    },
    {
      "id": "auth-002",
      "category": "functional",
      "description": "User can log out and session is cleared",
      "steps": [
        "Click user profile menu",
        "Click 'Log out' option",
        "Verify redirect to login page",
        "Verify protected routes are inaccessible"
      ],
      "passes": false
    }
  ]
}
```

**2. Immutability Constraints**

State these rules in the prompt, and enforce them in code where the harness allows it (see How to use it):

- Agent MAY set `passes: true` after verification
- Agent MAY NOT delete features from the list
- Agent MAY NOT modify acceptance criteria/steps
- Agent MAY NOT mark features as "not applicable"

**3. Verification Requirements**

Features are only marked passing after:

- Implementation is complete
- Manual or automated testing confirms all steps pass
- Agent has actually exercised the feature (not just written code)

```mermaid
graph TD
    A[Feature List Created] --> B[All Features: passes=false]
    B --> C{Select Next Feature}
    C --> D[Implement Feature]
    D --> E[Test Feature]
    E --> F{All Steps Pass?}
    F -->|No| D
    F -->|Yes| G[Set passes=true]
    G --> H{More Features?}
    H -->|Yes| C
    H -->|No| I[Project Complete]

    style A fill:#e1f5fe
    style I fill:#c8e6c9
    style G fill:#fff9c4
```

## How to use it

**Currency (December 2026):** The source reports the pattern on Claude Opus 4.5 (2025-11-26), and the documentation of Claude Code still says that Claude "said it was done and it wasn’t quite" (modified 2026-12-11). It adds that a check to pass is "still worth doing", and an engineering essay of 2026 says that completion needs "an external anchor" (2026-05-18). Anthropic also writes that models since Claude Opus 5 "began to check their own work without being asked", and it advises to avoid "intermediate quality review steps" (2026-12-08). So completion criteria with a pass-or-fail check still earn their cost on current Claude models. Verification instructions and fixed rules in the prompt often add cost without a gain. Sources: [Effective harnesses for long-running agents](https://www.anthropic.com/engineering/effective-harnesses-for-long-running-agents) (2025-11-26); [Best practices for Claude Code](https://code.claude.com/docs/en/best-practices) (modified 2026-12-11); [Unhobbling agent harnesses](https://claude.dev/blog/unhobbling-agent-harnesses/) (2026-12-08); [Engineering Reliable Coding Agents](https://prov1dence.top/posts/ai-agents/engineering-reliable-coding-agents) (2026-05-18).

**Creating effective feature lists:**

- Include 200 or more features for a complex application, as the source did for its example
- Be specific in acceptance criteria (observable behaviors, not implementation details)
- Group by category (functional, UI, performance, security)
- Include edge cases and error handling as separate features
- Write features as a human tester would verify them

**Prompt rules:** State the rules plainly and give the reason:

```
RULES FOR feature-list.json:
The list is the acceptance contract for the project, so its content stays as written.
1. Change only "passes", from false to true
2. Leave the features, "description", and "steps" as written
3. Set "passes" to true only after you run the steps and see each one pass
4. If a feature seems impossible, stop and ask the user
```

**A prompt is a request, not a lock.** The source also relies on "strongly-worded instructions", and its own example gives a reason ("this could lead to missing or buggy functionality"). A rule in a prompt does not stop a write. Emphasis words such as MUST and CRITICAL do not change that: on newer models they are a secondary, uncalibrated effort signal. Enforce in code the part that must hold. In Claude Code, a `PreToolUse` hook runs before a file write and can block it with exit code 2, and the message of the hook goes back to the agent. A hook can reject a write to `feature-list.json` that changes anything other than `passes`. [Hook-Based Safety Guard Rails](hook-based-safety-guard-rails.md) describes the mechanism, and [Deterministic Security Scanning Build Loop](deterministic-security-scanning-build-loop.md) uses a Stop hook for the same purpose. The source also reports that the model is less likely to change or overwrite a JSON file than a Markdown file, which is a reason to keep the list in JSON.

**Verification tooling:**

- Use browser automation (Puppeteer, Playwright) for E2E verification
- Run features as a user would, not just unit tests
- Capture evidence (screenshots, logs) when marking features passing

## Trade-offs

**Pros:**

- Prevents premature victory declaration with clear completion criteria
- Creates immutable record of requirements that survives session boundaries
- Makes agent progress measurable (X of Y features passing)
- Closes the "pass by deletion" route when a hook enforces the rules
- Provides natural work queue for incremental sessions

**Cons:**

- Requires significant upfront investment in feature specification
- Not suitable for exploratory or research-oriented work
- May miss emergent requirements discovered during implementation
- Rigid format doesn't accommodate changing requirements
- Large feature lists can overwhelm agent context
- A prompt alone does not make the file immutable; an enforced check needs a harness that has hooks
- **Counter-evidence of 2026:** Anthropic writes that models since Claude Opus 5 check their own work without being asked (2026-12-08). Claude Code removed over 80% of its system prompt for Claude Opus 5 and Claude Fable 5, with no measurable loss on coding evaluations. Verification rituals and intermediate review steps now often add cost without a gain. One harness at Anthropic moved its evaluator to "a single pass at the end of the run" on Claude Opus 4.6 (2026-03-24). On current Claude models, keep the completion criteria and the check. Drop instructions that only ask the agent to verify its work again.

**When to use:**

- Building complete applications with known requirements
- Projects spanning many agent sessions
- When agent accountability is important
- Replicable workflows (same feature list for multiple similar projects)

**When to avoid:**

- Exploratory prototyping
- Research tasks with unclear scope
- Small, single-session tasks
- Rapidly evolving requirements

## References

* [Anthropic Engineering: Effective Harnesses for Long-Running Agents](https://www.anthropic.com/engineering/effective-harnesses-for-long-running-agents)
* [GitHub - github/spec-kit](https://github.com/github/spec-kit) - a toolkit that gives coding agents structured processes and documented outcomes. Its specification is carried through planning, implementation, and convergence
* [Kiro: Ship quality software](https://kiro.dev/) - a platform of AWS that is built around specs: they capture what you meant before code is written and verify results after
* [Claude Code hooks reference](https://code.claude.com/docs/en/hooks) - a PreToolUse hook runs before the tool call, and exit code 2 blocks the call
* Lance Martin (Anthropic), [Unhobbling agent harnesses](https://claude.dev/blog/unhobbling-agent-harnesses/) (December 8, 2026) — on newer models, emphasis words such as IMPORTANT, MUST, and CRITICAL are a secondary, uncalibrated effort signal
* Related: [Specification-Driven Agent Development](specification-driven-agent-development.md) — the broader spec-first workflow and continuous spec-to-test CI loop this contract feeds. Distinct from that pattern: it fixes acceptance as an immutable, machine-readable checklist rather than a living spec document.
* Related: [Initializer-Maintainer Dual Agent Architecture](initializer-maintainer-dual-agent.md) — the session lifecycle that creates and then consumes this contract. Distinct from that pattern: this file owns the artifact and its enforcement rules; that one owns who runs when.
* Related: [Action-Selector Pattern](action-selector-pattern.md) — alternative approach using allowlists
* Related: [Sandboxed Tool Authorization](sandboxed-tool-authorization.md) — complementary pattern for capability restriction
