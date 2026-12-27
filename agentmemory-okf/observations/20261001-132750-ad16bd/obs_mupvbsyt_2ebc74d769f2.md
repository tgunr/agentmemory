---
type: CommandRun
title: Inspected Kanban worker log exit code and log directories
description: Located worker logging implementation and inspected ~/.hermes/kanban contents
resource: agentmemory://observation/obs_mupvbsyt_2ebc74d769f2
tags: ["worker log exit code", "Kanban dispatch", "log rotation", "filesystem log directory discovery", "commandrun"]
timestamp: 2026-10-01T18:29:13.443403+00:00
source: agentmemory
session_id: 20261001_132750_ad16bd
importance: 3
confidence: 1
---
# Summary

A terminal command inspected Kanban dispatch logging in the Hermes agent checkout and listed ~/.hermes/kanban. It found the worker-log exit-code helper and log rotation code, but no specific worker log files were printed. This establishes where worker logs and exit-code lookups live for later debugging.

## Facts
- `_worker_log_exit_code` is defined at line 265 in hermes_cli/kanban_db_dispatch.py with a task_id parameter and an optional board parameter.
- The helper is called at line 1082 as `_worker_log_exit_code(task_id, board=board)`.
- The worker log directory is resolved via `_kb.worker_logs_dir(board=board)` at line 2824, and log rotation is handled by `_rotate_worker_log(log_path, rotate_bytes, backup_count)` at line 2828.
- `~/.hermes/kanban/` exists and contains `.dispatcher.lock`, `attachments`, `boards`, `logs`, and `workspaces`; `.dispatcher.lock` is empty and `logs` was modified Oct 1 12:36.
- The find command did not print any worker or kanban log files, and the command exited 0.

## Concepts
- worker log exit code
- Kanban dispatch
- log rotation
- filesystem log directory discovery

## Files
- `~/.hermes/hermes-agent/hermes_cli/kanban_db_dispatch.py`
- `~/.hermes/kanban/`

_Importance: 3 · Confidence: 1_
