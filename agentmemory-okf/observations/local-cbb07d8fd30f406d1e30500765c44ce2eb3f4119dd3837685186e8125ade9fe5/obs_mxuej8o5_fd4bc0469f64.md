---
type: Error
title: Terminal command blocked due to recursive delete in single-query mode
description: Hermes turn attempted cp + rm -rf without user approval present
resource: agentmemory://observation/obs_mxuej8o5_fd4bc0469f64
tags: ["single-query mode", "recursive delete protection", "Hermes turn approval", "error"]
timestamp: 2026-12-19T12:37:04.805571+00:00
source: agentmemory
session_id: local-cbb07d8fd30f406d1e30500765c44ce2eb3f4119dd3837685186e8125ade9fe5
importance: 5
confidence: 1
---
# Summary

A terminal command to copy a kanban workspace directory and clean cache folders was blocked because it contained rm -rf. The system rejects dangerous commands in single-query mode unless a user is present to approve, or unless approvals.single_query_mode is set to approve in config.yaml. An alternative approach avoiding rm -rf is needed.

## Facts
- Tool: terminal, command was blocked (exit_code: -1, status: blocked)
- Command attempted: copy amazon-access from workspace t_9f86a4a2 to t_f40bd249, remove __pycache__ and .pytest_cache dirs, list files
- Block reason: recursive delete (rm -rf) flagged as dangerous; single-query mode (-q) started by Hermes turn, no user present to approve
- Required config to allow: approvals.single_query_mode: approve in config.yaml
- Task ID: c4e37d0a-851b-49ec-afc9-c31973de716a

## Concepts
- single-query mode
- recursive delete protection
- Hermes turn approval

## Files
- `/home/davec/.hermes/kanban/workspaces/t_f40bd249`
- `/home/davec/.hermes/kanban/workspaces/t_9f86a4a2/amazon-access`

_Importance: 5 · Confidence: 1_
