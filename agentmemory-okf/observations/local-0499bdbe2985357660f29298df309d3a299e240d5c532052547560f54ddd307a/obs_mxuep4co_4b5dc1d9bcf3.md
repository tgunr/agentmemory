---
type: CommandRun
title: Query kanban DB for Amazon-related tasks
description: sqlite3 query on ~/.hermes/kanban.db filtering tasks by Amazon/order keywords
resource: agentmemory://observation/obs_mxuep4co_4b5dc1d9bcf3
tags: ["kanban board", "sqlite3", "Amazon integration", "task management", "commandrun"]
timestamp: 2026-12-19T12:41:39.144271+00:00
source: agentmemory
session_id: local-0499bdbe2985357660f29298df309d3a299e240d5c532052547560f54ddd307a
importance: 3
confidence: 1
---
# Summary

A terminal command queried the Hermes kanban SQLite database to list Amazon-related tasks. Results show most Amazon integration tasks are done or running, with one "Amazon access" task still todo, indicating active progress on the Amazon ordering feature.

## Facts
- Tool: terminal, command ran sqlite3 on ~/.hermes/kanban.db selecting tasks matching '%mazon%' or '%order%'
- Exit code 0, duration 243ms, status ok, no error
- Task t_792c9df4 "Amazon access" status: todo, assignee: default
- Tasks t_8c9c784f (Research viable Amazon account access approaches) and t_9f86a4a2 (Design credential, session, and safety guardrails) status: done
- Tasks t_e9953b8d (Implement read-only Amazon order-history lookup), t_f40bd249 (Implement guarded Amazon ordering flow), t_f7cbf429 (Package Amazon integration as reusable skill) status: running

## Concepts
- kanban board
- sqlite3
- Amazon integration
- task management

## Files
- `~/.hermes/kanban.db`

_Importance: 3 · Confidence: 1_
