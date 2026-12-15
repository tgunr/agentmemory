---
type: discovery
title: Analyze projects_db.py structure
description: Searching for definitions in the projects database module
resource: agentmemory://observation/obs_mvwchat6_e69f432ebe5c
tags: ["SQLite database management", "CRUD operations", "Data persistence", "Slugification", "Project lifecycle management", "discovery"]
timestamp: 2026-10-31T11:55:42.708668+00:00
source: agentmemory
session_id: local-afb6403797bc02f9ec96f2658cc21ca41d2ed03d9c675693830e4d14e0ef3844
importance: 5
confidence: 1
---
# Summary

Performed a structural search of projects_db.py to identify the API surface. The module handles SQLite connections, project lifecycle management, folder hierarchies, and discovery policy reconciliation.

## Facts
- The file uses sqlite3 for database connectivity.
- Key classes include ProjectFolder and Project.
- Contains CRUD operations for projects: create_project, get_project, update_project, delete_project, and archive_project.
- Manages project folder structures and metadata via _upsert_meta_locked and _get_meta.
- Implements discovery policy management and repository reconciliation.

## Concepts
- SQLite database management
- CRUD operations
- Data persistence
- Slugification
- Project lifecycle management

## Files
- `/Users/davec/.hermes/hermes-agent/hermes_cli/projects_db.py`

_Importance: 5 · Confidence: 1_
