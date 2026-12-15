---
type: discovery
title: Hermes Project Hierarchy Skill Details
description: Documentation for implementing parent/child project structures
resource: agentmemory://observation/obs_mwv8yhwb_781c411de8c0
tags: ["project hierarchy", "SQLite schema migration", "cycle detection", "RPC API", "parent/child relationship", "discovery"]
timestamp: 2026-11-24T22:09:02.747430+00:00
source: agentmemory
session_id: local-063021bf49da52fd6c73224ce9431483a9de6723fe114f33019f12a2cc50ec94
importance: 7
confidence: 1
---
# Summary

The user retrieved the 'hermes-project-hierarchy' skill documentation. This skill outlines the technical requirements for adding hierarchical nesting to projects, including SQLite schema changes, dataclass updates, and RPC exposure in the TUI gateway.

## Facts
- Implements nested project structure (parent → child) for Hermes project registry.
- Affects two stores: `~/.hermes/projects.db` (SQLite) and `~/.hermes/skills/productivity/projects/scripts/projects.py` (YAML).
- Requires schema update in `hermes_cli/projects_db.py` with `parent_id TEXT REFERENCES projects(id)`.
- Mandates cycle detection in `update_project` using an `_ancestor_ids` helper.
- Avoid merging `upstream/main` due to recent refactors in `projects_db.py` and `methods_projects.py`.

## Concepts
- project hierarchy
- SQLite schema migration
- cycle detection
- RPC API
- parent/child relationship

## Files
- `~/.hermes/projects.db`
- `~/.hermes/skills/productivity/projects/scripts/projects.py`
- `hermes_cli/projects_db.py`
- `tui_gateway/methods_projects.py`
- `tui_gateway/project_tree.py`

_Importance: 7 · Confidence: 1_
