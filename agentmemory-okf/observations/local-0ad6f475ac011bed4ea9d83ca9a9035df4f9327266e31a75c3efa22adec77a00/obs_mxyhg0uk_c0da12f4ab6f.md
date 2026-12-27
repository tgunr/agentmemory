---
type: CommandRun
title: Searched codebase for editor and project_meta references
description: Ran grep in ~/.hermes/hermes-agent to locate project metadata usage
resource: agentmemory://observation/obs_mxyhg0uk_c0da12f4ab6f
tags: ["SQLite database", "project metadata key-value store", "active project pointer", "commandrun"]
timestamp: 2026-12-22T09:09:38.252500+00:00
source: agentmemory
session_id: local-0ad6f475ac011bed4ea9d83ca9a9035df4f9327266e31a75c3efa22adec77a00
importance: 5
confidence: 1
---
# Summary

A terminal command was executed to grep for "editor" references in project-related files and "project_meta" across Python files. The search revealed that project_meta is a SQLite key-value table used for active project pointer and discovery policy configuration in hermes_cli/projects_db.py, with a parallel copy in a kilo worktree. No "editor" matches were found in the targeted files.

## Facts
- Command searched hermes_cli/projects_db.py, tools/project_tools.py, tui_gateway/project_tree.py for "editor" with no matches found
- project_meta table is defined in hermes_cli/projects_db.py line 56: CREATE TABLE IF NOT EXISTS project_meta
- project_meta used as key-value store for active-project pointer (_ACTIVE_META_KEY) and discovery policy (_DISCOVERY_POLICY_META_KEY)
- Upsert/get/delete functions for project_meta rows exist around lines 483-502 in projects_db.py
- Duplicate implementation exists in .kilo/worktrees/foil-mailman/hermes_cli/projects_db.py lines 83, 635-665
- Command completed successfully with exit code 0, duration 11168ms

## Concepts
- SQLite database
- project metadata key-value store
- active project pointer

## Files
- `hermes_cli/projects_db.py`
- `.kilo/worktrees/foil-mailman/hermes_cli/projects_db.py`

_Importance: 5 · Confidence: 1_
