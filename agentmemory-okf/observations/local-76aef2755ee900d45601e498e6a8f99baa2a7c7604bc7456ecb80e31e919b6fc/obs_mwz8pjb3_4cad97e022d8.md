---
type: CommandRun
title: Inserted project folder into Hermes projects database
description: SQLite INSERT OR IGNORE into project_folders table
resource: agentmemory://observation/obs_mwz8pjb3_4cad97e022d8
tags: ["SQLite", "database insertion", "project folder registration", "Hermes projects database", "commandrun"]
timestamp: 2026-11-27T17:13:09.375380+00:00
source: agentmemory
session_id: local-76aef2755ee900d45601e498e6a8f99baa2a7c7604bc7456ecb80e31e919b6fc
importance: 4
confidence: 1
---
# Summary

A terminal command executed a SQLite INSERT OR IGNORE statement against ~/.hermes/projects.db, adding a project folder record for project p_fe9fd425 at path /Volumes/design/Laser labeled "Source Designs" as non-primary. The operation completed successfully with exit code 0 and no errors.

## Facts
- Tool: terminal, command: sqlite3 ~/.hermes/projects.db
- SQL: INSERT OR IGNORE INTO project_folders (project_id, path, label, is_primary, added_at)
- Project ID: p_fe9fd425
- Path: /Volumes/design/Laser
- Label: Source Designs
- is_primary: 0 (non-primary)
- added_at: strftime('%s','now')
- Exit code: 0, no error, duration 113ms

## Concepts
- SQLite
- database insertion
- project folder registration
- Hermes projects database

## Files
- `~/.hermes/projects.db`

_Importance: 4 · Confidence: 1_
