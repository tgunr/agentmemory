---
type: discovery
title: Hermes Project Hierarchy Skill Definition
description: Documentation for implementing parent/child project structures
resource: agentmemory://observation/obs_mwvbo4vc_9bb6bde1403b
tags: ["parent/child hierarchy", "SQLite schema migration", "cycle detection", "RPC params", "git rebase workflow", "projects-db", "discovery"]
timestamp: 2026-11-24T23:24:58.152886+00:00
source: agentmemory
session_id: local-063021bf49da52fd6c73224ce9431483a9de6723fe114f33019f12a2cc50ec94
importance: 7
confidence: 1
---
# Summary

The skill 'hermes-project-hierarchy' outlines the technical requirements for implementing nested project structures in Hermes. It specifies changes for the SQLite database schema, the Project dataclass, and RPC methods, while warning about specific git workflow constraints due to recent upstream refactoring.

## Facts
- Hierarchy affects two stores: ~/.hermes/projects.db (SQLite) and ~/.hermes/skills/productivity/projects/scripts/projects.py (YAML)
- SQLite implementation requires adding parent_id TEXT REFERENCES projects(id) to SCHEMA_SQL
- Migration uses an additive approach via add_column_if_missing and _OPTIONAL_PROJECT_COLUMNS
- Cycle detection must be implemented using a _ancestor_ids helper to prevent self-parenting or circularity
- Upstream/main branch contains refactored projects_db.py and methods_projects.py; avoid merging upstream/main directly to prevent conflict with hierarchy changes

## Concepts
- parent/child hierarchy
- SQLite schema migration
- cycle detection
- RPC params
- git rebase workflow
- projects-db

## Files
- `~/.hermes/projects.db`
- `~/.hermes/skills/productivity/projects/scripts/projects.py`
- `hermes_cli/projects_db.py`
- `tui_gateway/methods_projects.py`

_Importance: 7 · Confidence: 1_
