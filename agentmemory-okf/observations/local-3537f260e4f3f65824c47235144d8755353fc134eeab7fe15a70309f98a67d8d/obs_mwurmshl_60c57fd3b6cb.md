---
type: FileRead
title: Read projects_db.py parent_id and cycle detection logic
description: Lines 314-338 of /Users/davec/.hermes/hermes-agent/hermes_cli/projects_db.py
resource: agentmemory://observation/obs_mwurmshl_60c57fd3b6cb
tags: ["cycle detection", "project hierarchy", "parent_id", "slug normalization", "database update", "fileread"]
timestamp: 2026-11-24T14:04:03.129204+00:00
source: agentmemory
session_id: local-3537f260e4f3f65824c47235144d8755353fc134eeab7fe15a70309f98a67d8d
importance: 4
confidence: 1
---
# Summary

The agent read lines 314-338 of projects_db.py, revealing project parent assignment logic that includes cycle detection by walking ancestor IDs to prevent circular references. The code also constructs field tuples for updating name, description, icon, color, and board_slug, treating empty strings as NULL clears. Output was truncated at line 338 of 561, with continuation possible at offset 339.

## Facts
- File path: /Users/davec/.hermes/hermes-agent/hermes_cli/projects_db.py
- Read lines 314-338 of 561 total lines; file size 24605 bytes
- Tool: read_file, duration 6ms, status ok, no error
- Code sets parent_id with empty string clearing parent to None (unparent)
- Cycle detection uses _ancestor_ids(conn, parent_id); raises ValueError if project_id is an ancestor of proposed parent
- A project cannot be its own parent; raises ValueError if parent_id == project_id
- fields built for name, description, icon, color, board_slug; empty string clears icon/color/board_slug to NULL
- Output truncated; hint suggests continuing at offset=339

## Concepts
- cycle detection
- project hierarchy
- parent_id
- slug normalization
- database update

## Files
- `/Users/davec/.hermes/hermes-agent/hermes_cli/projects_db.py`

_Importance: 4 · Confidence: 1_
