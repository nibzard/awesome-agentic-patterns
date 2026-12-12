---
title: Structured Output Specification
status: foundational
authors:
  - Nikola Balic (@nibzard)
based_on:
  - Vercel AI Team
category: Reliability & Eval
source: 'https://vercel.com/blog/what-we-learned-building-agents-at-vercel'
tags:
  - structured-output
  - schema
  - validation
  - reliability
  - type-safety
  - integration
slug: structured-output-specification
id: structured-output-specification
summary: >-
  Constrain agent outputs using deterministic schemas that enforce structured,
  machine-readable results, enabling reliable validation, parsing, and integration
  with downstream systems.
signals: ["Agent output feeds databases, APIs, or other agents", "Classification or data extraction tasks", "Framework supports schema-constrained output"]
anti_signals: ["Task needs open-ended free-form text", "Output shape changes too often to keep a schema"]
related: ["action-selector-pattern", "llm-map-reduce-pattern", "discrete-phase-separation", "reasoning-token-firewall", "subagent-compilation-checker"]
updated_at: '2026-12-12'
last_reviewed: '2026-12-11'
review_verdict: 'confirmed'
---

## Problem

Free-form agent outputs are difficult to validate, parse, and integrate with downstream systems. When agents return unstructured text, you face:

- Unpredictable output formats requiring complex parsing
- Difficult validation and error handling
- Brittle integration with automated workflows
- Inconsistent categorization and classification
- Manual post-processing to extract structured data

This makes it nearly impossible to build reliable multi-step workflows where one agent's output feeds into another system or agent.

## Solution

Constrain agent outputs using deterministic schemas that enforce structured, machine-readable results. Instead of allowing free-form text responses, specify exact output formats using type systems, JSON schemas, or framework-specific structured output APIs.

**Core approach:**

**Define explicit output schemas:**

- Use TypeScript interfaces, JSON Schema, or Pydantic models
- Specify required fields, types, and constraints
- Define enumerations for categorical outputs
- Document field semantics and validation rules

**Leverage framework structured output APIs:**

- OpenAI's structured outputs with JSON schema (constrained decoding)
- Anthropic's structured outputs: JSON outputs plus strict tool use (beta 2025-11-13, now generally available)
- Vercel AI SDK's `generateObject` function
- LangChain's output parsers
- LlamaIndex Pydantic programs
- Instructor retry wrapper

**Validate at generation time:**

- The framework constrains the output to the schema in most cases
- Type errors caught before reaching application code
- Parseable outputs in most cases

**Example implementation:**

```typescript
import { generateObject } from 'ai';
import { z } from 'zod';

// Define strict output schema
const LeadQualificationSchema = z.object({
  qualification: z.enum(['qualified', 'unqualified', 'needs_review']),
  confidence: z.number().min(0).max(1),
  companySize: z.enum(['enterprise', 'mid-market', 'smb', 'unknown']),
  estimatedBudget: z.string().optional(),
  nextSteps: z.array(z.string()),
  reasoning: z.string()
});

// Agent returns structured, validated output
const result = await generateObject({
  model: openai('gpt-6.3-astra'),
  schema: LeadQualificationSchema,
  prompt: `Analyze this lead: ${leadData}`
});

// TypeScript knows exact structure
if (result.object.qualification === 'qualified') {
  await sendToSalesTeam(result.object);
}
```

**Integration benefits:**

```mermaid
graph LR
    A[Agent Input] --> B[LLM + Schema]
    B --> C[Validated Structured Output]
    C --> D[Downstream System]
    C --> E[Database Storage]
    C --> F[Next Agent Phase]

    style C fill:#90EE90
```

## How to use it

**When to apply:**

- Multi-phase agent workflows requiring structured handoffs
- Classification and categorization tasks
- Data extraction and transformation
- Integration with databases or APIs
- Compliance and audit requirements
- Quality assurance and validation

**Implementation steps:**

**1. Identify output requirements:**

- What decisions does the agent make?
- What data must be extracted?
- What downstream systems consume this output?

