---
type: FileRead
title: Read Hermes argv resolution helpers in kanban_db_dispatch.py
description: Lines 2460-2541 of /Users/davec/.hermes/hermes-agent/hermes_cli/kanban_db_dispatch.py
resource: agentmemory://observation/obs_mun4rqf1_7365aba06bda
tags: ["CLI dispatch", "PATH resolution", "Windows batch shim handling", "log rotation", "fileread"]
timestamp: 2026-09-29T20:30:14.648726+00:00
source: agentmemory
session_id: 20260929_152019_133ab0
importance: 5
confidence: 1
---
# Summary

The inspected section contains dispatcher helper functions for safely resolving the Hermes executable and rotating logs. It emphasizes avoiding current-directory PATH searches and preventing Windows batch shims from receiving task-derived argv values. The file content was truncated during _resolve_hermes_argv, so later implementation details were not shown.

## Facts
- Log rotation code renames existing rotated logs and swallows OSError.
- _module_hermes_argv returns [sys.executable, "-m", "hermes_cli.main"].
- _absolute_hermes_path expands ~ and converts relative paths to absolute.
- _looks_like_path identifies explicit paths, including Windows drive letters and backslashes.
- _is_windows_batch_shim recognizes .cmd and .bat paths.
- _path_search_names applies PATHEXT only on Windows for unqualified commands.
- _safe_which_no_cwd resolves bare commands from PATH while skipping empty and "." entries.
- _hermes_path_argv uses module form for Windows batch shims and absolute path otherwise.
- _resolve_hermes_argv documents precedence: HERMES_BIN, module invocation, then safe PATH lookup only when hermes_cli is not importable.

## Concepts
- CLI dispatch
- PATH resolution
- Windows batch shim handling
- log rotation

## Files
- `/Users/davec/.hermes/hermes-agent/hermes_cli/kanban_db_dispatch.py`

_Importance: 5 · Confidence: 1_
