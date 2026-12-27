---
type: file_edit
title: Add _resolve_parent function to projects_db.py
description: Patch inserted parent-resolution validation into projects_db.py
resource: agentmemory://observation/obs_mxiyynbc_2ba4db446d02
tags: ["project hierarchy validation", "parent resolution by id or slug", "cycle prevention in nested projects", "file_edit"]
timestamp: 2026-12-11T12:35:41.832038+00:00
source: agentmemory
session_id: local-2c2935580908fc542103c5d2b0854b3ebcb3fe101032bb7d2a08cb168d934729
importance: 5
confidence: 1
---
# Summary

A patch tool call inserted the _resolve_parent helper into projects_db.py after the existing ancestor-traversal code. The function resolves a parent identifier (id or slug) to a project id, validates existence, and prevents a project from nesting under itself or any descendant, protecting against orphaned children when slugs change. The edit succeeded cleanly with lint passing.

## Facts
- Added _resolve_parent(conn: sqlite3.Connection, parent: str, child_id: Optional[str] = None) -> str to /Users/davec/.hermes/hermes-agent/hermes_cli/projects_db.py
- Function looks up project by id or slug, raises ValueError if not found or if nesting would create a cycle/self-reference
- Stored parent value is always the project id, so slug renames do not orphan children
- Patch applied successfully with lint status ok and no errors (duration 1626 ms)

## Concepts
- project hierarchy validation
- parent resolution by id or slug
- cycle prevention in nested projects

## Files
- `/Users/davec/.hermes/hermes-agent/hermes_cli/projects_db.py`

_Importance: 5 · Confidence: 1_
