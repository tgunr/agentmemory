---
type: discovery
title: Git commit analysis for project scoping
description: Reviewing commit 73bec88bd1 for profile-based repo scoping
resource: agentmemory://observation/obs_mwgxxovw_c30802b56ca0
tags: ["multi-tenancy", "database schema migration", "data isolation", "profile scoping", "sqlite3", "discovery"]
timestamp: 2026-11-14T21:51:42.906127+00:00
source: agentmemory
session_id: local-c79a1792a581ab52288ff7977f9a6791a4872a595f133ed8252418add438aa0e
importance: 7
confidence: 1
---
# Summary

The user inspected a specific git commit to understand how repository discovery is scoped to user profiles. This reveals that the database schema and insertion logic were modified to prevent cross-profile data leakage.

## Facts
- Commit 73bec88bd1 fixes repo leaking between profiles.
- The `discovered_repos` table in `hermes_cli/projects_db.py` was updated to include a `profile` column.
- `record_discovered_repos` now accepts an optional `profile` parameter, defaulting to the active profile via `_active_profile()`.
- The `replace` flag in `record_discovered_repos` now only deletes rows matching the specific profile rather than clearing the entire table.

## Concepts
- multi-tenancy
- database schema migration
- data isolation
- profile scoping
- sqlite3

## Files
- `hermes_cli/projects_db.py`
- `tui_gateway/methods_projects.py`
- `tests/hermes_cli/test_projects_db.py`

_Importance: 7 · Confidence: 1_
