---
type: discovery
title: System State and Database Schema Inspection
description: Checking Hermes daemon processes, kanban tasks, and project schema
resource: agentmemory://observation/obs_muqn7yyn_fdf831c3ff1c
tags: ["process monitoring", "sqlite schema", "kanban workflow", "daemon processes", "discovery"]
timestamp: 2026-10-02T07:30:03.836399+00:00
source: agentmemory
session_id: 20261002_020829_e592e5
importance: 4
confidence: 1
---
# Summary

The user inspected the current operational state of the Hermes system. This included identifying running daemon processes, auditing active/blocked kanban tasks in SQLite, and verifying the database schema for projects.

## Facts
- Active processes include git-auto-commit daemon, hermes-webui server, and tui_gateway slash_worker.
- Kanban task 't_f8d7ce26' is currently running in directory '/Users/davec/Desktop/DXF/imgtagplus-fork'.
- Kanban task 't_83cf9a23' is blocked in worktree '/Users/davec/Work/spotlights/DXF/.worktrees/t_83cf9a23'.
- projects.db contains a 'projects' table with fields: id, slug, name, description, icon, color, board_slug, primary_path, created_at, and archived.

## Concepts
- process monitoring
- sqlite schema
- kanban workflow
- daemon processes

## Files
- `~/.hermes/kanban.db`
- `~/.hermes/profiles/personal/projects.db`

_Importance: 4 · Confidence: 1_
