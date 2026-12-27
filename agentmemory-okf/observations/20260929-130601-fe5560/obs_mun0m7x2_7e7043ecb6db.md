---
type: CommandRun
title: Grep search for persist and emit functions in tui_gateway
description: Searched methods_prompt.py and session_notifications.py for function definitions and _emit usage
resource: agentmemory://observation/obs_mun0m7x2_7e7043ecb6db
tags: ["grep code search", "session persistence functions", "_emit notification pattern", "Python function definitions", "commandrun"]
timestamp: 2026-09-29T18:33:58.932306+00:00
source: agentmemory
session_id: 20260929_130601_fe5560
importance: 4
confidence: 1
---
# Summary

Ran grep commands to locate persist and emit function definitions in the tui_gateway module. Found _persist_session_row_for_submit at line 447 but did not find _persist_submit_user_row, _sess_nowait, _ok, or _err. Identified multiple _emit call sites across methods_prompt.py at lines 508, 515, 992, 1174, and 1176. This helps map the session persistence and notification emission patterns in the codebase.

## Facts
- _persist_session_row_for_submit defined at line 447 of methods_prompt.py
- _persist_submit_user_row, _sess_nowait, _ok, _err function definitions not found in methods_prompt.py
- _emit called at lines 508, 515, 992, 1174, 1176 in methods_prompt.py
- _emit_terminal_turn_error called at line 502 in methods_prompt.py
- _voice_emit called at line 185 in methods_prompt.py
- Imports in methods_prompt.py include contextlib (line 7) and HandlerRegistry/bind_module from .method_ctx (line 9)
- SyntaxWarning about invalid escape sequence \| in grep regex patterns

## Concepts
- grep code search
- session persistence functions
- _emit notification pattern
- Python function definitions

## Files
- `/Users/davec/.hermes/hermes-agent/tui_gateway/methods_prompt.py`
- `/Users/davec/.hermes/hermes-agent/tui_gateway/session_notifications.py`

_Importance: 4 · Confidence: 1_
