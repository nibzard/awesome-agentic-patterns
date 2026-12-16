---
title: Action-Selector Pattern
status: emerging
authors: ["Nikola Balic (@nibzard)"]
based_on: ["Luca Beurer-Kellner et al. (2025)"]
category: Orchestration & Control
source: "https://arxiv.org/abs/2506.08837"
tags: [prompt-injection, control-flow, safety, tool-use]
summary: "LLM maps user intent to a pre-approved action ID with schema-validated parameters, and tool outputs never return to the selector"
signals: ["Agent processes untrusted data such as emails, web pages, or API responses", "Allowed actions are finite and auditable", "Prompt injection must not change which action runs"]
anti_signals: ["Tasks need open-ended tool use or frequent new capabilities", "Main risk is poisoned parameters passed to approved tools"]
updated_at: "2026-12-16"
last_reviewed: "2026-12-12"
review_verdict: "contested"
---

## Problem

In tool-enabled agents, untrusted data from emails, web pages, and API responses is often fed back into the model between steps. That creates a control-flow vulnerability: injected text can influence which action the agent chooses next, enabling control-flow hijacking. Even if individual tools are safe, a compromised action-selection loop can trigger harmful sequences at the orchestration layer and enable cascading prompt injection attacks.

## Solution

Treat the LLM as an instruction decoder, not a live controller. The model maps user intent to a pre-approved action ID plus schema-validated parameters, and execution is handled by deterministic code.

- Map natural language to a constrained action allowlist.
- Validate parameters against strict schemas before execution.
- Prevent tool outputs from re-entering the selector prompt.
- For multi-step workflows, compose actions in code with explicit state transitions.

This preserves natural-language usability while removing post-selection prompt-injection leverage. By preventing tool outputs from re-entering the LLM context, the pattern provides provable resistance to prompt injection through separation of duties and input/output control.

```pseudo
action = LLM.translate(prompt, allowlist)
execute(action)
# tool output NOT returned to LLM
```

## Evidence

- **Evidence Grade:** `medium` (academically grounded; the strict no-feedback variant has thin third-party adoption)
- **Most Valuable Findings:**
  - Provides provable resistance to control-flow hijacking via separation of duties and no feedback loop
  - The source paper describes the pattern as an "LLM-modulated 'switch' statement" with no action feedback returned to the agent
  - Caveat: mainstream function-calling APIs (OpenAI, Anthropic, LangChain) return tool outputs to the model, so they implement the allowlist-plus-schema-validation half of this pattern but not the no-feedback half
  - Does NOT protect against parameter poisoning—malicious data can still influence parameters passed to approved tools
- **Unverified:** Adoption in products. The source paper presents ten case studies and reports no quantitative evaluation.

## How to use it

**Currency (December 2026):** Among the sources below, no test of 2026 measures this pattern on a named model. Anthropic writes that Claude Opus 5.5 resists indirect prompt injection better than any earlier Opus model, and that you must treat its tags for pasted text as one guardrail beside other prompt-injection defenses. The Cloud Security Alliance wrote in April 2026 that indirect prompt injection has crossed the line from proof-of-concept to live exploitation. Guidance that Microsoft updated on 2026-11-04 still recommends an allowlist of tools and a deterministic check of the parameters before execution. The pattern earns its cost when an allowed action can cause damage that a wrong answer cannot undo, and when the guarantee must come from the design and not from the model. Sources: [Prompting Claude Opus 5.5](https://platform.claude.com/docs/en/build-with-claude/prompt-engineering/prompting-claude-opus-5-5) (date not shown); [Indirect Prompt Injection Goes Operational](https://labs.cloudsecurityalliance.org/research/csa-research-note-indirect-prompt-injection-in-the-wild-2026) (2026-04-26); [Reduce autonomous agentic AI risk](https://learn.microsoft.com/en-us/security/zero-trust/sfi/manage-agentic-risk) (modified 2026-11-04).

Provide a hard allowlist of actions (API calls, SQL templates, page links) and version it like an API contract. Use strict schema validation (for example, Pydantic, JSON Schema) for all parameters. Use it for customer-service bots, routing assistants, kiosk flows, and approval systems where allowed actions are finite and auditable.

## Trade-offs

* **Pros:** Near-immunity to prompt injection; trivial to audit.
* **Cons:** Limited flexibility; new capabilities require code updates.
* **Counter-evidence of 2026.** Anthropic writes that Claude Opus 5.5 "resists indirect prompt injection, meaning instructions that arrive through tool results, webpages, and on-screen or browser content, better than any earlier Opus model." The same guide says that its tags for pasted text "can be imitated, so treat this as one guardrail alongside other prompt-injection defenses". Other sources of 2026 still call for deterministic defenses. The Cloud Security Alliance wrote that indirect prompt injection "has crossed the line from proof-of-concept to live exploitation" (2026-04-26). Guidance of Microsoft (modified 2026-11-04) says: "Implement allowlist tools and validate parameters deterministically before execution." None of these sources tests the no-feedback variant on a named model.

## References

* Beurer-Kellner et al., §3.1 (1) Action-Selector.

- Primary source: https://arxiv.org/abs/2506.08837
- "ReAct" (Yao et al., 2022): Foundational reasoning-acting pattern that Action-Selector secures against injection
- SecAlign (Chen et al., 2024): Preference optimization defense against prompt injection
- StruQ (Chen et al., 2024): Structured query defense with type-safe construction
- Wang et al. (2024). [Learning From Failure: Integrating Negative Examples when Fine-tuning Large Language Models as Agents](https://arxiv.org/abs/2402.11651) - Failed trajectories as negative examples in fine-tuning
- [Defeating Prompt Injections by Design (CaMeL)](https://arxiv.org/abs/2503.18813) - Debenedetti et al., 2025: same research group; system-design defense with security guarantees, stricter than selector allowlists alone
- [OWASP GenAI Security Project](https://genai.owasp.org/) - current industry guidance including the LLM Top 10 and agent control standards
