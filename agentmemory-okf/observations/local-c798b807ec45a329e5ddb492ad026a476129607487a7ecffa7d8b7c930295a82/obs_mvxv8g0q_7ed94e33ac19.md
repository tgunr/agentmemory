---
type: FileRead
title: Inspect session management CLI implementation
description: Reading hermes_cli/sessions_cmd.py via sed
resource: agentmemory://observation/obs_mvxv8g0q_7ed94e33ac19
tags: ["CLI session management", "write guards", "session pruning", "error handling", "fileread"]
timestamp: 2026-11-01T13:28:28.439251+00:00
source: agentmemory
session_id: local-c798b807ec45a329e5ddb492ad026a476129607487a7ecffa7d8b7c930295a82
importance: 5
confidence: 1
---
# Summary

The agent inspected the implementation of session deletion and pruning logic within the Hermes CLI. This reveals how the system handles session safety, such as protecting active sessions and providing specific error guidance for lost turns or busy sessions.

## Facts
- The `_cmd_delete` function handles session deletion with checks for pinned sessions and active write guards.
- `SessionActiveWriteGuardError` prevents deleting sessions currently in use.
- `RuntimeStoreError` handles specific failure cases like 'unknown_execution' (lost turns) or 'session_busy' (queued/running turns).
- `_prune_never_active_keyed` is designed to clean up unused gateway rows, particularly escaped test fixtures.
- Default age floor for pruning never-active sessions is 30 days.

## Concepts
- CLI session management
- write guards
- session pruning
- error handling

## Files
- `~/.hermes/hermes-agent/hermes_cli/sessions_cmd.py`

_Importance: 5 · Confidence: 1_
