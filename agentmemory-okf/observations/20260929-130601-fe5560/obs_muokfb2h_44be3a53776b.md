---
type: CommandRun
title: Located _session_turn_admission in session_lifecycle.py
description: Grep of tui_gateway package revealed admission logic at line 16
resource: agentmemory://observation/obs_muokfb2h_44be3a53776b
tags: ["session lifecycle management", "concurrency admission control", "Python context manager", "history lock", "backend retirement", "commandrun"]
timestamp: 2026-09-30T20:36:14.918523+00:00
source: agentmemory
session_id: 20260929_130601_fe5560
importance: 5
confidence: 1
---
# Summary

Executed a grep to locate the definition of _session_turn_admission within the Hermes agent TUI gateway. The function implements process admission gated on both retirement.work() and the session history_lock, suggesting coordinated session lifecycle and concurrency control. A nearby _start_session_work function shows the complementary acquire/release pattern for worker threads.

## Facts
- Function _session_turn_admission(session: dict) defined at /Users/davec/.hermes/hermes-agent/tui_gateway/session_lifecycle.py line 16
- It is a context manager using `with retirement.work() as admitted, session["history_lock"]: yield admitted`
- Imports hermes_cli.backend_retirement.retirement lazily inside the function
- Related function _start_session_work at line 24 uses retirement.acquire()/retirement.release() around a spawned context thread

## Concepts
- session lifecycle management
- concurrency admission control
- Python context manager
- history lock
- backend retirement

## Files
- `/Users/davec/.hermes/hermes-agent/tui_gateway/session_lifecycle.py`

_Importance: 5 · Confidence: 1_