**2. Design schema:**

```python
from pydantic import BaseModel, Field
from typing import Literal

class AbuseAnalysis(BaseModel):
    content_type: Literal['spam', 'abuse', 'legitimate', 'unclear']
    severity: Literal['critical', 'high', 'medium', 'low']
    recommended_action: Literal['remove', 'warn', 'ignore', 'escalate']
    confidence_score: float = Field(ge=0, le=1)
    evidence: list[str]
    requires_human_review: bool
```

**3. Integrate with agent framework:**

```python
result = client.generate(
    model="gpt-6.3-astra",
    response_format=AbuseAnalysis,
    messages=[{"role": "user", "content": abuse_report}]
)

# the output matches the schema, except when the model refuses or stops at the token limit
if result.requires_human_review:
    await send_to_human(result)
else:
    await auto_execute(result.recommended_action)
```

**4. Handle validation failures:**

- Expect no valid object when the model refuses or the response is cut off at the `max_tokens` limit; handle that case as a failure
- Retry with clarified prompt (3 attempts standard)
- Fallback to human review
- Log schema violations for prompt improvement

**Prerequisites:**

- Agent framework with structured output support
- Clear understanding of downstream data requirements
- Schema validation library (Zod, Pydantic, JSON Schema)

## Trade-offs

**Pros:**

- **Reliability:** Structured outputs are parseable in most cases and remove most parsing errors
- **Type safety:** Compile-time checking in typed languages
- **Integration:** Seamless connection to databases, APIs, workflows
- **Validation:** The grammar enforces the types and the required fields; the SDK moves numerical and string constraints to the descriptions of the fields, so validate them in code
- **Security (limited):** Output schemas constrain format, not content; they do not stop prompt injection carried inside field values
- **Maintainability:** Explicit contracts between system components
- **Testability:** Easy to verify output correctness

**Cons:**

- **Rigidity:** Schema changes require coordinated updates
- **Complexity:** Requires upfront schema design effort
- **Expressiveness limits:** May constrain useful free-form outputs
- **Framework dependency:** Relies on LLM provider schema support
- **Over-specification:** Too strict schemas may cause generation failures
- **Evolution friction:** Adapting schemas as requirements change
- **Cache cost:** A change of `output_config.format` invalidates the prompt cache of the conversation, so keep the format stable in one conversation

**Mitigation strategies:**

- Include optional `additional_context` field for free-form notes
- Version schemas and support graceful degradation
- Use union types for evolving classifications
- Balance structure with flexibility (required vs optional fields)

## References

- [Vercel: What We Learned Building Agents](https://vercel.com/blog/what-we-learned-building-agents-at-vercel) - Lead qualification using structured categorization
- [OpenAI Structured Outputs](https://developers.openai.com/api/docs/guides/structured-outputs) - JSON schema enforcement
- [Anthropic Structured Outputs](https://platform.claude.com/docs/en/build-with-claude/structured-outputs) - JSON outputs plus strict tool use, generally available after a 2025-11-13 beta
- [Anthropic Tool Use](https://platform.claude.com/docs/en/agents-and-tools/tool-use/overview) - Structured outputs via tool calling
- [Vercel AI SDK generateObject](https://sdk.vercel.ai/docs/reference/ai-sdk-core/generate-object) - TypeScript-native structured generation
- [JSONformer](https://github.com/1rgs/jsonformer) - Open-source constrained decoding library for JSON generation (GitHub project, not a paper)
- [Outlines: Guided Generation for Instruction-Tuned LLMs](https://arxiv.org/abs/2307.09702) - Willard and Louf, 2023 - constrained decoding that guarantees schema-valid output
- Distinct from [Schema Validation Retry with Cross-Step Learning](schema-validation-retry-cross-step-learning.md): this pattern enforces the output contract at generation time, while that pattern handles validation failures with retries and cross-step error learning
- Related patterns: [Discrete Phase Separation](discrete-phase-separation.md), [Human-in-the-Loop Approval Framework](human-in-loop-approval-framework.md)
