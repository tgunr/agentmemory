---
type: discovery
title: Inspect Hermes projects database schema and data
description: Querying SQLite database for project folders, repos, and metadata
resource: agentmemory://observation/obs_mtbo1289_2ac9c9cac782
tags: ["SQLite schema", "project management", "repository discovery policy", "discovery"]
timestamp: 2026-08-27T15:16:26.116143+00:00
source: agentmemory
session_id: 20260827_101104_eb3618
importance: 5
confidence: 1
---
# Summary

The user inspected the internal Hermes projects database to understand how projects and paths are mapped. This revealed the current active project and the state of the repository discovery policy.

## Facts
- Database path: /Users/davec/.hermes/projects.db
- Table project_folders contains project IDs, paths, labels, and primary flags.
- Active project ID is p_5f5b5733 (turboquant-mlx-work).
- repo_discovery_policy is currently disabled: {"enabled":false,...}
- No records found in discovered_repos table.

## Concepts
- SQLite schema
- project management
- repository discovery policy

## Files
- `/Users/davec/.hermes/projects.db`

_Importance: 5 · Confidence: 1_
