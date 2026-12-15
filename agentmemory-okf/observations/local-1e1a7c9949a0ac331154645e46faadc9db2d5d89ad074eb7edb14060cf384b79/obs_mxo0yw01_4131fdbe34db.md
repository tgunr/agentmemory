---
type: CommandRun
title: Inspect Hermes database files
description: Listing contents of ~/.hermes/ directory
resource: agentmemory://observation/obs_mxo0yw01_4131fdbe34db
tags: ["SQLite database", "data persistence", "file system inspection", "commandrun"]
timestamp: 2026-12-15T01:30:43.201497+00:00
source: agentmemory
session_id: local-1e1a7c9949a0ac331154645e46faadc9db2d5d89ad074eb7edb14060cf384b79
importance: 3
confidence: 1
---
# Summary

The user executed a command to list files in the ~/.hermes directory to understand the application's persistence layer. This reveals the structure of the local databases used by the Hermes system, including state and project tracking.

## Facts
- The ~/.hermes/ directory contains several SQLite database files
- kanban.db and projects.db are present
- state.db is the largest file (approx. 815 MB)
- sessions.db is empty (0 bytes)
- shared-state.db and state.db have restricted permissions (600)

## Concepts
- SQLite database
- data persistence
- file system inspection

## Files
- `~/.hermes/kanban.db`
- `~/.hermes/projects.db`
- `~/.hermes/sessions.db`
- `~/.hermes/shared-state.db`
- `~/.hermes/state.db`
- `~/.hermes/verification_evidence.db`

_Importance: 3 · Confidence: 1_
