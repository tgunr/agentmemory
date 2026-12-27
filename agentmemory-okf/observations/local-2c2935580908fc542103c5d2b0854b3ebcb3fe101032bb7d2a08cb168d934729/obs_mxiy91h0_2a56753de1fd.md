---
type: CommandRun
title: Inspect parent_id logic in projects_db.py git history
description: Ran git show d32cea51ac on hermes_cli/projects_db.py
resource: agentmemory://observation/obs_mxiy91h0_2a56753de1fd
tags: ["project parent_id re-parenting", "project nesting hierarchy", "sqlite projects table", "git show file inspection", "commandrun"]
timestamp: 2026-12-11T12:15:47.124901+00:00
source: agentmemory
session_id: local-2c2935580908fc542103c5d2b0854b3ebcb3fe101032bb7d2a08cb168d934729
importance: 5
confidence: 1
---
# Summary

A terminal command inspected the git history of hermes_cli/projects_db.py to review how parent_id is handled during project creation and updates. The output confirms projects can be nested under a parent project or made top-level, with _resolve_parent used to validate the parent. This matters for understanding the project hierarchy and re-parenting logic.

## Facts
- Command ran in ~/.hermes/hermes-agent at commit d32cea51ac
- Lines 245-275 show project creation resolving parent_id via _resolve_parent and inserting into projects table
- update_project function located around lines 312-334 handles parent_id re-parenting
- parent_id accepts an id or slug; empty string makes the project top-level; nesting under another project is supported
- update path calls _resolve_parent(conn, parent_id, child_id=project_id) to prevent cycles

## Concepts
- project parent_id re-parenting
- project nesting hierarchy
- sqlite projects table
- git show file inspection

## Files
- `hermes_cli/projects_db.py`

_Importance: 5 · Confidence: 1_
