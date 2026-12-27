---
type: CommandRun
title: Locate kanban database and inspect default board config
description: Found kanban.db at ~/.hermes and default board metadata
resource: agentmemory://observation/obs_muqmhdsk_fab8f235fe43
tags: ["kanban database", "board configuration", "commandrun"]
timestamp: 2026-10-02T07:09:23.345612+00:00
source: agentmemory
session_id: 20261002_020829_e592e5
importance: 3
confidence: 1
---
# Summary

A find command searched common locations for kanban database files and located /Users/davec/.hermes/kanban.db. The default board's board.json was read, revealing its workdir points to the DXF spotlights project and its project_id is p_770c6748. Only a single default board exists.

## Facts
- Kanban database located at /Users/davec/.hermes/kanban.db
- Default board board.json at /Users/davec/.hermes/kanban/boards/default/board.json
- Board slug: default, name: Default, default_workdir: /Users/davec/Work/spotlights/DXF
- Board project_id: p_770c6748, created_at: 1790607391, archived: false
- Only one board directory exists under ~/.hermes/kanban/boards: default

## Concepts
- kanban database
- board configuration

## Files
- `/Users/davec/.hermes/kanban.db`
- `/Users/davec/.hermes/kanban/boards/default/board.json`

_Importance: 3 · Confidence: 1_
