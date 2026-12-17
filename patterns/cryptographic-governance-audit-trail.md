---
title: Cryptographic Governance Audit Trail
status: emerging
authors: ["jagmarques (@jagmarques)"]
based_on: ["SCITT (Supply Chain Integrity, Transparency and Trust)", "OWASP Agentic AI Threats and Mitigations (2025)"]
category: "Security & Safety"
source: "https://github.com/jagmarques/asqav-sdk"
tags: [governance, audit-trail, compliance, cryptographic-signing, policy-enforcement, eu-ai-act, owasp]
summary: "Middleware checks each tool call against a policy file, then signs a receipt of the action with ML-DSA and appends it to a tamper-evident chain"
signals: ["Regulated environment such as finance, healthcare, or EU AI Act, where a party outside your team must verify what an agent did", "You must prove what an agent did and whether it stayed within policy", "A signer or receipt issuer can run outside the reach of the agent, on another OS user or host", "The integration of the framework can block a call before it runs, when the policy check must come before execution"]
anti_signals: ["Per-call signing latency is not acceptable", "You cannot manage signing keys or store receipts that grow with activity", "The agent can reach the signing key, or the signer runs under the account of the agent, because the chain then proves nothing against the agent"]
updated_at: "2026-12-16"
last_reviewed: "2026-12-15"
review_verdict: "scoped"
---

## Problem

When AI agents execute tool calls autonomously, there is no tamper-evident record of what happened. Traditional logging is mutable - logs can be altered after the fact. In regulated environments (finance, healthcare, EU AI Act), teams need to prove exactly what an agent did, when, and whether it operated within policy. Conventional logs already carry compliance weight (SOC 2 and EU AI Act Article 12 accept conventional record-keeping); what they lack is tamper-evidence and resistance to after-the-fact repudiation, which is what cryptographic signing adds.

## Solution

Sign every agent action with a post-quantum digital signature (ML-DSA) at the point of execution. Each tool call produces a signed receipt containing the action, parameters, result hash, timestamp, and policy evaluation outcome. These receipts form an append-only chain that is tamper-evident by construction.

The governance layer operates as middleware that wraps the agent tool-calling interface:

1. **Pre-execution**: Check the tool call against a policy file (allowed tools, rate limits, data access rules)
2. **Execution**: Run the tool call normally
3. **Post-execution**: Sign the action receipt with ML-DSA and append to the audit trail

## Evidence

- **Evidence Grade:** medium
- **Most Valuable Findings:**
  - SCITT architecture (IETF RFC 9943, June 2026) defines signed statements in an append-only transparency ledger for supply chain integrity; RFC 9334 is the remote attestation (RATS) architecture, and Internet-Drafts of 2026 profile SCITT for AI-agent action receipts
  - OWASP's Agentic AI Threats and Mitigations guide (Version 1.1, December 2025) names "Repudiation & Untraceability" as threat T8 and asks for cryptographically signed and immutable logs, though the OWASP Top 10 for Agentic Applications (ASI01-ASI10) does not list the lack of an audit trail as a named vulnerability
- **Unverified / Unclear:** Long-term storage and verification overhead at scale needs more production data

## How to use it

**Currency (December 2026):** The pattern names no model, and its mechanism does not depend on one. The reference SDK signs cloud receipts on its server and local receipts with Ed25519 or ES256, and says that only 8 of its 29 integrations can stop an action: the others sign after the fact. Tracekit signs each call, decision, and result through a signer that the agent cannot reach, and says that a verified run proves that the record is intact, not that a result is true. An Internet-Draft of August 2026 profiles SCITT for AI-agent action receipts and makes the same narrow claim. The pattern earns its cost when a party outside your team must verify what an agent did, the signer runs outside the agent's reach, and the integration can block a call before it runs. Sources: [jagmarques/asqav-sdk](https://github.com/jagmarques/asqav-sdk) (date not shown); [Cygnux-Labs/Tracekit](https://github.com/Cygnux-Labs/Tracekit) (date not shown); [A SCITT Profile for AI-Agent Action Receipts](https://datatracker.ietf.org/doc/html/draft-noa-scitt-ai-agent-receipt-01) (date not shown).

- Apply the middleware only to an integration whose hook can block a call before it runs. The reference SDK rates each integration by coverage: a hook of the harness such as Claude Code can block, a callback of CrewAI blocks with `fail_closed` on, and a callback of LangChain or LlamaIndex only observes, so the SDK signs after the fact
- Define policies in YAML specifying which tools are allowed, rate limits, and data access rules
- Store signed receipts locally or export to a compliance system
- Use for EU AI Act Article 12 (record-keeping) and SOC2 audit evidence

## Trade-offs

- **Pros:** Tamper-evident audit trail, policy enforcement before execution, quantum-safe signatures, works with 29 integrations
- **Cons:** Adds latency to each tool call (signing overhead), requires key management, receipt storage grows linearly with agent activity

## References

- [asqav SDK](https://github.com/jagmarques/asqav-sdk) - Reference implementation. Disclosure: this SDK is a client for the author's own commercial signing service at asqav.com (Elastic License 2.0, Free/Pro/Enterprise plans); ML-DSA signing runs server-side in that service, and Ed25519/ES256 cover locally signed receipts, so "sign at the point of execution" is the pattern's design goal rather than a description of how this SDK's cloud-issued receipts are produced
- [Tracekit](https://github.com/Cygnux-Labs/Tracekit) - Open-source implementation of this pattern (contributor-owned, disclosed): a signer process outside the agent checks each tool call against a policy before it runs (allow, deny, or hold for a person) and appends an Ed25519-signed record of the call, the decision and the result to a per-run hash chain that verifies offline. MIT, self-hosted and signed locally; the chain resists tampering only when the signer runs outside the agent's OS account.
- [IETF SCITT](https://datatracker.ietf.org/wg/scitt/about/) - Supply Chain Integrity architecture
- [OWASP Agentic AI Threats and Mitigations](https://genai.owasp.org/resource/agentic-ai-threats-and-mitigations/) - Agent security risks (the OWASP Top 10 for Agentic Applications is a separate document)
- [ML-DSA (FIPS 204)](https://csrc.nist.gov/pubs/fips/204/final) - Post-quantum digital signature standard
- Related pattern: [Policy-Gated Tool Proxy](policy-gated-tool-proxy.md) - covers the same policy-checking middleware and immutable audit trail; this pattern adds cryptographic tamper-evidence and non-repudiation on top, where the proxy pattern leaves the audit log unsigned
