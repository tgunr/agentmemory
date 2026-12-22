---
type: Search
title: Explored gateway restart logic and webapp router structure
description: Searched Hermes agent codebase for restart references and webapp route definitions
resource: agentmemory://observation/obs_mxyf7o3w_2e8dbdced8ef
tags: ["gateway restart mechanism", "webapp router", "APIRouter route registration", "search"]
timestamp: 2026-12-22T08:07:09.260697+00:00
source: agentmemory
session_id: local-b04bac732b44aa80d85598403a98d8d3023ea7fb38f0f3af30cdaf65f76145c0
importance: 5
confidence: 1
---
# Summary

Ran multiple grep commands to locate restart-related logic and webapp route registrations across the Hermes agent. Discovered that webapp_listener.py contains documentation and error messages about gateway restarts, ops.py sets up an APIRouter with pairing endpoints, and numerous files across gateway/ and hermes_cli/ implement restart mechanisms and webapp routing.

## Facts
- webapp_listener.py mentions restarts at lines 4, 16, 416, 432, 445, 472, 502 including a RuntimeError at line 472 about restarting the gateway when webapp is off
- Webapp router modules found under hermes_cli/web_routers/: audio.py, backend_migration.py, chat_ws.py, display.py, gateway_connections.py, gateway_connections_reach.py, status.py, webapp_access.py, webapp.py, webapp_relay_proxy.py
- ops.py defines router at line 42 and registers /api/pairing GET route at line 87
- Files referencing restart_gateway or gateway restart paths include gateway/run_shutdown.py, gateway/restart_loop_guard.py, hermes_cli/main.py, hermes_cli/web_server_lifecycle.py, hermes_cli/web_server.py, hermes_cli/webapp_launcher.py, and several web_routers modules

## Concepts
- gateway restart mechanism
- webapp router
- APIRouter route registration

## Files
- `/home/davec/.hermes/hermes-agent/gateway/webapp_listener.py`
- `/home/davec/.hermes/hermes-agent/hermes_cli/web_routers/ops.py`
- `/home/davec/.hermes/hermes-agent/gateway/run_shutdown.py`
- `/home/davec/.hermes/hermes-agent/gateway/restart_loop_guard.py`
- `/home/davec/.hermes/hermes-agent/hermes_cli/web_server_lifecycle.py`
- `/home/davec/.hermes/hermes-agent/hermes_cli/web_server.py`
- `/home/davec/.hermes/hermes-agent/hermes_cli/webapp_launcher.py`

_Importance: 5 · Confidence: 1_
