---
type: CommandRun
title: Inspect Hermes worker profile and default board state
description: Verified worker profile absence and current board metadata
resource: agentmemory://observation/obs_muqn2dyg_c8c90260b0f6
tags: ["Hermes", "Kanban board", "Worker profile", "commandrun"]
timestamp: 2026-10-02T07:25:43.333594+00:00
source: agentmemory
session_id: 20261002_020829_e592e5
importance: 3
confidence: 1
---
# Summary

A terminal inspection confirmed the Hermes worker profile does not exist. It also displayed the current default board metadata and showed the board directory contains only board.json with no backups.

## Facts
- Worker profile directory ~/.hermes/profiles/worker is not present.
- Default board board.json has slug "default", name "Default", default_workdir "/Users/davec/Work/spotlights/DXF", project_id "p_770c6748", created_at 1790607391, and archived false.
- The board directory contains only board.json; no backup files were listed.
- Command exited with code 0.

## Concepts
- Hermes
- Kanban board
- Worker profile

## Files
- `/Users/davec/.hermes/profiles/worker`
- `/Users/davec/.hermes/kanban/boards/default/board.json`

_Importance: 3 · Confidence: 1_
