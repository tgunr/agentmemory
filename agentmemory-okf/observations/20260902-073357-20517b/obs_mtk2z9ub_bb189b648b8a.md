---
type: CommandRun
title: search_files for cwd/TERMINAL_CWD/launch in local.py
description: Searched Hermes environments directory for path-launch patterns
resource: agentmemory://observation/obs_mtk2z9ub_bb189b648b8a
tags: ["path resolution", "cwd handling", "terminal backend", "MSYS/Windows path translation", "commandrun"]
timestamp: 2026-09-02T12:37:06.319744+00:00
source: agentmemory
session_id: 20260902_073357_20517b
importance: 5
confidence: 1
---
# Summary

The search_files tool was used to locate cwd, TERMINAL_CWD, and launch references in the Hermes environments codebase. It surfaced local.py's terminal backend path-resolution logic, including Windows/MSYS/Cygwin/WSL path translation and anchoring of relative initial working directories from config.yaml. The result set was truncated (237 total matches), so additional matches may exist beyond the first 60.

## Facts
- Tool: search_files with pattern TERMINAL_CWD|cwd|launch, file_glob local.py, path /Users/davec/.hermes/hermes-agent/tools/environments
- Total matches: 237; results truncated after 60, offset hint suggests using offset=60 or narrower pattern
- Matched file: /Users/davec/.hermes/hermes-agent/tools/environments/local.py
- Functions found: _msys_to_windows_path (line 126), _resolve_local_initial_cwd (line 154), _windows_to_msys_path (line 194)
- _resolve_local_initial_cwd resolves TERMINAL_CWD from config.yaml to an absolute host path and anchors relative values to avoid nested cd failures
- Path translation handles MSYS (/c/Users/x), Cygwin (/cygdrive/c/...), WSL (/mnt/c/...), and Windows native (C:\Users\x) forms

## Concepts
- path resolution
- cwd handling
- terminal backend
- MSYS/Windows path translation

## Files
- `/Users/davec/.hermes/hermes-agent/tools/environments/local.py`

_Importance: 5 · Confidence: 1_
