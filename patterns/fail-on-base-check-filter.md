---
title: "Fail-on-Base Filter for Generated Checks"
status: proposed
authors: ["apex-engine-dev (@apex-engine-dev)"]
based_on: ["Test-first red/green practice", "SWE-bench FAIL_TO_PASS tests", "Apex verify (author-maintained example)"]
category: "Reliability & Eval"
source: "https://github.com/apex-engine-dev/apex-verify/blob/1543587da936e0f9dab23431863464f18025264a/docs/RESULTS.md"
tags: [verification, generated-tests, completion-gate, coding-agents]
summary: "Accepts a model-written check as evidence for a change only after running it on the pre-change code and seeing it fail"
updated_at: "2026-12-17"
last_reviewed: "2026-12-17"
signals: ["A model writes tests or checks that decide whether an agent's change is done", "The base commit is available and its tests can run", "Wrong changes pass the existing test suite"]
anti_signals: ["New features on empty code, where every check fails on the base for the wrong reason", "Tasks whose text does not state the expected behaviour"]
related: ["specification-driven-agent-development", "own-check-fault-injection"]
---

## Problem

When a model writes the checks that judge an agent's change, a passing check may prove nothing: it can assert what the code already did, or be unable to fail at all. A gate built on such checks reports success honestly against a weak test.

## Solution

Run every generated check twice, first on the base commit and then on the changed code. The pair of results decides what the check is worth:

| On the base | On the change | Meaning |
|---|---|---|
| fails | passes | Evidence that the change did something the task asked for |
| fails | fails | The requested behaviour is still missing: block |
| passes | passes or fails | Not evidence that the task was done: discard |
| cannot run | any | Broken check, or code that does not exist yet: treat separately |

```pseudo
checks = checker_model.write(task_text)        # never sees the change
kept = []
for check in checks:
    result = run(check, base_commit)
    if result == FAILED_ON_ASSERTION:
        kept.append(check)

if kept is empty:                      return UNKNOWN
if any(run(c, change) fails for c in kept): return NOT_READY
return READY
```

Three parts make the filter work:

- **An independent writer.** The checks come from the task text, written by a different model call than the one that made the change, without access to the diff. The agent's own tests share its misunderstanding of the task.
- **A reason for each failure.** Record whether a check failed on its assertion or on an import error, a missing fixture or a timeout. Only an assertion failure says something about behaviour.
- **A third verdict.** When no check survives, or a check itself looks wrong, the answer is `UNKNOWN` with the reason. It is never reported as a pass.

Regressions need their own signal. A check that passes on the base is dropped here because it cannot show that the task was done, so keep running the project's existing tests beside this filter.

## Evidence

- **Evidence Grade:** `low`
- **Most Valuable Findings:**
  - One maintainer-run benchmark (author-affiliated), 200 AI-written changes to 23 open-source libraries, labelled by hidden tests: the projects' tests plus a static scan stopped 85 of 107 wrong changes; a gate that adds filtered generated checks stopped 107 of 107.
  - The cost in the same run: 17 of 93 right changes were stopped, against 10 of 93 without the generated checks.
- **Unverified / Unclear:** the benchmark measures a whole gate, not the filter alone. One model family wrote every change, an earlier rerun gave a different verdict on 25 of 200 changes, and nobody has replicated the results independently.

## How to use it

- Use it where an agent's "done" triggers something: a stop hook, a merge gate, or an unattended queue.
- Build the base commit and the change in separate scratch copies, and install dependencies in each. A shared build folder lets the change leak into the base run.
- Run checks in a sandbox without network. Generated checks are untrusted code.
- Read the gate's configuration from the base commit, so that the change cannot alter it.
- Show the agent which check failed and its output, and cap how often the gate may block, so that a wrong check cannot trap it.
- Rerun a failing check once before blocking, to separate a flaky check from a missing behaviour.

## Trade-offs

- **Pros:** removes checks that cannot fail; the filter itself is mechanical and needs no model judgment; works on tasks that arrive without tests.
- **Cons:** doubles check run time and needs a second build; stops some right changes; a requirement the task text omits gets no check.

### Failure modes

- **Red for the wrong reason.** A check fails on the base because of a bad import, then passes once the change happens to add that module. Guard: count only assertion failures on the base.
- **A check stricter than the task.** It demands one way of fixing the problem, such as an exact error text, and blocks a right change. Guard: have a second model call compare the failing check with the task text, and let it turn a block into `UNKNOWN`, never into a pass.
- **New code with no base.** The function does not exist yet, so every check is red and the filter removes nothing. Guard: report these checks as unfiltered, or run them against a stub that returns a wrong value.
- **Silent loss of coverage.** Most checks pass on the base and are dropped, and one trivial survivor produces `READY`. Guard: report how many checks were written, dropped and kept next to the verdict.

## References

- [SWE-bench](https://github.com/SWE-bench/SWE-bench) - benchmark whose FAIL_TO_PASS tests apply the same before/after rule to human-written tests
- [proofcheck](https://github.com/bhaskargurram-ai/proofcheck) - independent project that classifies a pull request's own tests as fail-to-pass or pass-to-pass
- [Apex verify results](https://github.com/apex-engine-dev/apex-verify/blob/1543587da936e0f9dab23431863464f18025264a/docs/RESULTS.md) - author-maintained implementation; the benchmark figures above, their method and limits
