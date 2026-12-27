---
type: CommandRun
title: Grep for default_workdir references in Hermes CLI kanban modules
description: Searched hermes_cli/kanban*.py for default_workdir and set_default_workdir
resource: agentmemory://observation/obs_mxyksx26_116c0ea8f79f
tags: ["default_workdir", "Hermes CLI kanban boards", "board metadata", "workspace path containment", "commandrun"]
timestamp: 2026-12-22T10:43:38.718691+00:00
source: agentmemory
session_id: local-be2cb76ffba8afe9eb0c0d456f13bfe3935d0790e6d70bb10bfc16aead0bcebe
importance: 3
confidence: 1
---
# Summary

A terminal grep searched the Hermes CLI kanban modules for default_workdir and set_default_workdir usage. The search revealed the default_workdir board metadata field is used across kanban_boards.py, kanban_db_boards.py, kanban_db.py, kanban_db_workspace.py, and kanban_transfer.py, supporting board-level workspace path configuration.

## Facts
- Command ran in /home/davec/.hermes/hermes-agent with exit code 0
- Found default_workdir references in kanban_boards.py lines 81, 151, 155, 216
- Found references in kanban_db_boards.py lines 48, 75, 79, 95, 124, 134, 208
- Found references in kanban_db.py lines 1196, 1199
- Found references in kanban_db_workspace.py lines 346, 392, 710, 717, 721, 728, 735, 788
- Found reference in kanban_transfer.py line 151
- _cmd_boards_set_default_workdir function defined in kanban_boards.py:151

## Concepts
- default_workdir
- Hermes CLI kanban boards
- board metadata
- workspace path containment

## Files
- `hermes_cli/kanban_boards.py`
- `hermes_cli/kanban_db_boards.py`
- `hermes_cli/kanban_db.py`
- `hermes_cli/kanban_db_workspace.py`
- `hermes_cli/kanban_transfer.py`

_Importance: 3 · Confidence: 1_
