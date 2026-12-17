---
title: Parallel Tool Call Learning
status: emerging
authors:
  - Nikola Balic (@nibzard)
based_on:
  - Sam Pretty (Cognition)
  - Will Brown (OpenAI)
category: Orchestration & Control
source: 'https://youtu.be/1s_7RMG4O4U'
tags:
  - parallelization
  - latency-optimization
  - tool-use
  - reinforcement-learning
  - performance
slug: parallel-tool-call-learning
id: parallel-tool-call-learning
summary: "Uses agent reinforcement fine-tuning to teach the model to issue independent tool calls in parallel, which cuts sequential rounds and latency"
signals: ["You train a model that you host, and its base version issues independent tool calls one at a time", "Tool execution is faster than inference", "Agent RFT training and concurrent tool infrastructure are available"]
anti_signals: ["Each tool result decides the next call", "Tools are slow or rate-limited", "The model already makes parallel tool calls by default, as Claude 4 and later models do"]
updated_at: '2026-12-16'
last_reviewed: '2026-12-15'
review_verdict: 'scoped'
---

## Problem

Agents often execute tool calls sequentially even when they could run in parallel:

- **Unnecessary latency**: Sequential calls add up when tool execution time dominates inference time
- **Inefficient exploration**: Agent waits for one result before deciding the next action
- **Poor tool utilization**: Multiple independent information needs handled one-by-one
- **Suboptimal learned behavior**: Some base models, such as Mistral 7B, may not naturally parallelize without training signal

Cognition observed this with Devon: the baseline model would make 8-10 sequential tool calls during file planning, taking significant time even though many calls could have run in parallel.

## Solution

**Use Agent RFT to teach the model to parallelize independent tool calls, dramatically reducing latency when tool execution is faster than inference.**

**How Models Learn Parallelization:** during RL exploration the agent discovers that it can issue multiple tool calls at once, that results arriving together give the next reasoning step more context, and that parallel patterns earn similar rewards in less time (an implicit efficiency reward), so it converges toward parallel execution.

**Tool Classification for Safe Parallelization:**

Agents learn to distinguish between:

- **Read-only tools**: Safe to parallelize (search, read_file, list)
- **State-modifying tools**: Require serialization (write_file, delete, state-changing APIs)

This classification prevents race conditions while maximizing parallelism for safe operations.

**Natural Emergence through RL:**

Unlike explicit programming, the parallelization emerges from exploration, from optional reward shaping (slight bonuses for faster completion), from light efficiency pressure on token usage, and from the reinforcement of the parallel patterns that succeed.

## How to use it

