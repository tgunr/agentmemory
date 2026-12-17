---
type: FileRead
title: Read projects_db.py
description: Inspecting project creation logic in the database module
resource: agentmemory://observation/obs_mwurbhmj_38a4a72a539d
tags: ["SQLite transaction management", "slug normalization", "database schema", "Python sqlite3", "fileread"]
timestamp: 2026-11-24T13:55:15.835367+00:00
source: agentmemory
session_id: local-3537f260e4f3f65824c47235144d8755353fc134eeab7fe15a70309f98a67d8d
importance: 5
confidence: 1
---
# Summary

The agent read a portion of `projects_db.py` to understand how projects are instantiated and stored. This reveals the schema relationships between projects and their associated folder paths.

## Facts
- The file contains the `create_project` function which manages project metadata and folder associations.
- Projects are stored in a SQLite database using an `INSERT` into `projects` and `executemany` into `project_folders` within a write transaction.
- The function handles slug normalization, primary path assignment, and checks for existing primary paths to prevent duplicates.
- Project IDs are generated using a prefix 'p_' followed by a 4-byte hex token.

## Concepts
- SQLite transaction management
- slug normalization
- database schema
- Python sqlite3

## Files
- `/Users/davec/.hermes/hermes-agent/hermes_cli/projects_db.py`

_Importance: 5 · Confidence: 1_
