---
title: "Deterministic Threat Rule Scanning"
status: proposed
authors: ["eeee2345 (@eeee2345)"]
based_on: ["Agent Threat Rules (open-source rule library)", "OWASP Agentic Top 10"]
category: "Security & Safety"
source: "https://github.com/panguard-ai/agent-threat-rules"
tags: [security, threat-detection, regex, deterministic, prompt-injection, tool-poisoning, mcp, agent-safety]
summary: >-
  Apply deterministic regex rules as a first-pass security layer to detect known
  threat patterns in AI agent tool calls and skill definitions.
signals: ["Agent consumes tool descriptions, responses, or skill files from external MCP servers", "You scan tool definitions before deployment against the static indicators of entry MCP03 of the OWASP MCP Top 10", "You want a first pass on known signatures that reserves LLM security review for ambiguous cases"]
anti_signals: ["You need detection of novel attacks without rule updates", "You need the rules alone to catch behavioral injection or obfuscated payloads: add a model-based layer behind the rules", "No one can maintain the rule library as threats change"]
evidence_grade: medium
updated_at: "2026-12-15"
last_reviewed: "2026-12-15"
review_verdict: "scoped"
---

## Problem

AI agents that invoke external tools (MCP servers, function calls, skill files) are exposed to a class of attacks where malicious content is embedded in tool descriptions, responses, or skill definitions. These attacks include prompt injection via tool output, data exfiltration through encoded parameters, privilege escalation via hidden instructions, and tool poisoning through manipulated descriptions.

LLM-based detection alone is unreliable for these threats: adversaries can craft payloads that exploit the same reasoning flexibility that makes LLMs useful. Security requires a deterministic baseline that cannot be bypassed by clever prompt engineering.

## Solution

Maintain a library of deterministic regex-based rules, each targeting a specific threat pattern observed in real-world agent attacks. These rules run against tool descriptions, tool call arguments, tool responses, and skill definition files before the agent processes them.

Each rule specifies:
- A threat category (e.g., prompt injection, data exfiltration, privilege escalation)
- One or more regex patterns matching known attack signatures
- Severity level and recommended action (block, warn, log)
- Test cases for both true positives and false positives

```pseudo
function scan(content, rules):
    findings = []
    for rule in rules:
        for pattern in rule.patterns:
            matches = regex_match(pattern, content)
            if matches:
                findings.append({
                    rule_id: rule.id,
                    severity: rule.severity,
                    match: matches[0],
                    action: rule.action
                })
    return findings

// Integration point: intercept before agent processes tool output
function on_tool_response(tool_name, response):
    findings = scan(response, threat_rules)
    critical = findings.filter(f => f.severity == "CRITICAL")
    if critical:
        block_and_alert(tool_name, critical)
    return response
```

The scanning layer sits between the agent and its tools, inspecting content at well-defined interception points:

```mermaid
graph TD
    A[External Tool / MCP Server] --> B[Tool Response]
    B --> C[Threat Rule Scanner]
    C --> D{Matches Found?}
    D -->|CRITICAL| E[Block + Alert]
    D -->|HIGH/MEDIUM| F[Warn + Log]
    D -->|None| G[Pass to Agent]
    H[Skill Definition File] --> C
    I[Tool Description] --> C
```

The key insight is layered defense: deterministic rules catch known patterns cheaply and consistently, while LLM-based review handles novel or ambiguous threats as a second layer. The deterministic layer provides a floor of protection that does not degrade with adversarial prompt engineering.

## Evidence

- **Evidence Grade:** `medium`
- **Most Valuable Findings:**
  - An open-source rule library of this shape exists and is maintained (29 YAML rules across 9 attack categories at the time of writing), so the approach is concretely implementable and testable.
  - Layering deterministic scanning before LLM-based review reduces cost and latency: regex runs in microseconds per rule, reserving expensive LLM calls for ambiguous cases only.
