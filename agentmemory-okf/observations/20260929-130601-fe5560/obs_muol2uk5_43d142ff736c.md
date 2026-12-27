---
type: Search
title: Hermes CLI websocket/serve launch mechanism discovered
description: Searched hermes_cli directory for handle_ws and websocket references
resource: agentmemory://observation/obs_muol2uk5_43d142ff736c
tags: ["websocket", "handle_ws", "hermes serve", "TCP server", "Hermes CLI", "search"]
timestamp: 2026-09-30T20:54:33.267035+00:00
source: agentmemory
session_id: 20260929_130601_fe5560
importance: 4
confidence: 1
---
# Summary

The agent executed a shell search inside the Hermes agent CLI to locate the websocket server launch path. It listed serve/ws-related files and grepped Python sources for handle_ws or websocket, identifying web_server_chat.py, config_defaults.py, console_engine.py, pty_session.py, and shared_session_attach.py as the key files defining or referencing the WebSocket handler.

## Facts
- Directory listing of /Users/davec/.hermes/hermes-agent/hermes_cli matched files like gateway_windows.py, gateway_windows_legacy.py, web_server_chat.py, web_server_gateway.py, update_serve_resume.py
- Grep for handle_ws|websocket found: config_defaults.py, console_engine.py, pty_session.py, shared_session_attach.py, web_server_chat.py
- Investigation goal was to find how "hermes serve" mounts handle_ws over a TCP port

## Concepts
- websocket
- handle_ws
- hermes serve
- TCP server
- Hermes CLI

## Files
- `/Users/davec/.hermes/hermes-agent/hermes_cli/web_server_chat.py`
- `/Users/davec/.hermes/hermes-agent/hermes_cli/config_defaults.py`
- `/Users/davec/.hermes/hermes-agent/hermes_cli/console_engine.py`
- `/Users/davec/.hermes/hermes-agent/hermes_cli/pty_session.py`
- `/Users/davec/.hermes/hermes-agent/hermes_cli/shared_session_attach.py`

_Importance: 4 · Confidence: 1_
