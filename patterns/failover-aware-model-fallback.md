---
title: "Failover-Aware Model Fallback"
status: production
authors: ["OpenClaw Contributors"]
based_on: ["OpenClaw, formerly Clawdbot (https://github.com/openclaw/openclaw)"]
category: "Reliability & Eval"
source: "https://github.com/openclaw/openclaw/blob/main/src/agents/model-fallback-runner.ts"
tags: [fallback, reliability, error-classification, multi-model, failover, resilience]
summary: "Classifies each model failure by reason, falls back along a model chain for retryable errors, changes the credential for auth and billing errors, and stops on user aborts"
signals: ["The agent calls models from multiple providers or models", "Timeouts and rate limits interrupt requests", "Retries on the same credential waste calls on auth or billing errors"]
anti_signals: ["A single model with no alternative provider", "Downstream parsing cannot handle output differences between models", "Extra latency and API charges from failed attempts are not acceptable"]
related: ["agent-circuit-breaker", "budget-aware-model-routing-with-hard-cost-caps", "agent-sdk-for-programmatic-control", "extended-coherence-work-sessions"]
updated_at: "2026-12-16"
last_reviewed: "2026-12-11"
review_verdict: "changed"
---

## Problem

AI model requests fail for varied and often opaque reasons. Simple retry logic fails to distinguish between:

- **Transient failures** (timeouts, rate limits) that benefit from retry with backoff
- **Semantic failures** (auth errors, billing issues) where retry is futile
- **User aborts** where retry wastes resources and frustrates users

Agents using multiple models or providers need intelligent fallback strategies that respect failure semantics, avoid retry loops, and provide clear diagnostics.

## Solution

Semantic error classification with intelligent fallback chains. Each failure is categorized into a specific reason type, and fallback behavior is tailored to that reason. Multi-model fallback chains are a default of the harness or a setting of a request, with cooldown tracking.

**Core concepts:**

- **Error classification**: Failures are mapped to semantic reason types (`timeout`, `rate_limit`, `auth`, `billing`, `format`, `context_overflow`), mapping provider-specific error codes to universal semantic types for consistent handling.
- **Reason-aware fallback**: Different reasons trigger different fallback behaviors:
  - `timeout`, `rate_limit`: Move to the next model in the chain. OpenClaw first retries a rate limit on the same model within a bounded budget, then rotates the credential
  - `auth`, `billing`: Disable or rotate the credential, then move to the next model. A retry on the same credential does not help
  - One exception: the documentation of OpenClaw never skips the primary candidates, "so an explicit user model selection still surfaces the real auth error"
  - `format`, `context_overflow`: May retry with adjusted request
  - Unclassified errors: the two sources disagree. The post of OpenAI on failover across providers of its models says that "Unclassified errors should not trigger failover". The documentation of OpenClaw continues on "other unrecognized errors when there are still remaining candidates"
- **User abort detection**: Distinguishes user-initiated aborts from timeout-induced aborts. User aborts rethrow immediately; timeouts trigger fallback.
- **Multi-model chains**: Ordered list of `{provider, model}` candidates. OpenClaw retries the same model within a bounded budget first, then rotates the credential, and then moves to the next candidate.
- **Model allowlists**: OpenClaw does not filter the fallbacks that you configure with its model allowlist. List only models that support your request.
- **Diagnostics tracking**: Each failed attempt is recorded with error details, reason, status code, and provider/model for debugging.

**Implementation sketch:**

```typescript
type FailoverReason =
  | "timeout"
  | "rate_limit"
  | "auth"
  | "billing"
  | "format"
  | "context_overflow";

type ModelCandidate = {
  provider: string;
  model: string;
};

async function runWithModelFallback<T>(params: {
  candidates: ModelCandidate[];
  run: (provider: string, model: string) => Promise<T>;
}): Promise<{ result: T; provider: string; model: string; attempts: Attempt[] }> {
  const attempts: Attempt[] = [];

  for (const candidate of params.candidates) {
    try {
      const result = await params.run(candidate.provider, candidate.model);
      return { result, provider: candidate.provider, model: candidate.model, attempts };
    } catch (err) {
      const reason = classifyFailoverReason(err);
      if (isUserAbort(err)) {
        throw err;  // User canceled; don't fallback
      }
      attempts.push({ provider: candidate.provider, model: candidate.model, error: err, reason });
      // Continue to next candidate
    }
  }

  throw new Error(`All models failed: ${attempts.map(a => a.error).join(" | ")}`);
}

function classifyFailoverReason(err: unknown): FailoverReason | null {
  const status = getStatusCode(err);
  if (status === 402) return "billing";
  if (status === 429) return "rate_limit";
  if (status === 401 || status === 403) return "auth";
  if (status === 408) return "timeout";

  const message = getErrorMessage(err).toLowerCase();
  if (message.includes("timeout") || message.includes("timed out")) return "timeout";
  if (message.includes("rate limit") || message.includes("too many requests")) return "rate_limit";
  if (message.includes("context window") || message.includes("context length")) return "context_overflow";

  return null;
}
```

