---
type: CommandRun
title: Inspect project database and state.db schema
description: Attempting to recover project metadata from backup and inspect current state
resource: agentmemory://observation/obs_mvxqd40h_f39441607b6d
tags: ["sqlite3", "database schema inspection", "data recovery", "commandrun"]
timestamp: 2026-11-01T11:12:08.077697+00:00
source: agentmemory
session_id: local-7639efe6cf94028cbc97e241be74d377d9f95e5c68453db289d271cb12ca471a
importance: 4
confidence: 1
---
# Summary

The agent attempted to recover project information from a backup database, but the expected 'projects' table was missing. It then pivoted to inspect the current state.db to identify the correct table structure for projects.

## Facts
- Attempted to copy backup projects.db to /tmp/hermes-bak-projects.db
- The query 'select id,slug,name,primary_path,archived from projects' failed because the 'projects' table does not exist in the backup file
- Targeted ~/.hermes/state.db to list tables matching '%project%'

## Concepts
- sqlite3
- database schema inspection
- data recovery

## Files
- `/Volumes/davec/.hermes.bak.20260727/projects.db`
- `/tmp/hermes-bak-projects.db`
- `~/.hermes/state.db`

_Importance: 4 · Confidence: 1_
