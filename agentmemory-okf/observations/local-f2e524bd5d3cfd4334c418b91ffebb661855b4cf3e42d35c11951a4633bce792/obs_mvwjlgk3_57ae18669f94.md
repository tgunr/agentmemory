---
type: CommandRun
title: Grep found /api/ws WebSocket references across gateway, TUI, and CLI
description: Searched tui_gateway, gateway, and hermes_cli Python files for api/ws
resource: agentmemory://observation/obs_mvwjlgk3_57ae18669f94
tags: ["WebSocket endpoint /api/ws", "TUI gateway", "API routing", "セッション WebSocket", "commandrun"]
timestamp: 2026-10-31T15:14:54.093474+00:00
source: agentmemory
session_id: local-f2e524bd5d3cfd4334c418b91ffebb661855b4cf3e42d35c11951a4633bce792
importance: 5
confidence: 1
---
# Summary

A grep across the Hermes agent codebase located the /api/ws WebSocket endpoint definitions and usages. The endpoint is mounted in tui_gateway/ws.py, routed in gateway/run_api.py, consumed by hermes_cli/gateway_client.py and main.py, and referenced for drain/liveness logic in gateway/drain_control.py and scale_to_zero.py. This confirms /api/ws is the central native session WebSocket for local CLI/TUI/Desktop sessions.

## Facts
- Command searched for "api/ws" in tui_gateway/*.py, gateway/*.py, hermes_cli/*.py
- tui_gateway/ws.py line 4 documents mounting @app.websocket("/api/ws") async def ws(ws): await handle_ws(ws)
- gateway/run_api.py lines 358, 388, 402 check scope path == '/api/ws' for native session WebSocket
- hermes_cli/gateway_client.py line 44 constructs ws URL from api_origin + "/api/ws"
- hermes_cli/main.py line 2626 references Desktop chat using in-process /api/ws gateway
- tui_gateway/agent_factory.py line 642 notes Dashboard /api/ws uses mcp_startup; TUI stdio uses entry
- gateway/drain_control.py line 53 and gateway/scale_to_zero.py line 39 reference /api/ws dial-back and liveness

## Concepts
- WebSocket endpoint /api/ws
- TUI gateway
- API routing
- セッション WebSocket

## Files
- `tui_gateway/ws.py`
- `gateway/run_api.py`
- `hermes_cli/gateway_client.py`
- `hermes_cli/main.py`
- `tui_gateway/agent_factory.py`
- `gateway/drain_control.py`
- `gateway/scale_to_zero.py`

_Importance: 5 · Confidence: 1_
