---
type: CommandRun
title: Inspect Hermes projects.db schema and rows
description: SQLite database at ~/.hermes/projects.db
resource: agentmemory://observation/obs_mthl9oxc_0d622990ff60
tags: ["SQLite schema inspection", "projects database", "discovered_repos malformed column", "commandrun"]
timestamp: 2026-08-31T18:45:46.988676+00:00
source: agentmemory
session_id: 20260831_121935_c32b2d
importance: 5
confidence: 1
---
# Summary

Inspected the Hermes projects SQLite database to review its schema and current project records. The schema includes projects, project_folders, project_meta, and discovered_repos tables. A notable anomaly: discovered_repos appears to have a fourth column with type TEXT NOT NULL DEFAULT 'default' but no visible column name in the schema output, suggesting a malformed or unnamed column definition.

## Facts
- Database path: ~/.hermes/projects.db (backup created at /tmp/projects.db.bak-$(date +%s))
- Tables: projects, project_folders, project_meta, discovered_repos
- projects columns: id (PK), slug (UNIQUE), name, description, icon, color, board_slug, primary_path, created_at, archived
- project_folders columns: project_id (FK to projects, cascade), path, label, is_primary, added_at; PK (project_id, path); index idx_project_folders_path on path
- project_meta columns: key (PK), value
- discovered_repos columns: root (PK), label, last_seen INTEGER NOT NULL, plus a fourth TEXT column NOT NULL DEFAULT 'default' with no visible name in schema output (possible malformed/unnamed column)
- 5 projects present: website (WebSite, /Volumes/www), openwarp (OpenWarp, /Users/davec/Work/openwarp), designs (designs, /Users/davec/Work/designs), turboquant (TurboQuant, /Users/davec/MCP_Local/turboquant-mlx-work), leveler (Leveler, /Volumes/projects/Epoxy/Leveler)

## Concepts
- SQLite schema inspection
- projects database
- discovered_repos malformed column

## Files
- `~/.hermes/projects.db`

_Importance: 5 · Confidence: 1_
