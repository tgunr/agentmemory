---
type: file_edit
title: Implement shell argument substitution for quick commands
description: Fixing shell placeholder expansion in gateway and TUI
resource: agentmemory://observation/obs_mt4i6w25_73fbc995bfda
tags: ["shell argument substitution", "shlex quoting", "command injection prevention", "shell placeholder expansion", "file_edit"]
timestamp: 2026-08-22T14:58:37.130265+00:00
source: agentmemory
session_id: 20260822_095657_6e74af
importance: 6
confidence: 1
---
# Summary

The user implemented a mechanism to allow quick commands to accept arguments via $1 and $@ placeholders. This prevents arguments from expanding to empty strings and ensures they are correctly escaped for shell execution.

## Facts
- Added logic to replace $1 and $@ placeholders with shell-quoted user arguments.
- Implemented specific replacement order to handle quoted forms (e.g., "$1" or '$1') before bare placeholders to avoid nested quote issues.
- Used shlex.quote() to ensure safe shell command construction.
- Changes applied to gateway/run.py and tui_gateway/methods_tools.py.

## Concepts
- shell argument substitution
- shlex quoting
- command injection prevention
- shell placeholder expansion

## Files
- `gateway/run.py`
- `tui_gateway/methods_tools.py`

_Importance: 6 · Confidence: 1_
