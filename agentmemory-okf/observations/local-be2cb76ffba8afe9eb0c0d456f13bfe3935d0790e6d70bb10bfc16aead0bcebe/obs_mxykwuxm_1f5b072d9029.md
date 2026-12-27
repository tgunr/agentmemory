---
type: CommandRun
title: Query Hermes session database via terminal heredoc
description: Listed recent sessions from state.db SQLite database
resource: agentmemory://observation/obs_mxykwuxm_1f5b072d9029
tags: ["SQLite database query", "terminal heredoc script execution", "session state inspection", "commandrun"]
timestamp: 2026-12-22T10:46:42.586673+00:00
source: agentmemory
session_id: local-be2cb76ffba8afe9eb0c0d456f13bfe3935d0790e6d70bb10bfc16aead0bcebe
importance: 4
confidence: 1
---
# Summary

A terminal command ran a Python sqlite3 query against the Hermes state database to list the 6 most recently active sessions. The query succeeded with exit code 0 and returned session metadata including titles, activity timestamps, and message counts. The heredoc script execution was flagged but auto-approved under a previously saved 'always' rule.

## Facts
- Executed python3 heredoc script against /home/davec/.hermes/state.db
- Queried sessions table ordered by last_activity_at desc limit 6
- Returned 6 sessions with IDs, titles, timestamps, and message counts
- Command exit_code was 0, status ok, duration 247ms
- Command was flagged for script execution via heredoc and auto-approved by saved 'always' approval

## Concepts
- SQLite database query
- terminal heredoc script execution
- session state inspection

## Files
- `/home/davec/.hermes/state.db`

_Importance: 4 · Confidence: 1_
