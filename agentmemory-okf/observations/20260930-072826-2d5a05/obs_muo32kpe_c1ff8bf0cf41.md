---
type: CommandRun
title: Inspected Hermes projects database schema and project row
description: sqlite3 query on ~/.hermes/projects.db for project p_770c6748
resource: agentmemory://observation/obs_muo32kpe_c1ff8bf0cf41
tags: ["SQLite database schema inspection", "~/.hermes/projects.db", "project_folders foreign key cascade", "commandrun"]
timestamp: 2026-09-30T12:30:27.406502+00:00
source: agentmemory
session_id: 20260930_072826_2d5a05
importance: 5
confidence: 1
---
# Summary

Executed sqlite3 commands to inspect the Hermes projects database, retrieving the row for project p_770c6748 (slug 'dxf', name 'DXF') and the full table list and schema. This confirmed the database structure and that the project lives at /Users/davec/Work/spotlights/DXF and is not archived.

## Facts
- Ran sqlite3 against ~/.hermes/projects.db to select project id p_770c6748, list tables, and dump schema
- Project row: id=p_770c6748, slug=dxf, name=DXF, primary_path=/Users/davec/Work/spotlights/DXF, created_at=1789914128, archived=0
- Database tables: projects, project_folders, project_meta, discovered_repos
- projects schema: id TEXT PK, slug TEXT NOT NULL UNIQUE, name TEXT NOT NULL, primary_path TEXT, created_at INTEGER NOT NULL, archived INTEGER DEFAULT 0
- project_folders references projects(id) ON DELETE CASCADE, with PK (project_id, path)

## Concepts
- SQLite database schema inspection
- ~/.hermes/projects.db
- project_folders foreign key cascade

## Files
- `~/.hermes/projects.db`

_Importance: 5 · Confidence: 1_
