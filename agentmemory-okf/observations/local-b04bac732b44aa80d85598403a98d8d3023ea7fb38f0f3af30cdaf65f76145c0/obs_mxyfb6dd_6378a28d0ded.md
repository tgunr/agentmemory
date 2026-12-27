---
type: Search
title: Search gateway restart/reload references and pause_gateway_for_update usage
description: grep across tui_gateway and web routers for gateway restart/reload and update-pause helpers
resource: agentmemory://observation/obs_mxyfb6dd_6378a28d0ded
tags: ["gateway restart", "gateway reload", "pause_gateway_for_update", "update wait flow", "search"]
timestamp: 2026-12-22T08:09:52.897466+00:00
source: agentmemory
session_id: local-b04bac732b44aa80d85598403a98d8d3023ea7fb38f0f3af30cdaf65f76145c0
importance: 4
confidence: 1
---
# Summary

A broad grep mapped where gateway restart/reload concepts appear in the TUI gateway and web layer. The only pause_gateway_for_update call site is the update-wait router, which imports it from gateway.control_socket and invokes it with force, only_if_draining, and a 5s timeout during update flow.

## Facts
- Methods_slash.py handles /reload mcp via gateway's own reload.mcp with consent gate.
- Methods_tools.py surfaces gateway_reloaded, platforms_restarted, activation, restart_required, sha in tool results.
- hosted_room_peer_http.py reports interrupted status with "member gateway restarted" when a member gateway restarts mid-turn.
- methods_groups.py defines _WORKER_UNAVAILABLE message prompting gateway restart.
- pause_gateway_for_update is imported from gateway.control_socket only in hermes_cli/web_routers/update_wait.py (line 477).
- update_wait.py calls pause_gateway_for_update(home, force=True, only_if_draining=True, timeout=5.0) at line 497.
- No request_service_restart or pause-for-update references found in searched paths.

## Concepts
- gateway restart
- gateway reload
- pause_gateway_for_update
- update wait flow

## Files
- `/home/davec/.hermes/hermes-agent/tui_gateway/methods_slash.py`
- `/home/davec/.hermes/hermes-agent/tui_gateway/methods_tools.py`
- `/home/davec/.hermes/hermes-agent/tui_gateway/hosted_room_peer_http.py`
- `/home/davec/.hermes/hermes-agent/tui_gateway/methods_groups.py`
- `/home/davec/.hermes/hermes-agent/hermes_cli/web_routers/update_wait.py`

_Importance: 4 · Confidence: 1_
