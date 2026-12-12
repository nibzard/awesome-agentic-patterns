---
title: Filesystem-Based Agent State
status: foundational
authors:
  - Nikola Balic (@nibzard)
based_on:
  - Anthropic Engineering Team
category: Context & Memory
source: 'https://www.anthropic.com/engineering/code-execution-with-mcp'
tags:
  - state-management
  - persistence
  - resumption
  - long-running-tasks
slug: filesystem-based-agent-state
id: filesystem-based-agent-state
summary: >-
  Agents persist intermediate results and working state to files, creating durable
  checkpoints that enable workflow resumption, recovery from failures, and support
  for long-running tasks.
signals: ["Multi-step workflows with expensive operations such as API calls or data processing", "Tasks may be interrupted, or a small model reaches its context limit in one session", "Several agents or sessions build on earlier work"]
anti_signals: ["Short tasks with cheap steps that fit in one session of a model with a large context window", "The execution environment has no persistent storage", "Concurrent writers with no file locking or atomic writes"]
related: ["episodic-memory-retrieval-injection", "cross-cycle-consensus-relay", "proactive-agent-state-externalization", "tracker-as-desired-state-reconciliation", "filesystem-mediated-host-delegation"]
updated_at: '2026-12-12'
last_reviewed: '2026-12-11'
review_verdict: 'scoped'
---

## Problem

Many agent workflows are long-running or may be interrupted (by errors, timeouts, or user intervention). Keeping all intermediate state in the model's context window is fragile and doesn't persist across sessions. When failures occur or when agents hit context limits, work is lost and must restart from scratch.

## Solution

Agents persist intermediate results and working state to files in the execution environment. This creates durable checkpoints that enable workflow resumption, recovery from failures, and support for tasks that exceed single-session context limits.

Instead of treating state as transient prompt text, the workflow externalizes progress into explicit artifacts that any later run can inspect and continue from. This gives agents a resumable execution model and makes failure recovery deterministic.

File-backed state also improves observability: humans can inspect checkpoints, compare intermediate outputs across retries, and diagnose where runs diverged.

Some agents exhibit "proactive state externalization" — writing `SUMMARY.md` or `CHANGELOG.md` without explicit prompting when approaching context limits. That model-driven behavior, and how to shape it, is covered as its own pattern in [Proactive Agent State Externalization](proactive-agent-state-externalization.md); this entry stays with deliberate, workflow-level checkpointing.

**Core pattern:**

```python
# Agent writes intermediate state to files
def multi_step_workflow():
    # Check if previous work exists
    if os.path.exists("state/step1_results.json"):
        print("Resuming from step 1...")
        step1_data = json.load(open("state/step1_results.json"))
    else:
        print("Starting from beginning...")
        step1_data = perform_step1()
        with open("state/step1_results.json", "w") as f:
            json.dump(step1_data, f)

    # Continue with step 2
    if os.path.exists("state/step2_results.json"):
        print("Resuming from step 2...")
        step2_data = json.load(open("state/step2_results.json"))
    else:
        step2_data = perform_step2(step1_data)
        with open("state/step2_results.json", "w") as f:
            json.dump(step2_data, f)

    # Final step
    return perform_step3(step2_data)
```

**State organization:**

```
workspace/
├── state/
│   ├── step1_results.json
│   ├── step2_results.json
│   └── progress.txt
├── data/
│   ├── input.csv
│   └── processed.csv
└── logs/
    └── execution.log
```

## How to use it

