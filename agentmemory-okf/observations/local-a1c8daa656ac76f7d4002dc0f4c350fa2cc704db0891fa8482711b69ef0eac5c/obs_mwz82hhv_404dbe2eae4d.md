---
type: discovery
title: Project Creation Protocol Definition
description: Internal documentation for 'project-new' autonomous agent task
resource: agentmemory://observation/obs_mwz82hhv_404dbe2eae4d
tags: ["project registry", "SQLite schema", "workspace scaffolding", "Hermes Desktop Projects", "discovery"]
timestamp: 2026-11-27T16:55:13.939658+00:00
source: agentmemory
session_id: local-a1c8daa656ac76f7d4002dc0f4c350fa2cc704db0891fa8482711b69ef0eac5c
importance: 7
confidence: 1
---
# Summary

The system retrieved the definition for the 'project-new' autonomous agent task. This document outlines the strict procedural requirements for creating new project workspaces in the Hermes Desktop Projects system, emphasizing SQLite over legacy YAML files and defining the mandatory clarification workflow.

## Facts
- Canonical project registry is located at ~/.hermes/projects.db (SQLite)
- The `projects.yaml` files under `profiles/` are retired and should not be used
- Canonical project root is /Volumes/projects; avoid iCloud or Documents
- Project creation requires mandatory clarification on: name/description, category, parent project, and absolute path
- The `desktop_project` tool is the preferred method for registration, though direct SQLite is used for nesting/parent_id

## Concepts
- project registry
- SQLite schema
- workspace scaffolding
- Hermes Desktop Projects

## Files
- `~/.hermes/projects.db`

_Importance: 7 · Confidence: 1_
