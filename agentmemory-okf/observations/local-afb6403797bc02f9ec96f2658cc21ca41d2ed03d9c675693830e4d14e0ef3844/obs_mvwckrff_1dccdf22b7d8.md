---
type: Search
title: Searched contracts for project/workspace patterns
description: Searched /Users/davec/.hermes/hermes-agent/tui_gateway/contracts for pattern "projects\\.|workspace\\.move"
resource: agentmemory://observation/obs_mvwckrff_1dccdf22b7d8
tags: ["API contracts", "project management RPC methods", "workspace profiles", "repo discovery", "tui_gateway", "search"]
timestamp: 2026-10-31T11:58:24.211345+00:00
source: agentmemory
session_id: local-afb6403797bc02f9ec96f2658cc21ca41d2ed03d9c675693830e4d14e0ef3844
importance: 4
confidence: 1
---
# Summary

A search was performed across the contracts directory to find files related to project and workspace move patterns. The search surfaced projects_pets.py, which defines a comprehensive set of project management RPC methods covering CRUD operations, folder management, archiving, active project switching, repo discovery, and project tree retrieval. This reveals the API surface for per-profile multi-folder workspace management in the TUI gateway.

## Facts
- Search returned 20 total matches
- Primary match file: /Users/davec/.hermes/hermes-agent/tui_gateway/contracts/projects_pets.py
- File defines RPC methods for project management: projects.list, projects.get, projects.create, projects.update, projects.add_folder, projects.remove_folder, projects.set_primary, projects.archive, projects.delete, projects.set_active, projects.for_cwd, projects.discover_repos, projects.record_repos, projects.tree
- Methods use parameter types like ProfileParams, ProjectIdParams, ProjectsCreateParams, ProjectsUpdateParams, ProjectsArchiveParams, ProjectsSetActiveParams, ProjectsDiscoverReposParams
- Result types include ProjectsPayload, ProjectResult, OptionalProjectResult, ActiveIdResult, ProjectsForCwdResult, ProjectsDiscoverReposResult, ProjectsRecordReposResult, ProjectsTreeResult
- Docstrings reference per-profile multi-folder workspaces, repo discovery, project_tree.stamp_profile, and _repo_discovery_policy
- No matches for "workspace.move" pattern were shown in output

## Concepts
- API contracts
- project management RPC methods
- workspace profiles
- repo discovery
- tui_gateway

## Files
- `/Users/davec/.hermes/hermes-agent/tui_gateway/contracts/projects_pets.py`

_Importance: 4 · Confidence: 1_
