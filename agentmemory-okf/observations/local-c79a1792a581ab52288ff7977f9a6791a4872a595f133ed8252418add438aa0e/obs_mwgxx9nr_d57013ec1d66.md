---
type: FileRead
title: Inspect tui_gateway/methods_projects.py
description: Examining project and session management RPC methods
resource: agentmemory://observation/obs_mwgxx9nr_d57013ec1d66
tags: ["RPC method registration", "profile-scoped decorators", "data projection", "repository discovery policy", "session management", "fileread"]
timestamp: 2026-11-14T21:51:23.170898+00:00
source: agentmemory
session_id: local-c79a1792a581ab52288ff7977f9a6791a4872a595f133ed8252418add438aa0e
importance: 5
confidence: 1
---
# Summary

The user inspected the implementation of project and session management in the TUI gateway. The code reveals how projects are loaded, how RPC methods are decorated for project isolation, and how session data is projected for the sidebar UI.

## Facts
- _projects_payload returns projects and active_id from projects_db
- _projects_method is a decorator for registering project-scoped RPCs
- _require_project extracts a project by ID from params
- _project_tree_row transforms SessionDB rows into a lightweight shape for the sidebar
- _project_tree_inputs gathers sessions, projects, and discovered repos for the UI tree

## Concepts
- RPC method registration
- profile-scoped decorators
- data projection
- repository discovery policy
- session management

## Files
- `tui_gateway/methods_projects.py`

_Importance: 5 · Confidence: 1_
