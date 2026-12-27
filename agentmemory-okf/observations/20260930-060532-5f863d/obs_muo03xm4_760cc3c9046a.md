---
type: FileRead
title: Kanban worker CLI construction and log rotation
description: Read lines 2770-2839 of kanban_db_dispatch.py
resource: agentmemory://observation/obs_muo03xm4_760cc3c9046a
tags: ["Kanban worker dispatch", "CLI command building", "Log rotation", "Restart-safe scope", "fileread"]
timestamp: 2026-09-30T11:07:31.944417+00:00
source: agentmemory
session_id: 20260930_060532_5f863d
importance: 5
confidence: 1
---
# Summary

Read a section of kanban_db_dispatch.py showing how kanban workers are spawned: the dispatcher shares a registry DB handle for session retagging instead of creating another writer on state.db, worker CLI commands are assembled with profile, skills, model, provider, reasoning, and toolsets flags, per-task worker logs are append-mode and rotated at the board root, and systemd-hosted workers are wrapped in a restart-safe scope.

## Facts
- Session retag reuses the shared process registry handle via acquire()/release_or_close() to avoid opening a second writer connection to state.db (issue #100896)
- _worker_argv builds hermes worker command: hermes -p <profile> --cli --accept-hooks [--skills X ...] [-m model] [--provider provider] [--reasoning effort] [--toolsets csv] chat -q "work kanban task {id}"
- Workers run under profile-scoped HERMES_HOME and see that profile's shell-hook allowlist; --accept-hooks lets configured hooks register
- _open_worker_log writes append-mode per-task logs rotated by size, anchored at the board root so boards sharing task ids don't collide
- _restart_safe_worker_argv wraps systemd-hosted dispatcher workers in a restart-safe scope; require_restart_safe_scope=True raises RestartSafeScopeUnavailable under the managed gateway

## Concepts
- Kanban worker dispatch
- CLI command building
- Log rotation
- Restart-safe scope

## Files
- `/Users/davec/.hermes/hermes-agent/hermes_cli/kanban_db_dispatch.py`

_Importance: 5 · Confidence: 1_
