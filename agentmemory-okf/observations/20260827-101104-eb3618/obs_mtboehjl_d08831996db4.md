---
type: Observation
title: Hermes Projects sidebar architecture documented
description: skill_view of hermes-workspace-context from references/projects-sidebar-and-consolidation.md
resource: agentmemory://observation/obs_mtboehjl_d08831996db4
tags: ["hermes-workspace-context", "projects.db schema", "session-project association", "SQLite database", "tui_gateway/project_tree.py", "observation"]
timestamp: 2026-08-27T15:26:52.493764+00:00
source: agentmemory
session_id: 20260827_101104_eb3618
importance: 5
confidence: 1
---
# Summary

The skill_view tool returned documentation describing the Hermes Desktop Projects sidebar architecture. It clarifies that per-profile SQLite databases are the source of truth, session-to-project linking is automatic based on directory paths, and backend project tree logic in tui_gateway/project_tree.py drives the sidebar data while the Electron frontend only renders it.

## Facts
- Hermes Desktop Projects sidebar is backed by per-profile ~/.hermes/profiles/<name>/projects.db files; the global ~/.hermes/projects.db exists but is not read by the running gateway
- Schema: projects table (id, slug, name, description, icon, color, board_slug, primary_path, created_at, archived) and project_folders table (project_id, path, label, is_primary, added_at)
- Sessions appear under a project automatically when cwd or git_repo_root falls under any project_folders.path; empty cwd sessions do not match and can be backfilled via sqlite3 UPDATE on ~/.hermes/state.db
- A Python bulk registration script is provided for inserting projects with primary and secondary folders into projects.db
- Project tree is built authoritatively on the backend in tui_gateway/project_tree.py via projects.tree and projects.project_sessions RPCs; the Electron app is a thin renderer

## Concepts
- hermes-workspace-context
- projects.db schema
- session-project association
- SQLite database
- tui_gateway/project_tree.py

## Files
- `references/projects-sidebar-and-consolidation.md`
- `~/.hermes/profiles/<name>/projects.db`
- `~/.hermes/projects.db`
- `~/.hermes/state.db`
- `tui_gateway/project_tree.py`

_Importance: 5 · Confidence: 1_
