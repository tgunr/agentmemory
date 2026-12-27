---
type: Error
title: Kanban task t_9d82b48b blocked: hermes_cli module missing in worker Python
description: Agent crashed twice; status blocked with consecutive_failures=2
resource: agentmemory://observation/obs_mun4s6y8_53f23296afef
tags: ["ModuleNotFoundError", "Python environment misconfiguration", "hermes_cli missing module", "kanban task blocked", "worker crash", "error"]
timestamp: 2026-09-29T20:30:36.078179+00:00
source: agentmemory
session_id: 20260929_152019_133ab0
importance: 6
confidence: 1
---
# Summary

The designer task t_9d82b48b crashed twice because the worker Python environment lacks the hermes_cli module, reaching the retry limit and marking the task blocked. The hermes CLI invocation also fails with the same import error, indicating a broader environment/path configuration issue rather than a task-specific problem.

## Facts
- Task t_9d82b48b "Define category taxonomy and collect training images" is blocked, assignee designer, workspace scratch @ /Users/davec/.hermes/kanban/workspaces/t_9d82b48b
- Worker Python is /Users/davec/.hermes/tools/python-3.14.7+20250901-darwin-arm64/bin/python3
- Both runs crashed with ModuleNotFoundError: No module named 'hermes_cli' when invoking hermes_cli.main
- Consecutive failures=2 reached failure threshold/limit=2, triggering gave_up
- Children tasks: t_08fc10a2, t_dc94c7a4; created by auto-decomposer from t_dc94c7a4
- Task body: define CNC/laser design categories and collect diverse PNG/SVG/DXF training samples
- hermes kanban show command itself also failed with the same ModuleNotFoundError

## Concepts
- ModuleNotFoundError
- Python environment misconfiguration
- hermes_cli missing module
- kanban task blocked
- worker crash

## Files
- `/Users/davec/.hermes/kanban/logs/t_9d82b48b.log`
- `/Users/davec/.hermes/kanban/workspaces/t_9d82b48b`

_Importance: 6 · Confidence: 1_
