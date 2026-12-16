---
title: Soulbound Identity Verification
status: proposed
authors: ["Eiji Motomura (@EijiAC24)"]
based_on: ["Chitin (launch-stage implementation by @EijiAC24, contributor-owned, disclosed)", "ERC-5192", "ERC-8004"]
category: Security & Safety
source: "https://chitin.id"
tags: [identity, verification, trust, soulbound-token, blockchain, agent-identity]
summary: "Binds agent identity to a non-transferable credential with a committed state hash and logs signed state changes so verifiers can check continuity"
signals: ["A verifier outside the operator's own trust domain must check that an agent runs an approved configuration before it trusts the output", "Compliance requires auditable agent-state continuity", "Agent marketplaces need to detect impersonation or a changed prompt"]
anti_signals: ["No external registry or append-only log infrastructure", "All agents run under one operator, which trusts its own agents by default", "Semantic correctness of agent behavior matters more than state integrity"]
updated_at: "2026-12-16"
last_reviewed: "2026-12-15"
review_verdict: "scoped"
---

## Problem

As autonomous agents interact across networks, verifying identity and detecting prompt/operator drift becomes difficult. Without durable identity and an immutable change history, agents can impersonate others or silently diverge from authorized configurations. Standardization is nascent: ERC-8004 ("Trustless Agents", Draft since August 2025) proposes on-chain identity, reputation, and validation registries for agents, but the standard is still a Draft.

## Solution

Bind agent identity and mutable metadata to a non-transferable credential and record identity-bearing state transitions in a tamper-resistant log.

**Pattern flow:**

1. Compute a stable hash of the normalized system prompt/state and commit it at registration.
2. Issue a non-transferable identity credential (for example an SBT-style token).
3. Record meaningful changes (prompt updates, operator changes, policy updates) as signed events.
4. Require verifiers to check both credential validity and state continuity before trusting outputs.

```mermaid
graph TD
    A[Agent State] --> B[Normalize + Hash]
    B --> C[Non-transferable Identity Credential]
    C --> D[Verifier Checks Credential]
    E[Agent B] --> F[Verify Hash + Chronicle]
    F --> G[Trust Decision]
```

## Evidence

- **Evidence Grade:** `low`
- **Most Valuable Findings:** Non-transferable credentials prevent credential theft and impersonation; hash-based state commitments enable verifiable continuity checks without requiring identity disclosure.
- **Unverified / Unclear:** The public implementations are at an early stage. Chitin: registration is free for the first 10,000 agents, its contracts repository has 3 stars and 1 commit, and its MCP server npm package has one release (0.2.0, published 2026-02-09). RNWY (Soulbound Robots) runs another soulbound identity registry on Base, with a draft specification of February 2026 for robots ([specification](https://soulboundrobots.ai/specification)). Long-term operational costs and scalability across large agent fleets are unproven.

## When to use

- Before delegating work to another agent.
- In agent marketplaces or multi-org delegations.
- For compliance workflows requiring auditable agent-state continuity.

## How to use it

**Currency (December 2026):** The pattern names no model, and no page that the review read tests a non-transferable credential for agents in deployment. A preprint of 2026-11-17 tests the inner steps in a simulation on five models, with an approved prompt hash in the identity token and a signed hash-chained log. Its check of the running prompt stops prompt tampering in every trial, but it runs once at the entry of a request, not on every hop. The public registries are at an early stage, ERC-8004 is still a Draft with a transferable identity, and NIST has a concept paper and a summary of comments on agent identity, and no draft. The pattern earns its cost when a verifier outside the operator's trust domain must check a committed configuration, and a registry and a log exist. Sources: [Agent Trust Infrastructure (ATI): A Federated Identity, Trust, Attestation, and Accountability Architecture for Cross-Organization Autonomous AI Agents](https://arxiv.org/html/2611.23202v1) (2026-11-17); [ERC-8004: Trustless Agents](https://eips.ethereum.org/EIPS/eip-8004) (2025-08-13); [Comments on Software and Agentic AI Identity Concept Paper](https://www.nist.gov/news-events/news/2026/09/comments-software-and-agentic-ai-identity-concept-paper) (2026-09-29).

- Hash the normalized system prompt and configuration at registration, and commit the hash with the identity credential.
- Issue the non-transferable credential to the agent's own address so it cannot be reassigned.
- Record every prompt, operator, or policy change as a signed event in the append-only log.
- Before delegating, verify all three: the credential is valid and locked, the agent's current state hash matches the latest committed hash, and the change log has no gaps.

## Trade-offs

- **Pros:** Non-transferability prevents credential delegation and theft; tamper-resistant logging provides auditable state history; enables verification without identity disclosure.
- **Cons:** Requires external registry and append-only log infrastructure; hash commitments verify state integrity but not semantic correctness; operational overhead for issuing/rotating credentials; standards are still drafts and adoption is unproven.

## Known Implementations

- [Chitin](https://chitin.id) — on-chain agent identity on Base L2: EIP-5192 soulbound tokens, Merkle-proof selective disclosure, and a Chronicle log on Arweave; ERC-8004 passport compatible; launch-stage.
- [Chitin MCP Server](https://www.npmjs.com/package/chitin-mcp-server)
- [Chitin Contracts](https://github.com/chitin-id/chitin-contracts)
- [Soulbound Robots, SBR Protocol](https://soulboundrobots.ai/specification) — ERC-5192 identity for the AI that operates a robot, bound to hardware attestation; specification v0.1 Draft, February 2026.

## References

- Primary source: [Chitin](https://chitin.id) — the launch-stage implementation this entry's mechanism description follows: EIP-5192 soulbound identity on Base L2, state-hash commitments, selective disclosure, and a Chronicle log on Arweave. A vendor site, cited because no neutral deployment exists yet.
- [ERC-5192: Minimal Soulbound NFTs](https://eips.ethereum.org/EIPS/eip-5192) — Final standard for a minimal non-transferability lock on EIP-721 tokens. It defines non-transferability only and does not mention AI agents.
- [ERC-8004: Trustless Agents](https://eips.ethereum.org/EIPS/eip-8004) — Draft standard (August 2025) for on-chain AI-agent identity, reputation, and validation registries; the closest neutral standardization effort.
- [W3C Decentralized Identifiers v1.0](https://www.w3.org/TR/did-core/) — the neutral identifier layer this pattern complements: verifiable, decentralized identifiers resolvable to cryptographic material.
