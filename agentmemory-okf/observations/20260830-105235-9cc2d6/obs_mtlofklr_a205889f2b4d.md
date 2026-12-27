---
type: CommandRun
title: Inspect hermes chat CLI for oneshot/query and session resume options
description: Ran hermes chat --help and grepped for oneshot/query/resume/session targeting details
resource: agentmemory://observation/obs_mtlofklr_a205889f2b4d
tags: ["hermes CLI", "session resume", "oneshot mode", "--query-file stdin safety", "session targeting", "commandrun"]
timestamp: 2026-09-03T15:25:24.875430+00:00
source: agentmemory
session_id: 20260830_105235_9cc2d6
importance: 4
confidence: 1
---
# Summary

The agent ran a terminal command inspecting `hermes chat --help` to determine whether it can target the current session via resume or query options. The output documented session resume by ID/latest and by name, --create-if-missing for programmatic use, and oneshot/query-file semantics for non-interactive execution. This clarifies how to drive or continue a hermes session programmatically.

## Facts
- hermes chat supports -q/--query QUERY, --query-file PATH (read query from file; '-' reads stdin; nothing is shell-interpreted so quotes, $(...), and backticks are preserved verbatim; mutually exclusive with -q), --oneshot, --image IMAGE, -m/--model, -t/--toolsets, --reasoning, -s/--skills, --provider, -v, -Q, --resume/--resume SESSION_ID, --no-restore-cwd, --in DIR, --continue/-c [SESSION_NAME], --create-if-missing, --worktree, --accept-hooks, --checkpoints, --max-turns, --run-budget, --yolo, --pass-session-id, --ignore-user-config, --ignore-rules, --safe-mode, --source, --tui.
- --oneshot with -q/--query-file answers the query and exits (legacy single-query behavior) instead of seeding an interactive session; implied on non-TTY stdio and by -Q/--quiet.
- --resume/-r SESSION_ID resumes a previous session by ID (shown on exit) or 'latest' for the most recent session; --no-restore-cwd skips cd into a resumed session's recorded working directory.
- --continue/-c [SESSION_NAME] resumes a session by name or the most recent if no name given; --create-if-missing with -c/--create-if-missing creates a new session with that title if no session matches, instead of failing not-found, intended for programmatic callers wanting 'send to this named thread, making it if needed'.
- --in DIR changes into DIR before starting or resuming and scopes --resume latest / -c lookups to DIR's workspace.
- The command exited with code 0 and no error output.

## Concepts
- hermes CLI
- session resume
- oneshot mode
- --query-file stdin safety
- session targeting

_Importance: 4 · Confidence: 1_
