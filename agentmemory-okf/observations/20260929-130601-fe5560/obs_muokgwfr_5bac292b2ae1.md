---
type: FileRead
title: Read end of methods_prompt.py showing register function
description: Lines 1265-1274 of tui_gateway module
resource: agentmemory://observation/obs_muokgwfr_5bac292b2ae1
tags: ["Python module registration", "TUI gateway session management", "bind_module pattern", "fileread"]
timestamp: 2026-09-30T20:37:29.268815+00:00
source: agentmemory
session_id: 20260929_130601_fe5560
importance: 3
confidence: 1
---
# Summary

Read the final lines of methods_prompt.py, revealing the end of a session-lookup fallback and the module's register function. The register function publishes the module's helpers and handlers onto a server object, rebound to its globals, skipping private names. This is part of the TUI gateway's approval/respond session management.

## Facts
- File path: /Users/davec/.hermes/hermes-agent/tui_gateway/methods_prompt.py
- Read offset 1265, limit 20; total lines 1274, file size 66390 bytes
- Content shows fallback logic using _find_live_session_by_key(target) returning live[1]
- register(server) function binds module globals onto server via bind_module(globals(), server, skip=("_",))

## Concepts
- Python module registration
- TUI gateway session management
- bind_module pattern

## Files
- `/Users/davec/.hermes/hermes-agent/tui_gateway/methods_prompt.py`

_Importance: 3 · Confidence: 1_
