---
type: CommandRun
title: Listed SQLite tables across Hermes databases
description: Ran sqlite3 .tables on four ~/.hermes databases
resource: agentmemory://observation/obs_mxxxc9gq_a0021f63057f
tags: ["SQLite database schema inspection", "kanban database", "Hermes plugin data", "verification evidence", "commandrun"]
timestamp: 2026-12-21T23:46:50.474548+00:00
source: agentmemory
session_id: local-487a5a9b8a78618f29965e3a4117ef796714e30ad62f518219610733595fac45
importance: 5
confidence: 1
---
# Summary

A shell loop enumerated SQLite table names across four Hermes-related database files. The kanban database holds task-related tables (tasks, task_comments, task_links, kanban_notify_subs), while the kanban-empowered plugin state database tracks actions and handoffs. Verification evidence is stored in meta and verification_events/verification_state tables.

## Facts
- Command inspected ~/.hermes/kanban.db, shared-state.db, plugin-data/kanban-empowered/state.db, and verification_evidence.db
- kanban.db contains tables: kanban_notify_subs, task_comments, task_links, tasks
- shared-state.db contains tables: hosted_room_events, hosted_room_policy_publications
- plugin-data/kanban-empowered/state.db contains tables: actions, handoffs
- verification_evidence.db contains tables: meta, verification_events, verification_state
- Command completed successfully with exit code 0 in 404ms

## Concepts
- SQLite database schema inspection
- kanban database
- Hermes plugin data
- verification evidence

## Files
- `/Users/davec/.hermes/kanban.db`
- `/Users/davec/.hermes/shared-state.db`
- `/Users/davec/.hermes/plugin-data/kanban-empowered/state.db`
- `/Users/davec/.hermes/verification_evidence.db`

_Importance: 5 · Confidence: 1_
