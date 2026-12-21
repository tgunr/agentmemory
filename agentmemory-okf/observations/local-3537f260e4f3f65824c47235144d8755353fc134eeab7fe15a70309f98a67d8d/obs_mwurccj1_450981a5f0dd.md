---
type: FileRead
title: Read project update and lookup logic in projects_db.py
description: Inspected lines 278-307 of 526 in the project database module
resource: agentmemory://observation/obs_mwurccj1_450981a5f0dd
tags: ["SQLite", "partial update", "slug lookup", "Python", "project database", "fileread"]
timestamp: 2026-11-24T13:55:55.885576+00:00
source: agentmemory
session_id: local-3537f260e4f3f65824c47235144d8755353fc134eeab7fe15a70309f98a67d8d
importance: 2
confidence: 1
---
# Summary

The agent read the lookup and partial-update implementation in projects_db.py. This establishes how project identifiers are resolved and how optional fields are patched and cleared in SQLite.

## Facts
- Lookup resolves a project by id first, then by lowercased slug, returning None if no row matches.
- update_project accepts project_id plus optional name, description, icon, color, and board_slug keyword-only fields.
- Only non-None arguments are applied; empty strings clear icon, color, and board_slug to NULL, while None leaves them untouched.
- Empty project names raise ValueError; board_slug is normalized when non-empty.
- If no fields are provided, update_project returns False.
- File is 526 lines and 23036 bytes; the read was truncated and the next offset is 308.

## Concepts
- SQLite
- partial update
- slug lookup
- Python
- project database

## Files
- `/Users/davec/.hermes/hermes-agent/hermes_cli/projects_db.py`

_Importance: 2 · Confidence: 1_
