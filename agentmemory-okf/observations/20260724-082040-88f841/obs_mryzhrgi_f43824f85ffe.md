---
type: FileRead
title: Read Project Sidebar and Consolidation Reference
description: Workspace context for project management and sidebar synchronization
resource: agentmemory://observation/obs_mryzhrgi_f43824f85ffe
tags: ["SQLite schema design", "Single Source of Truth (SSOT)", "backend-driven UI", "RPC (Remote Procedure Call)", "project registration", "fileread"]
timestamp: 2026-07-24T13:36:38.460202+00:00
source: agentmemory
session_id: 20260724_082040_88f841
importance: 7
confidence: 1
---
# Summary

The user retrieved documentation regarding the architecture and management of the Hermes project sidebar. This knowledge is critical for understanding how projects are registered in the SQLite backend and how sessions are automatically associated with them.

## Facts
- The Hermes Desktop Projects sidebar is backed by a global SQLite database at `~/.hermes/projects.db`.
- Sidebar visibility for sessions is determined automatically by matching session `cwd` or `git_repo_root` against `project_folders.path` in `projects.db`.
- Projects consist of a primary folder (source code) and secondary folders (operational metadata).
- The project tree is built on the backend via `tui_gateway/project_tree.py` and exposed through RPCs (`projects.tree`, `projects.project_sessions`).
- The Electron app is a thin renderer; troubleshooting should focus on backend data first.

## Concepts
- SQLite schema design
- Single Source of Truth (SSOT)
- backend-driven UI
- RPC (Remote Procedure Call)
- project registration

## Files
- `references/projects-sidebar-and-consolidation.md`
- `~/.hermes/projects.db`
- `~/.hermes/state.db`
- `tui_gateway/project_tree.py`

_Importance: 7 · Confidence: 1_
