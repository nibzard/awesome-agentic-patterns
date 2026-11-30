---
title: Smallest Falsifiable Check Before Claiming Done
status: proposed
authors: ["DeadInternetStudios (@DeadInternetStudios)"]
based_on: ["prove-it skill, 100x Engineer Skill (DeadInternetStudios)"]
category: "Reliability & Eval"
source: "https://github.com/DeadInternetStudios/100x-engineer-skill/blob/main/standalone/prove-it/SKILL.md"
tags: [verification, completion-gate, evidence, coding-agents, reporting]
summary: "Before an agent reports work as done, it names the claim, runs the smallest real check that could prove the claim wrong, and reports what was checked and what was not."
signals: ["An agent is about to report a change as done, fixed, or passing", "Work was generated quickly and nobody watched it run", "A human reviewer cannot tell from the report whether anything was executed"]
anti_signals: ["The output is purely creative or exploratory with no correctness claim", "A full verification pipeline already gates this step and reports its own evidence"]
updated_at: "2026-11-30"
evidence_grade: low
evidence_snapshot: "Practitioner pattern shipped as a standalone skill and vendored into several community skill collections in Nov 2026; no controlled study measures its effect on defect rates."
---

## Problem

Coding agents end tasks with confident completion claims ("fixed", "done", "tests pass") that were never measured against the final state of the code. The failure is usually not the work itself but the report: nobody, including the agent, can tell whether a check ran, what it covered, or what it left out. Human reviewers then either re-verify everything by hand or trust the message and ship the miss.

## Solution

Insert a completion gate between "the work is finished" and "the agent may say so". The gate is deliberately small, sized to the claim rather than to the whole system:

1. **Name the claim** in one sentence, specific enough to be wrong ("a user with a wrong password now sees the error message instead of a blank page", not "the login fix is in").
2. **Pick the smallest check that could prove it wrong**: the test that fails without the change and passes with it, a build, running the thing itself, a screenshot (actually looked at) for visual work, row counts for data changes.
3. **Run it after the last edit**, never before, and show the output or where it lives.
4. **State the scope plainly**, including the kind of check (a formal check is exhaustive, bounded, or sampled, on a stated model; it is never "the app works").
5. **Name what is unverified**, with the reason and the command that would settle it.

```pseudo
claim = state_in_one_sentence(what_should_work_now)
check = smallest_check_that_could_falsify(claim)
result = run(check)              # after the final edit, no stale results
report(claim, result.output, scope_of(check), unverified_residue)
```

Inputs: the change and its intended effect. Outputs: a short report whose claim is exactly as large as the evidence. Control point: step 2, a no on "did a real check run after my last edit" blocks the word "done".

## Evidence

- **Evidence Grade:** `low`
- **Most Valuable Findings:** The pattern is packaged as the standalone `prove-it` skill in the 100x Engineer Skill suite and has been accepted into several independent community skill collections through their own review and validation pipelines (davila7/claude-code-templates, sickn33/agentic-awesome-skills, agentskillexchange/skills), which shows maintainers judge the mechanism useful enough to distribute.
- **Unverified / Unclear:** No controlled comparison exists. Whether the gate reduces escaped defects, or merely lengthens reports, is unmeasured; treat it as a reporting discipline, not a proven quality intervention.

## How to use it

- Add it as an instruction at the points where agents already report: end of a task, before a commit, before opening a PR, when asked "is it done?".
- Keep the check proportional. If the smallest real check is expensive (a full end-to-end suite), run the cheap one now and name the expensive one as unverified with its command.
- For docs or copy changes, the check is names, links, and commands spelled correctly; say that instead of pretending a test ran.
- Prerequisites: the project needs at least one runnable check for code claims. Where none exists, the honest output is the smallest manual run-through, described so a reader can repeat it.

## Trade-offs

- **Pros:** Cheap (minutes), model-agnostic, makes agent reports auditable, turns "should work" into a falsifiable, scoped statement, and names unverified work instead of hiding it.
- **Cons:** Adds friction to every completion; relies on the agent honestly reporting residue rather than performing the ritual; cannot create signal where a project has no runnable checks at all.

### Failure modes

- **Stale green.** The agent reports CI or a test run from before the last edit. The result describes code that no longer exists. Guard: the check must run after the final edit; treat any earlier result as no result.
- **The test that cannot fail.** A new test that also passes on the broken code certifies nothing. Guard: watch it fail on the old code first, or say plainly that you did not.
- **Evidence theater.** A screenshot is taken but never opened, a suite is "run" but its output never read. Guard: the report must cite something only visible in the output (a count, a test name, a rendered detail).
- **Scope creep in words.** One route checked, "the API works" claimed. Guard: the claim sentence is rewritten to match the check's actual coverage before sending.

## References

- prove-it, the standalone skill this pattern is extracted from: https://github.com/DeadInternetStudios/100x-engineer-skill/blob/main/standalone/prove-it/SKILL.md
- 100x Engineer Skill suite (MIT): https://github.com/DeadInternetStudios/100x-engineer-skill
- Related pattern in this catalogue: Output Verification Loop (fact-checking generated claims; this pattern instead gates engineering completion claims with the project's own runnable checks)
