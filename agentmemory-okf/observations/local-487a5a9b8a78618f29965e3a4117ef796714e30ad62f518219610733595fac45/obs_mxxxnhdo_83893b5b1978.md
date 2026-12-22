---
type: CommandRun
title: Query Hermes SQLite database message and session counts
description: Python script executed via execute_code tool
resource: agentmemory://observation/obs_mxxxnhdo_83893b5b1978
tags: ["SQLite database", "Hermes state", "database inspection", "commandrun"]
timestamp: 2026-12-21T23:55:33.948091+00:00
source: agentmemory
session_id: local-487a5a9b8a78618f29965e3a4117ef796714e30ad62f518219610733595fac45
importance: 4
confidence: 1
---
# Summary

A Python script queried three SQLite databases in the Hermes state directory to count messages and sessions across tables. The main state.db holds 113,047 messages across 1,601 sessions, while state.db.1.db holds 18,782 messages across 281 sessions; shared-state.db lacks both tables entirely. This provides insight into Hermes state volume and database structure.

## Facts
- Queried 3 SQLite databases: /Users/davec/.hermes/state.db, state.db.1.db, shared-state.db
- state.db: messages=113047, sessions=1601
- state.db.1.db: messages=18782, sessions=281
- shared-state.db: no messages or sessions tables exist
- Execution succeeded with exit code 0, duration 2424ms
- Task ID: local-487a5a9b8a78618f29965e3a4117ef796714e30ad62f518219610733595fac45

## Concepts
- SQLite database
- Hermes state
- database inspection

## Files
- `/Users/davec/.hermes/state.db`
- `/Users/davec/.hermes/state.db.1.db`
- `/Users/davec/.hermes/shared-state.db`

_Importance: 4 · Confidence: 1_
