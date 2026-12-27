---
type: discovery
title: _sess_nowait found in server.py; _lock_in_submit_turn not found
description: Explored hermes-agent TUI gateway codebase for session handling and turn lock interception points
resource: agentmemory://observation/obs_mun3zx8i_8fab07bdebad
tags: ["session management", "RPC error handling", "TUI gateway", "session-scoped RPC rejection", "discovery"]
timestamp: 2026-09-29T20:08:37.119136+00:00
source: agentmemory
session_id: 20260929_130601_fe5560
importance: 5
confidence: 1
---
# Summary

Searched for _sess_nowait signature and _lock_in_submit_turn interception point in the hermes-agent TUI gateway. _sess_nowait was found at line 1167 in server.py and handles session-scoped RPC with 4001 rejection and logging for missing sessions. _lock_in_submit_turn was not found in prompt_turn.py, suggesting the function may not exist under that name or location.

## Facts
- _sess_nowait defined at line 1167 of /Users/davec/.hermes/hermes-agent/tui_gateway/server.py
- _sess_nowait takes (params, rid), retrieves session via _sessions.get(sid), returns 4001 "session not found" error when session missing
- _sess_nowait logs warning for stale/reaped runtime IDs so "message vanished" is diagnosable as "request arrived and was rejected"
- grep for _lock_in_submit_turn in /Users/davec/.hermes/hermes-agent/tui_gateway/prompt_turn.py returned no results
- Codebase root: /Users/davec/.hermes/hermes-agent/

## Concepts
- session management
- RPC error handling
- TUI gateway
- session-scoped RPC rejection

## Files
- `/Users/davec/.hermes/hermes-agent/tui_gateway/server.py`
- `/Users/davec/.hermes/hermes-agent/tui_gateway/prompt_turn.py`

_Importance: 5 · Confidence: 1_
