---
type: task
title: Kanban task t_2f9f127b running: opportunity classifier and lead scorer
description: kanban_show returned full task state for task t_2f9f127b
resource: agentmemory://observation/obs_mxw1uxtu_c0f093c3ec71
tags: ["Kanban task queue", "Opportunity classification", "Lead scoring", "Worker process and file locking", "task"]
timestamp: 2026-12-20T16:17:47.970305+00:00
source: agentmemory
session_id: local-0362aa14a05beb2bd39dcd2cf062472dcf67ec92db1e124bae806ffdbfa4b09e
importance: 5
confidence: 1
---
# Summary

A kanban_show call retrieved the full state of task t_2f9f127b, which is currently running under run 182 with the "free" profile. The task implements an opportunity classifier and lead scorer that evaluates normalized items for sellable automation/CAD/CAM-related solutions and outputs structured scored results. The task was auto-decomposed from parent t_5539956c and has spawned child tasks, with worker state persisted via SQLite and file locks.

## Facts
- Task ID: t_2f9f127b, title: "Build opportunity classifier and lead scorer"
- Status: running; assignee: "free"; priority: 0; workspace kind: scratch
- Workspace path: /home/davec/.hermes/kanban/workspaces/t_2f9f127b
- Created by: auto-decomposer; created at: 1797782884; started at: 1797783376
- Parent task: t_5539956c; children: t_8742a3cd, t_88f1e873
- Current run ID: 182, profile "free", status running
- Worker bound PID 2011984, claim lock pve:2874844, owner admitted to SQLite state.db
- Task body: classify normalized items into opportunities (problems, questions, recommendations, manual workflows) solvable by automation, CAD/CAM, laser/CNC, sign-making, or cabinetry software; score leads 0-100
- Output schema: url, title, source, summary, problem, suggested_solution, skills_matched, score, why; uses free profile/models; versioned config; fixture tests with negative examples

## Concepts
- Kanban task queue
- Opportunity classification
- Lead scoring
- Worker process and file locking

## Files
- `/home/davec/.hermes/kanban/workspaces/t_2f9f127b`
- `/home/davec/.hermes/profiles/free/state.db`

_Importance: 5 · Confidence: 1_
