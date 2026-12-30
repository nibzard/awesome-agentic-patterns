---
title: Canonical Path and Argument Boundary Containment
status: emerging
authors: ["Oscar Chambers (@Oskii)"]
based_on: ["Google ADK (google/adk-python)", "Unicity AOS (unicity-aos/aos-ce)", "Baseten Truss (basetenlabs/truss)", "Hackerbane Security Research"]
category: "Security & Safety"
source: "https://github.com/google/adk-python/commit/4c2bafb7ed197046e44a2fa3a57f636c4f79054b"
tags: [security, filesystem, subprocess, mcp, path-traversal, symlink, argv]
summary: "Opens files relative to trusted directory handles and passes model-supplied paths as literal operands to command-line tools."
signals: ["Agent tools read, write, or delete files inside a workspace or project directory", "Tools invoke local CLIs such as git, ripgrep, or curl with model-supplied parameters", "Authorization checks approve tool names but do not constrain low-level OS argument parsing"]
anti_signals: ["Tools run inside ephemeral single-use microVMs with no sensitive host mounts or secrets", "All tool inputs are drawn exclusively from fixed server-side enums with zero free-form strings"]
updated_at: "2026-12-30"
last_reviewed: "2026-12-29"
evidence_grade: "high"
evidence_snapshot: "Four upstream fixes across Google ADK, Unicity AOS and Baseten Truss illustrate path and argument handling risks. The example assumes Linux and a trusted workspace root."
complexity: "low"
effort: "days"
impact: "high"
related: ["sandboxed-tool-authorization", "policy-gated-tool-proxy", "hook-based-safety-guard-rails"]
domains: ["coding", "ops", "research"]
---

## Problem

Approval prompts and policy proxies typically decide whether an agent is allowed to call a tool (such as `read_file`, `git_fetch`, or `save_artifact`), not how the tool runtime translates model-supplied strings into OS syscalls. Even when a tool call is explicitly authorized, three boundary bugs recur in production agent frameworks and MCP servers:

1. **String-prefix path checks:** Validating `path.startswith(workspace_dir)` fails on `..` traversal segments, sibling prefix collisions (`/repo` matching `/repo-secrets`), or symlinks swapped between check and open (TOCTOU).
2. **Option injection in subprocesses:** Passing model-supplied filenames, branch names, or refs to CLI binaries without an explicit `--` end-of-options separator lets values such as `--upload-pack=...` or `-o` act as command flags.
3. **Shell and template interpolation:** Rendering model or config strings into `sh -c` or build templates lets quotes, newlines, or metacharacters break out of the intended argument.

## Solution

Apply the policy inside the tool executor. An approved call still needs input checks when the runtime opens a file or constructs a command.

1. **File access.** Start with a trusted workspace directory. Reject absolute paths and parent components. Open each component relative to the previous directory handle with `O_NOFOLLOW`. Applying that flag only to the leaf leaves the parent directories unprotected.
2. **Command arguments.** Fix the command and options in code. Pass operands in an argument array. For Git, `--` ends option parsing and `--literal-pathspecs` disables wildcard and pathspec interpretation. Check the target program's own argument rules.

The Linux example assumes a trusted Git checkout, its configuration and environment, and a workspace without hostile mounts, device nodes or hard links. It rejects all symlinks during reads. Use a sandbox for untrusted repositories and apply separate resource limits to command output.

```python
import os
import stat
import subprocess
from contextlib import ExitStack
from pathlib import Path

def components(path: str) -> list[str]:
    parts = path.split("/")
    if any(part in ("", ".", "..") for part in parts) or "\x00" in path:
        raise ValueError("Expected a relative file path")
    return parts

def safe_read_bytes(workspace: Path, rel_path: str) -> bytes:
    parts = components(rel_path)
    directory = os.O_RDONLY | os.O_DIRECTORY | os.O_NOFOLLOW
    with ExitStack() as handles:
        parent = os.open(workspace, directory)
        handles.callback(os.close, parent)
        for part in parts[:-1]:
            parent = os.open(part, directory, dir_fd=parent)
            handles.callback(os.close, parent)
        flags = os.O_RDONLY | os.O_NOFOLLOW | os.O_NONBLOCK
        fd = os.open(parts[-1], flags, dir_fd=parent)
        handles.callback(os.close, fd)
        if not stat.S_ISREG(os.fstat(fd).st_mode):
            raise ValueError("Expected a regular file")
        with os.fdopen(fd, "rb", closefd=False) as stream:
            return stream.read()

def safe_git_diff(workspace: Path, file_arg: str) -> str:
    components(file_arg)
    return subprocess.run(
        ["git", "--literal-pathspecs", "diff", "--no-ext-diff",
         "--no-textconv", "--", file_arg],
        cwd=workspace, check=True, capture_output=True, text=True,
    ).stdout
```

