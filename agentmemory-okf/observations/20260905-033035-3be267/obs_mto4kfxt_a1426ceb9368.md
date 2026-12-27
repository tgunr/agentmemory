---
type: FileRead
title: Read command dispatch with unresolved merge conflict in methods_tools.py
description: /Users/davec/.hermes/hermes-agent/tui_gateway/methods_tools.py lines 840-889
resource: agentmemory://observation/obs_mto4kfxt_a1426ceb9368
tags: ["command dispatch handler", "Git merge conflict", "subprocess execution", "environment sanitization", "tui_gateway", "quick commands", "fileread"]
timestamp: 2026-09-05T08:32:38.317753+00:00
source: agentmemory
session_id: 20260905_033035_3be267
importance: 5
confidence: 1
---
# Summary

Read lines 840-889 of tui_gateway/methods_tools.py, revealing the command.dispatch handler that executes quick commands. The code contains an unresolved Git merge conflict marker (<<<<<< HEAD) and includes environment sanitization, subprocess execution with 120s timeout, and a note about absolute import of _substitute_quick_command_args due to global rebinding at install time. The read was truncated and continues at offset 890.

## Facts
- File path: /Users/davec/.hermes/hermes-agent/tui_gateway/methods_tools.py
- Read lines 840-889 of 2152 total lines; file size 101523 bytes; truncated, continuation at offset 890
- _SLASH_BUILTINS maps slash commands like queue, learn, plan, moa, focus, retry, steer, goal, loop, undo, snapshot, compress to handler functions
- @method("command.dispatch") handler resolves command name, looks up quick_commands config, and executes exec-type quick commands via subprocess.run
- Unresolved Git merge conflict marker <<<<<< HEAD present at line 853 within the dispatch handler
- Quick command execution sanitizes environment via build_subprocess_env() to prevent credential leakage, uses UTF-8 lossy decode (errors="replace"), 120s timeout, stdin=DEVNULL, and windows_hide_flags()
- Comment notes handler is rebound onto server.py globals at install time, so module-local _substitute_quick_command_args must be imported absolutely from tui_gateway.methods_tools to avoid NameError
- Previous 30s subprocess timeout caused bare "internal error" on desktop for slow children like cold local model load (#53137)

## Concepts
- command dispatch handler
- Git merge conflict
- subprocess execution
- environment sanitization
- tui_gateway
- quick commands

## Files
- `/Users/davec/.hermes/hermes-agent/tui_gateway/methods_tools.py`

_Importance: 5 · Confidence: 1_
