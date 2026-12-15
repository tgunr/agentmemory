---
type: CommandRun
title: Inspect project tree logic and session schema
description: Searching for project labeling constants and examining SQLite session schema
resource: agentmemory://observation/obs_mvxqe9bz_0d6776b04582
tags: ["SQLite schema", "session management", "project hierarchy", "constant definition", "commandrun"]
timestamp: 2026-11-01T11:13:01.628329+00:00
source: agentmemory
session_id: local-7639efe6cf94028cbc97e241be74d377d9f95e5c68453db289d271cb12ca471a
importance: 3
confidence: 1
---
# Summary

The agent searched for how projects are labeled in the absence of a specific project ID and inspected the database schema for managing agent sessions. This helps understand how session context and project hierarchy are persisted.

## Facts
- The constant NO_PROJECT_LABEL is set to "Home" in project_tree.py.
- The sessions table in ~/.hermes/state.db contains metadata including id, source, model, cwd, and token usage metrics.
- The NO_PROJECT_LABEL is used in dict structures for nodes without a specific project ID.

## Concepts
- SQLite schema
- session management
- project hierarchy
- constant definition

## Files
- `~/.hermes/hermes-agent/tui_gateway/project_tree.py`
- `~/.hermes/state.db`

_Importance: 3 · Confidence: 1_
