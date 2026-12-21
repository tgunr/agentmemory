---
type: CommandRun
title: Inspected command dispatch and error handling in methods_tools.py
description: grep for _resolve_name/unknown command/not found plus lines 1000-1150
resource: agentmemory://observation/obs_mt4iaf1f_d245e06981a5
tags: ["command dispatch", "error handling", "TUI gateway", "slash commands", "commandrun"]
timestamp: 2026-08-22T15:01:21.695842+00:00
source: agentmemory
session_id: 20260822_095657_6e74af
importance: 4
confidence: 1
---
# Summary

The agent ran a terminal command to inspect tui_gateway/methods_tools.py for command dispatch and not-found error patterns. It confirmed that unknown commands produce error 4011 at line 446, _resolve_name is invoked at line 454, and missing profiles/servers produce error 4064 across multiple lines. The dispatch section around lines 1000-1150 handles /snapshot (blocked in TUI) and /compress (with compute-host fallback), relevant to understanding how slash commands are routed and errors are returned.

## Facts
- Line 446 returns error 4011 "unknown command: {name}"
- Line 454 calls _resolve_name(name)
- Lines 97, 1727, 1871, 1958, 2148, 2222, 2291, 2331 return error 4064 for missing process/profile/server
- Lines 1000-1150 show dispatch handling for /snapshot and /compress subcommands
- /snapshot restore is blocked in TUI because it changes config/state on disk
- /compress supports compute-host delegation via slash.compress route or local manual compression feedback

## Concepts
- command dispatch
- error handling
- TUI gateway
- slash commands

## Files
- `~/.hermes/hermes-agent/tui_gateway/methods_tools.py`

_Importance: 4 · Confidence: 1_
