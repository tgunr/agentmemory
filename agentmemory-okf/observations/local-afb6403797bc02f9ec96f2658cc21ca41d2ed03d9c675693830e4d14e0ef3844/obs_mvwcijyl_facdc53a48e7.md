---
type: FileRead
title: Read projects RPC module for TUI gateway
description: Read /Users/davec/.hermes/hermes-agent/tui_gateway/methods_projects.py, first 135 lines
resource: agentmemory://observation/obs_mvwcijyl_facdc53a48e7
tags: ["projects RPC", "JSON-RPC error mapping", "profile-scoped handlers", "multi-folder workspaces", "hermes_cli.projects_db", "TUI gateway", "fileread"]
timestamp: 2026-10-31T11:56:41.226643+00:00
source: agentmemory
session_id: local-afb6403797bc02f9ec96f2658cc21ca41d2ed03d9c675693830e4d14e0ef3844
importance: 3
confidence: 1
---
# Summary

The read exposed the TUI gateway's projects RPC module, which centralizes per-profile workspace database access and error mapping. It registers list, get, create, and project mutators through hermes_cli.projects_db, with missing projects and invalid values mapped to JSON-RPC codes 5062 and 5063. The output stopped partway through projects.create, so later handler details are not captured.

## Facts
- The module implements the projects RPC surface for per-profile multi-folder workspaces, repo discovery, and sidebar tree behavior.
- Handler bodies are rebound onto server.py globals at install via method_ctx.bind_module.
- JSON-RPC error codes are 5061 for generic failure, 5062 when the project id resolves to nothing, and 5063 for invalid arguments.
- _projects_payload returns projects from pdb.list_projects(conn, include_archived=True) and active_id from pdb.get_active_id(conn), using hermes_cli.projects_db as pdb.
- Projects handlers are profile-scoped so app-global remote mode reads that profile's projects.db, and they open a connection with pdb.connect_closing before calling the implementation with rid, params, pdb, and conn.
- _require_project looks up params id through pdb.get_project and raises _NoProject when the project is missing.
- Registered mutators include projects.update calling pdb.update_project with name, description, icon, color, and board_slug; add_folder, remove_folder, and set_primary accept a path and return the refreshed project.
- The read output is truncated inside the start of the projects.create handler.

## Concepts
- projects RPC
- JSON-RPC error mapping
- profile-scoped handlers
- multi-folder workspaces
- hermes_cli.projects_db
- TUI gateway

## Files
- `/Users/davec/.hermes/hermes-agent/tui_gateway/methods_projects.py`

_Importance: 3 · Confidence: 1_
