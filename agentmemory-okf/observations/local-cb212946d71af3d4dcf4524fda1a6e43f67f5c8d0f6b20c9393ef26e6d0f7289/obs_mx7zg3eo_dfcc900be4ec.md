---
type: CommandRun
title: Query projects.db for 'systems' project record and folders
description: Verified project metadata and primary folder path
resource: agentmemory://observation/obs_mx7zg3eo_dfcc900be4ec
tags: ["SQLite query", "project metadata lookup", "project_folders schema", "projects database", "commandrun"]
timestamp: 2026-12-03T20:03:47.904543+00:00
source: agentmemory
session_id: local-cb212946d71af3d4dcf4524fda1a6e43f67f5c8d0f6b20c9393ef26e6d0f7289
importance: 3
confidence: 1
---
# Summary

Queried the Hermes projects SQLite database to confirm the 'systems' project record and its folder mappings. The project resolves to id p_70579250 with primary path /Volumes/projects/Systems, unarchived and root-level (no parent).

## Facts
- Database file: ~/.hermes/projects.db
- Project row: id=p_70579250, slug=systems, name=Systems, description="Local operating systems work", primary_path=/Volumes/projects/Systems, parent_id=empty, archived=0
- project_folders row: project_id=p_70579250, path=/Volumes/projects/Systems, label empty, is_primary=1
- Command exited 0 with no error; duration 131ms

## Concepts
- SQLite query
- project metadata lookup
- project_folders schema
- projects database

## Files
- `~/.hermes/projects.db`

_Importance: 3 · Confidence: 1_
