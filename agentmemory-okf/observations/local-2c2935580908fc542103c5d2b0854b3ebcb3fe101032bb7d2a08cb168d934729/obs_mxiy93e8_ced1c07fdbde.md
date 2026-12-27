---
type: CommandRun
title: Inspected git history of hermes_cli/projects_db.py
description: Viewed _resolve_parent and update_project regions from commit d32cea51ac
resource: agentmemory://observation/obs_mxiy93e8_ced1c07fdbde
tags: ["SQLite project hierarchy", "parent slug/id resolution", "cycle detection in nested projects", "partial update with NULL clearing", "git show file inspection", "commandrun"]
timestamp: 2026-12-11T12:15:49.616824+00:00
source: agentmemory
session_id: local-2c2935580908fc542103c5d2b0854b3ebcb3fe101032bb7d2a08cb168d934729
importance: 5
confidence: 1
---
# Summary

A terminal command used git show to extract the _resolve_parent function and the update_project body from hermes_cli/projects_db.py at commit d32cea51ac. This reveals how the SQLite-backed project hierarchy resolves parents, prevents nesting cycles, and applies partial updates with NULL-clearing semantics. The inspection succeeded with exit code 0 and no error.

## Facts
- Command ran in ~/.hermes/hermes-agent against commit d32cea51ac
- _resolve_parent(conn, parent, child_id=None) -> str resolves a parent id or slug to a project id
- _resolve_parent raises ValueError if parent not found, or if child would nest under itself or a descendant (cycle guard via _ancestor_ids)
- update_project accepts name, description, icon, color, board_slug, and parent_id keyword args
- An empty string for icon/color/board_slug stores NULL; parent_id == "" clears the parent to NULL
- update_project validates non-empty name, normalizes board_slug, and returns False if no fields to update

## Concepts
- SQLite project hierarchy
- parent slug/id resolution
- cycle detection in nested projects
- partial update with NULL clearing
- git show file inspection

## Files
- `hermes_cli/projects_db.py`

_Importance: 5 · Confidence: 1_
