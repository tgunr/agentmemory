---
type: FileRead
title: Read kanban_db_dispatch.py utility functions
description: Inspecting command resolution and path handling logic
resource: agentmemory://observation/obs_mun5aqm4_e3dd87de4f18
tags: ["command resolution", "path sanitization", "Windows batch shims", "sys.executable -m pattern", "PATH environment variable", "fileread"]
timestamp: 2026-09-29T20:45:01.368777+00:00
source: agentmemory
session_id: 20260929_152019_133ab0
importance: 5
confidence: 1
---
# Summary

The user is examining the utility functions in the kanban_db_dispatch.py file, specifically focusing on how the CLI resolves executable paths and handles cross-platform (Windows vs POSIX) command invocation. This is critical for ensuring the dispatcher executes the correct Hermes instance reliably.

## Facts
- Contains path resolution logic for the Hermes CLI (`_absolute_hermes_path`, `_looks_like_path`).
- Implements a safe `_safe_which_no_cwd` to avoid Windows `shutil.which` security issues where the current directory is searched before PATH.
- Handles Windows-specific batch shim detection (`_is_windows_batch_shim`) to prevent argument corruption by falling back to module invocation (`sys.executable -m hermes_cli.main`).
- `_resolve_hermes_argv` prioritizes module invocation over PATH search to ensure consistency across different environments (cron, systemd, etc.).

## Concepts
- command resolution
- path sanitization
- Windows batch shims
- sys.executable -m pattern
- PATH environment variable

## Files
- `/Users/davec/.hermes/hermes-agent/hermes_cli/kanban_db_dispatch.py`

_Importance: 5 · Confidence: 1_
