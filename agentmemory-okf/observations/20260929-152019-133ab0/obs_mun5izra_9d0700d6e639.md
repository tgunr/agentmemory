---
type: CommandRun
title: kanban dispatch command located in CLI and dispatch module
description: grep and help output in hermes-agent repo
resource: agentmemory://observation/obs_mun5izra_9d0700d6e639
tags: ["kanban CLI", "command routing", "dispatcher", "hermes gateway", "commandrun"]
timestamp: 2026-09-29T20:51:26.467850+00:00
source: agentmemory
session_id: 20260929_152019_133ab0
importance: 5
confidence: 1
---
# Summary

A terminal grep confirmed that the `dispatch` subcommand of `hermes kanban` is registered in `hermes_cli/kanban.py` (line 1332 maps `"dispatch"` to `_cmd_dispatch`, and line 210 lists it among commands) with implementation in `hermes_cli/kanban_db_dispatch.py`. The help text describes it as a single dispatcher pass that reclaims stale tasks, promotes ready tasks, and spawns workers. The related `daemon` subcommand is deprecated because the dispatcher now runs in the gateway.

## Facts
- hermes_cli/kanban.py:210 lists "dispatch" among available kanban commands
- hermes_cli/kanban.py:1332 maps "dispatch" to _cmd_dispatch in the command dictionary
- Dispatch logic resides in hermes_cli/kanban_db_dispatch.py (defines dispatch_once or run_dispatch)
- `hermes kanban dispatch` performs one dispatcher pass: reclaim stale, promote ready, spawn workers
- `daemon` subcommand is DEPRECATED; dispatcher now runs in the gateway via `hermes gateway start`

## Concepts
- kanban CLI
- command routing
- dispatcher
- hermes gateway

## Files
- `hermes_cli/kanban.py`
- `hermes_cli/kanban_db_dispatch.py`

_Importance: 5 · Confidence: 1_
