---
type: FileRead
title: Read kanban worker dispatch logic from kanban_db_dispatch.py
description: lines 2701-2768 of hermes_cli/kanban_db_dispatch.py
resource: agentmemory://observation/obs_mun4nwd9_09dc2b85cbcf
tags: ["kanban worker command construction", "hermes CLI spawning", "restart-safe systemd scope", "per-task log rotation", "fileread"]
timestamp: 2026-09-29T20:27:15.737965+00:00
source: agentmemory
session_id: 20260929_152019_133ab0
importance: 5
confidence: 1
---
# Summary

Read the worker command construction and logging functions in the kanban dispatcher. The code shows how hermes CLI workers are spawned with profile-scoped settings, skills, model/provider overrides, reasoning effort, and toolsets, plus per-task rotated logging and restart-safe systemd scoping for long-lived agentic runs.

## Facts
- _worker_argv builds the hermes worker command: hermes argv, -p profile, --cli, --accept-hooks, one --skills per skill name, -m model override, optional --provider, --reasoning effort, --toolsets comma-joined, then chat -q "work kanban task {id}"
- _open_worker_log opens an append-mode per-task log at board root under worker_logs_dir(board), rotates first via _rotate_worker_log, path is {task.id}.log
- _restart_safe_worker_argv wraps systemd-hosted workers via restart_safe_gateway_child_argv from tools.process_registry; requires current_run_id to avoid untraceable managed workers, uses outlives_parent=True for non-managed systemd units

## Concepts
- kanban worker command construction
- hermes CLI spawning
- restart-safe systemd scope
- per-task log rotation

## Files
- `/Users/davec/.hermes/hermes-agent/hermes_cli/kanban_db_dispatch.py`

_Importance: 5 · Confidence: 1_
