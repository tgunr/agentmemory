---
type: Search
title: Search for project and workspace configuration
description: Scanning .hermes directory for database and workspace management patterns
resource: agentmemory://observation/obs_mwuoxgie_2cf798abf98f
tags: ["sqlite database", "workspace management", "project metadata", "session migration", "hermes-workspace-context", "search"]
timestamp: 2026-11-24T12:48:21.974148+00:00
source: agentmemory
session_id: local-6553cd15b597e25d370561c35ed697087138345c4500b60b1cbc5906b34b6563
importance: 7
confidence: 1
---
# Summary

The search identified the core infrastructure for project and workspace management within the Hermes system. It revealed that project metadata is managed via a SQLite database and highlighted the specific scripts and skills responsible for workspace plumbing and session movement.

## Facts
- Hermes desktop projects are stored in a SQLite database at ~/.hermes/projects.db
- The projects.db schema includes tables: projects, project_folders, project_meta, and discovered_repos
- Workspace directory management is handled by 'hermes-workspace-context' and 'project-workspace-setup'
- session_move.py is used for merging or moving sessions
- Workspaces may contain stale artifacts, especially in 'dir:' and 'worktree' types

## Concepts
- sqlite database
- workspace management
- project metadata
- session migration
- hermes-workspace-context

## Files
- `/Users/davec/.hermes/projects.db`
- `/Users/davec/.hermes/config.yaml`
- `/Users/davec/.hermes/memories/MEMORY.md`
- `/Users/davec/.hermes/skills/productivity/projects/scripts/projects.py`

_Importance: 7 · Confidence: 1_
