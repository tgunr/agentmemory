---
type: CommandRun
title: Queried sessions from Hermes state database
description: Terminal command listing session records from SQLite DB
resource: agentmemory://observation/obs_mtd7zyq6_4604cb7e8800
tags: ["SQLite database query", "session management", "terminal command execution", "commandrun"]
timestamp: 2026-08-28T17:23:13.420579+00:00
source: agentmemory
session_id: 20260828_122050_a979c1
importance: 2
confidence: 1
---
# Summary

A terminal command queried the Hermes CC profile's SQLite state database to inspect session records. It displayed 10 sample sessions with their IDs, working directories, and titles, then reported a total count of 83 sessions. This is a read-only inspection with no data modifications.

## Facts
- Database path: ~/.hermes/profiles/cc/state.db
- Query selected id, cwd, title from sessions table LIMIT 10
- Total session count is 83
- Sample sessions span 2026-06-21 to 2026-07-05
- One session (20260624_123431_adf75c) has an empty cwd value
- Command exit code was 0 with no errors

## Concepts
- SQLite database query
- session management
- terminal command execution

## Files
- `~/.hermes/profiles/cc/state.db`

_Importance: 2 · Confidence: 1_
