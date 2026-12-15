---
type: CommandRun
title: Discovery of project management implementation
description: Searching for parent/child project relationships and database schema
resource: agentmemory://observation/obs_mwwkozwn_c677eaedf470
tags: ["SQLite schema", "Hierarchical projects", "State management", "TypeScript/React frontend", "commandrun"]
timestamp: 2026-11-25T20:25:21.095267+00:00
source: agentmemory
session_id: local-cd5c857e25f50226fcaf6d2cfb6c84761a5478ae08310bee68f7ec05a040f33d
importance: 6
confidence: 1
---
# Summary

The agent executed a complex command string to trace how projects and their hierarchies are managed across the CLI, database, and desktop application. This provides a map of the data flow from the SQLite backend to the React/TypeScript frontend.

## Facts
- The 'projects' table in ~/.hermes/projects.db contains a 'parent_id' column (TEXT).
- Found project 'equipment' with ID 'p_4862a180' and path '/Volumes/projects/Equipment'.
- Relevant files include hermes_cli/projects_cmd.py, projects_db.py, and desktop store files like apps/desktop/src/store/projects.ts.
- Desktop UI components for projects are located in apps/desktop/src/app/chat/sidebar/project-dialog.tsx.

## Concepts
- SQLite schema
- Hierarchical projects
- State management
- TypeScript/React frontend

## Files
- `~/.hermes/projects.db`
- `hermes_cli/projects_db.py`
- `apps/desktop/src/store/projects.ts`
- `apps/desktop/src/app/chat/sidebar/project-dialog.tsx`

_Importance: 6 · Confidence: 1_
