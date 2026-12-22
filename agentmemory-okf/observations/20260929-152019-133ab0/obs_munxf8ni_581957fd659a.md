---
type: CommandRun
title: Git history investigation of kanban import-root fix
description: Compared local main vs origin/main for _propagate_module_import_root fix
resource: agentmemory://observation/obs_munxf8ni_581957fd659a
tags: ["git merge-base", "git log -S pickaxe search", "PYTHONPATH propagation", "kanban_db_dispatch worker env", "cron/scheduler_worker_env.py", "commandrun"]
timestamp: 2026-09-30T09:52:20.620306+00:00
source: agentmemory
session_id: 20260929_152019_133ab0
importance: 5
confidence: 1
---
# Summary

Ran a git investigation command to determine whether local main contains the upstream fix for kanban worker import failures. Found that origin/main has commit 7e3b34ca84 which propagates the module import root to the worker environment via PYTHONPATH, but local main lacks it (grep returned 0). The fix addresses issue #122299 where spawned child processes die before work due to scrubbed PYTHONPATH.

## Facts
- merge-base of main vs origin/main is 6f7a7991bb (2026-09-27 20:49:08 +0530)
- Upstream fix commit 7e3b34ca84 "fix(kanban): carry the module argv's import root to the worker env" dated 2026-09-28 03:37:09 -0700
- Local main does NOT have the propagate fix: grep count for pin_hermes_tree_on_pythonpath is 0
- cron/scheduler_worker_env.py exists locally
- origin/main gateway/run.py contains _resolve_hermes_bin at line 2959
- The fix (92 insertions across 2 files) propagates the package root onto worker PYTHONPATH so spawned sys.executable -m hermes_cli.main children can import the package; fixes #122299

## Concepts
- git merge-base
- git log -S pickaxe search
- PYTHONPATH propagation
- kanban_db_dispatch worker env
- cron/scheduler_worker_env.py

## Files
- `hermes_cli/kanban_db_dispatch.py`
- `tests/hermes_cli/test_kanban_db.py`
- `gateway/run.py`
- `cron/scheduler_worker_env.py`

_Importance: 5 · Confidence: 1_
