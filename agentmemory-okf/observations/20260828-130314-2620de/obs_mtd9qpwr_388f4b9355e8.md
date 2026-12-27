---
type: FileRead
title: Read methods_tools.py lines 10-49
description: tui_gateway command argument substitution and battery status method
resource: agentmemory://observation/obs_mtd9qpwr_388f4b9355e8
tags: ["shell argument substitution", "shlex.quote", "battery status monitoring", "TUI status bar", "fileread"]
timestamp: 2026-08-28T18:12:01.321068+00:00
source: agentmemory
session_id: 20260828_130314_2620de
importance: 4
confidence: 1
---
# Summary

Read the top portion of methods_tools.py, revealing a shell argument substitution helper and the system.battery TUI method. The helper safely replaces $1/$@ placeholders in configured commands with shell-quoted arguments, handling both quoted and bare forms. The battery method polls host battery status for the status bar, gracefully degrading when no battery is present.

## Facts
- File path: /Users/davec/.hermes/hermes-agent/tui_gateway/methods_tools.py
- File size: 102,364 bytes; 2,637 total lines; read offset 10, limit 40 (showing lines 10-49)
- Function _substitute_quick_command_args(cmd, arg) replaces $1/$@ with shlex.quote() output
- Handles quoted forms ("$1", '$1') before falling back to bare $1/$@
- $1 substitutes whole arg as one argument; $@ substitutes each word as its own argument
- @method("system.battery") reads host battery status via agent.battery.read_battery()
- Battery method returns _ok() payload; available: false means no battery or read failed
- TUI only polls battery while the battery indicator is enabled

## Concepts
- shell argument substitution
- shlex.quote
- battery status monitoring
- TUI status bar

## Files
- `/Users/davec/.hermes/hermes-agent/tui_gateway/methods_tools.py`

_Importance: 4 · Confidence: 1_
