---
type: Search
title: Locate session.close handler in TUI gateway
description: tui_gateway/methods_session.py around line 2177
resource: agentmemory://observation/obs_mvuh7q1n_9306a291fdfd
tags: ["session lifecycle", "RPC method handler", "TUI gateway", "search"]
timestamp: 2026-10-30T04:32:41.623758+00:00
source: agentmemory
session_id: 20261029_233055_974394
importance: 3
confidence: 1
---
# Summary

Explored the session.close RPC handler to understand teardown flow: it pops the session under a lock and tears it down with end_reason="tui_close", returning any buffered _end_msgs. Lock only covers ownership claim; finalization runs outside it.

## Facts
- `@method("session.close")` registered at line 2177 in tui_gateway/methods_session.py
- Handler acquires `_session_resume_lock`, then `_pop_session_by_id(params.get("session_id", ""))`
- Returns `{"closed": _teardown_popped_session(session, end_reason="tui_close"), "messages": list((session or {}).get("_end_msgs") or [])}`
- Adjacent methods: session.branch, session.branch_whole, delegation.status, delegation.pause, subagent.steer

## Concepts
- session lifecycle
- RPC method handler
- TUI gateway

## Files
- `tui_gateway/methods_session.py`

_Importance: 3 · Confidence: 1_
