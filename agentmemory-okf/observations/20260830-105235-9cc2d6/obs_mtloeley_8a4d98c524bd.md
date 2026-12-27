---
type: CommandRun
title: Trace Hermes gateway socket and /apply dispatch
description: Post-tool grep of Hermes CLI and TUI gateway code
resource: agentmemory://observation/obs_mtloeley_8a4d98c524bd
tags: ["Hermes CLI subcommands", "tui_gateway JSON-RPC dispatch", "WebSocket dashboard", "slash command routing", "/apply quick command", "newline-framed JSON", "commandrun"]
timestamp: 2026-09-03T15:24:39.271583+00:00
source: agentmemory
session_id: 20260830_105235_9cc2d6
importance: 4
confidence: 1
---
# Summary

A terminal grep was run to trace how Hermes gateway.sock handles chat/slash commands and how the /apply quick command is dispatched. Results show dispatch plumbing centered on tui_gateway.server invoked by tui_gateway/entry.py, with dashboard-owned sockets and JSON-RPC plus separate CLI subcommand imports in hermes_cli/main.py. The captured output truncated before revealing the full /apply quick-command path.

## Facts
- Grep targeted ~/.hermes/hermes-agent/hermes_cli/main.py and ~/.hermes/hermes-agent/tui_gateway/*.py for gateway.sock, loop-tick, dispatch, slash, /model, command, quick_commands, apply-last, and apply.
- hermes_cli/main.py lines 471-489 import subcommand parsers for gateway, model, slack, whatsapp, profile, setup, cron, sync, and other commands.
- tui_gateway/entry.py imports dispatch from tui_gateway.server and calls dispatch(req) at line 508; line 50 mirrors dispatcher emits to the dashboard sidebar via WebSocket.
- tui_gateway/host_supervisor.py states the dashboard process owns sockets and JSON-RPC dispatch.
- tui_gateway/event_publisher.py describes newline-framed JSON dicts matching the dispatcher wire protocol; event_replay.py notes replay matches the client's dispatch path.
- hosted_room_peer_http.py references invalid_room_dispatch and room grant handling in generic dispatch.
- Captured output was truncated after hosted_room_peer_http.py; no explicit gateway.sock chat/slash routing or /apply quick-command implementation was visible.

## Concepts
- Hermes CLI subcommands
- tui_gateway JSON-RPC dispatch
- WebSocket dashboard
- slash command routing
- /apply quick command
- newline-framed JSON

## Files
- `/Users/davec/.hermes/hermes-agent/hermes_cli/main.py`
- `/Users/davec/.hermes/hermes-agent/tui_gateway/entry.py`
- `/Users/davec/.hermes/hermes-agent/tui_gateway/event_publisher.py`
- `/Users/davec/.hermes/hermes-agent/tui_gateway/event_replay.py`
- `/Users/davec/.hermes/hermes-agent/tui_gateway/host_supervisor.py`
- `/Users/davec/.hermes/hermes-agent/tui_gateway/hosted_room_peer_http.py`

_Importance: 4 · Confidence: 1_
