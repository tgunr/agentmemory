---
type: CommandRun
title: Kanban boards listed; task lookup failed
description: hermes kanban boards list; hermes kanban show t_e558747b
resource: agentmemory://observation/obs_mxyu09xx_d3c5aa40d068
tags: ["kanban board management", "task lookup failure", "commandrun"]
timestamp: 2026-12-22T15:01:18.549014+00:00
source: agentmemory
session_id: local-986b33ced2fd1aa7dfac5ba6311a731e779054f790730a6b3263ec6e6c7b10f9
importance: 2
confidence: 1
---
# Summary

The first command successfully listed all kanban boards and their counts. The second command attempted to show task t_e558747b but failed because no such task exists on the current board.

## Facts
- Three boards exist: default (archived=8, done=104), develop (done=1), website (empty)
- Current board is default
- Task t_e558747b does not exist; command exited with status 1

## Concepts
- kanban board management
- task lookup failure

_Importance: 2 · Confidence: 1_
