---
type: FileRead
title: Find callers of try_acquire_active_session
description: Read /tmp/ku_callers.txt, a grep-style list of call sites for the active-session acquisition function.
resource: agentmemory://observation/obs_mtydyr5s_8068d7059e7b
tags: ["try_acquire_active_session", "active session lease registry", "atomic session acquisition", "Python function import and call", "fileread"]
timestamp: 2026-09-12T12:53:24.335820+00:00
source: agentmemory
session_id: 20260912_071642_47f640
importance: 3
confidence: 1
---
# Summary

The read confirmed three application call sites for try_acquire_active_session plus its definition in the active_sessions module. This establishes where session acquisition is invoked and where the atomic lease/registry logic lives.

## Facts
- /tmp/ku_callers.txt contains 10 lines and 895 bytes, not truncated.
- The file header says it lists who calls try_acquire_active_session.
- try_acquire_active_session is defined at ./hermes_cli/active_sessions.py:435; nearby comments at lines 114 and 591 discuss atomic checking and registry entry/own_live_lease_ids behavior.
- ./tui_gateway/session_lifecycle.py lines 31-32 import the function and return try_acquire_active_session(...).
- ./cli.py lines 2960-2962 import the function and call it as lease, message = try_acquire_active_session(...).
- ./gateway/run_busy.py lines 180-182 import the function and return try_acquire_active_session(...).

## Concepts
- try_acquire_active_session
- active session lease registry
- atomic session acquisition
- Python function import and call

## Files
- `/tmp/ku_callers.txt`
- `./hermes_cli/active_sessions.py`
- `./tui_gateway/session_lifecycle.py`
- `./cli.py`
- `./gateway/run_busy.py`

_Importance: 3 · Confidence: 1_
