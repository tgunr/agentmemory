---
type: CommandRun
title: Inspected Hermes state.db file descriptors across three PIDs on pve.local
description: SSH command checked /proc/[pid]/fd for state.db references in PIDs 840627, 846474, 849087
resource: agentmemory://observation/obs_mu1j1jn5_8307d31ee9f5
tags: ["SQLite WAL mode", "/proc filesystem file descriptors", "Hermes state database", "Linux process file descriptors", "commandrun"]
timestamp: 2026-09-14T17:38:51.173323+00:00
source: agentmemory
session_id: 20260914_123113_811454
importance: 5
confidence: 1
---
# Summary

An SSH command to pve.local enumerated open file descriptors for three PIDs, filtering for state.db. All three processes have open handles to /home/davec/.hermes/state.db, with several also holding references to deleted SQLite WAL (-wal) and shared memory (-shm) files, indicating active SQLite WAL-mode database usage by a Hermes-related application across multiple processes.

## Facts
- Command ran via SSH to pve.local with 20s timeout, exit code 0
- PID 840627 has FDs 20, 22, 24-28 referencing /home/davec/.hermes/state.db, including deleted state.db-wal and state.db-shm
- PID 846474 has FDs 108, 116, 21-22, 26, 34-36, 43, 45, 64 referencing state.db and deleted WAL/SHM files
- PID 849087 has FDs 18-19, 34-35, 8 referencing state.db, including deleted state.db-wal and state.db-shm
- All processes run as user davec; multiple processes share the same SQLite database file

## Concepts
- SQLite WAL mode
- /proc filesystem file descriptors
- Hermes state database
- Linux process file descriptors

## Files
- `/home/davec/.hermes/state.db`

_Importance: 5 · Confidence: 1_
