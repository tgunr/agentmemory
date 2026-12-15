---
type: discovery
title: Hermes Project Hierarchy Skill Discovery
description: Detailed implementation plan for parent/child project structures
resource: agentmemory://observation/obs_mwv81aar_e7c1cf3ffa2b
tags: ["SQLite schema migration", "Cycle detection", "RPC exposure", "parent/child hierarchy", "project-hierarchy", "discovery"]
timestamp: 2026-11-24T21:43:13.251208+00:00
source: agentmemory
session_id: local-063021bf49da52fd6c73224ce9431483a9de6723fe114f33019f12a2cc50ec94
importance: 8
confidence: 1
---
# Summary

The 'hermes-project-hierarchy' skill defines how to implement nested project structures. It outlines specific changes needed for the SQLite database schema, the Project dataclass, and the RPC methods to support parent/child relationships while preventing circular dependencies.

## Facts
- Targeting two stores: ~/.hermes/projects.db (SQLite) and ~/.hermes/skills/productivity/projects/scripts/projects.py (YAML)
- Requires adding 'parent_id' to projects.db schema via 'add_column_if_missing'
- Implementation must include cycle detection using an '_ancestor_ids' helper
- Branching strategy: Rebase local branch onto main; do not pull upstream/main due to major refactors in projects_db.py

## Concepts
- SQLite schema migration
- Cycle detection
- RPC exposure
- parent/child hierarchy
- project-hierarchy

## Files
- `~/.hermes/projects.db`
- `~/.hermes/skills/productivity/projects/scripts/projects.py`
- `hermes_cli/projects_db.py`
- `tui_gateway/methods_projects.py`

_Importance: 8 · Confidence: 1_
