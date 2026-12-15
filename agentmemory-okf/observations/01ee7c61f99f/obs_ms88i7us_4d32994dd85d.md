---
type: FileRead
title: Read projects_db.py implementation details
description: Inspecting database logic for repo discovery and project resolution
resource: agentmemory://observation/obs_ms88i7us_4d32994dd85d
tags: ["SQLite UPSERT", "longest-prefix match", "deterministic branch naming", "path resolution", "fileread"]
timestamp: 2026-07-31T00:58:51.838054+00:00
source: agentmemory
session_id: 01ee7c61f99f
importance: 5
confidence: 1
---
# Summary

The user read the implementation of the projects database utility. This reveals how the system identifies which project owns a specific file path and how it constructs branch names for tasks.

## Facts
- Uses SQLite for managing discovered_repos and project_meta.
- Implements UPSERT logic for discovered_repos using ON CONFLICT(root) DO UPDATE.
- project_for_path function uses longest-prefix folder match to resolve a path to a project.
- branch_name_for generates deterministic git branch names in the format <project-slug>/<task-id>-<title-slug>.

## Concepts
- SQLite UPSERT
- longest-prefix match
- deterministic branch naming
- path resolution

## Files
- `/Users/davec/.hermes/hermes-agent/hermes_cli/projects_db.py`

_Importance: 5 · Confidence: 1_