**Currency (December 2026):** A current frontier model makes parallel tool calls without training: the documentation of Anthropic says that Claude 4 and later models make parallel tool calls by default. The same page says that Claude Fable 5.1 may issue fewer parallel tool calls in long agent loops, and it points to a batching instruction for that case. The documentation of OpenAI says that models from GPT-5 can call functions in parallel, and a preprint of February 2026 obtains 62.2% on BrowseComp with GPT-5-Medium and its intrinsic parallel tool calling. The page of OpenAI on model optimization says that eligible existing customers can create new training jobs until December 15, 2026. In the case of Cognition, a fine-tuned model needed 4 rounds where the base model needed 8 to 10, so the pattern earns its cost for a model that you host and train. Sources: [Parallel tool use](https://platform.claude.com/docs/en/agents-and-tools/tool-use/parallel-tool-use) (date not shown); [Function calling](https://developers.openai.com/api/docs/guides/function-calling) (date not shown); [W&D:Scaling Parallel Tool Calling for Efficient Deep Research Agents](https://arxiv.org/abs/2602.07359) (2026-02-07); [Model optimization](https://developers.openai.com/api/docs/guides/fine-tuning) (date not shown); [Build Hour: Agent RFT](https://www.youtube.com/watch?v=1s_7RMG4O4U) (date not shown).

**Prerequisites:**

Your infrastructure must support parallel tool execution:

```python
# Tool server must handle concurrent requests
@app.cls(image=base_image, concurrency_limit=10, allow_concurrent_inputs=True)  # 10 concurrent tools per rollout
class ParallelToolExecutor:
    @method()
    async def execute_tool(self, rollout_id: str, tool: str, params: dict):
        return await self._async_execute(tool, params)   # async for I/O-bound operations
```

No special training configuration is needed; parallelization emerges naturally from a standard Agent RFT job (tools, grader, hyperparameters). The Cognition case study fine-tuned GPT-5-family models.

After December 15, 2026, the hosted path of the vendor accepts no new training job: the page on model optimization says that "Eligible existing customers can create new training jobs until December 15, 2026, provided the base model is still available". The API reference still documents the method; in that case, run the pattern in an open framework on a model that you host.

**Optional: explicit latency rewards.**

You can encourage parallelization through reward shaping:

```python
def grade(self, answer, ground_truth, tool_trace):
    correctness = self.check_correctness(answer, ground_truth)
    rounds = self.count_sequential_rounds(tool_trace)     # parallel calls in one round count once
    efficiency_bonus = 0.1 if rounds <= 3 else 0.05 if rounds <= 5 else 0.0
    return {"score": correctness + efficiency_bonus,
            "subscores": {"correctness": correctness, "efficiency": efficiency_bonus}}
```

`count_sequential_rounds` walks the trace and adds a round each time all the tool calls issued together have received their responses.

**Monitoring parallelization:**

Group the tool calls between assistant messages into batches and track their size, to see whether the model learns parallel patterns:

```python
def analyze_parallelization(tool_trace):
    batches, current = [], []
    for event in tool_trace:                        # a batch ends at the next assistant message
        if event['type'] == 'tool_call':
            current.append(event)
        elif event['type'] == 'assistant_message' and current:
            batches.append(len(current))
            current = []
    return {'num_batches': len(batches), 'calls_per_batch': batches, 'max_parallelism': max(batches) if batches else 0,
            'total_calls': sum(batches)}
# Baseline:   {'num_batches': 8, 'calls_per_batch': [1,1,1,1,1,1,1,1], 'max_parallelism': 1}
# Fine-tuned: {'num_batches': 2, 'calls_per_batch': [4,2], 'max_parallelism': 4}
```

### When parallelization helps most

**High impact:**

1. **Tool execution << inference time**: If tools return in 100ms but inference takes 2s, parallelization saves multiple inference rounds (API calls, database queries, file reads)
2. **Independent information gathering**: Multiple search queries, reading multiple files, checking multiple conditions
3. **Broad exploration phases**: Initial reconnaissance (find all Python files, check all tests) and multi-source research (docs, code, and tests at once)

**Low impact:**

1. **Sequential dependencies**: You must read file A to know which file B to read; each tool result determines the next action
2. **Tool execution >> inference time**: If each tool takes 10s and inference takes 1s, parallelization saves less (heavy computation, large file processing)
3. **Rate-limited APIs**: External APIs that throttle concurrent requests; parallel calls just hit rate limits

### Worked example: Cognition (Devon)

- **Task**: a file planning agent that identifies which files need editing, with `read_file(path)` (~500ms) and `shell(command)` for grep, find, and ls (~300ms).
- **Baseline behavior before RFT**, 8-10 sequential calls:

  ```
  shell("find . -name '*.py'") → read_file("main.py") → shell("grep 'UserAuth' .") → read_file("auth.py")
  → shell("grep 'DatabaseConnection' .") → read_file("db.py") → shell("ls tests/") → read_file("tests/test_auth.py")
  ```

- **After Agent RFT**, 3-4 rounds (50% reduction in back-and-forth):

  ```
  Round 1 (parallel): shell("find . -name '*.py'"), shell("grep 'UserAuth' ."), shell("grep 'DatabaseConnection' ."), shell("ls tests/")
  Round 2 (parallel, based on Round 1): read_file("main.py"), read_file("auth.py")
  Round 3 (if needed): read_file("db.py")
  ```

- **Results**: planning time reduced by ~50%; the improvement is larger still when tool execution takes less time than inference; and the model learned this without an explicit parallelization reward.

**Sam's Observation:**

> "We noticed that the model starts learning how to do a lot of parallel tool calls. The first action that the model does, it will kick off like eight different things... and then following on it will independently explore all of those things by again running more parallel tool calls."

**Additional validation:** Ambience Healthcare (medical coding with ICD-10 code lookups) cut average response time by 18% after Agent RFT; the video credits this drop to fine-tuning overall and does not attribute it to parallel code lookups specifically.

## Trade-offs

**Pros:**

- **Dramatic latency reduction**: 40-50% reduction common when applicable
- **No manual coding**: Parallelization emerges from training, not programming
- **Adaptive**: Model learns optimal parallelization for your specific tools and tasks
- **Scales naturally**: Works across different numbers of tools and complexity levels
- **Better UX**: Faster agent responses improve user experience

**Cons:**

- **Infrastructure requirements**: Tool servers must handle concurrent requests
- **Resource usage**: More simultaneous tool calls = higher peak resource usage
- **Doesn't always emerge**: Requires enough variance in training data
- **May need reward shaping**: Explicit latency bonuses can help if parallelization doesn't emerge naturally
- **Debugging complexity**: Parallel execution makes traces harder to follow

### Compared with explicit parallelization

| Approach | Agent RFT Learning | Manual Programming |
|----------|-------------------|-------------------|
| **Implementation** | Emerges from training | Explicit parallel tool API |
| **Flexibility** | Adapts to task | Fixed strategy |
| **Dependencies** | Learns safe patterns | Must hand-code logic |
| **Optimization** | Optimizes for your tools | Generic parallelization |
| **Maintenance** | Automatic with retraining | Manual updates |

### Checklist

- [ ] Tool infrastructure supports concurrent requests (async, multiple workers)
- [ ] Each tool can handle being called multiple times in parallel safely
- [ ] Monitoring tracks parallelization metrics (calls per batch, rounds per rollout)
- [ ] Reward function doesn't penalize parallelization (for example, per-tool-call costs)
- [ ] Training data has variance in tool call patterns
- [ ] Optional: Latency-aware reward shaping to encourage parallelization
- [ ] Load testing confirms infrastructure can handle burst parallelism

## References

- [OpenAI Build Hour: Agent RFT - Cognition Case Study (November 2025)](https://youtu.be/1s_7RMG4O4U)
- W&D: [Scaling Parallel Tool Calling for Efficient Deep Research Agents](https://arxiv.org/abs/2602.07359) (2026) - scales agent "width" through parallel tool calling instead of multi-agent orchestration
- Related patterns: [Parallel Tool Execution](parallel-tool-execution.md) batches already-issued tool calls in an orchestrator, while this pattern trains the model itself to issue independent calls in one round; see also Agent Reinforcement Fine-Tuning and Tool Use Incentivization via Reward Shaping

### Academic Foundations

- Schick et al. [ToolFormer: Language Models Can Teach Themselves to Use Tools](https://arxiv.org/abs/2302.04761) (ACL, 2023)
- Yao et al. [ReAct: Synergizing Reasoning and Acting in Language Models](https://arxiv.org/abs/2210.03629) (NeurIPS, 2022)
