---
type: CommandRun
title: Inspect Hermes state database files via SSH
description: Searching for recent SQLite state database variations and modification times
resource: agentmemory://observation/obs_mu1j1hzo_7e18db8376d8
tags: ["SQLite WAL mode", "database rotation", "SSH remote command execution", "file lifecycle management", "commandrun"]
timestamp: 2026-09-14T17:38:49.039161+00:00
source: agentmemory
session_id: 20260914_123113_811454
importance: 3
confidence: 1
---
# Summary

Executed a remote command via SSH to locate recent versions of the Hermes state database and its Write-Ahead Log (WAL) components. The output reveals a pattern of rotating/retiring database files and confirms the recent modification timestamp of the active state file.

## Facts
- Found multiple retired WAL files and shm files in /home/davec/.hermes/
- Current state.db modification time: 2026-09-14 12:38:06.316121770 -0500
- The original state.db birth time is 2026-07-02
- Retired WAL directories include timestamps: 20260914-173815 and 20260914-173827

## Concepts
- SQLite WAL mode
- database rotation
- SSH remote command execution
- file lifecycle management

## Files
- `/home/davec/.hermes/state.db`
- `/home/davec/.hermes/state.db-wal`

_Importance: 3 · Confidence: 1_
