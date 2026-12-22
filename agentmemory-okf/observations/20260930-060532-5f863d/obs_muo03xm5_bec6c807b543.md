---
type: FileRead
title: Read worker dispatch logic in kanban_db_dispatch.py
description: Lines 2955-2999 of 3077 total; env var setup and subprocess.Popen for worker spawning
resource: agentmemory://observation/obs_muo03xm5_bec6c807b543
tags: ["kanban worker dispatch", "environment variable injection", "subprocess spawning", "systemd cgroup handoff", "fileread"]
timestamp: 2026-09-30T11:07:31.944694+00:00
source: agentmemory
session_id: 20260930_060532_5f863d
importance: 3
confidence: 1
---
# Summary

Read a section of kanban_db_dispatch.py showing how the kanban dispatcher prepares environment variables and spawns worker subprocesses. The code pins board DB/workspaces paths, strips delegation markers, handles systemd cgroup safety, and launches the worker via subprocess.Popen with captured logging.

## Facts
- File: /Users/davec/.hermes/hermes-agent/hermes_cli/kanban_db_dispatch.py
- Read offset 2955, limit 45; file size 139543 bytes, total lines 3077
- Env vars set: HERMES_KANBAN_GOAL_MAX_TURNS, TERMINAL_TIMEOUT, TERMINAL_MAX_FOREGROUND_TIMEOUT, HERMES_KANBAN_DB, HERMES_KANBAN_WORKSPACES_ROOT, HERMES_KANBAN_BOARD, HERMES_PROFILE
- DELEGATED_CHILD_ENV_MARKER and HERMES_TUI are popped from env
- Worker argv built via _worker_argv, import root propagated via _propagate_module_import_root
- systemd_user_bus_env applied to env; worker log opened via _open_worker_log
- subprocess.Popen called with stdin=DEVNULL, stdout=log_f, stderr=STDOUT, start_new_session=True

## Concepts
- kanban worker dispatch
- environment variable injection
- subprocess spawning
- systemd cgroup handoff

## Files
- `/Users/davec/.hermes/hermes-agent/hermes_cli/kanban_db_dispatch.py`

_Importance: 3 · Confidence: 1_
