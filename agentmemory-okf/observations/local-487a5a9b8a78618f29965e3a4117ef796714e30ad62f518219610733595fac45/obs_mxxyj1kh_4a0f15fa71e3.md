---
type: CommandRun
title: SSH SQLite query of Hermes session database
description: Ran remote sqlite3 query on root@10.1.2.1 to list recent non-cron sessions
resource: agentmemory://observation/obs_mxxyj1kh_4a0f15fa71e3
tags: ["SQLite database query", "SSH remote command execution", "hermes session database", "kanban/oneshot/local session types", "commandrun"]
timestamp: 2026-12-22T00:20:06.449376+00:00
source: agentmemory
session_id: local-487a5a9b8a78618f29965e3a4117ef796714e30ad62f518219610733595fac45
importance: 3
confidence: 1
---
# Summary

Executed a remote SQLite query over SSH to inspect the Hermes session database, retrieving the 15 most recent non-cron sessions. The results show a mix of oneshot, kanban, and local session types with varying message counts, providing visibility into recent activity on the remote host.

## Facts
- Connected via SSH to root@10.1.2.1 with ConnectTimeout=8
- Queried /home/davec/.hermes/state.db sessions table, excluding source='cron', ordered by started_at DESC, LIMIT 15
- Query returned 15 sessions with IDs, titles, local timestamps, sources (oneshot, kanban, local), and message counts
- Command completed successfully with exit_code 0 and duration 317ms
- Session sources observed: oneshot (2 messages each), kanban (25-134 messages), local (38-254 messages)
- Timestamps range from 2026-12-19 07:31 to 2026-12-20 11:09

## Concepts
- SQLite database query
- SSH remote command execution
- hermes session database
- kanban/oneshot/local session types

## Files
- `/home/davec/.hermes/state.db`

_Importance: 3 · Confidence: 1_
