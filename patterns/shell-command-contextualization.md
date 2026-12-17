---
title: Shell Command Contextualization
status: production
authors: ["Nikola Balic (@nibzard)"]
based_on: ["Boris Cherny (via Claude Code)"]
category: UX & Collaboration
source: "https://code.claude.com/docs/en/interactive-mode"
tags: [shell integration, context management, local execution, bash, cli, interactive tools]
summary: "Lets the user run a shell command with a prefix such as ! and injects the command and its full output into the agent's context"
signals: ["Agent works in a local development environment", "Users paste command output into prompts by hand", "Agent needs linter, git, or file listing output to reason"]
anti_signals: ["Agent has no local shell access", "Commands produce large output that inflates token costs"]
related: ["dynamic-context-injection", "intelligent-bash-tool-execution", "context-budget-as-a-governed-resource"]
updated_at: "2026-12-16"
last_reviewed: "2026-12-11"
review_verdict: "changed"
---

## Problem

When an AI agent interacts with a local development environment, it often needs to execute shell commands (for example, run linters, check git status, list files) and then use the output of these commands as context for its subsequent reasoning or actions. Manually copying and pasting command output into the prompt is tedious and error-prone.

## Solution

Provide a dedicated mechanism within the agent's interface (for example, a special prefix like `!` or a specific command mode) that allows the user to directly issue a shell command to be executed in the local environment. Crucially, both the command itself and its full output (stdout and stderr) are automatically captured and injected into the agent's current conversational or working context.

The `!` prefix syntax originates from IPython (2001). Claude Code documents it as shell mode. The Gemini CLI (command-line interface) documents the same prefix, and the page of the Cursor CLI shows `! shell`. The examples below list the mechanism of Claude Code and those of other platforms.

This ensures that the agent is immediately aware of the command that was run and its results, allowing it to incorporate this information into its ongoing tasks without requiring manual data transfer by the user.

## Example (shell integration flow)

```mermaid
sequenceDiagram
    participant User
    participant Interface
    participant Shell
    participant Agent

    User->>Interface: !ls -la
    Interface->>Shell: Execute: ls -la
    Shell-->>Interface: Command output
    Interface->>Agent: Inject command + output
    Agent->>Agent: Process context
    Agent-->>User: Response with shell context
```

## Example

-   Claude Code: typing `!ls -la` in interactive mode executes `ls -la` locally, and the command plus its output enter the conversation context (officially documented as shell mode).
-   Cursor: the page of the Cursor CLI says "Cursor is now Grok Build". The CLI has a Shell Mode, and the page shows `! shell`. The documentation of Grok Build says: "Grok Build runs shell commands directly in your terminal."
-   Continue.dev: the assistant reads from the IDE's integrated terminal on demand, a different injection path again.
-   OpenAI Code Interpreter: executes Python in a sandboxed cell and returns the output - same user-visible effect (command plus output become context), different mechanism.

## How to use it

**Currency (December 2026):** The docs of Claude Code still document shell mode: a command with the prefix `!` runs locally, and the command and its output enter the conversation context. The command needs no approval from Claude and runs outside the sandbox, except in a session of strict sandbox mode. Claude responds to the output automatically; set `respondToBashCommands` to `false` to add the output without a response. Gemini CLI documents the same prefix, so the prefix is not limited to Claude Code. The page of Gemini CLI shows this banner: "Unpaid tier and Google One users: Gemini CLI was replaced by Antigravity CLI on June 18th, 2026." Sources: [Interactive mode](https://code.claude.com/docs/en/interactive-mode) (modified 2026-12-09); [CLI commands](https://geminicli.com/docs/reference/commands) (date not shown).

- Use this when agent success depends on reliable tool invocation and environment setup.
- In the shell mode of Claude Code, the command needs no approval from Claude. The command runs outside the sandbox, except in a session of strict sandbox mode. Claude responds to the output automatically, and the response costs the same as a normal prompt. Set `respondToBashCommands` to `false` in `settings.json` to add the output without a response.
- Implement PTY-aware execution with graceful fallback for non-interactive commands.
- Validate commands before execution (allowlist-based, dangerous pattern detection).
- Capture full output (stdout, stderr, exit codes) for complete context.
- Add observability around tool latency, failures, and fallback paths.

## Trade-offs

* **Pros:** Eliminates manual copy-paste workflow; enables direct context injection; a documented first-party implementation (Claude Code shell mode) with a long IPython lineage; related tool-use foundations (ToolFormer, ReAct).
* **Cons:** Introduces integration coupling and environment-specific upkeep; requires security considerations (validation, sandboxing); output size can impact token costs.

## References

-   [Claude Code interactive mode](https://code.claude.com/docs/en/interactive-mode) - official documentation of the `!` shell mode: run a command, add it and its output to the session (primary source)
-   Based on the `!` (Exclamation mark) keybinding for Bash mode in "Mastering Claude Code: Boris Cherny's Guide & Cheatsheet," section V (author's supplementary writeup, May 2025: https://www.nibzard.com/claude-code)
-   Schick, T., et al. (2023). [ToolFormer: Language Models Can Teach Themselves to Use Tools](https://arxiv.org/abs/2302.04761). ICLR 2024.
-   Yao, S., et al. (2022). [ReAct: Synergizing Reasoning and Acting in Language Models](https://arxiv.org/abs/2210.03629). ICLR 2023.
-   [IPython Documentation](https://ipython.org/) - Origin of `!` shell escape syntax (2001)
