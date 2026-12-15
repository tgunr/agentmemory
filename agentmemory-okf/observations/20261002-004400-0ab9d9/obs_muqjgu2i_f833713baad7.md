---
type: Search
title: Search for gateway shutdown and termination logic
description: Searching for lifecycle management patterns in the hermes-agent codebase
resource: agentmemory://observation/obs_muqjgu2i_f833713baad7
tags: ["process termination", "lifecycle management", "gateway shutdown", "child process management", "search"]
timestamp: 2026-10-02T05:44:58.935816+00:00
source: agentmemory
session_id: 20261002_004400_0ab9d9
importance: 5
confidence: 1
---
# Summary

The search identified several components responsible for terminating the gateway and its child processes. This includes platform-specific termination in Windows, desktop-managed gateway termination, and shutdown health reporting.

## Facts
- Found references to `_terminate_desktop_managed_gateway` in `hermes_cli/web_server_gateway.py` and `hermes_cli/web_server.py`
- Found `_force_terminate_known_gateway_pids` in `hermes_cli/gateway_windows.py` and `hermes_cli/gateway.py`
- Found shutdown health export logic in `gateway/run.py` and `gateway/run_shutdown.py`
- Documentation indicates the Raft agent bridge is terminated when the gateway shuts down

## Concepts
- process termination
- lifecycle management
- gateway shutdown
- child process management

## Files
- `/Users/davec/.hermes/hermes-agent/tools/approval_human_wait.py`
- `/Users/davec/.hermes/hermes-agent/gateway/status.py`
- `/Users/davec/.hermes/hermes-agent/hermes_cli/web_server_gateway.py`
- `/Users/davec/.hermes/hermes-agent/gateway/run_shutdown.py`
- `/Users/davec/.hermes/hermes-agent/hermes_cli/gateway_windows.py`
- `/Users/davec/.hermes/hermes-agent/gateway/run.py`
- `/Users/davec/.hermes/hermes-agent/hermes_cli/gateway.py`
- `/Users/davec/.hermes/hermes-agent/hermes_cli/web_server.py`
- `/Users/davec/.hermes/hermes-agent/website/docs/user-guide/messaging/raft.md`
- `/Users/davec/.hermes/hermes-agent/website/docs/user-guide/features/kanban.md`
- `/Users/davec/.hermes/hermes-agent/tests/hermes_cli/test_dashboard_admin_endpoints.py`

_Importance: 5 · Confidence: 1_
