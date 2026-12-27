---
type: CommandRun
title: Queried Hermes SQLite state DBs locally and over SSH
description: Compared session and message counts between local and remote databases
resource: agentmemory://observation/obs_mxxyim6i_2be3f16a3601
tags: ["SQLite database", "Hermes state database", "SSH remote command execution", "Write-Ahead Logging (WAL)", "commandrun"]
timestamp: 2026-12-22T00:19:46.506629+00:00
source: agentmemory
session_id: local-487a5a9b8a78618f29965e3a4117ef796714e30ad62f518219610733595fac45
importance: 4
confidence: 1
---
# Summary

A terminal command used sqlite3 to count sessions and messages in both the local ~/.hermes/state.db and a remote database at /home/davec/.hermes/state.db on host 10.1.2.1 via SSH, then listed the database files. The remote DB holds more messages and is much larger (~884 MB) with active WAL files, retired WAL archives, and a backup, indicating active production use.

## Facts
- Local ~/.hermes/state.db: 1602 sessions, 113169 messages
- Remote /home/davec/.hermes/state.db on 10.1.2.1: 1534 sessions, 115845 messages
- Remote state.db is 884375552 bytes (~884 MB), owned by davec, modified Dec 21 18:09
- Remote directory contains state.db-shm (32768 B), state.db-wal (9813872 B), retired WAL directory, and debian-backup-20260702_144035 (2129920 B)
- Command completed successfully with exit code 0 in 471 ms

## Concepts
- SQLite database
- Hermes state database
- SSH remote command execution
- Write-Ahead Logging (WAL)

## Files
- `~/.hermes/state.db`
- `/home/davec/.hermes/state.db`

_Importance: 4 · Confidence: 1_
