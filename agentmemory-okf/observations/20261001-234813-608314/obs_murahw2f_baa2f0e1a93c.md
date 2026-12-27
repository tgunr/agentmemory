---
type: discovery
title: Project definitions stored in projects.db and projects.yaml
description: Investigation of p_770c6748 project storage location
resource: agentmemory://observation/obs_murahw2f_baa2f0e1a93c
tags: ["project storage", "SQLite projects.db", "projects.yaml", "discovery"]
timestamp: 2026-10-02T18:21:37.811164+00:00
source: agentmemory
session_id: 20261001_234813_608314
importance: 4
confidence: 1
---
# Summary

Explored ~/.hermes to locate where project definitions (specifically project id p_770c6748) are persisted. Found project storage in SQLite databases (projects.db) with dedicated tables plus a YAML file (projects.yaml), and related CLI/tool code in hermes-agent. config.yaml does not contain the project id.

## Facts
- projects.db (root and profiles/default) contains tables: projects, project_folders, project_meta, discovered_repos
- projects.yaml exists at ~/.hermes/projects.yaml
- checkpoints/store/projects directory exists
- Project code lives in hermes-agent/tools/project_tools.py, hermes_cli/projects_cmd.py, hermes_cli/projects_db.py
- grep for p_770c6748 in config.yaml returned no matches
- Other DBs (state.db, kanban.db, verification_evidence.db) are not project-definition stores

## Concepts
- project storage
- SQLite projects.db
- projects.yaml

## Files
- `~/.hermes/projects.db`
- `~/.hermes/projects.yaml`
- `~/.hermes/checkpoints/store/projects`
- `hermes-agent/tools/project_tools.py`
- `hermes-agent/hermes_cli/projects_cmd.py`
- `hermes-agent/hermes_cli/projects_db.py`

_Importance: 4 · Confidence: 1_