**Currency (December 2026):** File-backed state still holds on current Claude models. The best practices of Claude Code start a fresh session from a written `SPEC.md`, and Claude Code keeps its own memory in files per project. An earlier harness of Anthropic handed the state to the next agent in an artifact at each context reset, until its author dropped the resets with Claude Opus 4.5. The context limit is no longer the usual trigger, because most current models have a 1M-token window with automatic compaction. The pattern earns its cost when steps are expensive to repeat, when a run can stop, or when several agents build on one state. Sources: [Best practices for Claude Code](https://code.claude.com/docs/en/best-practices) (modified 2026-12-10); [Harness design for long-running apps](https://www.anthropic.com/engineering/harness-design-long-running-apps) (2026-03-24); [How Claude remembers your project](https://code.claude.com/docs/en/memory) (modified 2026-12-11).

**Best for:**

- Multi-step workflows with expensive operations (API calls, data processing)
- Long-running tasks that may exceed session limits
- Workflows that need recovery from transient failures
- Collaborative tasks where multiple agents or sessions build on previous work
- Batch processing jobs with checkpointing

**Implementation patterns:**

1. **Checkpoint after expensive operations:**

   ```python
   def process_large_dataset():
       checkpoint_file = "state/processed_rows.json"

       # Load progress if exists
       if os.path.exists(checkpoint_file):
           processed = json.load(open(checkpoint_file))
           start_row = len(processed)
       else:
           processed = []
           start_row = 0

       # Process from checkpoint
       for i, row in enumerate(data[start_row:]):
           result = expensive_operation(row)
           processed.append(result)

           # Checkpoint every 100 rows
           if (i + 1) % 100 == 0:
               with open(checkpoint_file, "w") as f:
                   json.dump(processed, f)

       return processed
   ```

2. **State file with metadata:**

   ```json
   {
     "workflow_id": "abc-123",
     "current_step": "data_processing",
     "completed_steps": ["data_fetch", "validation"],
     "last_update": "2024-01-15T10:30:00Z",
     "data": {
       "records_processed": 1500,
       "errors_encountered": 3
     }
   }
   ```

3. **Progress logging for visibility:**

   ```python
   def log_progress(step, status, details=None):
       with open("logs/progress.log", "a") as f:
           timestamp = datetime.now().isoformat()
           log_entry = f"{timestamp} | {step} | {status}"
           if details:
               log_entry += f" | {json.dumps(details)}"
           f.write(log_entry + "\n")
           print(log_entry)  # Also show in agent context
   ```

4. **Using framework primitives:**

   ```python
   # The langchain-classic package exposes LocalFileStore
   from langchain_classic.storage import LocalFileStore
   store = LocalFileStore("agent_memory")
   store.mset([("step1", step1_data), ("step2", step2_data)])
   ```

## Trade-offs

**Pros:**

- Enables workflow resumption after interruption
- Protects against data loss from transient failures
- Supports long-running tasks beyond single-session limits
- Allows inspection of intermediate results
- Facilitates debugging (can examine state at each checkpoint)
- Multiple agents can collaborate by reading/writing shared state

**Cons:**

- Agents must write checkpoint/recovery logic
- File I/O adds overhead to workflow execution
- Requires discipline around state naming and organization
- Stale state files can cause confusion if not cleaned up
- Concurrent access needs coordination (file locking, atomic writes)
- Execution environment needs persistent storage

**Operational considerations:**

- Define state file cleanup policies (retention period, automatic cleanup)
- Use atomic writes to prevent corruption (write to temp, then rename)
- Include timestamps and version info in state files
- Consider state file size limits (don't checkpoint massive datasets)
- Secure state files if they contain sensitive data
- For very large state, use memory-mapped files or efficient serialization (MessagePack)

## References

* Anthropic Engineering: Code Execution with MCP (published November 4, 2025): https://www.anthropic.com/engineering/code-execution-with-mcp
* Cognition AI: Devin's proactive state externalization to `SUMMARY.md`/`CHANGELOG.md` (posted September 2025): https://cognition.com/blog/devin-sonnet-4-5-lessons-and-challenges
* Claude Code memory (auto memory and CLAUDE.md as shipped file-backed memory): https://code.claude.com/docs/en/memory
* LangChain: `LocalFileStore` for persistent key-value state (now in the `langchain-classic` package): https://github.com/langchain-ai/langchain
* Related: [Proactive Agent State Externalization](proactive-agent-state-externalization.md) (the model-initiated counterpart) and Episodic Memory Retrieval & Injection (conversation-level persistence)
