---
title: Fail-Loud Context Preflight
status: proposed
authors: ["kestrelq6nb (@kestrelq6nb)"]
based_on: ["Three silent failure patterns in coding-agent file reads"]
category: "Reliability & Eval"
source: "https://github.com/kestrelq6nb/agent-preflight"
tags: [preflight, context-files, fail-loud, validation, pre-commit, mcp, agents-md]
summary: "Validate readability, encoding, syntax, size, and local links of context files before an agent reads them, aborting on error instead of continuing with empty context"
signals: ["Coding agents read repo-local instruction, config, or documentation files before acting", "CI or hook pipelines feed generated or truncated files into an agent", "Context files mix YAML, JSON, TOML, Python, and Markdown links"]
anti_signals: ["Single throwaway file typed directly in a chat prompt", "Tasks where a best-effort partial read is acceptable", "Untrusted remote content that needs sandboxing rather than syntax validation"]
updated_at: "2026-12-25"
last_reviewed: "2026-12-25"
evidence_grade: "low"
---

## Problem

Coding agents routinely start a task by reading `AGENTS.md`, workflow YAML, JSON
configs, or generated docs. When one of those files is missing, truncated,
invalid UTF-8, or malformed, many readers degrade quietly: they return an empty
string, skip the invalid block, or paraphrase a broken structure. The agent then
plans and edits against an invented version of the repository's rules. The
failure is silent because no tool call explicitly said "this file is broken".

## Solution

Put a deterministic preflight gate between the file store and the agent's
context assembly. The gate checks each candidate file and returns a hard error
with the file path and reason; only a clean pass proceeds to reading.

- **Existence and readability:** missing or unreadable paths fail immediately.
- **Encoding and budget:** invalid UTF-8 or size above `max_bytes` fails loudly.
- **Structure by extension:** `.py` via `ast.parse`, `.json`/`.jsonl` via `json`,
  `.toml` via `tomllib`/`tomli`, `.yaml`/`.yml` via PyYAML.
- **Local link integrity:** for `.md`, relative Markdown links must resolve to
  existing files, so agents never follow dead references.
- **Multiple control points:** CLI (`preflight.py --check-links FILES`), git
  pre-commit hook on staged files, CI workflow, composite GitHub Action, and an
  MCP stdio tool (`preflight_files`) that lets the agent self-check.

```bash
python preflight.py --max-bytes 200000 --check-links AGENTS.md docs/*.md
```

```json
{"jsonrpc": "2.0", "id": 3, "method": "tools/call", "params": {
  "name": "preflight_files",
  "arguments": {"files": ["AGENTS.md", ".github/workflows/ci.yml"], "check_links": true}
}}
```

Exit code `0` means all files passed; `2` means one or more explicit error lines
were printed to stderr. MCP returns `{"ok": false, "errors": [...]}` with
`isError: true`. Either way the agent receives a concrete repair target instead
of silently empty context.

## How to use it

**Currency (December 2026):** On current frontier models, tool results that
return empty strings or partial parses are still easy to misread as "no rules
here"; the gate is cheap (milliseconds per file) and earns its cost whenever
agent behavior depends on repo-local files. Sources:
[agent-preflight](https://github.com/kestrelq6nb/agent-preflight) (2026-12-25);
[fail-loud patterns](https://github.com/kestrelq6nb/agent-preflight/blob/main/docs/fail-loud-patterns.md) (2026-12-25).

1. List the files your agent must read (instructions, workflows, schemas, docs).
2. Run the preflight CLI before context assembly, or install the git hook so
   broken files never reach a commit.
3. In CI, run the same check on pull requests and pass explicit paths rather
   than relying on a fresh checkout's empty git index.
4. For interactive agents, expose `preflight_files` over MCP stdio and call it
   at the start of file tasks.
5. On failure, repair the named file first; do not retry the agent step with a
   smaller file list.

## Trade-offs

- **Pros:** converts silent context loss into a reproducible error; shares one
  rule set across local hooks, CI, and agent tooling; zero runtime dependencies
  for the core checks.
- **Cons:** adds a gate before reading, which can block work on intentionally
  incomplete drafts; optional validators (PyYAML, `tomli`) need installing for
  full format coverage on older Python versions.

### Failure modes

- **Truncated file accepted as short file:** a size cap alone passes a half-written
  YAML. Guard with syntax parsing plus an explicit `max_bytes` budget.
- **Fresh CI checkout with empty git index:** `--staged` sees nothing. Guard by
  passing explicit paths or `--dir` in CI workflows.
- **Relative link false positives:** links inside fenced code blocks or external
  URLs are not local files. Guard by skipping fenced blocks and skipping
  `http://`, `https://`, `mailto:`, and anchor-only targets.
- **Hook bypass on direct writes:** a pre-commit hook only sees staged files;
  generated files written after staging bypass it. Guard by running the CLI in
  CI as well.

## References

- [agent-preflight implementation](https://github.com/kestrelq6nb/agent-preflight)
- [Reusable GitHub Action](https://github.com/kestrelq6nb/agent-preflight/blob/main/action.yml)
- [MCP stdio server setup](https://github.com/kestrelq6nb/agent-preflight/blob/main/docs/mcp-setup.md)
- [Fail-loud hook recipes](https://github.com/kestrelq6nb/agent-preflight/blob/main/docs/fail-loud-patterns.md)
