---
type: CommandRun
title: Inspect SQLite database schema and sessions
description: Querying opencode.db for table structures and project sessions
resource: agentmemory://observation/obs_muxu6lcs_dc757319397b
tags: ["SQLite schema", "session management", "relational database", "commandrun"]
timestamp: 2026-10-07T08:19:20.091792+00:00
source: agentmemory
session_id: 20261006_035053_a8bfca
importance: 4
confidence: 1
---
# Summary

The user executed a command to inspect the schema and session data of the local opencode SQLite database. This reveals the internal data model used for managing projects, messages, and sessions.

## Facts
- Database located at ~/.local/share/opencode/opencode.db
- Tables include: workspace, data_migration, account_state, account, control_account, credential, event_sequence, event, permission, project_directory, project, message, part, session_context_epoch, session_input, session_message, session, todo, session_share, migration
- Search for sessions containing 'imgtagplus' in the directory returned no immediate results in the limit

## Concepts
- SQLite schema
- session management
- relational database

## Files
- `~/.local/share/opencode/opencode.db`

_Importance: 4 · Confidence: 1_
