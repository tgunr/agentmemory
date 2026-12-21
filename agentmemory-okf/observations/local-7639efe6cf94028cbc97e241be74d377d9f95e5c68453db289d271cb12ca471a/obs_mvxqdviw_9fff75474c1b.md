---
type: CommandRun
title: Inspected SQLite schema for ~/.hermes/projects.db
description: Listed tables projects, project_folders, and project_meta via sqlite3 .schema
resource: agentmemory://observation/obs_mvxqdviw_9fff75474c1b
tags: ["SQLite schema inspection", "SQL foreign keys and cascading deletes", "project database data model", "commandrun"]
timestamp: 2026-11-01T11:12:43.732194+00:00
source: agentmemory
session_id: local-7639efe6cf94028cbc97e241be74d377d9f95e5c68453db289d271cb12ca471a
importance: 5
confidence: 1
---
# Summary

The terminal command dumped the schemas of the three tables in the Hermes project database. This reveals the data model used to track projects, their associated folders, and arbitrary key-value metadata, which is useful for any subsequent queries or modifications.

## Facts
- projects table: id TEXT PRIMARY KEY, slug TEXT NOT NULL UNIQUE, name TEXT NOT NULL, description TEXT, icon TEXT, color TEXT, board_slug TEXT, primary_path TEXT, created_at INTEGER NOT NULL, archived INTEGER NOT NULL DEFAULT 0
- project_folders table: project_id TEXT NOT NULL REFERENCES projects(id) ON DELETE CASCADE, path TEXT NOT NULL, label TEXT, is_primary INTEGER NOT NULL DEFAULT 0, added_at INTEGER NOT NULL, PRIMARY KEY (project_id, path)
- Index idx_project_folders_path exists on project_folders(path)
- project_meta table: key TEXT PRIMARY KEY, value TEXT
- Command exited with code 0 and no errors

## Concepts
- SQLite schema inspection
- SQL foreign keys and cascading deletes
- project database data model

## Files
- `~/.hermes/projects.db`

_Importance: 5 · Confidence: 1_
