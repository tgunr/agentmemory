---
type: CommandRun
title: Retrieved project-new skill definition
description: skill_view tool returned documentation for creating new project workspaces
resource: agentmemory://observation/obs_mxj61zyd_8ef02e9b9176
tags: ["project registry", "SQLite database", "project scaffolding", "workspace setup", "commandrun"]
timestamp: 2026-12-11T15:54:15.493328+00:00
source: agentmemory
session_id: 20261210_135748_60caed
importance: 5
confidence: 1
---
# Summary

The skill_view tool returned the full definition of the project-new skill, which governs how new project workspaces are created in the Hermes Desktop Projects system. It specifies the SQLite registry schema, the question-asking workflow, default paths, scaffold structure, and that legacy projects.yaml files are retired in favor of projects.db.

## Facts
- Skill name: project-new, version 2.0.0, tags: project, workspace, setup, brief
- Canonical registry is ~/.hermes/projects.db (SQLite) with tables projects, project_folders, project_meta
- projects.yaml files under profiles/ are retired; all metadata lives in projects.db
- projects table columns: id, slug, name, description, primary_path, parent_id, archived
- Nesting via parent_id; child primary_path typically <parent_path>/<child_name>
- default top-level path: /Volumes/projects/<PROJECT_NAME>
- standard scaffold directories: work/, assets/, deliverables/, notes/, archive/
- Every run begins with one clarify call before creating anything
- categories: software/app, making/CNC, writing/research, other

## Concepts
- project registry
- SQLite database
- project scaffolding
- workspace setup

## Files
- `~/.hermes/projects.db`

_Importance: 5 · Confidence: 1_
