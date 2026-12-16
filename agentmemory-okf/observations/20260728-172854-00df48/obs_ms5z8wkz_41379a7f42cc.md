---
type: FileRead
title: Read projects database schema
description: Inspecting ~/.hermes/hermes-agent/hermes_cli/projects_db.py
resource: agentmemory://observation/obs_ms5z8wkz_41379a7f42cc
tags: ["SQLite schema", "Path resolution", "Python Path", "projects_db", "fileread"]
timestamp: 2026-07-29T11:04:08.430586+00:00
source: agentmemory
session_id: 20260728_172854_00df48
importance: 3
confidence: 1
---
# Summary

The agent inspected the source code for the projects database implementation to understand how paths are resolved and how the SQLite schema is structured. This provides context for how projects are persisted within the Hermes CLI.

## Facts
- The projects database is stored at $HERMES_HOME/projects.db
- The database path is determined by get_hermes_home()
- The projects table uses a TEXT PRIMARY KEY named 'id' and a UNIQUE 'slug' column

## Concepts
- SQLite schema
- Path resolution
- Python Path
- projects_db

## Files
- `~/.hermes/hermes-agent/hermes_cli/projects_db.py`

_Importance: 3 · Confidence: 1_
