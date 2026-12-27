---
type: Search
title: Search for profile column in projects_db.py
description: Located profile column definitions in discovered_repos table
resource: agentmemory://observation/obs_mxix4zk6_f302cb12d115
tags: ["SQLite migration", "profile column", "search"]
timestamp: 2026-12-11T11:44:38.406320+00:00
source: agentmemory
session_id: local-2c2935580908fc542103c5d2b0854b3ebcb3fe101032bb7d2a08cb168d934729
importance: 3
confidence: 1
---
# Summary

Searched projects_db.py for profile column references in the discovered_repos table. Found the schema definition at line 67 and the migration helper call at line 133, confirming both initial creation and migration paths handle the profile column.

## Facts
- File: hermes_cli/projects_db.py
- Line 67: profile TEXT NOT NULL DEFAULT 'default' column definition
- Line 133: _add_column_if_missing call for discovered_repos profile column

## Concepts
- SQLite migration
- profile column

## Files
- `hermes_cli/projects_db.py`

_Importance: 3 · Confidence: 1_
