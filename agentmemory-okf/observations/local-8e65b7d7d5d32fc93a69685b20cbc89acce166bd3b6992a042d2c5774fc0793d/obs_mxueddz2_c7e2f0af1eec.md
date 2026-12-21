---
type: CommandRun
title: Terminal command timed out after 180 seconds
description: post_tool_call hook for terminal tool invocation
resource: agentmemory://observation/obs_mxueddz2_c7e2f0af1eec
tags: ["terminal command timeout", "exit code 124", "hermes workspace enumeration", "背景执行 / background execution", "commandrun"]
timestamp: 2026-12-19T12:32:31.742743+00:00
source: agentmemory
session_id: local-8e65b7d7d5d32fc93a69685b20cbc89acce166bd3b6992a042d2c5774fc0793d
importance: 5
confidence: 1
---
# Summary

A terminal exploration command timed out after 180 seconds while listing Hermes kanban workspaces and searching for smoke-test.js or mock_hermes.py files. The command partially succeeded, listing 18 workspace directories, but did not complete the find or attachments listing. This indicates the filesystem traversal was slow or blocked.

## Facts
- Tool: terminal, task_id: 7df0dabc-304a-4671-8af9-f55040d946ca
- Command: ls /home/davec/.hermes/kanban/workspaces/ ; find /home/davec/.hermes -name 'smoke-test.js' -o -name 'mock_hermes.py' ; ls /home/davec/.hermes/kanban/attachments/t_910c8483/
- Exit code: 124 (command timeout), duration: 180673 ms (~180s)
- Partial output listed 18 workspace directories (t_056e2400 through t_dd4ebcfb) before timeout
- Hint suggests raising timeout= (foreground max 600s) or using background=true with notify_on_complete=true

## Concepts
- terminal command timeout
- exit code 124
- hermes workspace enumeration
- 背景执行 / background execution

## Files
- `/home/davec/.hermes/kanban/workspaces/`
- `/home/davec/.hermes/kanban/attachments/t_910c8483/`

_Importance: 5 · Confidence: 1_
