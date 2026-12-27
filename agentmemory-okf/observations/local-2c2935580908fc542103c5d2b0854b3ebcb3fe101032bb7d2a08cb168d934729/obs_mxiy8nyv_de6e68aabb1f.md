---
type: Search
title: Inspected create_project and parent_id logic in projects_db.py
description: grep of hermes_cli/projects_db.py for project creation and parent resolution
resource: agentmemory://observation/obs_mxiy8nyv_de6e68aabb1f
tags: ["project hierarchy", "parent_id", "自作循环防止", "SQLite foreign key", "search"]
timestamp: 2026-12-11T12:15:29.623080+00:00
source: agentmemory
session_id: local-2c2935580908fc542103c5d2b0854b3ebcb3fe101032bb7d2a08cb168d934729
importance: 4
confidence: 1
---
# Summary

A terminal grep was run to inspect the create_project function and parent_id handling in the Hermes projects database module. The code confirms hierarchical project support with foreign-key reference to projects(id), validation that a parent exists, and rejection of self-parenting. Cycle rejection is documented but the visible code only shows the self-parent check.

## Facts
- File inspected: ~/.hermes/hermes-agent/hermes_cli/projects_db.py
- create_project defined at line 226; accepts parent_id: Optional[str] = None
- Docstring states parent_id must reference existing project; self-parenting and cycles are rejected
- Lines 253-256: parent_id validated via get_project(conn, parent_id); ValueError raised if parent not found
- Lines 257-258: self-parenting explicitly rejected (parent_id == pid)
- Schema line 39: parent_id TEXT REFERENCES projects(id)
- _OPTIONAL_PROJECT_COLUMNS at line 80 includes parent_id

## Concepts
- project hierarchy
- parent_id
- 自作循环防止
- SQLite foreign key

## Files
- `~/.hermes/hermes-agent/hermes_cli/projects_db.py`

_Importance: 4 · Confidence: 1_
