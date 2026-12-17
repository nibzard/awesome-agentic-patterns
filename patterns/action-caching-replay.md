---
title: "Action Caching & Replay Pattern"
status: emerging
authors: ["Nikola Balic (@nibzard)"]
based_on: ["Hyperbrowser Team (@hyperbrowserai)"]
category: "Reliability & Eval"
source: "https://github.com/hyperbrowserai/HyperAgent"
tags: [caching, replay, regression-testing, cost-reduction, deterministic, xpath]
summary: "Records each agent action with XPath and frame metadata so later runs replay it without LLM calls, with LLM fallback when replay fails"
signals: ["Same browser workflow runs many times", "LLM cost or latency per run is too high", "Agent workflows need deterministic regression tests in CI"]
anti_signals: ["Workflow is not deterministic and changes each run", "Target UI goes through frequent major redesigns"]
updated_at: "2026-12-16"
last_reviewed: "2026-12-14"
review_verdict: "changed"
---

## Problem

LLM-based agent execution is expensive (both in costs and latency) and non-deterministic. Running the same workflow multiple times yields different results and incurs repeated LLM costs.

- **Cost explosion**: Every workflow run burns LLM tokens even for identical tasks
- **Non-determinism**: Same input produces different outputs across runs
- **No regression testing**: Impossible to verify fixes don't break existing workflows
- **Slow iteration**: Can't quickly test changes without paying LLM costs
- **No CI/CD integration**: Automated testing of agent workflows is impractical

## Solution

Record every action during execution with precise metadata (XPaths, frame indices, execution details), enabling deterministic replay without LLM calls. The cache captures enough information to replay actions even when page structure changes slightly.

This pattern builds on **experience replay** from reinforcement learning, where agents learn by reusing past successful actions rather than exploring anew each time.

**Action cache entries** store complete execution metadata:

```typescript
interface ActionCacheEntry {
  stepIndex: number;   // Order in workflow
  instruction: string; // Natural language description
  elementId: string;   // Encoded frameIndex-backendNodeId
  method: string;      // click, fill, type, and so on.
  arguments: string[]; // Method parameters
  frameIndex: number;  // Frame context for iframes
  xpath: string;       // Normalized XPath for element
  actionType: string;  // Action category
  success: boolean;    // Execution result
  message: string;     // Output or error message
}

interface ActionCacheOutput {
  taskId: string;
  createdAt: string;
  status?: TaskStatus;
  steps: ActionCacheEntry[];  // the recorded actions, in the order of the run
}
```

**Building cache entries** during the LLM-powered first run:

```typescript
const entry: ActionCacheEntry = {
  stepIndex,
  instruction: extractInstruction(action),
  elementId,                                    // frameIndex-backendNodeId
  method: extractMethod(action),                // click, fill, type, ...
  arguments: extractArguments(action),
  frameIndex: extractFrameIndex(elementId),
  xpath: normalizeXPath(domState.xpathMap?.[elementId] || extractXPathFromDebug(actionOutput)),
  actionType: action.type,
  success: actionOutput.success,
  message: actionOutput.message,
};
```

**Replay with intelligent fallback:**

```typescript
const replay = await page.runFromActionCache(cache, {
  maxXPathRetries: 3,  // Retry XPath resolution up to 3 times before the LLM fallback
  debug: true,         // Log execution details
});

// 1. Try cached XPath directly
// 2. If it fails, retry with normalized XPath variations
// 3. If it still fails, invoke the LLM for element resolution
// 4. Update the cache with the successful resolution
```

**Generate standalone scripts** from a cache for manual debugging or CI:

```typescript
const script = agent.createScriptFromActionCache(cache.steps);  // typed helpers such as performClick() and performType()
```

### Architecture

```mermaid
graph TB
    subgraph "First Run (LLM-Powered)"
        A[User Request] --> B[Agent with LLM]
        B --> C[Action 1: Click Login]
        C --> D[Cache Entry #1 recorded]
        D --> E[Action 2: Fill Email]
        E --> F[Cache Entry #2 recorded]
        F --> G[Complete]
    end
    subgraph "Subsequent Runs (Cache-Powered)"
        H[User Request] --> I{Cache Exists?}
        I -->|Yes| J[Load Action Cache]
        J --> K[Replay Action 1]
        K --> L{XPath Works?}
        L -->|Yes| M[Replay Action 2]
        L -->|No| N[LLM Fallback]
        N --> M
        M --> O{XPath Works?}
        O -->|Yes| P[Complete - Zero LLM Cost]
        O -->|No| Q[LLM Fallback]
        Q --> P
    end
    style B fill:#f9f,stroke:#333
    style P fill:#9f9,stroke:#333
```

## How to use it

