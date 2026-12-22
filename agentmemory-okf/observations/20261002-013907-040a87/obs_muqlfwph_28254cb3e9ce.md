---
type: FileRead
title: Projects sidebar SQLite schema and session matching
description: Reference doc for per-profile projects.db and automatic sidebar session association
resource: agentmemory://observation/obs_muqlfwph_28254cb3e9ce
tags: ["Hermes Desktop Projects sidebar", "SQLite projects.db schema", "session cwd and git_repo_root association", "tui_gateway/project_tree.py backend RPCs", "projects.yaml consolidation avoidance", "fileread"]
timestamp: 2026-10-02T06:40:14.931349+00:00
source: agentmemory
session_id: 20261002_013907_040a87
importance: 4
confidence: 1
---
# Summary

Read a reference document about the Hermes Desktop Projects sidebar storage and session association. It documents per-profile SQLite project databases, folder roles, automatic matching through cwd or git_repo_root, and backend project tree RPCs. This is useful for debugging sidebar visibility or registering projects without reintroducing a disconnected projects.yaml.

## Facts
- Hermes Desktop Projects sidebar is backed by per-profile projects.db files under ~/.hermes/profiles/, with one per profile; the global ~/.hermes/projects.db exists but may not be the store the running gateway reads, so verify the active store before editing.
- A retired projects skill maintained a parallel projects.yaml disconnected from the sidebar; do not revive that disconnected-project pattern.
- The projects table has columns id TEXT PRIMARY KEY, slug TEXT UNIQUE, name, description, icon, color, board_slug, primary_path, created_at INTEGER, and archived INTEGER.
- The project_folders table has project_id, path, label, is_primary INTEGER, added_at INTEGER, and PRIMARY KEY (project_id, path).
- Primary folders are the source or canonical project root opened in an editor; secondary folders hold operational metadata such as runbooks, notes, and scripts.
- A session appears under a project automatically when its cwd from ~/.hermes/state.db or git_repo_root falls under any project_folders.path value; there is no explicit session-linking step for sidebar visibility.
- Sessions with an empty cwd will not match a project; backfill cwd with a sqlite3 UPDATE on the sessions table using the session id and the project path.
- A listing query joins projects to project_folders on p.id = pf.project_id, selecting p.name, pf.path, pf.label, and pf.is_primary ordered by p.name.
- A bulk registration Python script inserts projects with generated uuid4 ids when slugs are new and uses INSERT OR REPLACE for project_folders, creates folder paths with os.makedirs, and reuses a projects list with name, slug, description, and (path, label, is_primary) folders.
- Debug sidebar by isolating backend vs frontend first; the project tree is built authoritatively on the backend in tui_gateway/project_tree.py and exposed via gateway RPCs projects.tree and projects.project_sessions; the observed reference was truncated in its Electron frontend debugging section.

## Concepts
- Hermes Desktop Projects sidebar
- SQLite projects.db schema
- session cwd and git_repo_root association
- tui_gateway/project_tree.py backend RPCs
- projects.yaml consolidation avoidance

## Files
- `/Users/davec/.hermes/profiles/designer/skills/autonomous-ai-agents/hermes-workspace-context/references/projects-sidebar-and-consolidation.md`

_Importance: 4 · Confidence: 1_
