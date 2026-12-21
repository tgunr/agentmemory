---
type: FileRead
title: Read projects_db.py lines 330-354
description: Hermes CLI project database module
resource: agentmemory://observation/obs_mwurmwwi_bf0b9ec09bc0
tags: ["SQLite database operations", "parameterized SQL queries", "database transaction management", "proyectos_db", "fileread"]
timestamp: 2026-11-24T14:04:08.850409+00:00
source: agentmemory
session_id: local-3537f260e4f3f65824c47235144d8755353fc134eeab7fe15a70309f98a67d8d
importance: 3
confidence: 1
---
# Summary

Read a section of the Hermes CLI projects database module showing the project update logic and the start of the add_folder function. The code uses parameterized SQLite queries within a transaction context manager to update project fields, converting empty strings to NULL for icon/color/board_slug. This reveals the data access pattern used by the Hermes agent for project persistence.

## Facts
- File path: /Users/davec/.hermes/hermes-agent/hermes_cli/projects_db.py
- Read offset 330, limit 25, showing lines 330-354 of 561 total lines
- File size: 24605 bytes, not truncated content shown but file continues beyond line 354
- Code shows dynamic UPDATE projects SET ... WHERE id = ? with parameterized fields
- Fields handled: name, description, icon, color, board_slug, parent_id
- Empty string values converted to None for icon, color, board_slug columns
- _execute_rowcount helper runs write statements inside write_txn context manager and returns affected row count
- add_folder function definition begins at line 353
- Operation status: ok, no error, duration 6ms

## Concepts
- SQLite database operations
- parameterized SQL queries
- database transaction management
- proyectos_db

## Files
- `/Users/davec/.hermes/hermes-agent/hermes_cli/projects_db.py`

_Importance: 3 · Confidence: 1_
