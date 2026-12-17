---
title: Layered Configuration Context
status: production
authors: ["Nikola Balic (@nibzard)"]
based_on: ["Boris Cherny (via Claude Code)"]
category: Context & Memory
source: "https://code.claude.com/docs/en/memory"
tags: [context management, configuration, scoped context, automatic loading, CLAUDE.md]
summary: "Loads context files from enterprise, user, project, and local levels automatically and merges them into the agent's baseline context"
signals: ["Agent needs instructions in every session that it cannot read in the repository or work out by itself", "Organization, user, and project need different baseline context", "The same facts or rules apply in each session of a project"]
anti_signals: ["One-off tasks that need no persistent context", "The instructions describe the architecture or the file layout, which a current Claude model reads in the repository itself", "A small model has a context window that is too small to hold several layers"]
related: ["dynamic-context-injection", "context-budget-as-a-governed-resource", "prompt-caching-via-exact-prefix-preservation", "surface-scoped-system-prompt", "versioned-constitution-governance"]
updated_at: "2026-12-16"
last_reviewed: "2026-12-11"
review_verdict: "scoped"
---

## Problem

AI agents require relevant context to perform effectively. Providing this context manually in every prompt is cumbersome, and a one-size-fits-all global context is often too broad or too narrow. Different projects, users, and organizational policies may require different baseline information for the agent.

## Solution

Implement a system of layered configuration files (for example, named `CLAUDE.md` or a similar convention) that the agent automatically discovers and loads based on their location in the file system hierarchy. This allows for:

-   **Enterprise/Organizational Context:** A file at a managed location that the documentation gives for each system (`/Library/Application Support/ClaudeCode/CLAUDE.md` on macOS, `/etc/claude-code/CLAUDE.md` on Linux and WSL, `C:\Program Files\ClaudeCode\CLAUDE.md` on Windows) for policies or information shared across all projects in an organization.
-   **User-Specific Global Context:** A file in the user's home directory (`~/.claude/CLAUDE.md`) for personal preferences, common tools, or notes shared across all their projects.
-   **Project-Specific Context:** A file within the project's root directory (`<project_root>/CLAUDE.md`), typically version-controlled, for project-specific instructions that the agent cannot work out from the code itself, such as the commands to confirm work and the decisions of the team.
-   **Project-Local Context:** A local, non-version-controlled file (`<project_root>/CLAUDE.local.md`) for individual overrides, temporary notes, or secrets relevant to the project for that user.

The agent intelligently merges or prioritizes these context layers, providing a rich, tailored baseline of information without manual intervention in each query.

Current Claude Code documentation extends the same layering with four mechanisms worth knowing:

- **AGENTS.md interop**: Claude Code reads a repository's `AGENTS.md` in place of or alongside `CLAUDE.md`, so a repo set up for other coding agents works unchanged.
- **Path-scoped rules**: `.claude/rules/*.md` files can carry a `paths` field so instructions load only when the agent works on matching files, keeping the baseline smaller.
- **Imports**: `@path/to/import` in any memory file expands and loads the referenced file at launch (recursively, up to four hops).
- **Auto memory**: alongside the layers you write, Claude writes its own learning notes per repository. With auto memory on, the first 200 lines or 25KB of the index file `MEMORY.md` load at session start, and Claude reads the topic files on demand.

## Example (configuration hierarchy)

```mermaid
flowchart TD
    A[Managed location<br/>/etc/claude-code/CLAUDE.md] --> E[Merged Context]
    B[User Global<br/>~/.claude/CLAUDE.md] --> E
    C[Project Root<br/>project/CLAUDE.md] --> E
    D[Project Local<br/>project/CLAUDE.local.md] --> E
    E --> F[Agent Context Window]

    style A fill:#e1f5fe
    style B fill:#f3e5f5
    style C fill:#e8f5e8
    style D fill:#fff3e0
    style F fill:#ffebee
```

## Evidence

- **Documented implementations:** layered memory files, AGENTS.md interop, `.claude/rules/` scoping, and `@` imports are documented features (Claude Code memory docs, linked below)
- **Cross-tool convention:** AGENTS.md is an open format stewarded by the Agentic AI Foundation under the Linux Foundation, adopted by OpenAI Codex, Google Jules and Gemini CLI, GitHub Copilot's coding agent, Cursor, Devin, and others, with the project reporting over 60k open-source projects using it: https://agents.md
- **Practitioner origin:** popularized by Boris Cherny's account of Claude Code's design (interview linked below); limited formal academic literature

## How to use it

**Currency (December 2026):** The layers still load in Claude Code, with rules that have a `paths` filter, imports, and `AGENTS.md`. On current Claude models, keep each layer short: Claude reads the repository itself, so write only what Claude cannot work out from the code, and put procedures in a skill. `/doctor prompt-audit` finds instructions that were written for older models, and Thoughtworks advises a check of each instruction against each new model. The pattern earns its cost when the layers hold commands, decisions, and team rules that apply in each session. Sources: [How Claude remembers your project](https://code.claude.com/docs/en/memory) (modified 2026-12-11); [Best practices for Claude Code](https://code.claude.com/docs/en/best-practices) (modified 2026-12-10); [Agent instruction bloat](https://www.thoughtworks.com/radar/techniques/agent-instruction-bloat) (modified 2026-11-04); [AGENTS.md](https://agents.md) (date not shown).

- Use this when model quality depends on selecting or retaining the right context.
- Start with strict context budgets and explicit memory retention rules.
- Check the files with `/doctor prompt-audit` before you add a layer.
- Version-control project context (`CLAUDE.md`); exclude local overrides (`CLAUDE.local.md`) from VCS.

## Trade-offs

* **Pros:** Raises answer quality by keeping context relevant and reducing retrieval noise; enables enterprise-wide policy enforcement; supports automatic context loading without manual intervention.
* **Cons:** Requires ongoing tuning of memory policies and indexing quality; context window limits may truncate layers; potential for configuration conflicts.

## References

- Claude Code memory documentation (CLAUDE.md hierarchy, AGENTS.md interop, `.claude/rules/`, imports, auto memory): https://code.claude.com/docs/en/memory
- Boris Cherny on "Claude MD" (spoken in the interview): [How to Use Claude Code Like the People Who Built It](https://every.to/podcast/transcript-how-to-use-claude-code-like-the-people-who-built-it) (secondary summary: [Mastering Claude Code](https://www.nibzard.com/claude-code))
- AGENTS.md open format (adoption list and stewardship): https://agents.md
- Claude Code: https://github.com/anthropics/claude-code
- Continue.dev: https://github.com/continuedev/continue
- Cursor rules: https://cursor.com/docs
