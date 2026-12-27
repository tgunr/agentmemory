---
type: discovery
title: Kanban data layout under ~/.hermes/kanban; no per-profile DBs
description: Workspace and boards live in ~/.hermes/kanban; profiles have no kanban DBs
resource: agentmemory://observation/obs_muqmhdun_dd91f0d1d143
tags: ["kanban storage layout", "workspace samples", "discovery"]
timestamp: 2026-10-02T07:09:23.420586+00:00
source: agentmemory
session_id: 20261002_020829_e592e5
importance: 3
confidence: 1
---
# Summary

The filesystem probe confirmed kanban state is centralized under ~/.hermes/kanban rather than per-profile, with task workspace t_9d82b48b holding categorized sample assets. This informs where to look for boards and attachments when debugging kanban behavior.

## Facts
- No kanban databases or files found under ~/.hermes/profiles
- Kanban root is ~/.hermes/kanban containing attachments, boards, logs, workspaces directories
- Workspace t_9d82b48b exists with taxonomy.md, README.md, and samples (toolpath, abstract, sheet_drawing, geometric) in png/svg/dxf formats
- No SQLite files surfaced in first 30 results under ~/.hermes/kanban (only workspace files)

## Concepts
- kanban storage layout
- workspace samples

## Files
- `~/.hermes/kanban`
- `~/.hermes/kanban/workspaces/t_9d82b48b`

_Importance: 3 · Confidence: 1_
