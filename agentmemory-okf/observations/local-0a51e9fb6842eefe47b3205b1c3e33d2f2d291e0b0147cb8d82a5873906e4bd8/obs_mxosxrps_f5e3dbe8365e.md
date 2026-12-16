---
type: discovery
title: Explore Hermes Kanban directory structure
description: Listing contents of ~/.hermes/kanban
resource: agentmemory://observation/obs_mxosxrps_f5e3dbe8365e
tags: ["directory structure", "task-based storage", "kanban data", "discovery"]
timestamp: 2026-12-15T14:33:40.240974+00:00
source: agentmemory
session_id: local-0a51e9fb6842eefe47b3205b1c3e33d2f2d291e0b0147cb8d82a5873906e4bd8
importance: 3
confidence: 1
---
# Summary

The user performed a directory listing of the Hermes Kanban data directory to understand its organization. The structure reveals a task-based storage pattern where attachments and logs are indexed by task IDs.

## Facts
- Root directory is ~/.hermes/kanban
- Contains subdirectories: attachments, boards, logs, workspaces
- Attachments directory contains multiple task-prefixed folders (e.g., t_3060a0ca)
- Logs directory contains various .log files with task-prefixed names
- A .dispatcher.lock file exists in the root kanban directory
- Database files (*.db) are present in root and boards directories but appear to be 0 bytes

## Concepts
- directory structure
- task-based storage
- kanban data

## Files
- `~/.hermes/kanban`
- `~/.hermes/kanban/attachments`
- `~/.hermes/kanban/boards`
- `~/.hermes/kanban/logs`
- `~/.hermes/kanban/workspaces`

_Importance: 3 · Confidence: 1_
