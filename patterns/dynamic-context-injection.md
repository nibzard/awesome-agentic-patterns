---
title: Dynamic Context Injection
status: production
authors: ["Nikola Balic (@nibzard)"]
based_on: ["Boris Cherny (via Claude Code)"]
category: Context & Memory
source: "https://www.nibzard.com/claude-code"
tags: [context management, dynamic context, lazy loading, slash commands, at-mention, interactive context]
summary: "Lets users inject files, folders, or saved prompts into the agent's context mid-session with @-mentions and custom slash commands"
signals: ["Interactive sessions need specific files or script output on demand", "Users often paste large text blocks or edit static context files", "Teams reuse the same complex instructions across sessions"]
anti_signals: ["Non-interactive agents with no user in the session", "The needed context is static and fits in baseline configuration files", "You cannot enforce path allowlists and secret scanning on injected files"]
related: ["layered-configuration-context", "shell-command-contextualization", "curated-code-context-window", "progressive-tool-discovery", "self-identity-accumulation"]
updated_at: "2026-12-11"
last_reviewed: "2026-12-11"
review_verdict: "changed"
---

## Problem

While layered configuration files provide good baseline context, agents often need specific pieces of information (e.g., contents of a particular file, output of a script, predefined complex prompt) on-demand during an interactive session. Constantly editing static context files or pasting large chunks of text into prompts is inefficient.

## Solution

Implement mechanisms for users to dynamically inject context into the agent's working memory during a session. Common approaches include:

- **File/Folder At-Mentions:** Allowing users to type a special character (for example, `@`) followed by a file or folder path (for example, `@src/components/Button.tsx` or `@app/tests/`). The agent then ingests the content of the specified file or a listing of the folder into its current context for the ongoing task.
- **Custom Slash Commands:** Enabling users to define reusable, named prompts or instructions as skills (for example, in `.claude/skills/<name>/SKILL.md`). These can be invoked with a slash command (for example, `/skill-name`), which loads the body of the skill into the agent's context. Claude Code can also start a skill when the task calls for it. This is useful for frequently used complex instructions or context snippets.

These methods allow for a more fluid and efficient way to provide targeted context exactly when needed. Current agent harnesses carry the same idea further: Claude Code supports `@` file references and mentions of MCP resources, skills invoked with `/skill-name` or started by Claude, and Agent Skills whose name and description load in every session, with the body read only when the task calls for it.

**File at-mention mechanics** (folded in from the retired On-Demand File Fetch entry):

- Support ranges (`@file.ts:10-50`); when a file exceeds the read limit, narrow the range or summarize instead of loading it whole. Claude Code documents a 25,000-token default per file reference and a 256KB text-file cap.
- For oversized files, extract the relevant portions with a parser (for example tree-sitter AST extraction of function and class definitions) rather than loading entire files.
- Validate every path before reading: reject traversal (`../../etc/passwd`), absolute paths outside the project root, and symlinks that escape it; block sensitive files such as `.env` and `*.key`.

## Example (context injection flow)

```mermaid
sequenceDiagram
    participant User
    participant Agent
    participant FS as File System
    participant Commands as Command Store

    User->>Agent: Working on task...
    User->>Agent: @src/components/Button.tsx
    Agent->>FS: Read Button.tsx
    FS-->>Agent: File contents
    Agent->>Agent: Inject into context

    User->>Agent: /user:deployment
    Agent->>Commands: Load ~/.claude/commands/deployment.md
    Commands-->>Agent: Deployment instructions
    Agent->>Agent: Inject into context

    Agent-->>User: Continue with enriched context
```

## Evidence

- **Evidence Grade:** `high`
- **Documented implementations:** `@` file references, `@server:resource` MCP resource mentions, and slash commands are documented product features of Claude Code (see References); equivalent at-mention mechanisms ship in other coding agents
- **Security-critical:** injected files and command output are an injection surface, so allowlist validation and secret scanning matter

## How to use it

**Currency (December 2026):** In Claude Code on current Claude models, a mention of a file with `@` is still a user action, and a mention of a directory shows a listing and not the content. Custom commands have been merged into skills: Claude reads the body of a skill only when the task calls for it, and can start it without a command from you. One study of 2026 on three model families, read as an abstract only, found a gain near zero when a strong harness finds the passages by itself. The same study found a gain when the corpus is too large to read. The pattern earns its cost in an interactive session where a person knows which context the task needs, or when the corpus is too large to read. Sources: [Common workflows](https://code.claude.com/docs/en/common-workflows) (modified 2026-12-08); [Best practices for Claude Code](https://code.claude.com/docs/en/best-practices) (modified 2026-12-10); [Extend Claude with skills](https://code.claude.com/docs/en/skills) (modified 2026-12-10); [Is Progressive Disclosure All You Need for Long-Context Agents?](https://arxiv.org/abs/2607.17598) (2026-07-20).

- Use `@` mentions for specific files or folders the task needs now; reserve baseline configuration files for instructions that apply to every session.
- Put repeated multi-step instructions in a skill instead of pasting them each time. Claude Code loads the body of a skill only when Claude uses it, and Claude can start a skill without you typing its command.
- Keep commands and skills version-controlled so the team shares one definition.
- Enforce path allowlists, file size limits, and credential scanning on whatever the injection mechanism can pull in.

## Trade-offs

* **Pros:** Delivers exactly the context the current step needs; keeps large files out of the baseline context; turns recurring instructions into reusable, reviewable commands.
* **Cons:** Prompt tokens grow with each injection, so over-mentioning bloats the session; commands and skills need maintenance as workflows change; injected content is an injection and exfiltration surface.

## References

- Claude Code docs: common workflows covering `@` file references, `@server:resource` MCP resource mentions, and slash-command usage: https://code.claude.com/docs/en/common-workflows
- Claude Code docs: Agent Skills (progressive-disclosure `SKILL.md` invoked with `/skill-name`): https://code.claude.com/docs/en/skills
- Boris Cherny on at-mentions and custom commands: [How to Use Claude Code Like the People Who Built It](https://every.to/podcast/transcript-how-to-use-claude-code-like-the-people-who-built-it) (secondary summary: [Mastering Claude Code](https://www.nibzard.com/claude-code))
- Aider: `/add`, `/drop` CLI commands with tree-sitter AST parsing — an independent implementation of file at-mention mechanics.
- Beurer-Kellner, M., et al. (2025). "Design Patterns for Securing LLM Agents against Prompt Injections." arXiv:2506.08837.
