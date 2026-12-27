---
type: CommandRun
title: Remote SQLite session query via SSH
description: Queried Hermes state database on root@10.1.2.1 for session matching 8db7e3ff
resource: agentmemory://observation/obs_mxxyifbn_8fadab8b2fd5
tags: ["SSH remote command execution", "SQLite database query", "session state management", "commandrun"]
timestamp: 2026-12-22T00:19:37.619257+00:00
source: agentmemory
session_id: local-487a5a9b8a78618f29965e3a4117ef796714e30ad62f518219610733595fac45
importance: 5
confidence: 1
---
# Summary

An SSH command was executed to query a remote SQLite database for a specific Hermes session record. The query succeeded and returned session metadata including title, timestamps, source, message count, and working directory for a laser equipment project session.

## Facts
- Tool: terminal, command executed via SSH to root@10.1.2.1 with ConnectTimeout=8
- Database: /home/davec/.hermes/state.db, table sessions, query filtered by id LIKE "%8db7e3ff%"
- Result: session id local-8db7e3ffb7083ebf436617bd88ea89a071363bd01e73a92fd6364a907b53383c
- Session title: "Xtool P3 80w black powder coating settings #2", source: gui, message_count: 13
- Timestamps: started 2026-12-18 12:15:39, ended 2026-12-19 04:29:17 (localtime)
- archived=0, hidden=0, cwd=/Volumes/projects/Equipment/P3
- Exit code 0, duration 686ms, no error

## Concepts
- SSH remote command execution
- SQLite database query
- session state management

## Files
- `/home/davec/.hermes/state.db`

_Importance: 5 · Confidence: 1_
