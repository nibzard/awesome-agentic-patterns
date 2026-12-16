---
title: Dual-Rail Message Delivery
status: emerging
authors: ["Anton Dziatkovskii (@Palo-Alto-AI-Research-Lab)"]
based_on: ["Chandra & Toueg (1996), unreliable failure detectors", "Helland (2012), at-least-once delivery and idempotence"]
category: "Orchestration & Control"
source: "https://www.cs.utexas.edu/~lorenzo/corsi/cs380d/papers/p225-chandra.pdf"
tags: [multi-agent, coordination, message-bus, reliability, redundancy, fault-detection, human-in-the-loop, distributed-systems]
summary: "Sends every inter-agent message on two independent channels through one entry point, alerts when the rails diverge, and requires ACKs to confirm completion"
signals: ["Agents on separate machines or networks coordinate over one channel", "Silence could mean either nothing to do or a lost message", "Humans want to watch fleet traffic without a dashboard"]
anti_signals: ["Agents share a process or a single machine", "Receivers cannot dedupe or handle messages idempotently", "No payload form is safe to carry on both rails"]
evidence_grade: medium
evidence_snapshot: "In one 5-machine fleet over ~2 months, every observed coordination outage was a silent single-channel failure rather than a message-content failure; no controlled comparison against a single-rail baseline exists."
updated_at: "2026-12-16"
last_reviewed: "2026-12-15"
review_verdict: "contested"
---

## Problem

Agents running on separate machines coordinate over a single channel: a synced folder, a queue, or a chat. That channel eventually fails, and it fails *quietly*.

The damage is not the outage itself, it is the ambiguity it creates. A dead channel and an idle channel produce exactly the same observation: nothing arrives. The sender's log says "sent" and stops there. The receiver has nothing to report, because it never learned a message existed. No exception is raised, no retry fires, and the fleet keeps behaving as if silence meant agreement. Outages are typically discovered hours later, by a human noticing that something downstream never happened.

Two properties make this failure mode expensive:

1. **"Sent" is not "delivered", and "delivered" is not "done"** — but a single channel collapses all three into one unobservable event.
2. **Machine-to-machine traffic is invisible to humans**, so the people who could intervene are the last to find out.

Retries do not fix this. Retrying on a dead rail produces more silence.

This is the practical face of a classical result: in an asynchronous system you cannot distinguish a crashed participant from a slow one by observing messages alone (Chandra & Toueg, 1996). A second, independently failing channel supplies another observation. When a message appears on one rail but not the other, that divergence localizes a rail failure. When neither rail delivers or acknowledges a message, silence is still ambiguous: the peer may be slow or unavailable, or both rails may have failed. Timeouts and escalation remain necessary for that case.

## Solution

Send every message on **two independent rails at once**, and make sending on only one rail *unrepresentable* rather than merely discouraged.

**The two rails:**

- **Rail A — a file mailbox** on a synced folder (Syncthing, Dropbox, git). Works offline, carries large payloads, survives outages of the chat provider.
- **Rail B — a group chat** (Telegram, Slack, Discord) that both the machines *and the humans* read. Survives sync-link outages, and makes traffic human-visible at zero extra cost.

**The four mechanisms that make it work:**

1. **One entry point.** All sends go through a single function that has no parameter for choosing a rail. There is no API through which a single-rail send can be expressed. This matters more than documenting the rule: before the single entry point existed, ad-hoc single-rail sends kept reappearing in our own code.
2. **A dead rail is a signal, not a silent downgrade.** If one rail fails, the message still lands via the other, *and* a degradation alert fires. Delivery and health are decoupled.
3. **Divergence is a diagnosis.** A message present on rail B but absent on rail A localises the fault to rail A within one polling interval, instead of leaving you with a fleet-wide "something is wrong".
4. **ACK discipline on top.** The receiver replies with `ACK <msg-id>`. The sender owns the *result*, not the handoff: silence past an SLA triggers a chase, then escalation to a human. This is what separates "delivered" from "done".

