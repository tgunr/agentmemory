---
type: FileRead
title: Read session_notifications.py lines 120-190
description: TUI gateway session notification and loop tick handlers
resource: agentmemory://observation/obs_mtokhvaz_934fd8a10154
tags: ["TUI session notification handling", "turn claiming / session lock", "slash command /loop wakeup routing", "LoopManager / hermes_cli.loops", "fileread"]
timestamp: 2026-09-05T15:58:32.087132+00:00
source: agentmemory
session_id: 20260830_105235_9cc2d6
importance: 3
confidence: 1
---
# Summary

Read lines 120-190 of session_notifications.py to inspect TUI notification logic. The file contains turn claiming, message submission, slash loop tick handling, and scheduled /loop wakeup dispatch via LoopManager from hermes_cli.loops.

## Facts
- Command: sed -n '120,190p' ~/.hermes/hermes-agent/tui_gateway/session_notifications.py
- Exit code 0, no error output
- Functions visible: _notif_claim_turn, _notif_log_failure, _notif_submit, _notif_loop_status, _notif_slash_loop_tick, _maybe_fire_tui_loop_tick
- _notif_claim_turn uses history_lock and session["running"] flag to claim idle sessions
- _notif_slash_loop_tick routes /loop wakeups through command.dispatch, not the model
- _maybe_fire_tui_loop_tick imports LoopManager and goal_blocks_loop_tick from hermes_cli.loops

## Concepts
- TUI session notification handling
- turn claiming / session lock
- slash command /loop wakeup routing
- LoopManager / hermes_cli.loops

## Files
- `~/.hermes/hermes-agent/tui_gateway/session_notifications.py`

_Importance: 3 · Confidence: 1_
