---
type: CommandRun
title: Inspected project DB lookup and RPC create parent_id usage
description: hermes-agent: projects_db.py get_project and tui_gateway/methods_projects.py project creation
resource: agentmemory://observation/obs_mxiy8sw1_66a868e97b54
tags: ["SQLite project lookup by id or slug", "cross-profile read-only project access", "RPC project creation with parent_id", "commandrun"]
timestamp: 2026-12-11T12:15:36.001349+00:00
source: agentmemory
session_id: local-2c2935580908fc542103c5d2b0854b3ebcb3fe101032bb7d2a08cb168d934729
importance: 5
confidence: 1
---
# Summary

Inspected project lookup logic and RPC project creation to understand how parent_id is threaded through project creation and how cross-profile project reads are isolated to read-only identity fields. This matters because boards are shared across agents while projects are per-agent, so cross-profile references must never mutate foreign stores.

## Facts
- Command ran in ~/.hermes/hermes-agent, exit_code 0, duration 82ms, no error
- projects_db.py lines 295-320 show get_project(conn, id_or_slug) looking up by id then slug, returning Optional[Project]
- _profile_project_rows(profile, where, params) performs read-only cross-profile project reads from another agent's store, only identity + primary path columns
- tui_gateway/methods_projects.py line 79 uses _pick for create including "parent_id"
- tui_gateway/methods_projects.py line 101 uses **_pick for create including "parent_id" alongside slug, primary_path, description, icon, color, board_slug

## Concepts
- SQLite project lookup by id or slug
- cross-profile read-only project access
- RPC project creation with parent_id

## Files
- `~/.hermes/hermes-agent/hermes_cli/projects_db.py`
- `~/.hermes/hermes-agent/tui_gateway/methods_projects.py`

_Importance: 5 · Confidence: 1_
