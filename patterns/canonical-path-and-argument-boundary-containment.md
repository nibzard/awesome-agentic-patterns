---
title: Canonical Path and Argument Boundary Containment
status: emerging
authors: ["Oscar Chambers (@Oskii)"]
based_on: ["Google ADK (google/adk-python)", "Unicity AOS (unicity-aos/aos-ce)", "Baseten Truss (basetenlabs/truss)", "Hackerbane Security Research"]
category: "Security & Safety"
source: "https://github.com/google/adk-python/pull/7034"
tags: [security, filesystem, subprocess, mcp, path-traversal, symlink, argv]
summary: "Enforces canonical realpath/O_NOFOLLOW file containment and argv-array option termination inside tool executors so authorized agent calls cannot escape workspace boundaries"
signals: ["Agent tools read, write, or delete files inside a workspace or project directory", "Tools invoke local CLIs such as git, ripgrep, or curl with model-supplied parameters", "Authorization checks approve tool names but do not constrain low-level OS argument parsing"]
anti_signals: ["Tools run inside ephemeral single-use microVMs with no sensitive host mounts or secrets", "All tool inputs are drawn exclusively from fixed server-side enums with zero free-form strings"]
updated_at: "2026-12-29"
last_reviewed: "2026-12-29"
evidence_grade: "high"
evidence_snapshot: "Corroborated across four merged upstream fixes in Google ADK, Unicity AOS, Baseten Truss, and AWS Labs CLI Agent Orchestrator; OS-specific edge cases (Windows path separators and non-POSIX filesystems) require dedicated regression tests."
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

Enforce two deterministic OS-boundary invariants directly inside every file and subprocess tool handler, independent of upstream prompt rules or policy gates:

1. **Canonical, symlink-safe file containment:** Resolve the workspace root and target path via canonical realpath, confirm containment via path-segment ancestry (not raw string prefix), and open leaf handles with `O_NOFOLLOW` or `openat` directory file descriptors to close TOCTOU symlink races.
2. **Shell-free argv execution with `--` termination:** Invoke subprocesses directly with an explicit argument array (`shell=False`), reject control characters where inappropriate, and place `--` before every positional argument derived from model or external input.

```python
import os
import subprocess
from pathlib import Path

def safe_read_bytes(workspace: Path, rel_path: str) -> bytes:
    root = workspace.resolve(strict=True)
    target = (root / rel_path).resolve(strict=True)
    if not target.is_relative_to(root):
        raise ValueError("Path escapes workspace root")
    flags = os.O_RDONLY | getattr(os, "O_NOFOLLOW", 0)
    fd = os.open(target, flags)
    try:
        with os.fdopen(fd, "rb") as fh:
            return fh.read()
    except Exception:
        os.close(fd)
        raise

def safe_git_diff(workspace: Path, file_arg: str) -> str:
    # "--" ensures values starting with "-" are treated strictly as paths
    proc = subprocess.run(
        ["git", "-C", str(workspace.resolve(strict=True)), "diff", "--", file_arg],
        check=True,
        capture_output=True,
        text=True,
    )
    return proc.stdout
```

```mermaid
flowchart LR
    A[Model Tool Call] --> B[Policy / Permission Gate]
    B --> C{Filesystem or Subprocess?}
    C -->|Filesystem| D["resolve() + is_relative_to(root)"]
    D --> E["open(..., O_NOFOLLOW)"]
    C -->|Subprocess| F["argv list (shell=False) + '--' separator"]
    E --> G[Bounded Execution]
    F --> G
```

## Evidence

- **Evidence Grade:** `high`
- **Most Valuable Findings:** Real-world agent frameworks and build pipelines repeatedly failed on these exact boundaries when authorization relied on string checks or shell templates, including path traversal in Google ADK web test endpoints (`google/adk-python#7034`), TOCTOU symlink swaps and multi-line shell bypasses in Unicity AOS (`unicity-aos/aos-ce#255`, `#256`), and Dockerfile `curl` argument breakout in Baseten Truss (`basetenlabs/truss#2616`).
- **Unverified / Unclear:** `O_NOFOLLOW` prevents following a symlink at the final path component, while intermediate directory races on shared multi-tenant hosts still require `openat2(..., RESOLVE_BENEATH)` on Linux or container mount namespaces.

## How to use it

1. **Centralize tool primitives:** Wrap filesystem access and subprocess execution in one shared runtime helper module and forbid raw `open()`, `os.system()`, and `subprocess(..., shell=True)` inside individual tool handlers via lint rules.
2. **Validate at the boundary, not in prompts:** Treat every tool argument from the model, fetched web content, or repository metadata as untrusted input even inside local developer agents.
3. **Add negative regression tests:** For every filesystem and CLI tool, include CI unit tests passing `../outside`, a symlink pointing outside the root, a leading-dash argument (`--help`, `-c`), and quote/newline payloads.
4. **Combine with isolation:** Pair boundary containment with container or microVM sandboxing when agents execute arbitrary user-generated code.

## Trade-offs

- **Pros:**
  - Deterministic OS-enforced containment that does not depend on model compliance.
  - Negligible latency overhead compared to spinning up new sandboxes per tool call.
  - Prevents an entire class of authorized-tool escapes across MCP servers and coding agents.
- **Cons:**
  - Legitimate symlinks pointing outside the workspace (such as shared monorepo caches) are rejected unless explicitly allowlisted.
  - Requires per-CLI knowledge of flag parsing rules because some older binaries do not support `--` consistently.

### Failure modes

- **Check-then-open symlink race (TOCTOU):** *Symptom:* A file passes `resolve()` + `is_relative_to()` but writes outside the workspace. *Cause:* Another process swaps a regular path for a symlink between validation and `open()`. *Guard:* Open parent directories safely and use `O_NOFOLLOW` or Linux `openat2` with `RESOLVE_BENEATH` rather than relying on path strings alone.
- **String-prefix collision:** *Symptom:* A path like `/srv/work-admin/key` passes a containment check for `/srv/work`. *Cause:* Comparing raw strings via `startswith(str(root))` without a path separator boundary. *Guard:* Use structured path APIs (`Path.is_relative_to` in Python, `Path::starts_with` on canonical paths in Rust).
- **Subprocess flag smuggling without shell:** *Symptom:* A command run with `shell=False` still executes arbitrary behavior (for example `git fetch --upload-pack=...`). *Cause:* Omitting `--` before untrusted positional arguments. *Guard:* Insert `--` before positional operands and validate identifiers against strict allowlists when the target CLI lacks `--`.

## References

- [Google ADK PR #7034: Path traversal fix in web server test endpoints](https://github.com/google/adk-python/pull/7034) (merged upstream fix)
- [Unicity AOS PR #255: Symlink TOCTOU hardening on channel updates](https://github.com/unicity-aos/aos-ce/pull/255) and [PR #256: Multi-line shell check fix](https://github.com/unicity-aos/aos-ce/pull/256)
- [Baseten Truss PR #2616: Shell-safe quoting for external_data Dockerfile commands](https://github.com/basetenlabs/truss/pull/2616)
- [Linux openat2(2) and RESOLVE_BENEATH manual](https://man7.org/linux/man-pages/man2/openat2.2.html)
- [OWASP Top 10 for Agentic Applications](https://genai.owasp.org/resource/owasp-top-10-for-agentic-applications-for-2026/)
- [MCP Server Security Checklist (Hackerbane)](https://hackerbane.com/research/mcp-server-security-checklist) - contributor-affiliated technical checklist documenting Python patterns for canonical symlink containment, `--` argument termination, Host/Origin checks, and DNS-pinned SSRF
