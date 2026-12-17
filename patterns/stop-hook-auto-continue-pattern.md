---
title: Stop Hook Auto-Continue Pattern
status: emerging
authors: ["Nikola Balic (@nibzard)"]
based_on: ["Boris Cherny (Anthropic)", "Reflexion (Shinn et al., NeurIPS 2023)", "Self-Refine (Madaan et al., NeurIPS 2023)"]
category: "Orchestration & Control"
source: "https://every.to/podcast/transcript-how-to-use-claude-code-like-the-people-who-built-it"
tags: [hooks, automation, testing, determinism, success-criteria, continuous-execution]
summary: "Runs a stop hook after each agent turn that checks success criteria and makes the agent continue until tests or checks pass"
signals: ["A run that nobody watches stops before tests, builds, or linters pass", "Success criteria can be checked by a script", "Agent runs in a sandbox or container"]
anti_signals: ["You watch the session and can read the output yourself", "No reliable automated success check exists", "Criteria may be impossible to meet, or no timeout or token budget can be set"]
updated_at: "2026-12-16"
last_reviewed: "2026-12-12"
review_verdict: "scoped"
---

## Problem

Agents complete their turn and return control to the user even when the task isn't truly done. Common scenarios:

- Code compiles but tests fail
- Changes made but quality checks haven't passed
- Feature implemented but integration tests broken
- Migrations run but verification steps not completed

Without intervention, the user must manually check and re-prompt the agent, creating friction.

## Solution

Use **stop hooks** to programmatically check success criteria after each agent turn. If criteria aren't met, automatically continue the agent's execution until the task is genuinely complete.

**Stop hook**: A script that runs when the agent finishes a turn. It can inspect state and decide whether to return control to the user or keep the agent running.

```pseudo
define_stop_hook() {
    # Runs after every agent turn completion

    test_result = run_tests()

    if test_result.failed:
        agent.continue_with_prompt(
            "Tests failed with: {test_result.errors}. Fix these issues."
        )
    else:
        agent.stop()  # Return control to user
}
```

**Combined with dangerous mode**: In containerized/sandboxed environments, this enables fully autonomous operation until success.

## Evidence

- **Evidence Grade:** `high`
- **Most Valuable Findings:**
  - Academic foundations: Reflexion (NeurIPS 2023) and Self-Refine (NeurIPS 2023) establish the `generate → verify → continue if needed` loop structure
  - Related security work: Beurer-Kellner et al. (2025) propose designs with "provable resistance to prompt injection", and one of them is Plan-Then-Execute; the paper does not discuss hooks
  - Production implementations: Claude Code, LangGraph, AutoGen, GitHub Agentic Workflows
- **Unverified / Unclear:** Cost vs. reliability trade-offs lack empirical quantification

## How to use it

**Currency (December 2026):** In Claude Code, a Stop hook runs your script when Claude tries to end its turn, and sends Claude back to work if the script exits with code 2. Claude Code now also has `/goal`, a built-in shortcut for a Stop hook that a small fast model evaluates after each turn. In a session that you watch, current Claude models usually carry on through an agreed task without a stop hook, and models from Claude Opus 5 on check their own work. The pattern earns its cost for runs that nobody watches, with a limit on retries: Claude Code ends the turn after eight blocked stops in a row with no tool call between them. The setting `CLAUDE_CODE_STOP_HOOK_BLOCK_CAP` raises the cap. Sources: [Best practices for Claude Code](https://code.claude.com/docs/en/best-practices) (modified 2026-12-11); [Hooks reference](https://code.claude.com/docs/en/hooks) (modified 2026-12-11); [Keep Claude working toward a goal](https://code.claude.com/docs/en/goal) (modified 2026-12-10); [Unhobbling agent harnesses](https://claude.dev/blog/unhobbling-agent-harnesses/) (2026-12-08).

**Basic implementation:**

1. Define success criteria (tests pass, build succeeds, linter clean, and so on)
2. Create stop hook that checks these criteria
3. If criteria fail, inject feedback and continue agent execution
4. If criteria pass, return control to user

**Claude Code configuration:**

Claude Code runs stop hooks on the **Stop** event, which fires when the main agent finishes responding. Configure the command in the settings JSON:

```json
{
  "hooks": {
    "Stop": [
      {
        "hooks": [
          { "type": "command", "command": "./scripts/check_success.sh" }
        ]
      }
    ]
  }
}
```

The script continues the agent by printing a decision block with a reason:

```json
{
  "decision": "block",
  "reason": "Tests failed: 2 assertions. Fix these issues."
}
```

Exit code 0 with no output lets the turn end. Stop hooks receive a `stop_hook_active` flag that is true when the agent is already continuing because of a stop hook; check it to avoid blocking on a condition that will never resolve. Claude Code also caps consecutive stop-hook continuations at eight.

**Power user pattern (from transcript):**

> "And so you can define a stop hook that’s like, if the tests don’t pass, keep going. Essentially it’s like you can just make the model keep going until the thing is done."

**Advanced usage with programmatic SDK:**

Combine with dangerous mode in containers for autonomous operation:

- Agent makes changes
- Stop hook checks tests
- If failing, agent continues autonomously
- Loops until tests pass or timeout
- Result: "with scaffolding you can get these deterministic outcomes"

## Trade-offs

**Pros:**

- **True task completion**: Don't stop until actually done
- **Reduced human intervention**: No manual re-prompting needed
- **Systematic quality**: Encoded success criteria, not human judgment
- **Autonomous operation**: Combined with SDK, enables fully hands-off tasks
- **Prevents premature completion**: Agent can't declare victory too early

**Cons:**

- **Runaway costs**: Agent might loop indefinitely if criteria impossible
- **Models can ignore the hook**: practitioner reports describe models bypassing stop hooks, so treat auto-continue as best-effort rather than a guarantee ([Hacker News reports](https://news.ycombinator.com/item?id=47895029))
- **Requires good criteria**: Bad success checks lead to infinite loops
- **Container overhead**: Safest in sandboxed environments
- **Debugging challenges**: Harder to inspect mid-execution state
- **Timeout management**: Need sensible limits to prevent infinite execution

**Safety considerations:**

- Use timeouts to bound execution
- Monitor token usage during loops
- Test hooks in safe environments first
- Start with simple criteria before complex checks
- Log all auto-continue decisions for debugging

## References

* Boris Cherny: "And so you can define a stop hook that’s like, if the tests don’t pass, keep going. Essentially it’s like you can just make the model keep going until the thing is done."
* Boris Cherny: "And this is just insane when you combine it with the SDK and this kind of programmatic usage. Yeah, you can, you know, this is a stochastic thing, it’s a non-deterministic thing, but with scaffolding you can get these deterministic outcomes."
* [AI & I Podcast: How to Use Claude Code Like the People Who Built It](https://every.to/podcast/transcript-how-to-use-claude-code-like-the-people-who-built-it)
* Shinn et al. (2023). [Reflexion: Language Agents with Verbal Reinforcement Learning](https://arxiv.org/abs/2303.11366). NeurIPS.
* Madaan et al. (2023). [Self-Refine: Iterative Refinement with Self-Feedback](https://arxiv.org/abs/2303.17651). NeurIPS.
* Beurer-Kellner et al. (2025). [Design Patterns for Securing LLM Agents against Prompt Injections](https://arxiv.org/abs/2506.08837).
* Claude Code hooks documentation (Stop event, decision blocks, `stop_hook_active` loop guard): https://code.claude.com/docs/en/hooks
