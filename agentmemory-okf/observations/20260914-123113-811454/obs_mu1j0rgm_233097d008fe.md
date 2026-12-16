---
type: CommandRun
title: Check deleted state.db file handles and service status
description: Remote SSH inspection of pve.local
resource: agentmemory://observation/obs_mu1j0rgm_233097d008fe
tags: ["deleted file handles", "SQLite WAL mode", "systemd user services", "lsof", "commandrun"]
timestamp: 2026-09-14T17:38:14.651349+00:00
source: agentmemory
session_id: 20260914_123113_811454
importance: 6
confidence: 1
---
# Summary

The command identifies that several hermes processes are still holding file descriptors to deleted SQLite WAL and SHM files. This indicates that while the main state.db might be gone, the processes haven't released the auxiliary files, likely preventing disk space reclamation or causing database inconsistencies. Both gateway and dashboard services are currently running.

## Facts
- Multiple processes (PIDs 840627, 846474, 849087) are holding deleted handles to /home/davec/.hermes/state.db-wal and state.db-shm
- hermes-gateway systemd user service is active
- hermes-dashboard systemd user service is active

## Concepts
- deleted file handles
- SQLite WAL mode
- systemd user services
- lsof

## Files
- `/home/davec/.hermes/state.db-wal`
- `/home/davec/.hermes/state.db-shm`

_Importance: 6 · Confidence: 1_
