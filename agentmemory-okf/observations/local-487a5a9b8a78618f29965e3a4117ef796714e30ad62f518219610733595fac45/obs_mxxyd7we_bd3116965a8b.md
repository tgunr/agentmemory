---
type: CommandRun
title: Queried Hermes sessions for Dec 18-19 window
description: sqlite3 query against ~/.hermes/state.db sessions table
resource: agentmemory://observation/obs_mxxyd7we_bd3116965a8b
tags: ["SQLite", "Hermes sessions", "session audit", "commandrun"]
timestamp: 2026-12-22T00:15:34.718602+00:00
source: agentmemory
session_id: local-487a5a9b8a78618f29965e3a4117ef796714e30ad62f518219610733595fac45
importance: 4
confidence: 1
---
# Summary

The command audited non-cron Hermes sessions around the requested period. It found several kanban task sessions, including device validation/cutover work, plus idle gui and tui sessions.

## Facts
- Query selected sessions with started_at between 2026-12-18 11:00:00 and 2026-12-19 13:00:00, excluding source cron, ordered by started_at.
- Returned 9 sessions; all had archived=0 and hidden=0.
- local-748d... "Inventory and back up Hermes state on the mini": kanban, 71 messages, 2026-12-18 05:26:52-05:43:55, cwd /Users/davec/.hermes/kanban/workspaces/t_d33a3091.
- local-6845... "Validate client devices and cut over to pve.local": kanban, 30 messages, 2026-12-18 07:04:35-07:16:21, cwd /Users/davec/.hermes/kanban/workspaces/t_c3649ee5.
- local-646f... "Validate client devices and cut over to pve.local #2": kanban, 96 messages, 2026-12-18 07:11:22-13:37:29, same workspace.
- Four untitled kanban sessions with 1 message each ran 2026-12-18 07:37:46 through 13:39:59 in workspace t_c3649ee5.
- Two untitled gui sessions with 0 messages ran 2026-12-18 05:19:27-11:19:27 and 05:40:05-11:40:05 from /Users/davec/Desktop.
- One untitled tui session with 0 messages ran 2026-12-18 09:46:46 to 2026-12-19 16:54:21 from /Users/davec/Work/OpenWarp.

## Concepts
- SQLite
- Hermes sessions
- session audit

## Files
- `~/.hermes/state.db`

_Importance: 4 · Confidence: 1_
