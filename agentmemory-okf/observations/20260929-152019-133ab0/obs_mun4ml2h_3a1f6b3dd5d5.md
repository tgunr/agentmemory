---
type: FileRead
title: Read kanban dispatch log rotation and Hermes argv helpers
description: Read offset 2460 limit 200 of kanban_db_dispatch.py; output truncated near the end of _resolve_hermes_argv
resource: agentmemory://observation/obs_mun4ml2h_3a1f6b3dd5d5
tags: ["log rotation", "process argv resolution", "PATH lookup safety", "Windows batch shims", "Python module invocation", "Hermes CLI dispatch", "fileread"]
timestamp: 2026-09-29T20:26:14.438167+00:00
source: agentmemory
session_id: 20260929_152019_133ab0
importance: 2
confidence: 1
---
# Summary

The tool read exposed helper logic in kanban_db_dispatch.py for log rotation and safe resolution of the Hermes CLI argv used by dispatch. The logic tries to avoid unsafe current-directory execution and Windows batch-shim problems when spawning subprocesses. The returned content is truncated before the remainder of _resolve_hermes_argv.

## Facts
- Log rotation code renames existing logs to generation-based rotated paths and suppresses OSError during renames.
- The Hermes module argv is [sys.executable, -m, hermes_cli.main] because the console-script target is hermes_cli.main, not a top-level hermes package.
- _absolute_hermes_path expands tilde and converts relative paths to absolute filesystem paths.
- _looks_like_path treats tilde, absolute paths, a directory component, backslash, and a drive-letter prefix as explicit path values.
- _is_windows_batch_shim identifies .cmd and .bat files so they are not used as argv[0] on Windows.
- _path_search_names appends PATHEXT extensions on Windows and returns the command unchanged when not needed.
- _safe_which_no_cwd scans only nonempty PATH entries, skips empty and current-directory entries, and requires an existing executable file.
- _hermes_path_argv uses the module argv for Windows batch shims and an absolute path otherwise.
- _resolve_hermes_argv prefers HERMES_BIN, then the running interpreter module form, then PATH hermes only when hermes_cli is not importable, with the module argv intended to win over PATH.

## Concepts
- log rotation
- process argv resolution
- PATH lookup safety
- Windows batch shims
- Python module invocation
- Hermes CLI dispatch

## Files
- `/Users/davec/.hermes/hermes-agent/hermes_cli/kanban_db_dispatch.py`

_Importance: 2 · Confidence: 1_
