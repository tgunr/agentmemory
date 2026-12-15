---
type: file_edit
title: Update projects skill documentation
description: Clarifying project nesting discrepancies between CLI and Desktop sidebar
resource: agentmemory://observation/obs_ms63died_2f7a8f8e3343
tags: ["project nesting", "SQLite schema migration", "hierarchical data structures", "longest-prefix match", "two-project-systems", "file_edit"]
timestamp: 2026-07-29T12:59:41.795151+00:00
source: agentmemory
session_id: 20260729_063034_d5fbde
importance: 7
confidence: 1
---
# Summary

The documentation for the 'projects' skill was patched to explicitly distinguish between the CLI's hierarchical project system and the Desktop sidebar's flat project system. This prevents user confusion regarding project nesting capabilities in the UI.

## Facts
- Two independent project systems exist: `projects.yaml` (CLI/nesting support) and `projects.db` (Desktop sidebar/flat schema).
- `projects.yaml` nesting does NOT propagate to the Desktop sidebar because `projects.db` lacks a `parent_id` column.
- Desktop sidebar grouping relies on `cwd` longest-prefix matches in `state.db` and `link-session` associations.
- Enabling sidebar hierarchy requires patching `hermes_cli/projects_db.py`, `tui_gateway/project_tree.py`, and the `SidebarProjectTree` frontend interface.

## Concepts
- project nesting
- SQLite schema migration
- hierarchical data structures
- longest-prefix match
- two-project-systems

## Files
- `projects.yaml`
- `~/.hermes/profiles/<name>/projects.db`
- `tui_gateway/project_tree.py`
- `hermes_cli/projects_db.py`
- `workspace-groups.ts`

_Importance: 7 · Confidence: 1_
