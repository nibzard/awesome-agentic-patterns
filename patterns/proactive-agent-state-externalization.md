---
title: Proactive Agent State Externalization
status: emerging
authors:
  - Nikola Balic (@nibzard)
based_on:
  - Cognition AI (2025)
category: Context & Memory
source: 'https://cognition.com/blog/devin-sonnet-4-5-lessons-and-challenges'
tags:
  - state-externalization
  - memory-management
  - self-documentation
  - note-taking
slug: proactive-agent-state-externalization
id: proactive-agent-state-externalization
summary: "Gives agents note templates, completeness checks, and an external memory fallback so self-written notes keep objectives, decisions, and knowledge gaps"
signals: ["An older model works on multi-hour or multi-session tasks, and its own notes miss its goal or its gaps", "A later session, a subagent, or a memory system reads the notes that the agent writes", "The main agent must pass state to subagents, or the harness has no built-in memory"]
anti_signals: ["A frontier model whose own notes already keep its goal and its validated rules", "Short single-session tasks", "Documentation tokens cost more than the continuity they give"]
updated_at: '2026-12-14'
last_reviewed: '2026-12-12'
review_verdict: 'scoped'
---

## Problem

A model of 2025, Claude Sonnet 4.5, proactively attempts to externalize its state by writing summaries and notes (for example, `CHANGELOG.md`, `SUMMARY.md`) to the file system without explicit prompting. However:

- Self-generated notes are often incomplete or miss crucial context
- Models may spend more tokens on documentation than actual problem-solving
- Performance can degrade when agents rely exclusively on their own summaries
- Knowledge gaps emerge from inadequate self-documentation
- Behavior intensifies near context window limits as a coping mechanism

When the harness auto-compacts context (see [Context Window Auto-Compaction](context-window-auto-compaction.md)), the trigger changes: the agent no longer faces a hard wall that forces externalization, and compaction's own summary can lull it into skipping note-writing. If you rely on externalized notes, run compaction late or explicitly re-prompt for notes after each compaction event.

## Solution

Implement structured approaches to leverage and enhance the model's natural tendency toward state externalization:

**1. Guided Self-Documentation Framework**
- For an older model, provide templates and schemas for agent-generated notes
- Define minimum information requirements for state preservation
- Establish validation checkpoints for self-generated summaries

**2. Hybrid Memory Architecture**
- Combine agent self-documentation with external memory management
- Use agent notes as supplementary, not primary, state storage
- Implement fallback mechanisms when self-generated context is insufficient
- Account for increased summary token generation with shorter context windows

**3. Progressive State Building**
- Encourage incremental note-taking throughout long sessions
- Structure documentation to capture decision rationale, not just actions
- Include explicit uncertainty markers and knowledge gaps

```pseudo
# Proactive state externalization framework
class ProactiveStateManager:
    def __init__(self):
        self.state_template = {
            "session_id": str,
            "current_objective": str,
            "completed_actions": List[Action],
            "pending_decisions": List[Decision],
            "knowledge_gaps": List[str],
            "confidence_scores": Dict[str, float]
        }
    
    def capture_agent_state(self, agent_notes):
        # Validate completeness of agent-generated notes
        structured_state = self.parse_agent_notes(agent_notes)
        missing_fields = self.validate_completeness(structured_state)
        
        if missing_fields:
            return self.prompt_for_clarification(missing_fields)
        
        return self.merge_with_external_memory(structured_state)
    
    def guide_note_taking(self, current_context):
        return f"""
        As you work, maintain notes in this format:
        ## Current Objective
        {current_context.objective}
        
        ## Progress Summary
        - What you've completed
        - What you're currently working on
        - What's next
        
        ## Decision Log
        - Key decisions made and why
        - Alternatives considered
        - Confidence levels
        
        ## Knowledge Gaps
        - What you don't know
        - What needs clarification
        """
```

## How to use it

**Currency (December 2026):** The source of the pattern observed Claude Sonnet 4.5, and Claude Opus 4.5 largely removed the context anxiety on its own. In tests of Anthropic, the notes of Claude Opus 5.5 kept its current goal and next steps, and a fixed rule on what to write lowered the gain of Opus 5 and Opus 4.7. Steering helped older models most: on Claude Sonnet 4.6, a prompt to read the memory files and to test theories nearly doubled the score. On one benchmark, Claude wrote hand-off notes that nothing picked up (an illustrative result), and a wrong note can be trusted in a later session. The pattern earns its cost on an older model, or in a harness with no built-in memory, when a later session, a subagent, or a memory system reads the notes. Sources: [The components of agent memory](https://www.anthropic.com/research/components-of-agent-memory) (2026-11-06); [Harness design for long-running apps](https://www.anthropic.com/engineering/harness-design-long-running-apps) (2026-03-24); [Unhobbling agent harnesses](https://claude.dev/blog/unhobbling-agent-harnesses/) (2026-12-08); [Rebuilding Devin for Claude Sonnet 4.5: Lessons and Challenges](https://cognition.com/blog/devin-sonnet-4-5-lessons-and-challenges) (2025-09-29).

Best applied in scenarios where agents work on extended tasks:

- **Long-Running Development Sessions**: Multi-hour coding projects requiring state continuity
- **Research and Analysis**: Complex investigations spanning multiple sessions
- **Subagent Coordination**: When main agents need to communicate state to spawned subagents; this behavior may represent a natural pattern for agent-to-agent communication

Monitor self-documentation quality and supplement with external memory systems when agent notes prove insufficient.

## Trade-offs

* **Pros:** Leverages natural model behavior; enables better session continuity; facilitates subagent communication; creates audit trails
* **Cons:** May consume tokens on documentation over progress; requires validation overhead; risk of incomplete self-assessment; potential for "documentation theater"

## References

* [Rebuilding Devin for Claude Sonnet 4.5: Lessons and Challenges](https://cognition.com/blog/devin-sonnet-4-5-lessons-and-challenges) (September 2025)
* Related: [Filesystem-Based Agent State](filesystem-based-agent-state.md) — the deliberate, workflow-level counterpart that checkpoints state on purpose rather than reacting to context pressure
* Related: [Context Window Auto-Compaction](context-window-auto-compaction.md) — the harness mechanism that changes when this behavior triggers
* Related: [Episodic Memory Retrieval & Injection](episodic-memory-retrieval-injection.md)
