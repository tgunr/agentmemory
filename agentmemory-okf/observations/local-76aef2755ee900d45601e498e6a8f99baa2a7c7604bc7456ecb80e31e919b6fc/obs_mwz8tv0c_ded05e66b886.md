---
type: discovery
title: Viewed project-new skill definition for workspace creation
description: skill_view returned project-new v2.0.0 documentation
resource: agentmemory://observation/obs_mwz8tv0c_ded05e66b886
tags: ["project workspace setup", "SQLite project registry", "Hermes Desktop Projects", "clarify workflow", "discovery"]
timestamp: 2026-11-27T17:16:31.164507+00:00
source: agentmemory
session_id: local-76aef2755ee900d45601e498e6a8f99baa2a7c7604bc7456ecb80e31e919b6fc
importance: 5
confidence: 1
---
# Summary

The agent retrieved the project-new skill definition, which governs how new project workspaces are created in the Hermes Desktop Projects system. It establishes that project metadata is stored in a SQLite database at ~/.hermes/projects.db (not retired YAML files), requires a clarification step before any creation, and designates /Volumes/projects as the canonical project root.

## Facts
- Skill name: project-new, version 2.0.0, tags: [project, workspace, setup, brief]
- Canonical project registry is ~/.hermes/projects.db (SQLite) with tables: projects, project_folders, project_meta
- projects.yaml files under profiles/ are retired; all metadata lives in projects.db
- desktop_project tool creates/switches projects; direct SQLite used for queries, updates, and parent_id nesting
- /Volumes/projects is the canonical project root; do not default to iCloud, Nextcloud, or ~/Documents
- Every project-new run must begin with one clarify call before creating directories, writing to DB, or calling desktop_project
- Project categories: software/app, making/CNC, writing/research, other (I'll describe)

## Concepts
- project workspace setup
- SQLite project registry
- Hermes Desktop Projects
- clarify workflow

## Files
- `~/.hermes/projects.db`

_Importance: 5 · Confidence: 1_
