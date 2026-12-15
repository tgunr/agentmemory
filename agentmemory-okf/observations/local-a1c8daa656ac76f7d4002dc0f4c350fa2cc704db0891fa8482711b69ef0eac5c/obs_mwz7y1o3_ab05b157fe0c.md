---
type: discovery
title: Skill Discovery: Project Workspace Setup
description: Retrieved documentation for project initialization via Hermes Desktop Projects
resource: agentmemory://observation/obs_mwz7y1o3_ab05b157fe0c
tags: ["project workspace setup", "SQLite registry", "project nesting", "Hermes Desktop Projects", "discovery"]
timestamp: 2026-11-27T16:51:46.803020+00:00
source: agentmemory
session_id: local-a1c8daa656ac76f7d4002dc0f4c350fa2cc704db0891fa8482711b69ef0eac5c
importance: 7
confidence: 1
---
# Summary

The agent retrieved the 'project-workspace-setup' skill documentation. This defines the mandatory workflow for creating new projects in the Hermes system, emphasizing the use of the SQLite registry over deprecated YAML files and the requirement for user clarification before directory or database modification.

## Facts
- Canonical project registry is located at `~/.hermes/projects.db` (SQLite).
- `projects.yaml` files under `profiles/` are retired; all metadata is in the SQLite DB.
- Canonical project root is `/Volumes/projects`.
- The setup process requires clarifying Project Name, Category, Parent Project, and Folder Location before any execution.
- Nesting is managed via `parent_id` in the `projects` table.

## Concepts
- project workspace setup
- SQLite registry
- project nesting
- Hermes Desktop Projects

## Files
- `~/.hermes/projects.db`

_Importance: 7 · Confidence: 1_
