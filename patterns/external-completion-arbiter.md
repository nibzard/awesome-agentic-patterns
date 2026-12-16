---
title: "External Completion Arbiter"
status: proposed
authors: ["Anton Smolin (@neurophant)"]
based_on: ["punchtape (@neurophant)"]
category: "Orchestration & Control"
source: "https://github.com/neurophant/punchtape"
tags: [verification, acceptance-criteria, task-completion, agent-oversight, deterministic-checks]
summary: "Moves the right to declare a task finished out of the agent: a state machine outside the conversation runs the agent's declared checks itself, and only its verdict stands"
signals: ["An agent announces done while part of the ask is missing or a check was weakened to pass", "The work has outcomes a command can check byte for byte: code, configs, generated documents", "One human runs several agent sessions and cannot re-check every result", "A finish has to be re-provable later, in CI or on another machine"]
anti_signals: ["The outcome has no machine-checkable form, such as open-ended writing or design judgement", "A one-line answer or a throwaway script", "Nobody will read the declared checks before trusting a verdict"]
related: ["feature-list-as-immutable-contract", "deterministic-zero-llm-orchestration", "specification-driven-agent-development", "stop-hook-auto-continue-pattern"]
domains: ["coding"]
complexity: medium
effort: days
impact: medium
evidence_grade: "low"
evidence_snapshot: "One contributor-run field series on a single model family: an outside verifier, a model (GLM-5.3) and not a person, stepped in far less often with the arbiter. No independent replication"
updated_at: "2026-12-16"
last_reviewed: "2026-12-16"
---

## Problem

The party that does the work is also the party that says the work is done. A coding agent ends its turn with a claim, and the human inherits the verification: read the result against their own words, re-run things, find the missing half, send it back. Three failures recur.

- **Early finish.** The agent reports done while part of the ask is missing, or a check was weakened until it passed.
- **Words that move.** The ask lives in the chat, so every session reads it its own way.
- **Finish without evidence.** "Tested" leaves nothing a third party can re-run.

A checklist or a self-critique loop helps, but the verifier sits in the same context as the worker: the agent grades its own homework.

## Solution

Give the finish to a party outside the agent. A small state machine stands beside the project. It holds no model and owns three things.

1. **The words.** The human's words are recorded word for word, one demand a line, in a file the machine owns. Editing a recorded word stops the machine. New words enter the same way and are requirements from the moment they are written.
2. **The claims.** The agent cannot say "done". It can only submit a document: for each demand, a behavior with declared checks, each a real command with the exact bytes it must print and the work units it stands behind. Every unit of the tree is either claimed by a check or crossed out with a written reason.
3. **The verdict.** The machine runs the checks itself in a clean environment and compares bytes. A broken submission is refused with the exact place and the exact law. A passing one ends in a completion act, `done: true`, which the machine re-checks and seals with a signature.

The verdict expires. If the tree moves under it, rows turn red on the next run and the finish no longer stands until they heal.

```pseudo
loop:
    line = arbiter.next_instruction()              # one line per run
    if line asks for a document:
        arbiter.submit(agent.write_declared_checks(demands, tree))
    if line asks for the finish:
        arbiter.submit({ done: true })
    answer = arbiter.run()                         # clean environment, byte compare
    if answer.refused:
        agent.fix(answer.place, answer.law)
    if answer.verdict:
        stop                                       # the machine announces, not the agent
```

The agent's whole interface is one call with no arguments. Every answer is one line.

## Evidence

- **Evidence Grade:** `low`
- **Most Valuable Findings:** In one contributor-run field battery (25 tasks, one model family) an outside verifier, a model (GLM-5.3) and not a person, asked agents working under the arbiter for proof 2 times, against 32 for agents working alone. Blind judges saw no quality gap between the two camps.
- **Unverified / Unclear:** Not yet shown: independent replication, results on other model families, what happens when the agent writes weak checks and nobody reads them.

## How to use it

- Put the words first. The human's request goes into the machine's file before any work, never paraphrased.
- Let the agent write the checks, then read them. A check that claims "prints one per line" and runs `echo ok` sits next to the human's words on one page, in one glance.
- Keep a re-proof outside the agent's reach. The machine's folder is writable by the agent, so re-prove a verdict in CI or on another machine where the agent cannot write.
- Start with tasks that have machine-checkable outcomes: code, configs, generated documents.
- Run several sessions against one arbiter. Each session, model or agent starts from the machine's state page instead of a transcript.

### Known implementations

- [punchtape](https://github.com/neurophant/punchtape): open-source reference implementation of this loop, contributor-owned.

## Trade-offs

- **Pros:** The agent cannot self-certify, and a finish is a byte-level fact with a record behind it. The machine takes over the re-running, so the human reads the checks once instead of every result.
- **Cons:** The agent writes the checks, so a hollow check passes unless someone reads it. Writing the document costs work on every task. The machine compares bytes and never reads meaning, so the last look stays with the human.

### Failure modes

1. **Hollow checks.** Symptom: a green verdict over missing behavior. Cause: the check runs `echo ok`. Guard: read the declared checks next to the words before trusting a verdict.
2. **Forged record.** Symptom: a verdict nobody watched being earned. Cause: the agent can write the machine's folder. Guard: re-prove it where the agent cannot write.
3. **Red after a later edit.** Symptom: rows turn red under a standing verdict. Cause: the tree moved. Fix: this is the pattern working. Run again and heal the rows before new work.
4. **Checkless task.** Symptom: endless refusals or mass exclusions. Cause: the outcome has no machine-checkable form. Fix: do not use the pattern for judgement-only work.

## References

- [punchtape](https://github.com/neurophant/punchtape): reference implementation and documentation, contributor-owned.
- [Field measurements](https://github.com/neurophant/punchtape/blob/main/docs/METRICS.md): three rounds with raw numbers, contributor-owned.
- [Closing the Verification Loop in Generative Development](https://doi.org/10.2139/ssrn.7566638): preprint by the implementation author.
