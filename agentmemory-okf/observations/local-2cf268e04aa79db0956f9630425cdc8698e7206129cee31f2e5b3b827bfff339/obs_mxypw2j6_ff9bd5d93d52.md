---
type: CommandRun
title: SQLite query against Hermes state DB partially failed
description: execute_code ran sqlite3 on /home/davec/.hermes/state.db; sessions query errored on missing created_at column
resource: agentmemory://observation/obs_mxypw2j6_ff9bd5d93d52
tags: ["SQLite state database inspection", "execute_code tool", "Hermes state DB schema", "commandrun"]
timestamp: 2026-12-22T13:06:03.858073+00:00
source: agentmemory
session_id: local-2cf268e04aa79db0956f9630425cdc8698e7206129cee31f2e5b3b827bfff339
importance: 4
confidence: 1
---
# Summary

An execute_code call inspected the Hermes SQLite state database. The sessions table query failed because the created_at column does not exist, but a subsequent messages query returned task content about downloading a YouTube music playlist to /Volumes/alpha/media/newmusic, along with filesystem path info showing /Volumes/alpha symlinks to /alpha.

## Facts
- Tool: execute_code via hermes_tools.terminal, duration 5058 ms, status ok
- Database path: /home/davec/.hermes/state.db
- First query failed: "no such column: created_at" on select id,title,created_at from sessions
- Second query succeeded: returned 5 messages for session local-31084c560f6dcb05271b2465ccd536582847f1aeca7bf93c14fe6361a3c4c9d8
- Session content: Kanban task t_e558747b "Download YouTube music playlist to /Volumes/alpha/media/newmusic", status running, assignee default
- Filesystem output showed symlinks /Users/davec/projects -> /Volumes/projects and /Volumes/alpha -> /alpha

## Concepts
- SQLite state database inspection
- execute_code tool
- Hermes state DB schema

## Files
- `/home/davec/.hermes/state.db`

_Importance: 4 · Confidence: 1_
