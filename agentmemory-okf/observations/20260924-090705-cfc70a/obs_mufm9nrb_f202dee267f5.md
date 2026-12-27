---
type: FileRead
title: Read inbound gateway message handling in run_inbound.py
description: Reviewed lines 1180-1359 of the Hermes agent gateway inbound dispatcher.
resource: agentmemory://observation/obs_mufm9nrb_f202dee267f5
tags: ["skill slash commands", "stacked skills", "gateway command dispatch", "pending reply interception", "liveness watchdog", "executor contextvars", "Hermes agent gateway", "fileread"]
timestamp: 2026-09-24T14:17:55.075403+00:00
source: agentmemory
session_id: 20260924_090705_cfc70a
importance: 2
confidence: 1
---
# Summary

The read inspected inbound gateway routing logic covering skill invocation, slash command dispatch, and pending reply interception. The key finding is an executor hop for skill-slash rewriting to prevent the event loop from being blocked by cold disk-bound skill scans. This matters for gateway responsiveness and liveness under large skill installs.

## Facts
- File read: ~/.hermes/hermes-agent/gateway/run_inbound.py, offset 1180, limit 180 lines.
- Skill slash-command handling emits an error telling the user to run `hermes skills config` when stacked-invocation skills are disabled for the platform.
- Stacked skills are built via `_build_stacked` with keys `[cmd_key, *extra_keys]` and `task_id=_quick_key`; failure returns "Failed to load stacked skills for /command."
- `_hm_pending_reply_intercepts` only intercepts replies owned by in-flight work (pending update prompt, clarify, slash-confirm) and only when `event.allow_gateway_control` is true.
- `_hm_dispatch_idle_commands` resolves/dispatches bang shell, canonical commands, and quick/plugin commands; non-handled skill-slash rewrites fall through to the agent.
- Skill-slash rewriting was moved to `_run_in_executor_with_context` because cold skill scans are disk-bound and previously held the loop past the liveness watchdog (#111091); the executor hop preserves profile contextvars.

## Concepts
- skill slash commands
- stacked skills
- gateway command dispatch
- pending reply interception
- liveness watchdog
- executor contextvars
- Hermes agent gateway

## Files
- `~/.hermes/hermes-agent/gateway/run_inbound.py`

_Importance: 2 · Confidence: 1_
