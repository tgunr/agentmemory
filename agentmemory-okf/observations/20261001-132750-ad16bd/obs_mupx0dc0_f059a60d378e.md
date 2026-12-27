---
type: CommandRun
title: Inspected Hermes databases and backed them up before deletion
description: Python script queried develop/projects.db, state.db schemas, then copied three DB files to a timestamped backup dir
resource: agentmemory://observation/obs_mupx0dc0_f059a60d378e
tags: ["SQLite database inspection", "database backup", "Hermes profiles", "commandrun"]
timestamp: 2026-10-01T19:16:19.192987+00:00
source: agentmemory
session_id: 20261001_132750_ad16bd
importance: 5
confidence: 1
---
# Summary

A Python script inspected the Hermes develop profile databases, printing all projects and project folders from projects.db and comparing the messages table schema between develop and default state.db. It then created a timestamped backup directory and copied develop-state.db, develop-projects.db, and default-projects.db into it. The backup directory name "develop-delete" suggests this is a precautionary backup ahead of a deletion operation.

## Facts
- Develop projects.db contains 6 projects: voidbreath (VoidBreath), e5273abb-6f67-4a2b-a200-a578578dd54d (Factor), p_2248a3a4 (TiltPal), p_d5fe38f5 (V), p_29461eda (CameraGrid), p_238908e4 (Leveler)
- Project_folders table has 8 rows across projects with paths, labels, is_primary flags, and added_at timestamps
- messages table schema is identical in develop-state.db and default state.db: id INTEGER PRIMARY KEY AUTOINCREMENT, session_id TEXT NOT NULL REFERENCES sessions(id), role TEXT NOT NULL, content TEXT, tool_call_id TEXT, tool_calls ...
- Three databases backed up: develop-state.db, develop-projects.db, default-projects.db
- Backup directory: /Users/davec/.hermes/backups/develop-delete-20261001_141619
- Script executed with exit_code 0, duration 0.09s, kernel session reused

## Concepts
- SQLite database inspection
- database backup
- Hermes profiles

## Files
- `/Users/davec/.hermes/profiles/develop/projects.db`
- `/Users/davec/.hermes/profiles/develop/state.db`
- `/Users/davec/.hermes/state.db`
- `/Users/davec/projects.db`
- `/Users/davec/.hermes/backups/develop-delete-20261001_141619`

_Importance: 5 · Confidence: 1_