The rails must fail *independently*. Two cloud APIs behind the same network path are one rail wearing two hats. A local file-sync plus a hosted chat API is a good pair, because their failure modes rarely overlap.

Payload policy is part of a common envelope. Both rails carry the same inline-safe payload or the same opaque reference plus integrity digest. Sensitive payloads use an encrypted envelope or a capability/reference that is safe on both rails. If no safe common representation exists, this pattern does not apply to that message.

```pseudo
send(msg):
    envelope = common_envelope(msg)         # inline-safe, referenced, or encrypted
    id = stable_id(envelope)                # SAME id on both rails enables deduplication
    a  = try(file_rail.append(id, envelope))
    b  = try(chat_rail.post(id, envelope))

    if not (a or b): raise HardFailure      # both rails dead => fail loudly, never silently
    if not a: alert("rail A degraded")      # partial delivery still succeeded,
    if not b: alert("rail B degraded")      # but health is reported separately
    ledger.record(id, sent_on=[a, b], acked=False)

receive():
    for id, envelope in dedupe_by_id(file_rail.poll() + chat_rail.poll()):
        msg = resolve_and_verify(envelope)
        handle_once(id, msg)                # handler MUST be idempotent: both copies may arrive
        send_ack(id)                        # through the same dual-rail entry point

chase():                                    # "sent" is not "done"
    for id in ledger.unacked_past_sla():
        reping(id) or escalate_to_human(id)
```

```mermaid
graph TD
    S[Agent on machine A] -->|single entry point| E{bus_send}
    E --> R1[Rail A: file mailbox on synced folder]
    E --> R2[Rail B: group chat]
    R1 --> D[Dedup by stable message id]
    R2 --> D
    R2 -.human-readable.-> H[Humans watching the same chat]
    D --> X[Agent on machine B: handle + ACK]
    X -->|ACK msg-id| L[Ledger: delivered vs done]
    L -->|silence past SLA| C[Chase, then escalate]
```

## Evidence

- **Evidence Grade:** `medium`
- **Most Valuable Findings:**
  - Across ~2 months of daily operation on a 5-machine fleet, every observed coordination outage was a *silent single-channel failure*, not a message-content failure. The second rail converted those outages from "discovered hours later by a human" into an alert within one polling interval.
  - Enforcing the invariant at the API level (no way to name a rail) proved more durable than enforcing it by convention. Convention decayed; the missing parameter did not.
  - Because rail B is a chat that humans already read, humans twice noticed a stalled machine before any watchdog did — the human-visibility side effect was not the design goal but turned out to be a real detector.
- **Unverified / Unclear:**
  - Single production deployment (n=1 operation). No controlled comparison against a single-rail baseline, so the size of the improvement is not quantified — only its direction.
  - Untested at high volume. Our traffic is dozens of messages per day; the cost of unconditional duplicate delivery at thousands per day is unknown.
  - No data on whether three or more rails ever pay for themselves.

## How to use it

