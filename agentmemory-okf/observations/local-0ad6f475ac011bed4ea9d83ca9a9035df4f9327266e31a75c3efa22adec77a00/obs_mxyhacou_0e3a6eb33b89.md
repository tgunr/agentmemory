---
type: CommandRun
title: Inspected Hermes projects database schema
description: Ran ls and sqlite3 .schema on ~/.hermes/projects.db
resource: agentmemory://observation/obs_mxyhacou_0e3a6eb33b89
tags: ["SQLite database schema", "project management database", "database introspection", "commandrun"]
timestamp: 2026-12-22T09:05:13.662761+00:00
source: agentmemory
session_id: local-0ad6f475ac011bed4ea9d83ca9a9035df4f9327266e31a75c3efa22adec77a00
importance: 4
confidence: 1
---
# Summary

Inspected the schema of the Hermes projects SQLite database to understand its structure. The database contains project records with hierarchical parent_id support, folder associations, metadata key-value storage, and discovered repository tracking. This reveals the underlying data model used by the Hermes tool for project and folder management.

## Facts
- Database located at /Users/davec/.hermes/projects.db, size 45056 bytes
- Tables discovered: projects, project_folders, project_meta, discovered_repos
- projects table columns: id, slug, name, description, icon, color, board_slug, primary_path, created_at, archived, parent_id
- project_folders links projects to folder paths with ON DELETE CASCADE on project_id
- discovered_repos table has root, label, last_seen columns with a DEFAULT 'default' clause
- Command completed successfully with exit code 0 and no errors

## Concepts
- SQLite database schema
- project management database
- database introspection

## Files
- `/Users/davec/.hermes/projects.db`

_Importance: 4 · Confidence: 1_
