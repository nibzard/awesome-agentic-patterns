---
title: Black-Box Skill Invocation
status: proposed
authors: ["Ziwei Zhao (@ZiwayZhao)"]
based_on: ["Capability-Based Security (Dennis & Van Horn, 1966)", "Remote Procedure Call (Birrell & Nelson, 1984)"]
category: "Security & Safety"
source: "https://github.com/ZiwayZhao/agent-coworker"
tags: [privacy, skill-sharing, black-box, schema-only, prompt-protection, inter-agent, trust]
summary: "Shares skills through input and output schemas only and runs them on the provider side, so prompts and code never cross the boundary"
signals: ["Provider must share a skill with a peer in another organization without exposing its prompts or code", "Each peer runs an endpoint that its owner controls", "Collaboration is temporary and trust must end when the objective completes"]
anti_signals: ["Caller must inspect, debug, or verify how the skill ran", "Schemas cannot express valid inputs for the skill", "A remote MCP (Model Context Protocol) server or an A2A (Agent2Agent) agent can serve the capability, and trust does not need to end with the objective"]
updated_at: "2026-12-12"
last_reviewed: "2026-12-12"
review_verdict: "scoped"
---

## Problem

When agents collaborate by sharing skills, the typical approach exposes implementation details: source code, prompts, internal logic, and model configurations. This creates knowledge leakage — a collaborator's agent can learn and replicate proprietary workflows after a single interaction.

Traditional mitigations (NDAs, API gateways, access control lists) constrain humans but do not constrain agent memory. Once an agent observes implementation details during collaboration, the knowledge cannot be "unlearned."

## Solution

Separate **what a skill can do** from **how it works** at the protocol level:

- **Schema-only discovery**: Peers discover skill capabilities through input/output schema contracts (name, description, parameter types, return types, minimum trust tier). Implementation code, prompts, and internal logic are never transmitted.
- **Remote execution, local processing**: The skill runs on the provider's machine. The caller sends structured input and receives structured output. No intermediate state, chain-of-thought, or model artifacts cross the boundary.
- **Uniform error responses**: Hidden skills, nonexistent skills, and trust-insufficient skills all return the same generic error ("Unknown skill"), preventing existence enumeration.
- **Revocable trust tiers**: Access is granted per collaboration, not permanently. Trust automatically downgrades when the task objective completes, ensuring short-term collaboration does not become long-term access.

The attack surface shrinks from "the entire LLM context" to "the function parameter boundary."

**How this differs from ordinary remote tool invocation.** Protocols such as MCP (Model Context Protocol) and plain tool APIs already give callers schema-only discovery of a remote capability. A2A (Agent2Agent) gives the caller a name, a description, and tags for each skill, with optional examples and no schema. That capability executes on the provider side, so schema-only remote execution alone is not new. The delta is what never crosses the boundary and how long trust lasts. In those protocols the caller can receive the description of each tool or skill, and an MCP server can also expose a prompt template to clients. The specification of MCP requires the status code 401 for a token that expired. Here the provider's code and prompts never leave the provider, and trust tiers expire automatically when the collaboration's objective completes.

## How to use it

**Currency (December 2026):** A skill in the open Agent Skills format is a folder with a SKILL.md file that holds instructions and optional scripts, so a caller that receives the file can read all of it. A remote MCP server already gives schema-only discovery of a tool that runs on the server, so that part of the pattern is not new. The pattern earns its cost only for its two additions, and only when each side runs a protocol that you control. The code and the prompts stay with the provider, and the trust tier ends when the objective of the collaboration completes. The README of the reference implementation names DeepSeek as its example model and names no frontier model. Sources: [Tools - Model Context Protocol](https://modelcontextprotocol.io/specification/2026-07-28/server/tools) (modified 2026-11-24); [Agent Skills Overview - Agent Skills](https://agentskills.io/home) (modified 2026-08-09); [agent-coworker/README_en.md at main · ZiwayZhao/agent-coworker · GitHub](https://github.com/ZiwayZhao/agent-coworker/blob/main/README_en.md) (date not shown).

Adopt it as a protocol between two agents you control on each side:

1. **Publish skills as schemas.** For each skill you want to share, expose only its name, description, input/output schema, and minimum trust tier. Keep implementation, prompts, and model configuration off the wire.
2. **Execute on the provider side.** Accept structured input from the peer, run the skill locally, and return structured output. Never send intermediate state or chain-of-thought back.
3. **Collapse error cases.** Return one generic "Unknown skill" error for hidden, nonexistent, and trust-insufficient skills, so the caller cannot enumerate what exists.
4. **Grant trust per collaboration.** Map peers to trust tiers (for example untrusted, known, internal, privileged) and downgrade automatically when the task objective completes.
5. **Verify the boundary.** Test that no prompt text, code, or model artifact appears in outbound traffic, and that a lapsed tier yields the same error as a nonexistent skill.

## Trade-offs

- **Pros:** Prevents knowledge leakage across agent collaboration boundaries; enables monetization without IP exposure; reduces attack surface to parameter boundaries only.
- **Cons:** The caller cannot inspect or debug the skill implementation — they must trust the output. Schema contracts must be expressive enough for valid input construction. Asynchronous execution is needed when the provider is not always online. No verifiable computation — the caller cannot prove the skill ran correctly.

## References

- CoWorker Protocol (reference implementation): https://github.com/ZiwayZhao/agent-coworker — a single-project proof of concept (21 stars at the time of writing), not a widely adopted standard; its README also carries self-reported ecosystem statistics that this pattern file does not rely on
- Capability-Based Security: Dennis, J. B., & Van Horn, E. C. (1966). "Programming Semantics for Multiprogrammed Computations." *Communications of the ACM*.
- Remote Procedure Call: Birrell, A. D., & Nelson, B. J. (1984). "Implementing Remote Procedure Calls." *ACM TOCS*.
- Related catalogue patterns: [Zero-Trust Agent Mesh](zero-trust-agent-mesh.md), [Policy-Gated Tool Proxy](policy-gated-tool-proxy.md), [Tool Capability Compartmentalization](tool-capability-compartmentalization.md)
