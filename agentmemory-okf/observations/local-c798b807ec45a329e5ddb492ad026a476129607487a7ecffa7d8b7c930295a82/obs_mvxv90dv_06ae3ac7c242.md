---
type: CommandRun
title: Grep for "running" state references in tui_gateway
description: Searched all Python files in tui_gateway for occurrences of "running"
resource: agentmemory://observation/obs_mvxv90dv_06ae3ac7c242
tags: ["session state management", "task lifecycle tracking", "running state constant", "async task status", "commandrun"]
timestamp: 2026-11-01T13:28:54.828587+00:00
source: agentmemory
session_id: local-c798b807ec45a329e5ddb492ad026a476129607487a7ecffa7d8b7c930295a82
importance: 4
confidence: 1
---
# Summary

A grep search revealed that the "running" state is a central concept across the tui_gateway codebase, used for session tracking, task lifecycle management, and activity status computation. The state appears in session dictionaries, task statuses, and runtime status constants across compute host, hosted room driver/service, and methods modules.

## Facts
- Command: grep -rn '"running"' tui_gateway/*.py | head -30
- Found matches across 13 Python files in the tui_gateway directory
- session["running"] is set to True at methods_prompt.py:806
- session["running"] is set to False at compute_host.py:269,301; methods_prompt.py:666,691,697
- _ACTIVE_RUN_STATES in hosted_room_peer_http.py:42 includes "running", "queued", "waiting_for_approval", "stopping"
- _LIVE_STATUSES in hosted_room_service.py:37 is ("queued", "running", "stopping")
- _STOPPABLE_STATUSES in hosted_room_service.py:38 includes "running", "indeterminate", "deferred", "stopping"
- hosted_room_driver.py:998 checks info.get("active", info.get("running", False)) for activity status

## Concepts
- session state management
- task lifecycle tracking
- running state constant
- async task status

## Files
- `tui_gateway/agent_callbacks.py`
- `tui_gateway/compute_host_bridge.py`
- `tui_gateway/compute_host.py`
- `tui_gateway/hosted_room_driver.py`
- `tui_gateway/hosted_room_peer_http.py`
- `tui_gateway/hosted_room_server_rpc.py`
- `tui_gateway/hosted_room_service.py`
- `tui_gateway/methods_config_set.py`
- `tui_gateway/methods_display_watch.py`
- `tui_gateway/methods_groups.py`
- `tui_gateway/methods_prompt.py`
- `tui_gateway/methods_session_interrupt.py`

_Importance: 4 · Confidence: 1_
