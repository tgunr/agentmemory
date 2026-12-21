---
type: file_edit
title: Updated project-workspace-setup skill to v2.0.0
description: Hermes Desktop skill defining project workspace scaffolding and registry rules
resource: agentmemory://observation/obs_mwz7umqj_fd623b2e54dc
tags: ["project workspace setup", "SQLite project registry", "clarify-first workflow", "project nesting via parent_id", "skill versioning", "desktop_project tool", "file_edit"]
timestamp: 2026-11-27T16:49:07.483835+00:00
source: agentmemory
session_id: local-a1c8daa656ac76f7d4002dc0f4c350fa2cc704db0891fa8482711b69ef0eac5c
importance: 6
confidence: 1
---
# Summary

The project-workspace-setup skill was patched to v2.0.0, consolidating workspace setup guidance around the SQLite registry ~/.hermes/projects.db and enforcing a clarify-first workflow before creating any directories or project metadata. The update retires profiles/projects.yaml and fixes /Volumes/projects as the canonical project root. These rules prevent split metadata and incorrect project locations when scaffolding new workspaces.

## Facts
- Skill project-workspace-setup was patched to version 2.0.0 with tags project, workspace, setup, brief.
- Canonical project registry is SQLite database ~/.hermes/projects.db with tables projects (id, slug, name, description, primary_path, parent_id, archived), project_folders (project_id, path, label, is_primary), and project_meta (active project, discovery policy).
- profiles/projects.yaml files are retired; do not read, write, or consult them — all project metadata lives in projects.db.
- /Volumes/projects is the canonical project root; defaults must not use iCloud, Nextcloud, or ~/Documents.
- Workflow requires a single clarify call before any creation: ask project name/description/existing sources, category, parent project, and folder location; missing answers must trigger re-ask, never guessing or falling back to a home or profile directory.
- Category choices are software/app, making/CNC, writing/research, and other (described).
- Nesting uses projects.parent_id; a nested project default path is parent_primary_path/PROJECT_NAME and a top-level default is /Volumes/projects/PROJECT_NAME.
- The desktop_project tool creates and switches projects; direct SQLite is used for queries, updates, and setting parent_id since the tool does not expose nesting.

## Concepts
- project workspace setup
- SQLite project registry
- clarify-first workflow
- project nesting via parent_id
- skill versioning
- desktop_project tool

_Importance: 6 · Confidence: 1_
