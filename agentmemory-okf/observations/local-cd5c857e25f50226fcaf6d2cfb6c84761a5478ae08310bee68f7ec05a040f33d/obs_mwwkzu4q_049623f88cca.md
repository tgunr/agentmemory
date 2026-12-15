---
type: CommandRun
title: Search project hierarchy and documentation
description: Analyzing database schema and frontend project tree structures
resource: agentmemory://observation/obs_mwwkzu4q_049623f88cca
tags: ["hierarchical data", "sqlite foreign keys", "adjacency list model", "project hierarchy", "parent_id", "commandrun"]
timestamp: 2026-11-25T20:33:46.826591+00:00
source: agentmemory
session_id: local-cd5c857e25f50226fcaf6d2cfb6c84761a5478ae08310bee68f7ec05a040f33d
importance: 5
confidence: 1
---
# Summary

The user ran multiple greps to understand how projects are structured hierarchically. The search revealed the backend implementation of parent-child relationships in the SQLite database and identified the relevant frontend files for project tree visualization.

## Facts
- hermes_cli/projects_db.py uses a SQLite table with a 'parent_id' column for hierarchical project organization.
- The database schema enforces foreign keys and implements checks to prevent self-parenting and cycles.
- 'parent_id' is a TEXT field referencing projects(id).
- The frontend component 'apps/desktop/src/app/chat/sidebar/projects/workspace-groups.ts' contains a 'SidebarProjectTree' interface/type that likely reflects this hierarchy.

## Concepts
- hierarchical data
- sqlite foreign keys
- adjacency list model
- project hierarchy
- parent_id

## Files
- `hermes_cli/projects_db.py`
- `apps/desktop/src/app/chat/sidebar/projects/workspace-groups.ts`
- `website/docs`

_Importance: 5 · Confidence: 1_
