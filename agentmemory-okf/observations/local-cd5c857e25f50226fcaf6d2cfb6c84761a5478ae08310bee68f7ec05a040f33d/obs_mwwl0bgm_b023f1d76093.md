---
type: file_edit
title: Refactor project hierarchy and deletion logic
description: Updating projects_db.py to improve parent resolution and handle deletions
resource: agentmemory://observation/obs_mwwl0bgm_b023f1d76093
tags: ["slug-based resolution", "cycle detection", "hierarchical data management", "orphan prevention", "SQLite transaction management", "file_edit"]
timestamp: 2026-11-25T20:34:09.286693+00:00
source: agentmemory
session_id: local-cd5c857e25f50226fcaf6d2cfb6c84761a5478ae08310bee68f7ec05a040f33d
importance: 7
confidence: 1
---
# Summary

The project hierarchy management in `projects_db.py` was refactored to support slug-based parent references and safer deletions. This change ensures that deleting a project doesn't fail due to foreign key constraints by automatically promoting child projects.

## Facts
- Introduced `_resolve_parent` helper to allow parent identification via ID or slug.
- Refactored `create_project` and `update_project` to use the new resolution helper.
- Implemented cycle detection and self-parenting prevention within `_resolve_parent`.
- Modified `delete_project` to prevent orphan errors by re-parenting children to the deleted project's parent before deletion.

## Concepts
- slug-based resolution
- cycle detection
- hierarchical data management
- orphan prevention
- SQLite transaction management

## Files
- `/Users/davec/.hermes/.git/modules/hermes-agent/.worktrees/merge-project/hermes_cli/projects_db.py`

_Importance: 7 · Confidence: 1_