- **Unverified / Unclear:**
  - No public benchmark evaluation of recall or precision for this rule set exists; an earlier revision of this file cited PINT benchmark numbers that do not trace to any published source, and they have been removed.
  - Recall on novel attack patterns not yet captured by rules is unknown.
  - Effectiveness against adversarial evasion techniques (e.g., encoding variations, Unicode obfuscation) has not been systematically benchmarked.

## How to use it

**Currency (December 2026):** Deterministic rules still earn their cost as a first pass on known signatures, and not as the only detector. Entry MCP03 of the OWASP (Open Worldwide Application Security Project) MCP Top 10 defines five static indicators, updated on 2026-07-29, and the guide of Microsoft says to scan tool definitions with them before deployment. Snyk writes that its engine combines deterministic rules with several models, and that regex-only scanners miss behavioral prompt injection. Elastic writes that obfuscation hides payloads from simple regex searches. The rule library that this pattern cites shows no adopter and no benchmark on 2026-12-15, so add a model-based layer behind the rules and maintain the rules. Sources: [MCP03: Tool Poisoning - OWASP MCP Top 10 Security Guidance for Azure](https://microsoft.github.io/mcp-azure-security-guide/mcp/mcp03-tool-poisoning) (modified 2026-11-29); [Snyk Finds Prompt Injection in 36%, 1467 Malicious Payloads in a ToxicSkills Study of Agent Skills Supply Chain Compromise](https://snyk.io/blog/toxicskills-malicious-ai-agent-skills-clawhub) (2026-02-05); [AI agent security: Detect prompt injection in GenAI logs](https://www.elastic.co/security-labs/blog/prompt-injection-detection-ai-agents) (2026-11-23).

1. **Choose interception points** based on your agent framework:
   - Tool descriptions (scan when tools are registered)
   - Tool call arguments (scan before execution)
   - Tool responses (scan before agent processes output)
   - Skill/plugin definition files (scan at install time)

2. **Start with high-confidence rules** targeting well-documented attack patterns:
   - Base64-encoded payloads in tool responses
   - Hidden instructions using Unicode or whitespace tricks
   - Cross-tool data exfiltration patterns
   - Privilege escalation via `sudo`, `chmod`, or role manipulation

3. **Integrate into your agent pipeline** as a synchronous check:
   - Block on CRITICAL findings (known dangerous patterns)
   - Warn on HIGH findings (suspicious but may be legitimate)
   - Log everything for post-incident analysis

4. **Evolve rules continuously** as new attack techniques emerge. Each rule should include test cases to prevent false positives from regressing precision.

## Trade-offs

- **Pros:**
  - Deterministic and auditable: every detection decision is traceable to a specific rule
  - Near-zero latency compared to LLM-based security review
  - Cannot be bypassed by prompt injection (rules run outside the LLM context)
  - Rules are composable and independently testable
  - Complements LLM-based detection as part of a layered defense

- **Cons:**
  - Regex rules only catch known patterns; novel attacks require rule updates
  - Recall is inherently limited by the rule library's coverage
  - May produce false positives on legitimate content that resembles attack patterns
  - Requires ongoing maintenance as the threat landscape evolves
  - Pattern matching cannot understand semantic intent (e.g., distinguishing a legitimate base64 string from an exfiltration payload)

## References

- [Agent Threat Rules (ATR)](https://github.com/panguard-ai/agent-threat-rules) — Open-source rule library with 29 deterministic detection rules across 9 categories covering prompt injection, tool poisoning, data exfiltration, and privilege escalation; a small project (0 stars, 9 commits) whose README marks it RFC/experimental status
- [OWASP Top 10 for Large Language Model Applications](https://owasp.org/www-project-top-10-for-large-language-model-applications/) — Industry framework categorizing LLM application security risks
- Related pattern: [Deterministic Security Scanning Build Loop](deterministic-security-scanning-build-loop.md) — the same deterministic-control idea applied to scanning the code the agent generates in its build loop, rather than scanning tool traffic directed at the agent