**User abort vs. timeout distinction:**

```typescript
function isUserAbort(err: unknown): boolean {
  // Only treat explicit AbortError names as user aborts
  // Message-based checks (for example, "aborted") can mask timeouts
  if (!err || typeof err !== "object") return false;
  const name = "name" in err ? String(err.name) : "";
  return name === "AbortError" && !isTimeoutError(err);
}
```

**Configuration example:**

```yaml
agents:
  defaults:
    model:
      primary: "anthropic/claude-sonnet-4-20250514"
      fallbacks:
        - "openai/gpt-4o"
        - "google/gemini-2.0-flash"
```

## How to use it

**Currency (December 2026):** The pattern holds, but the source changed its policy, and the fallback chain is a setting of the harness or of the gateway. OpenClaw retries the same model with a bounded budget before it rotates a credential or changes the model, and auth and billing errors advance the fallback after OpenClaw disables or rotates the credential. OpenAI gives the other policy for these errors: do not switch routes for 401/403 errors or exhausted credits, and correct the cause. Use failover only when you can repeat a request safely and the other model meets the needs of the workflow. Let one layer control the retries across the application, the SDK, and the gateway. Sources: [Model failover](https://docs.openclaw.ai/concepts/model-failover) (date not shown); [Designing failover across OpenAI model providers](https://developers.openai.com/blog/designing-failover-across-openai-model-providers) (2026-10-14); [Router - Load Balancing](https://docs.litellm.ai/docs/routing) (date not shown).

1. **Define fallback chains**: Specify ordered list of alternative models per use case (coding vs. general chat).
2. **List only capable fallbacks**: OpenClaw does not filter your fallback list with its model allowlist. List only models that support your request format (for example, image models only).
3. **Classify errors**: Map provider-specific error codes to semantic reasons for consistent handling. Then set the policy for auth and billing errors: correct the cause, or disable the credential and move to the next model.
4. **Track attempts**: Log each fallback attempt with provider, model, error, and reason for observability.
5. **Handle exhaustion**: When all candidates fail, aggregate error messages to provide actionable feedback.
6. **Use one retry owner**: Let the harness or the gateway control the retries. Retries in the application, the SDK, and the gateway multiply when each layer retries.

**Pitfalls to avoid:**

- **Over-fallback**: Too many fallback chains can cascade failures across providers. Use exponential backoff with jitter to prevent thundering herd problems.
- **Semantic mismatch**: Fallback models may have different capabilities (vision, tools). Filter by required features.
- **Silent failures**: Some errors (`format`) indicate request incompatibility. Fallback may fail identically.

## Trade-offs

**Pros:**

- **Resilience**: Transient failures (timeouts, rate limits) don't block the agent.
- **Cost optimization**: Fallback to cheaper models when premium models are unavailable.
- **Clear diagnostics**: Attempt history shows which models failed and why.
- **User abort respect**: Distinguishes user cancellation from timeout, avoiding unnecessary fallbacks.

**Cons/Considerations:**

- **Latency penalty**: Each failed attempt adds round-trip time before success.
- **Inconsistent outputs**: Different models may respond differently, affecting downstream parsing.
- **Cost accumulation**: Fallback chains may incur multiple API charges for a single logical request.
- **Complex configuration**: Managing allowlists, chains, and provider-specific behavior adds operational overhead.

## References

- [OpenClaw model-fallback-runner.ts](https://github.com/openclaw/openclaw/blob/main/src/agents/model-fallback-runner.ts) - Fallback orchestration (`runWithModelFallback`)
- [Release It! Second Edition](https://pragprog.com/titles/mnee2/release-it-second-edition/) by Michael Nygard (2018) - Circuit Breaker pattern foundation
- [OpenClaw failover-error.ts](https://github.com/openclaw/openclaw/blob/main/src/agents/failover-error.ts) - Error classification wrapper
- [OpenClaw classification-rules.ts](https://github.com/openclaw/openclaw/blob/main/src/agents/failover/classification-rules.ts) - Reason classification rules for billing, rate limit, and overflow signals
- [LiteLLM routing](https://docs.litellm.ai/docs/routing) - Independent implementation: router cooldowns, retries, and provider failover
- Related: [Extended Coherence Work Sessions](/patterns/extended-coherence-work-sessions) for reliability patterns
