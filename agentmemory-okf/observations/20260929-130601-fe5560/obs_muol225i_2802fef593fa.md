---
type: CommandRun
title: Searched Hermes agent files for WebSocket gateway port configuration
description: execute_code probed config.yaml, gateway_cli.py, and tui_gateway/ws.py for WS port details
resource: agentmemory://observation/obs_muol225i_2802fef593fa
tags: ["WebSocket transport", "JSON-RPC server", "gateway port configuration", "Hermes agent", "commandrun"]
timestamp: 2026-09-30T20:53:56.450601+00:00
source: agentmemory
session_id: 20260929_130601_fe5560
importance: 5
confidence: 1
---
# Summary

Ran shell greps to locate the WebSocket gateway port and transport implementation in the Hermes agent. Confirmed tui_gateway/ws.py is the WS transport module, though the specific port value was not returned in the captured output. This helps map how the desktop app connects to the local gateway.

## Facts
- Searched /Users/davec/.hermes/config.yaml for ws://, wss://, gateway.port, GATEWAY_WS
- Searched /Users/davec/.hermes/hermes-agent/hermes_cli/gateway_cli.py for DEFAULT_PORT, default_port, 8787, 9310
- Identified /Users/davec/.hermes/hermes-agent/tui_gateway/ws.py as the WebSocket transport for the tui_gateway JSON-RPC server, reusing tui_gateway.server.dispatch
- ws.py imports asyncio, contextlib, concurrent.futures, json, logging, socket

## Concepts
- WebSocket transport
- JSON-RPC server
- gateway port configuration
- Hermes agent

## Files
- `/Users/davec/.hermes/config.yaml`
- `/Users/davec/.hermes/hermes-agent/hermes_cli/gateway_cli.py`
- `/Users/davec/.hermes/hermes-agent/tui_gateway/ws.py`

_Importance: 5 · Confidence: 1_
