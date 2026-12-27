---
type: CommandRun
title: Inspect kanban directory, dispatcher process, and logs
description: Diagnostic check of ~/.hermes/kanban/ state
resource: agentmemory://observation/obs_mxuczkyw_139b2799aa3b
tags: ["kanban worker", "dispatcher lock", "commandrun"]
timestamp: 2026-12-19T11:53:48.008242+00:00
source: agentmemory
session_id: local-e309da6313138da251d3b471a031a88b77a44982b5906762c2858db3eb0e7755
importance: 3
confidence: 1
---
# Summary

Checked the kanban state directory and running processes to diagnose dispatcher status. A single kanban_worker_client process is active, but no log files were found under the queried paths, and the dispatcher lock file is empty.

## Facts
- ~/.hermes/kanban/ contains attachments, boards, logs, workspaces, and scratch-am-migrate-20261219 directories
- .dispatcher.lock exists but is empty (0 bytes)
- One kanban_worker_client process running as PID 3149717, started 05:34
- No kanban log files matched the glob patterns queried

## Concepts
- kanban worker
- dispatcher lock

## Files
- `~/.hermes/kanban/.dispatcher.lock`

_Importance: 3 · Confidence: 1_
