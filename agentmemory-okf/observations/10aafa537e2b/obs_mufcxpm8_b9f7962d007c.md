---
type: Search
title: Search for web_server/dashboard/tui_gateway references in hermes_cli
description: Investigating dashboard backend and gateway integration points
resource: agentmemory://observation/obs_mufcxpm8_b9f7962d007c
tags: ["dashboard backend", "in-process gateway", "web_server lifecycle", "tui_gateway dispatch", "fastapi uvicorn", "search"]
timestamp: 2026-09-24T09:56:41.069684+00:00
source: agentmemory
session_id: 10aafa537e2b
importance: 5
confidence: 1
---
# Summary

A grep search across hermes_cli revealed the architecture of the dashboard backend. web_server.py is the central module that lazily installs dashboard extras, imports tui_gateway.server for an in-process gateway, mounts dashboard_auth routes, runs cron scheduling, and performs periodic self-tests. chat_workspaces and chat_ws routers interact with the tui_gateway dispatch surface. The dashboard is distinct from the standalone gateway process.

## Facts
- Search command: grep -rn "web_server|dashboard" --include=*.py hermes_cli/ filtered for tui_gateway|server.py|transport
- hermes_cli/web_server.py imports from web_server_lifecycle and re-exports module-level names
- hermes_cli/web_server.py lazily ensures dashboard extras (fastapi+uvicorn) via _lazy_ensure("tool.dashboard")
- web_server.py runs cron scheduler tick inside desktop dashboard backend (not gateway)
- web_server.py has a periodic authenticated self-test loop feeding dashboard component on /api/status
- dashboard_auth/routes.py mounted at root by web_server.py; gated by gated_auth_middleware
- web_routers/chat_workspaces.py notes dashboard hosts in-process gateway (web_server imports tui_gateway.server)
- web_routers/chat_ws.py references tui_gateway.dispatch surface Ink uses over stdio for dashboard rendering
- dashboard update flow does not reliably restart dashboard (noted at line ~175)

## Concepts
- dashboard backend
- in-process gateway
- web_server lifecycle
- tui_gateway dispatch
- fastapi uvicorn

## Files
- `hermes_cli/web_server.py`
- `hermes_cli/web_server_lifecycle.py`
- `hermes_cli/dashboard_auth/routes.py`
- `hermes_cli/web_routers/chat_ws.py`
- `hermes_cli/web_routers/chat_workspaces.py`

_Importance: 5 · Confidence: 1_
