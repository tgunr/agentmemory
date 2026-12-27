---
type: file_edit
title: Add _resolve_parent function to projects_db.py
description: Patch applied to hermes_cli/projects_db.py
resource: agentmemory://observation/obs_mxiy9cms_0947dfdd57cd
tags: ["Python", "SQLite", "project hierarchy cycle detection", "slug-to-id resolution", "file_edit"]
timestamp: 2026-12-11T12:16:01.588831+00:00
source: agentmemory
session_id: local-2c2935580908fc542103c5d2b0854b3ebcb3fe101032bb7d2a08cb168d934729
importance: 5
confidence: 1
---
# Summary

A patch inserted the _resolve_parent helper into projects_db.py after the ancestors-returning block. The function looks up a parent by id or slug, validates existence, rejects self-nesting and nesting under any descendant via _ancestor_ids, and returns the stable project id. This ensures project hierarchy integrity is independent of slug renames.

## Facts
- Added function _resolve_parent(conn, parent, child_id=None) to /Users/davec/.hermes/hermes-agent/hermes_cli/projects_db.py
- Function resolves a parent project id or slug to a project id with cycle detection
- Raises ValueError if parent project not found or if nesting would create a self-reference or descendant loop
- Stored parent value is always the project's id, so slug renames never orphan children
- Patch succeeded; lint status ok; files_modified: [/Users/davec/.hermes/hermes-agent/hermes_cli/projects_db.py]

## Concepts
- Python
- SQLite
- project hierarchy cycle detection
- slug-to-id resolution

## Files
- `/Users/davec/.hermes/hermes-agent/hermes_cli/projects_db.py`

_Importance: 5 · Confidence: 1_
