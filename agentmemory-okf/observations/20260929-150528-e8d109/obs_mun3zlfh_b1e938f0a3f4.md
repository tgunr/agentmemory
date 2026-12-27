---
type: CommandRun
title: Extract session messages from Hermes database to scratch file
description: sqlite3 query for session 20260828_120911_c41db6, 1701 lines output
resource: agentmemory://observation/obs_mun3zlfh_b1e938f0a3f4
tags: ["sqlite3", "database query", "session logging", "message export", "commandrun"]
timestamp: 2026-09-29T20:08:21.819060+00:00
source: agentmemory
session_id: 20260929_150528_e8d109
importance: 4
confidence: 1
---
# Summary

A terminal command queried the Hermes state database for all non-empty messages from a specific session, exporting id, role, tool_name, and content columns ordered by timestamp. The result was redirected to a scratch file containing 1701 lines, completing successfully with exit code 0.

## Facts
- Database: /Users/davec/.hermes/state.db
- Session ID: 20260828_120911_c41db6
- Output file: /Users/davec/.hermes/cache/scratch/session-20260828.txt
- Columns selected: id, role, tool_name, content
- Filter: content != '' AND content IS NOT NULL, ordered by timestamp ASC, LIMIT 250 rows
- Result: 1701 lines written, exit code 0, no error

## Concepts
- sqlite3
- database query
- session logging
- message export

## Files
- `/Users/davec/.hermes/state.db`
- `/Users/davec/.hermes/cache/scratch/session-20260828.txt`

_Importance: 4 · Confidence: 1_
