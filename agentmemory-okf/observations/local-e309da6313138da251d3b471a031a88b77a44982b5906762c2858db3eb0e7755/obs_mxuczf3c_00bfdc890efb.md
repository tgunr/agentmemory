---
type: CommandRun
title: Kanban list query returns blocked task "Relocate MCP"
description: kanban_list tool filtered by status=blocked
resource: agentmemory://observation/obs_mxuczf3c_00bfdc890efb
tags: ["kanban board", "task management", "blocked status", "task dependencies", "commandrun"]
timestamp: 2026-12-19T11:53:40.392444+00:00
source: agentmemory
session_id: local-e309da6313138da251d3b471a031a88b77a44982b5906762c2858db3eb0e7755
importance: 3
confidence: 1
---
# Summary

A kanban_list tool call filtered by blocked status returned a single task titled "Relocate MCP". The task is assigned to default, belongs to a scratch workspace, has 5 parent tasks and no children, and was created by admin. The query succeeded in 16ms with no errors.

## Facts
- Tool kanban_list executed with input {"status": "blocked"} and returned status ok in 16ms
- One task returned: id t_095f8e94, title "Relocate MCP", status blocked, priority 0, assignee default, created_by admin
- Task workspace_path is /home/davec/.hermes/kanban/workspaces/t_095f8e94 with workspace_kind scratch
- Task has 5 parent tasks (t_144508f3, t_3acafcc6, t_7af13b2d, t_912d0aa4, t_dd4ebcfb) and 0 children

## Concepts
- kanban board
- task management
- blocked status
- task dependencies

## Files
- `/home/davec/.hermes/kanban/workspaces/t_095f8e94`

_Importance: 3 · Confidence: 1_
