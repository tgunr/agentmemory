---
type: CommandRun
title: Inspected personal projects SQLite schema
description: Ran .schema and .tables on ~/.hermes/profiles/personal/projects.db
resource: agentmemory://observation/obs_muqnr2el_debc41ba0799
tags: ["SQLite schema inspection", "projects database", "project folders", "project metadata", "discovered repos", "commandrun"]
timestamp: 2026-10-02T07:44:54.761965+00:00
source: agentmemory
session_id: 20261002_020829_e592e5
importance: 3
confidence: 1
---
# Summary

The command dumped the full schema and table list of the personal projects database to understand how project records, folders, metadata, and discovered repos are modeled. This is useful before querying or modifying project data. The malformed column definition in discovered_repos is worth verifying before relying on that table.

## Facts
- projects table columns: id (TEXT PRIMARY KEY), slug (TEXT NOT NULL UNIQUE), name (TEXT NOT NULL), description, icon, color, board_slug, primary_path, created_at (INTEGER NOT NULL), archived (INTEGER NOT NULL DEFAULT 0).
- project_folders columns: project_id (FK to projects(id) ON DELETE CASCADE), path (TEXT NOT NULL, part of PK with project_id), label, is_primary (INTEGER NOT NULL DEFAULT 0), added_at (INTEGER NOT NULL); index idx_project_folders_path on project_folders(path).
- project_meta is a key/value table: key (TEXT PRIMARY KEY), value (TEXT).
- discovered_repos schema shows root (TEXT PRIMARY KEY), label, last_seen (INTEGER NOT NULL), and a column with no name before TEXT NOT NULL DEFAULT 'default' — the schema output appears malformed or truncated in that column definition.
- Database tables are: discovered_repos, project_folders, project_meta, projects.

## Concepts
- SQLite schema inspection
- projects database
- project folders
- project metadata
- discovered repos

## Files
- `~/.hermes/profiles/personal/projects.db`

_Importance: 3 · Confidence: 1_
