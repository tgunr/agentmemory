---
type: file_edit
title: Removed _BANG_EXEC_TIMEOUT constant from methods_prompt.py
description: patch tool deleted a module-level timeout constant and its comment
resource: agentmemory://observation/obs_muol44ya_e8816c1e4cb3
tags: ["dead code removal", "Python module constant cleanup", "file_edit"]
timestamp: 2026-09-30T20:55:33.391872+00:00
source: agentmemory
session_id: 20260929_130601_fe5560
importance: 4
confidence: 1
---
# Summary

A patch edit removed the `_BANG_EXEC_TIMEOUT = 120` constant and its associated comment from `tui_gateway/methods_prompt.py`, likely as dead-code cleanup since the value matched an external default. The edit succeeded and lint passed, but a warning indicates the file was externally modified since it was last read, so it should be re-read before further writes.

## Facts
- Removed `_BANG_EXEC_TIMEOUT = 120  # matches hermes_cli.bang_shell.DEFAULT_TIMEOUT` from /Users/davec/.hermes/hermes-agent/tui_gateway/methods_prompt.py
- Edit succeeded; lint status ok
- Warning: file was modified on disk since last read; re-read before writing
- Only blank lines remain between the comment block and `def _bang_command(text) -> str | None:`

## Concepts
- dead code removal
- Python module constant cleanup

## Files
- `/Users/davec/.hermes/hermes-agent/tui_gateway/methods_prompt.py`

_Importance: 4 · Confidence: 1_
