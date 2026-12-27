---
type: FileRead
title: Hermes Projects sidebar backed by per-profile SQLite projects.db
description: Reference doc on projects.db schema, session association, and backend project tree
resource: agentmemory://observation/obs_mupx1fpo_daaf4f12d9bd
tags: ["SQLite projects.db schema", "Hermes sidebar session association", "tui_gateway/project_tree.py backend RPC", "fileread"]
timestamp: 2026-10-01T19:17:08.936806+00:00
source: agentmemory
session_id: 20261001_132750_ad16bd
importance: 5
confidence: 1
---
# Summary

Read the Hermes projects sidebar reference documentation describing how the Desktop sidebar associates sessions with projects through per-profile SQLite databases. The doc explains the schema, automatic session matching via cwd/git_repo_root path prefixes, direct database management, and that the backend tui_gateway/project_tree.py authoritatively builds the project tree via RPCs.

## Facts
- The Hermes Desktop Projects sidebar is backed by per-profile ~/.hermes/profiles/<name>/projects.db files; the global ~/.hermes/projects.db is not what the running gateway reads.
- Schema includes projects (id, slug, name, description, icon, color, board_slug, primary_path, created_at, archived) and project_folders (project_id, path, label, is_primary, added_at).
- A session appears under a project automatically when its cwd or git_repo_root falls under any project_folders.path; empty cwd prevents sidebar visibility.
- The project tree is built authoritatively on the backend in tui_gateway/project_tree.py via projects.tree and projects.project_sessions RPCs.
- A bulk registration Python script inserts projects and project_folders rows into ~/.hermes/projects.db with UUID ids and timestamps.

## Concepts
- SQLite projects.db schema
- Hermes sidebar session association
- tui_gateway/project_tree.py backend RPC

## Files
- `/Users/davec/.hermes/skills/autonomous-ai-agents/hermes-workspace-context/references/projects-sidebar-and-consolidation.md`

_Importance: 5 · Confidence: 1_
