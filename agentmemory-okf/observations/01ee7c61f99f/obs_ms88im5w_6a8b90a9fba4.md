---
type: Search
title: Search for project-related logic and API endpoints
description: Scanning python files for project management and path parsing patterns
resource: agentmemory://observation/obs_ms88im5w_6a8b90a9fba4
tags: ["REST API endpoints", "MCP server", "profile scoping", "path parsing", "project management", "search"]
timestamp: 2026-07-31T00:59:10.379158+00:00
source: agentmemory
session_id: 01ee7c61f99f
importance: 6
confidence: 1
---
# Summary

The search identifies the core components of the project management system, including API routes, data models, and MCP server integration. It also reveals relevant tests for project scoping and path-based ID handling.

## Facts
- Found project-related API endpoints in api/routes.py: /api/projects, /api/projects/create, /api/projects/rename, /api/projects/delete.
- api/models.py contains core project logic: load_projects, save_projects, and _backfill_project_profiles_if_needed.
- mcp_server.py implements handle_list_projects.
- Tests in tests/test_issue1614_project_profile_filtering.py confirm /api/projects is scoped to active profiles.
- Path parsing using .split('/') is used in several places for filename extraction and segment parsing.

## Concepts
- REST API endpoints
- MCP server
- profile scoping
- path parsing
- project management

## Files
- `/Users/davec/hermes-webui/mcp_server.py`
- `/Users/davec/hermes-webui/api/routes.py`
- `/Users/davec/hermes-webui/api/models.py`
- `/Users/davec/hermes-webui/api/updates.py`
- `/Users/davec/hermes-webui/tests/test_issue1614_project_profile_filtering.py`

_Importance: 6 · Confidence: 1_
