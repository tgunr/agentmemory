---
type: CommandRun
title: Inspect Kilo UI SQLite database schema
description: Exploring the local application database structure
resource: agentmemory://observation/obs_muxu6cno_c4a76849fd75
tags: ["SQLite", "Drizzle ORM", "database schema", "sqlite_master", "commandrun"]
timestamp: 2026-10-07T08:19:08.818964+00:00
source: agentmemory
session_id: 20261006_035053_a8bfca
importance: 4
confidence: 1
---
# Summary

The user executed a terminal command to inspect the schema of the Kilo UI plugin database. This revealed the existence of workspaces and workspace folders, as well as the Drizzle migration tracking table.

## Facts
- Database path: /Users/davec/Library/Application Support/Kilo Desktop/plugins/kilo-ui/data.db
- SQLite version used: 3.x (specifically 3053003)
- Tables identified: __drizzle_migrations, workspace_folders, workspaces
- The application uses Drizzle ORM for database migrations

## Concepts
- SQLite
- Drizzle ORM
- database schema
- sqlite_master

## Files
- `/Users/davec/Library/Application Support/Kilo Desktop/plugins/kilo-ui/data.db`

_Importance: 4 · Confidence: 1_
