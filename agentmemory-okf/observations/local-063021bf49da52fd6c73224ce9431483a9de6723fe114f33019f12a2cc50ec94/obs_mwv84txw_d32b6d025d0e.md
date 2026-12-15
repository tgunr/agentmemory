---
type: CommandRun
title: Examine update_project function in projects_db.py
description: Reading lines 302-312 of the project database module
resource: agentmemory://observation/obs_mwv84txw_d32b6d025d0e
tags: ["sqlite3", "database patching", "Python optional types", "parent-child hierarchy", "commandrun"]
timestamp: 2026-11-24T21:45:58.676548+00:00
source: agentmemory
session_id: local-063021bf49da52fd6c73224ce9431483a9de6723fe114f33019f12a2cc50ec94
importance: 4
confidence: 1
---
# Summary

The user executed a sed command to inspect the implementation details of the `update_project` function. This reveals the logic for field patching and the distinction between None and empty strings for database updates.

## Facts
- The function `update_project` uses a sqlite3.Connection object.
- It performs a patch operation on top-level project fields: name, description, icon, color, board_slug, and parent_id.
- Empty strings ("") are used to clear specific fields (icon, color, board_slug), while None leaves them untouched.
- The function handles re-parenting via `parent_id` with logic to reject cycles and self-parenting.

## Concepts
- sqlite3
- database patching
- Python optional types
- parent-child hierarchy

## Files
- `~/.hermes/hermes-agent/hermes_cli/projects_db.py`

_Importance: 4 · Confidence: 1_