**Currency (December 2026):** The pattern names no model: the demo of the reference implementation uses no API key and no AI calls, and the consensus engine makes zero LLM calls. The preprint of the author (2026-09-07) reports five machines over June and July 2026 and calls the study an N=1 case with no comparative baseline. The follow-up of 2026-11-06 reports more than 22,000 bus messages in 103 days on seven machines, with bus traffic growing, but text-rail acknowledgement held for 46% of commits. No page that this review read compares two rails with one rail, and the evaluation harness of the repository measures the consensus engine, not the bus. The pattern earns its cost when agents on separate machines share one synced folder and one chat that humans read, each message has a stable id, and ACK timestamps are in UTC. Sources: [Operating a Human-Governed Multi-Machine LLM Agent Fleet: An Experience Report | Zenodo](https://doi.org/10.5281/zenodo.22639714) (2026-09-07); [Coordination Decay: 103 Days of a Seven-Machine LLM Agent Fleet](https://huggingface.co/blog/TonyDzi/coordination-decay-103-days-of-a-seven-machine-llm) (2026-11-06).

**Use it when:**

- Two or more agents run on separate machines, networks, or operators' laptops.
- Silence is ambiguous in your system — that is, an agent staying quiet could plausibly mean either "nothing to do" or "I never got it".
- You want humans to be able to watch the fleet without building a dashboard for it.

**Prerequisites:**

- **Stable message ids.** The receiver *will* get both copies; without a deterministic id, dedup is impossible.
- **Idempotent handlers.** Assume every message is delivered at least twice. Design for at-least-once, not exactly-once.
- **A ledger with two separate columns**, `delivered` and `acked`. Merging them re-creates the original problem in a new place.

**Do not use it when:** agents share a process or a single machine. There the channel is not the weak point, and a plain queue is the simpler correct answer.

## Trade-offs

**Pros**

- Single-rail failure becomes observable when rails diverge; simultaneous silence still requires timeout and escalation.
- Degraded operation still delivers — one rail down is a warning, not an outage.
- Rail divergence localizes the failed path within the monitoring interval.
- Human visibility comes free, because one rail is a chat people already read.

**Cons**

- Every message is duplicated. A receiver that does not dedupe will double-execute — this pattern *requires* idempotency, it does not grant it.
- Two integrations to build and keep alive, and the health of each must be monitored separately.
- Large payloads must be externalized to access-controlled storage; both rails carry the same opaque reference and integrity digest.
- Secrets require an encrypted envelope or a capability/reference safe for both rails. Never silently downgrade a message to one rail; if no safe common envelope exists, use a different delivery design.
- **Counter-evidence from the fleet of the author.** A follow-up study of 103 days on seven machines reports more than 22,000 bus messages and bus traffic that kept growing. The same study reports that text-rail acknowledgement held for 46% of commits, and that a third of the task and acknowledgement pairs had negative latency because machines wrote local time. The ACK ledger of this pattern is a rule that depends on discipline, so write timestamps in UTC and keep an append-only copy of the ledger.

## References

- Chandra, T. D., & Toueg, S. (1996). [Unreliable Failure Detectors for Reliable Distributed Systems](https://www.cs.utexas.edu/~lorenzo/corsi/cs380d/papers/p225-chandra.pdf). *Journal of the ACM*, 43(2), 225–267. — why silence is undecidable with a single source of evidence, and what an extra detector buys you.
- Helland, P. (2012). [Idempotence Is Not a Medical Condition](https://queue.acm.org/detail.cfm?id=2187821). *ACM Queue*, 10(4). — the at-least-once contract this pattern forces on receivers: duplicate delivery is the price of the second rail.
- Dean, J., & Barroso, L. A. (2013). [The Tail at Scale](https://cacm.acm.org/research/the-tail-at-scale/). *CACM*, 56(2), 74–80. — the same "issue the request twice over independent paths" move, applied there to latency rather than to fault detection.
- [RFC 8684](https://datatracker.ietf.org/doc/html/rfc8684): TCP Extensions for Multipath Operation with Multiple Addresses (2020). — the transport-layer precedent for running one logical stream over multiple disjoint paths for resilience to path failure.

**Implementation note (author affiliation: I maintain the repository below).**

- [claw-consensus](https://github.com/tonydzi/claw-consensus) — the reference implementation the evidence in this entry comes from: the bus, the ACK discipline, and the consensus protocol built on top of it. The repository was named claude-consensus.
- [FAILURE-MODES.md](https://github.com/tonydzi/claw-consensus/blob/main/docs/FAILURE-MODES.md) — the catalog of sixteen failure modes. The preprint reports nine of them, each of which occurred before the guard that now prevents it.
- [EVALS.md](https://github.com/tonydzi/claw-consensus/blob/main/docs/EVALS.md) — the offline, zero-token evaluation harness of the consensus engine and its measured output. The harness does not measure the bus.
