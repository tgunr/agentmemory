---
type: FileRead
title: Read cli.py terminal config CWD resolution logic
description: Lines 640-669 of /Users/davec/.hermes/hermes-agent/cli.py
resource: agentmemory://observation/obs_ms682pvs_8649fe68e8be
tags: ["terminal config CWD resolution", "backend env_type mapping", "CLI/TUI configuration", "fileread"]
timestamp: 2026-07-29T15:11:16.358090+00:00
source: agentmemory
session_id: 20260729_083331_2ab38b
importance: 3
confidence: 1
---
# Summary

Read lines 640-669 of cli.py revealing terminal configuration and CWD resolution logic. The code maps "backend" to "env_type" with backend taking precedence, then resolves the working directory differently for local vs non-local backends. Local backends use an explicit cwd or fall back to os.getcwd() with os.chdir, while non-local backends strip placeholder cwd values. This is significant because gateway/run.py may lazily import cli.py, executing this CWD resolution.

## Facts
- File: /Users/davec/.hermes/hermes-agent/cli.py (17748 lines, 824412 bytes)
- "backend" key takes precedence over "env_type"; backend value is copied to env_type in terminal_config
- effective_backend defaults to "local" when env_type is absent
- Local backend: uses explicit terminal.cwd (os.path.expanduser applied) or falls back to os.getcwd(); calls os.chdir if directory exists, otherwise pops cwd
- Non-local backend: pops cwd if value is a placeholder (".", "auto", "cwd"); keeps explicit paths as-is
- gateway/run.py has its own config bridge and may lazily import cli.py, triggering this code

## Concepts
- terminal config CWD resolution
- backend env_type mapping
- CLI/TUI configuration

## Files
- `/Users/davec/.hermes/hermes-agent/cli.py`

_Importance: 3 · Confidence: 1_
