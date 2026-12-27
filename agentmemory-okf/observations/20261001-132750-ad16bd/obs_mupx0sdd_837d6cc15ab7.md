---
type: CommandRun
title: Discovered project folder functions and project metadata
description: Searched Hermes CLI codebase and inspected projects.db
resource: agentmemory://observation/obs_mupx0sdd_837d6cc15ab7
tags: ["project folder association", "SQLite project metadata", "repository discovery policy", "commandrun"]
timestamp: 2026-10-01T19:16:38.685909+00:00
source: agentmemory
session_id: 20261001_132750_ad16bd
importance: 5
confidence: 1
---
# Summary

The agent searched for project-related folder/session functions in the Hermes CLI codebase and queried the projects database metadata. It discovered add_folder and remove_folder functions in projects_db.py that manage project folder associations, and found that the active project is p_de24ddd0 with repository discovery disabled.

## Facts
- Found add_folder(conn, project_id, path, *, label=None, is_primary=False) -> str at hermes_cli/projects_db.py:305
- Found remove_folder(conn, project_id, path) -> bool at hermes_cli/projects_db.py:327
- project_meta table contains active_id=p_de24ddd0
- repo_discovery_policy is {"enabled":false,"exclude_paths":[],"roots":[]}
- Database path is ~/.hermes/projects.db
- Command ran in /Users/davec/.hermes/hermes-agent with exit code 0

## Concepts
- project folder association
- SQLite project metadata
- repository discovery policy

## Files
- `hermes_cli/projects_db.py`
- `~/.hermes/projects.db`

_Importance: 5 · Confidence: 1_
