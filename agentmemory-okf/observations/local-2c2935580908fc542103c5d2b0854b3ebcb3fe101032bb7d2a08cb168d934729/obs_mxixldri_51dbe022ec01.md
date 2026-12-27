---
type: FileRead
title: Read projects_db.py revealing Git merge conflict in project access code
description: hermes-cli projects_db.py lines 305-370
resource: agentmemory://observation/obs_mxixldri_51dbe022ec01
tags: ["SQLite read-only cross-profile database access", "Git merge conflict", "per-agent project stores", "fileread"]
timestamp: 2026-12-11T11:57:23.310505+00:00
source: agentmemory
session_id: local-2c2935580908fc542103c5d2b0854b3ebcb3fe101032bb7d2a08cb168d934729
importance: 4
confidence: 1
---
# Summary

The agent read projects_db.py and found an unresolved merge conflict in the project database layer. The HEAD side implements read-only cross-profile project access so Kanban boards can reference projects from other agents' stores without opening or mutating them, while the other side introduces ancestor project traversal. This matters because it reveals the multi-agent project ownership model and an in-progress refactor of project hierarchy handling.

## Facts
- Tool read_file read /Users/davec/.hermes/hermes-agent/hermes_cli/projects_db.py at offset 305 with limit 85
- Content shows an unresolved Git merge conflict between HEAD and another branch around lines 311-370
- HEAD branch defines _PROFILE_PROJECT_COLUMNS = "id, slug, name, primary_path" and cross-profile read-only project access functions
- Other branch defines _ancestor_ids(conn, project_id) for walking parent project relationships
- Functions include list_profile_projects, list_agent_projects, canonical_agent, get_profile_project for per-agent project stores
- Read completed successfully in 12 ms with no error

## Concepts
- SQLite read-only cross-profile database access
- Git merge conflict
- per-agent project stores

## Files
- `/Users/davec/.hermes/hermes-agent/hermes_cli/projects_db.py`

_Importance: 4 · Confidence: 1_
