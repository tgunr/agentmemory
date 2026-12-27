---
type: CommandRun
title: grep found last_failure_error SQL NULL updates across kanban DB modules
description: Searched hermes_cli Python files for last_failure_error = NULL patterns
resource: agentmemory://observation/obs_mxyk89zj_7fdb9113f078
tags: ["SQL UPDATE last_failure_error NULL", "kanban database dispatch", "hermes_cli task failure handling", "commandrun"]
timestamp: 2026-12-22T10:27:35.695418+00:00
source: agentmemory
session_id: local-be2cb76ffba8afe9eb0c0d456f13bfe3935d0790e6d70bb10bfc16aead0bcebe
importance: 4
confidence: 1
---
# Summary

A terminal grep searched the hermes_cli package for SQL statements that reset last_failure_error to NULL. It found seven match locations across three database module files, all performing task failure-state cleanup via parameterized UPDATE queries. This documents where task failure errors are cleared in the kanban dispatch system.

## Facts
- Command searched /home/davec/.hermes/hermes-agent hermes_cli/ for SQL patterns setting last_failure_error to NULL
- Matches found in kanban_db_dispatch.py lines 1199, 1400, 1407, 1427, 1518
- Matches found in kanban_db.py lines 1419, 3534
- Match found in kanban_db_schedule.py line 147
- All matches relate to UPDATE tasks SET ... last_failure_error = NULL WHERE id = ?
- Command exited with code 0, no error

## Concepts
- SQL UPDATE last_failure_error NULL
- kanban database dispatch
- hermes_cli task failure handling

## Files
- `/home/davec/.hermes/hermes-agent/hermes_cli/kanban_db_dispatch.py`
- `/home/davec/.hermes/hermes-agent/hermes_cli/kanban_db.py`
- `/home/davec/.hermes/hermes-agent/hermes_cli/kanban_db_schedule.py`

_Importance: 4 · Confidence: 1_
