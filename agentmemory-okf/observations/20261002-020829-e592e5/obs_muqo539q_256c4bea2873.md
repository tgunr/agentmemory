---
type: CommandRun
title: Board default_workdir cleared after comparison
description: Compared kanban board JSON backup vs current; CLI view confirms default board active
resource: agentmemory://observation/obs_muqo539q_256c4bea2873
tags: ["kanban board state comparison", "default_workdir configuration", "commandrun"]
timestamp: 2026-10-02T07:55:49.068050+00:00
source: agentmemory
session_id: 20261002_020829_e592e5
importance: 5
confidence: 1
---
# Summary

A semantic diff between a board backup and the current board JSON revealed that only default_workdir was cleared, changing from an absolute path to an empty string. All other board metadata remained identical. The subsequent CLI view confirmed the default board is active with 2 blocked and 8 done tasks.

## Facts
- Compared /tmp/hv-board-before.json with ~/.hermes/kanban/boards/default/board.json; keys equal
- Only changed field: default_workdir '/Users/davec/Work/spotlights/DXF' -> ''
- Unchanged fields: slug='default', name='Default', project_id='p_770c6748', created_at=1790607391, archived=False
- CLI view: board 'default' counts blocked=2, done=8; current board is default
- Command ran in ~/.hermes using hermes-agent/.venv/bin/python3

## Concepts
- kanban board state comparison
- default_workdir configuration

## Files
- `~/.hermes/kanban/boards/default/board.json`
- `/tmp/hv-board-before.json`

_Importance: 5 · Confidence: 1_
