---
type: Search
title: Found session CWD management in terminal_tool.py
description: Searched for TERMINAL_CWD, session_cwd, _resolve_cwd patterns in /Users/davec/.hermes/hermes-agent/tools/terminal_tool.py
resource: agentmemory://observation/obs_mtk2z2d4_f7a54e79ad67
tags: ["session CWD management", "thread-safe dictionary storage", "working directory tracking", "search"]
timestamp: 2026-09-02T12:36:56.629331+00:00
source: agentmemory
session_id: 20260902_073357_20517b
importance: 5
confidence: 1
---
# Summary

A file search was performed in terminal_tool.py to locate session working directory management code. The search revealed a thread-safe session CWD store using a dictionary protected by a threading lock, with functions to record, retrieve, and clear per-session working directories. The code at line 1313 shows session CWD being recorded when a task's cwd is set, indicating this is used for tracking working directories across agent sessions.

## Facts
- File searched: /Users/davec/.hermes/hermes-agent/tools/terminal_tool.py
- Patterns searched: TERMINAL_CWD|initial_cwd|session_cwd|_resolve_cwd|def __init__
- Found _session_cwd: Dict[str, str] = {} at line 1247
- Found _session_cwd_lock = threading.Lock() at line 1248
- Found record_session_cwd(session_key, cwd) at line 1251
- Found get_session_cwd(session_key) at line 1268
- Found clear_session_cwd(session_key) at line 1280
- record_session_cwd called at line 1313 with task_id and new_cwd
- Session CWD uses default key when session_key is None or empty
- Total match count: 121, results truncated

## Concepts
- session CWD management
- thread-safe dictionary storage
- working directory tracking

## Files
- `/Users/davec/.hermes/hermes-agent/tools/terminal_tool.py`

_Importance: 5 · Confidence: 1_
