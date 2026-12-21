---
type: CommandRun
title: Inspect kanban defaults in hermes-agent config
description: Read-only inspection of the "kanban" section in hermes_cli/config_defaults.py
resource: agentmemory://observation/obs_mupvwlg9_d3032a098cf9
tags: ["kanban configuration", "config_defaults.py", "dispatcher tick", "failure limit auto-block", "sdlc-review skill", "commandrun"]
timestamp: 2026-10-01T18:45:23.479003+00:00
source: agentmemory
session_id: 20261001_132750_ad16bd
importance: 2
confidence: 1
---
# Summary

A terminal command read the kanban section of hermes_cli/config_defaults.py to confirm default gateway and dispatch behavior. It showed in-process gateway dispatch with a 60-second tick and auto-blocking after two consecutive failures. These defaults matter for understanding Kanban notification and task execution behavior before changing them.

## Facts
- kanban.auto_subscribe_on_create = True: auto-subscribes the originating gateway/TUI session to completion and block events when kanban_create is called from a session with a persistent delivery channel; disable for profiles that prefer explicit kanban_notify-subscribe calls.
- kanban.notify_in_gateway = True: gateway polls and delivers Kanban subscriptions; disabling avoids an idle five-second board probe on profiles that do not own notification subscriptions.
- kanban.dispatch_in_gateway = True: dispatcher runs inside the gateway process (~300µs per idle tick); False only if running as a separate unit or not wanting the gateway to spawn workers.
- kanban.review_dispatch = True: auto-claims review-column tasks and spawns the assigned profile with the bundled sdlc-review skill; disable when reviews are done manually from the dashboard.
- kanban.dispatch_interval_seconds = 60: seconds between dispatcher ticks; lower is snappier pickup, higher reduces SQL pressure.
- kanban.failure_limit = 2: auto-block after this many consecutive non-success attempts (spawn_failed, timed_out, crashed) for the same task/profile; reassignment resets the streak.
- Worker stdout/stderr log rotation at spawn time is set to 2 MiB plus one backup (output truncated), and raising it retains more early-failure evidence from long-running workers.

## Concepts
- kanban configuration
- config_defaults.py
- dispatcher tick
- failure limit auto-block
- sdlc-review skill

## Files
- `~/.hermes/hermes-agent/hermes_cli/config_defaults.py`

_Importance: 2 · Confidence: 1_
