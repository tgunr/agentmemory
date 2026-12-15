---
type: FileRead
title: Read projects_db.py database logic
description: Examining project and folder management functions
resource: agentmemory://observation/obs_ms61r5r2_a4ba2614bf08
tags: ["sqlite3", "slug normalization", "database transactions", "patch updates", "fileread"]
timestamp: 2026-07-29T12:14:19.221142+00:00
source: agentmemory
session_id: 20260729_063034_d5fbde
importance: 5
confidence: 1
---
# Summary

The agent read the implementation of project and folder management in the projects database module. This reveals the schema interaction patterns for projects, slugs, and folder assignments.

## Facts
- get_project looks up projects by id or slug (case-insensitive).
- update_project allows patching name, description, icon, color, and board_slug.
- update_project distinguishes between None (no change) and empty string (clear value).
- add_folder inserts into project_folders and handles primary folder logic.
- The system uses sqlite3 and a write_txn context manager for transactions.

## Concepts
- sqlite3
- slug normalization
- database transactions
- patch updates

## Files
- `/Users/davec/.hermes/hermes-agent/hermes_cli/projects_db.py`

_Importance: 5 · Confidence: 1_
