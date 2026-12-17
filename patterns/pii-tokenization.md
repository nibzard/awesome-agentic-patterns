---
title: PII Tokenization
status: production
authors:
  - Nikola Balic (@nibzard)
based_on:
  - Anthropic Engineering Team
category: Security & Safety
source: 'https://www.anthropic.com/engineering/code-execution-with-mcp'
tags:
  - privacy
  - pii
  - security
  - mcp
  - data-protection
slug: pii-tokenization
id: pii-tokenization
summary: "Replaces PII in tool results with placeholder tokens before the model sees them and restores the real values in outgoing tool calls"
signals: ["Compliance rules such as GDPR, HIPAA, or CCPA apply to customer, HR, or medical records that reach the model context", "A later tool call needs the real value, and the agent routes the data without reading it"]
anti_signals: ["Agent must reason over the actual content of the sensitive values", "Data contains no PII, or the model does not need the value and no tool call writes it back, so hard redaction is enough", "Tokenization would replace access controls and encryption instead of adding to them"]
related: ["context-minimization-pattern", "lethal-trifecta-threat-model", "local-first-credential-broker", "policy-gated-tool-proxy", "sandboxed-tool-authorization"]
updated_at: '2026-12-16'
last_reviewed: '2026-12-10'
review_verdict: 'scoped'
---

## Problem

AI agents often need to process workflows involving personally identifiable information (PII) such as emails, phone numbers, addresses, or financial data. However, sending raw PII through the model's context creates privacy risks and compliance concerns. Organizations need agents to orchestrate data workflows without exposing sensitive information to the LLM.

## Solution

Implement an interception layer in the Model Context Protocol (MCP) client that automatically tokenizes PII before it reaches the model, and untokenizes it when making subsequent tool calls.

**Architecture:**

```mermaid
graph LR
    A[Tool Response] --> B[MCP Client]
    B --> C{PII Detection}
    C --> D[Tokenization]
    D --> E[Model Context]
    E --> F[Model Reasoning]
    F --> G[Tool Call Request]
    G --> H[Untokenization]
    H --> I[Actual Tool Call]
```

**Flow:**

1. **Interception**: When tools return data, MCP client intercepts responses
2. **Detection**: Identify PII using pattern matching or classification models
3. **Tokenization**: Replace real values with placeholders
   - `john.doe@company.com` → `[EMAIL_1]`
   - `(555) 123-4567` → `[PHONE_1]`
   - `123-45-6789` → `[SSN_1]`
4. **Model reasoning**: Agent works with tokenized placeholders
5. **Untokenization**: When agent makes tool calls with placeholders, MCP client substitutes real values back

**Example workflow:**

```python
# Tool returns customer data
customer = get_customer(id="C123")
# Raw: {"name": "John Doe", "email": "john@example.com", "phone": "555-1234"}

# MCP client tokenizes before sending to model
# Context sees: {"name": "[NAME_1]", "email": "[EMAIL_1]", "phone": "[PHONE_1]"}

# Agent reasons with tokens
"Send welcome email to [EMAIL_1] with link for [NAME_1]"

# MCP client untokenizes for tool execution
send_email(
    to="john@example.com",  # Real value substituted
    body="Welcome John Doe, here's your link..."  # Real value substituted
)
```

## How to use it

**Currency (December 2026):** The mechanism holds: sources of 2026 describe the same three steps (detect personal data, replace it with a placeholder, restore the real value). A gateway or a proxy before the model call is the usual place for the layer. The pattern pays off in a stated scope: a regulated workflow in which a later tool call needs the real value, and the model sees only the token. Use a hard redaction for a field that the model must never see and that no tool call writes back. The sources of 2026 report no measured result on a current frontier model. Sources: [Developers: Stop 80% of PII Before Any LLM Call](https://mlflow.org/articles/pii-redaction-llm) (2026-09-14); [PII Redaction for MCP: Stop Leaking SaaS Data to LLMs](https://truto.one/blog/how-to-implement-pii-redaction-when-passing-saas-data-to-llms-via-mcp) (2026-04-30); [Code execution with MCP: Building more efficient agents](https://www.anthropic.com/engineering/code-execution-with-mcp) (2025-11-04).

**Best for:**

- Workflows processing customer data, HR records, medical information
- Multi-step automation involving PII
- Compliance-sensitive environments (GDPR, HIPAA, CCPA)
- Agents that coordinate data flows without needing to "see" raw PII

**Implementation requirements:**

1. **PII detection layer:**
   - Regex patterns for common PII (email, phone, SSN, credit cards)
   - Named entity recognition models for names, addresses
   - Custom rules for domain-specific sensitive data
   - Hybrid approach: regex for the fast path, ML models for semantic PII

2. **Token mapping storage:**
   - Secure mapping of tokens to real values
   - Session-scoped or request-scoped lifetime
   - Encryption at rest if persistent
   - Format-preserving tokenization maintains data structure for validation

3. **Untokenization in tool calls:**
   - Scan outgoing tool call parameters
   - Replace placeholders with real values before execution
   - Maintain referential integrity (same placeholder → same value)

**Integration point:**

Most effective when implemented in the MCP client layer, so it's transparent to both the agent (sees tokens) and tools (see real values).

## Trade-offs

**Pros:**

- Prevents raw PII from entering model context
- Agents can orchestrate sensitive workflows without seeing data
- Enables audit trails that don't contain PII
- Reduces compliance risk and regulatory burden
- Transparent to agent reasoning (works with placeholders)

**Cons:**

- Adds complexity to MCP client implementation
- PII detection must be accurate (false positives/negatives)
- Doesn't protect against PII inference (model might deduce sensitive info)
- Requires secure token mapping storage
- May complicate debugging (need to map tokens back for troubleshooting)
- Pattern matching can miss novel PII formats

**Limitations:**

- Doesn't prevent the model from learning patterns about PII structure
- Won't catch domain-specific sensitive data without custom rules
- Contextual PII (for example, "my address is...") may leak before tokenization
- Not a substitute for proper access controls and encryption
- Tokenization is pseudonymization, not anonymization—under GDPR Article 4(5), tokenized data remains personal data
- Multiple tokenized fields can be combined to reveal identities (composition effects)

## References

* Anthropic Engineering: Code Execution with MCP (published 2025-11-04)
* [Microsoft Presidio: Open-source PII detection and anonymization framework](https://data-privacy-stack.github.io/presidio/)
* GDPR Article 4(5): Pseudonymization definition
* NIST Privacy Framework

- Primary source: https://www.anthropic.com/engineering/code-execution-with-mcp
