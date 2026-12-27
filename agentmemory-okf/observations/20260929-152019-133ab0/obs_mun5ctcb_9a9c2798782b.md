---
type: FileRead
title: Read kanban_db tests around dispatcher argv and task_age guards
description: tests/hermes_cli/test_kanban_db.py lines 1560-1634
resource: agentmemory://observation/obs_mun5ctcb_9a9c2798782b
tags: ["pytest", "kanban_db_dispatch", "_resolve_hermes_argv", "PATH security", "task_age", "_safe_int", "fileread"]
timestamp: 2026-09-29T20:46:38.216571+00:00
source: agentmemory
session_id: 20260929_152019_133ab0
importance: 5
confidence: 1
---
# Summary

The read covers tests for secure dispatcher command resolution and notes for graceful handling of corrupt task timestamps. It verifies the module-form invocation remains runnable and that timestamp parsing degrades to None rather than crashing board API responses.

## Facts
- Tests assert `_resolve_hermes_argv()` prefers `[sys.executable, "-m", "hermes_cli.main"]` over a PATH `hermes` shim unless `HERMES_BIN` is set.
- With `HERMES_BIN=/opt/hermes/bin/hermes`, `_resolve_hermes_argv()` returns `["/opt/hermes/bin/hermes"]`.
- A subprocess test runs the resolved argv with `--version` and requires return code 0.
- Comments document `task_age` corruption handling: `_safe_int` returns None for bad timestamp input instead of raising `ValueError`.

## Concepts
- pytest
- kanban_db_dispatch
- _resolve_hermes_argv
- PATH security
- task_age
- _safe_int

## Files
- `/Users/davec/.hermes/hermes-agent/tests/hermes_cli/test_kanban_db.py`

_Importance: 5 · Confidence: 1_