**Currency (December 2026):** Replay of a recorded run still pays off in 2026: a paper on computer-using agents, with Claude Sonnet 4.6 and Gemini 3 Flash, reports a replay 8.5-13x faster, with no per-step language-model calls. No page that this review opened names a current frontier model for this pattern, which earns its cost for a workflow that repeats on a page that changes little. The same paper checks the screen at each step and hands control back to the agent when the screen differs. In HyperAgent, the recording is automatic in each `page.ai()` call, the replay options are `maxXPathRetries` and `debug`, and the script comes from `agent.createScriptFromActionCache()`. Other platforms record and replay too: Cagent of Docker returns the recorded responses from a cassette when it runs in replay mode. Sources: [PreAct: Computer-Using Agents that Get Faster on Repeated Tasks](https://arxiv.org/abs/2606.17929) (2026-06-16); [Action Caching](https://docs.hyperbrowser.ai/hyperagent/action-cache) (modified 2026-12-10); [Docker’s Cagent Brings Deterministic Testing to AI Agents](https://www.infoq.com/news/2026/01/cagent-testing) (2026-01-19).

### 1. Record the workflow

Action caching is on by default: HyperAgent records each action of a `page.ai()` call. Run the workflow to get its cache:

```typescript
const agent = new HyperAgent();
const page = await agent.newPage();

// Each page.ai() call returns an actionCache
const { output, actionCache } = await page.ai("Login and navigate to dashboard");
```

### 2. Persist and replay the cache

Save the cache as JSON, then load it for later runs. The replay tries the cached XPath first, retries up to `maxXPathRetries` times, and falls back to the LLM with the cached instruction when the XPath fails. It stops at the first failure by default.

```typescript
fs.writeFileSync('workflows/login-cache.json', JSON.stringify(actionCache, null, 2));

const savedCache = JSON.parse(fs.readFileSync('workflows/login-cache.json', 'utf-8'));
const result = await page.runFromActionCache(savedCache, {
  maxXPathRetries: 3,  // Retry XPath resolution up to 3 times before the LLM fallback
  debug: true,         // Log execution details
});
```

### 3. Run the replay in CI

Cached workflows double as deterministic regression tests. To debug one outside the agent, generate a standalone TypeScript script with `agent.createScriptFromActionCache(actionCache.steps)` and save it as a test file.

```typescript
it('should login successfully', async () => {
  const cache = JSON.parse(readFileSync('workflows/login-cache.json'));
  const result = await page.runFromActionCache(cache);

  expect(result.status).toBe('completed');
});
```

## Trade-offs

**Pros:**

- **Dramatic cost reduction**: Replay costs near-zero LLM spend when cached XPaths still resolve. A paper of 2026 on computer-using agents reports that a replayed run is 8.5-13x faster, with no per-step language-model calls (arXiv:2606.17929). Plan caching for agent serving reports 50.31% average cost reduction (arXiv:2506.14852).
- **Deterministic regression testing**: Verify fixes don't break existing workflows
- **Performance**: Replays skip LLM inference entirely, so they run at browser-automation speed rather than model latency
- **Debugging**: Cache provides complete execution history
- **Script generation**: Export workflows as standalone automation scripts
- **Graceful degradation**: LLM fallback handles page structure changes

**Cons:**

- **Cache management overhead**: Need to store, version, and invalidate caches
- **Brittle to significant UI changes**: Major redesigns break XPaths
- **Initial LLM cost**: First run still requires full LLM execution
- **Storage complexity**: Caches accumulate and need cleanup
- **Not universal**: Only works for deterministic workflows
- **Repeated side effects**: A replay runs the recorded actions again, so an action that changed the page the first time changes it again. Do not blindly replay an action whose effect is uncertain; replay only actions that are safe to repeat

**Mitigation strategies:**

- Implement cache versioning and automatic expiration
- Use LLM fallback with cache update for failed replays
- Store caches alongside workflow definitions in version control
- Set up automated cache validation in CI pipelines

## References

- [HyperAgent GitHub Repository](https://github.com/hyperbrowserai/HyperAgent) - Original implementation
- [HyperAgent Documentation](https://docs.hyperbrowser.ai/hyperagent/introduction) - Usage guide
- [Agentic Plan Caching: Test-Time Memory for Fast and Cost-Efficient LLM Agents](https://arxiv.org/abs/2506.14852) (Zhang et al., 2025) - Academic foundation reporting 50.31% average cost and 27.28% latency reduction from reusing cached plans
- [Deterministic Replay for AI Agent Systems](https://arxiv.org/abs/2607.16200) (2026) - independent 2026 evidence for replaying agent runs by reusing recorded external interactions
- [Docker Cagent](https://github.com/docker/docker-agent) - Proxy-and-cassette model for deterministic agent testing
- Related patterns: [Structured Output Specification](structured-output-specification.md), [Schema Validation Retry](schema-validation-retry-cross-step-learning.md)
