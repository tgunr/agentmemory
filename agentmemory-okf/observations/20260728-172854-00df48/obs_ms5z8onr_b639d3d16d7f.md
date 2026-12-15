---
type: CommandRun
title: Search project tree metadata
description: Searching for database and project structure references in project_tree.py
resource: agentmemory://observation/obs_ms5z8onr_b639d3d16d7f
tags: ["project schema", "hex identifiers", "sqlite database", "projects.db", "commandrun"]
timestamp: 2026-07-29T11:03:58.161772+00:00
source: agentmemory
session_id: 20260728_172854_00df48
importance: 4
confidence: 0.9
---
# Summary

The user searched the project tree definition file to understand how project IDs and database structures are represented. This reveals that project IDs are hex-based strings stored in `projects.db`.

## Facts
- Line 13: Explicit project ID follows the pattern `p_<hex>` and is sourced from `projects.db`
- Line 436: Projects are defined as shapes produced by `projects_db.Project.to_dict()` for non-archived items

## Concepts
- project schema
- hex identifiers
- sqlite database
- projects.db

## Files
- `~/.hermes/hermes-agent/tui_gateway/project_tree.py`

_Importance: 4 · Confidence: 0.9_
