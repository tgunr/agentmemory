---
type: CommandRun
title: Kanban DB query failed: no 'project' column in tasks table
description: Queried develop and website boards for PopClip/Hermes extension tasks
resource: agentmemory://observation/obs_mxyjxw8o_e5dfbc7c3951
tags: ["sqlite schema mismatch", "kanban task query", "commandrun"]
timestamp: 2026-12-22T10:19:31.320988+00:00
source: agentmemory
session_id: api-60cb742706742e28
importance: 4
confidence: 1
---
# Summary

A terminal command attempted to look up PopClip/Hermes extension tasks across two kanban boards. Both queries failed because the tasks table has no 'project' column; the title-based filters never executed. The schema needs inspection before retrying.

## Facts
- Command queried sqlite3 kanban.db in both /home/davec/.hermes/kanban/boards/develop and /home/davec/.hermes/kanban/boards/website
- SQL selected id, status, title, substr(result,1,600) from tasks where title like '%PopClip%' or project='hermes-popclip' or title like '%Hermes extension%' or title like '%extension%'
- Both databases errored: "no such column: project" — tasks table schema lacks a project column
- Exit code 0 (terminal wrapper), but both queries failed at prepare stage

## Concepts
- sqlite schema mismatch
- kanban task query

## Files
- `/home/davec/.hermes/kanban/boards/develop/kanban.db`
- `/home/davec/.hermes/kanban/boards/website/kanban.db`

_Importance: 4 · Confidence: 1_
