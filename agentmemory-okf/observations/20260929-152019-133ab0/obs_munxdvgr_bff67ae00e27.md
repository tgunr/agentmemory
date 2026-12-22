---
type: CommandRun
title: Inspected _propagate_module_import_root and pre-push hook in hermes-agent
description: Ran git show/grep on origin/main:hermes_cli/kanban_db_dispatch.py and cat of pre-push hook
resource: agentmemory://observation/obs_munxdvgr_bff67ae00e27
tags: ["Python subprocess worker path propagation", "git pre-push hook", "hermes_cli kanban_db_dispatch", "commandrun"]
timestamp: 2026-09-30T09:51:16.873162+00:00
source: agentmemory
session_id: 20260929_152019_133ab0
importance: 5
confidence: 1
---
# Summary

Inspected the _propagate_module_import_root function and its callers on origin/main to understand how Hermes propagates package root to spawned module workers, and read the local pre-push hook that blocks pushing to origin, requiring pushes to tg instead.

## Facts
- _propagate_module_import_root is defined at line 2498 in hermes_cli/kanban_db_dispatch.py on origin/main
- _module_hermes_argv is defined at line 2492; _propagate_module_import_root is called at line 2943; _module_hermes_argv referenced at lines 2572, 2598, 2602, 2609
- _propagate_module_import_root adds the running install's package root to sys.path for spawned children running "-m hermes_cli.main" with scrubbed PYTHONPATH, preventing import failure (#122299, #122487, #122500)
- Same pin pattern used by cron's external worker (#112729); resolved shim paths are left alone
- Pre-push hook at /Users/davec/.hermes/.git/modules/hermes-agent/hooks/pre-push blocks pushes to "origin" and instructs to use "git push tg" instead
- Repo working directory: /Users/davec/.hermes/hermes-agent

## Concepts
- Python subprocess worker path propagation
- git pre-push hook
- hermes_cli kanban_db_dispatch

## Files
- `hermes_cli/kanban_db_dispatch.py`
- `/Users/davec/.hermes/.git/modules/hermes-agent/hooks/pre-push`

_Importance: 5 · Confidence: 1_
