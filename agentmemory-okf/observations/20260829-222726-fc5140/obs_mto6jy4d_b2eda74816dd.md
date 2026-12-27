---
type: FileRead
title: Read methods_tools.py quick command substitution helper
description: Inspected lines 465-489 of tui_gateway/methods_tools.py
resource: agentmemory://observation/obs_mto6jy4d_b2eda74816dd
tags: ["quick commands", "shell escaping", "shlex", "TUI gateway", "fileread"]
timestamp: 2026-09-05T09:28:14.457026+00:00
source: agentmemory
session_id: 20260829_222726_fc5140
importance: 2
confidence: 1
---
# Summary

The read exposed the quick-command argument substitution helper and the start of quick-command dispatch. It confirms shell-safe expansion semantics for $1 and $@, including fallback handling for malformed quoting.

## Facts
- File path: /Users/davec/.hermes/hermes-agent/tui_gateway/methods_tools.py; read offset 465, limit 25; file has 1410 lines and 70343 bytes.
- _substitute_quick_command_args(cmd, arg) returns cmd unchanged when arg is empty.
- $1 is replaced with shlex.quote(arg); $@ is replaced with each whitespace-separated shlex.split word individually quoted and joined by spaces.
- If shlex.split raises ValueError, the implementation falls back to treating the whole arg as one word.
- _dispatch_quick begins by loading quick_commands[name] from _load_cfg(); output is truncated at the qc is None check.

## Concepts
- quick commands
- shell escaping
- shlex
- TUI gateway

## Files
- `/Users/davec/.hermes/hermes-agent/tui_gateway/methods_tools.py`

_Importance: 2 · Confidence: 1_