```mermaid
flowchart LR
    A[Authorized tool call] --> B[Check relative path components]
    B --> C{Operation}
    C -->|Read| D[Open each component relative to its parent]
    D --> E[Read a regular file]
    C -->|Git diff| F[Pass a literal path after the option separator]
```

## Evidence

- **Evidence Grade:** `high`
- **Most Valuable Findings:** Google ADK centralized path checks for test endpoints. Unicity AOS fixed symlink handling and multiline command checks. Baseten Truss fixed quoting in generated Dockerfile commands. These changes illustrate different parts of the pattern.
- **Unverified / Unclear:** The example does not cover Windows reparse points, concurrent directory moves or mount changes. Depending on your threat model, use Linux `openat2` with resolution restrictions or isolate the filesystem.

## How to use it

1. **Centralize tool primitives:** Wrap filesystem access and subprocess execution in one shared runtime helper module and forbid raw `open()`, `os.system()`, and `subprocess(..., shell=True)` inside individual tool handlers via lint rules.
2. **Validate at the boundary:** Treat every tool argument from the model, fetched web content, or repository metadata as untrusted input even inside local developer agents.
3. **Add negative regression tests:** For every filesystem and CLI tool, include CI unit tests passing `../outside`, a symlink pointing outside the root, a leading-dash argument (`--help`, `-c`), and quote/newline payloads.
4. **Combine with isolation:** Pair boundary containment with container or microVM sandboxing when agents execute arbitrary user-generated code.

## Trade-offs

- **Pros:**
  - A symlink in any path component causes the read to fail.
  - A filename can start with a dash or contain a wildcard without changing the Git invocation.
- **Cons:**
  - The read helper rejects legitimate symlinks too and holds a descriptor per directory until it returns.
  - Each command needs its own operand rules. Git can still select a directory subtree, so enforce a separate allowlist if only specific files are authorized.

### Failure modes

- **Check-then-open race.** Resolving a path and opening it in separate steps lets another process substitute a symlink. Keep directory handles open and reject symlinks during each lookup.
- **String-prefix collision.** A sibling such as `/srv/work-admin` shares a prefix with `/srv/work`. Treat paths as components and perform lookups relative to the workspace.
- **Argument interpretation.** A shell-free call can still interpret flags or patterns. Use the program's documented option separator and literal mode, or restrict input to an allowlist.

## References

- [Google ADK test endpoint fix](https://github.com/google/adk-python/commit/4c2bafb7ed197046e44a2fa3a57f636c4f79054b) shipped in v2.10.0. [The maintainer confirmed](https://github.com/google/adk-python/pull/7034#issuecomment-6751346891) that this superseded PR #7034.
- [Unicity AOS PR #255: Symlink TOCTOU hardening on channel updates](https://github.com/unicity-aos/aos-ce/pull/255) and [PR #256: Multi-line shell check fix](https://github.com/unicity-aos/aos-ce/pull/256)
- [Baseten Truss PR #2616: Shell-safe quoting for external_data Dockerfile commands](https://github.com/basetenlabs/truss/pull/2616)
- [Linux openat2(2) and RESOLVE_BENEATH manual](https://man7.org/linux/man-pages/man2/openat2.2.html)
- [Git literal pathspecs](https://git-scm.com/docs/git#Documentation/git.txt---literal-pathspecs) and [Linux open flags](https://man7.org/linux/man-pages/man2/open.2.html)
- [MCP Server Security Checklist (Hackerbane)](https://hackerbane.com/research/mcp-server-security-checklist) - contributor-affiliated checklist covering filesystem access, subprocess arguments and outbound requests.
