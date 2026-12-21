---
type: file_edit
title: Add parent_id support with cycle detection to update_project
description: Introduces _ancestor_ids helper and re-parenting validation in SQLite project update logic
resource: agentmemory://observation/obs_mwure7y6_da7569abce56
tags: ["SQLite", "project hierarchy / re-parenting", "cycle detection", "ancestor traversal", "dynamic UPDATE field building", "patch semantics (None vs empty string)", "file_edit"]
timestamp: 2026-11-24T13:57:23.262658+00:00
source: agentmemory
session_id: local-3537f260e4f3f65824c47235144d8755353fc134eeab7fe15a70309f98a67d8d
importance: 6
confidence: 1
---
# Summary

The edit extends the project persistence layer to support a hierarchical project tree by adding a `parent_id` patchable field to `update_project`. A new `_ancestor_ids` helper walks the parent chain to prevent self-parenting and cycles by rejecting any parent that is already an ancestor of the project. This is important for maintaining referential integrity of the project hierarchy without a schema-level constraint.

## Facts
- Added `_ancestor_ids(conn, project_id) -> set[str]` which walks the `parent_id` chain upward via `SELECT parent_id FROM projects WHERE id = ?`, stopping at NULL/missing/duplicate ancestors.
- `update_project` gains a `parent_id: Optional[str] = None` keyword parameter for re-parenting.
- Validation: raises ValueError if parent project not found, if `parent_id == project_id` (self-parenting), or if `parent_id in ancestors` (cycle detection).
- parent_id is appended to the dynamic `fields` tuple list as `("parent_id", parent_id, parent_id)` and included in the generated UPDATE SET clause.
- Existing semantics preserved: None leaves a field untouched, "" clears icon/color/board_slug to NULL, empty name rejected, returns False when no fields provided.
- Cycle detection uses "project_id is an ancestor of parent_id" wording in the error message.

## Concepts
- SQLite
- project hierarchy / re-parenting
- cycle detection
- ancestor traversal
- dynamic UPDATE field building
- patch semantics (None vs empty string)

_Importance: 6 · Confidence: 1_
