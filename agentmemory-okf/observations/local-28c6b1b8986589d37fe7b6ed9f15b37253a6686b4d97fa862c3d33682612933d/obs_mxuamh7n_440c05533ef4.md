---
type: FileRead
title: Read hermes-agent Programmatic Integration docs
description: Terminal sed read of apps/docs/content/en/developer-guide/programmatic-integration.md
resource: agentmemory://observation/obs_mxuamh7n_440c05533ef4
tags: ["ACP (Agent Client Protocol)", "JSON-RPC over stdio", "TUI gateway", "hermes-gateway-v1", "WebSocket", "OpenAI-compatible HTTP API", "Server-Sent Events", "AIAgent core", "fileread"]
timestamp: 2026-12-19T10:47:37.379121+00:00
source: agentmemory
session_id: local-28c6b1b8986589d37fe7b6ed9f15b37253a6686b4d97fa862c3d33682612933d
importance: 5
confidence: 1
---
# Summary

An agent read the first 120 lines of the hermes-agent programmatic integration documentation to learn how external programs can drive the agent. The doc enumerates three wire-level protocols (ACP, TUI gateway JSON-RPC, HTTP/SSE API server) all built on one AIAgent core, with concrete commands, file paths, and gateway client details that are relevant for building IDE plugins or custom UIs.

## Facts
- Docs document three protocols for driving hermes-agent externally: ACP, TUI gateway JSON-RPC, and OpenAI-compatible HTTP API server; all three share the same AIAgent core.
- ACP is JSON-RPC over stdio, implemented in acp_adapter/, invoked via `hermes acp`, `hermes acp --check`, `hermes acp --setup`; used by VS Code, Zed, JetBrains IDE ACP plugins; exposes session creation, prompt submission, streaming chunks, tool-call events, permission requests, session fork, cancel, auth.
- TUI gateway is the method/event catalog behind the Ink TUI, Desktop app, and embedded dashboard PTY bridge, implemented in tui_gateway/server.py; Ink TUI connects over WebSocket at /api/ws with protocol hermes-gateway-v1 using a single-use ticket per connection; external hosts can speak the same frames over stdio via tui_gateway/entry.py or WebSocket via tui_gateway/ws.py.
- A Node client package @hermes/shared/gateway-client in apps/shared dials the owner with a ticket, reads runtime.describe before session.create, translates for hermes-gateway-v1 via @hermes/shared/gateway-canonical, reconnects with backoff, re-ensures a gone owner bounded times per minute, and emits typed events from @hermes/shared/gateway-types; caller supplies connect(start, recover) returning {url, protocols, profile_id, instance_id}, re-run per reconnect since tickets are single-use.
- API server is HTTP + Server-Sent Events in gateway/platforms/api_server.py, targeting OpenAI-compatible frontends such as Open WebUI, LobeChat, LibreChat and language-agnostic web clients.

## Concepts
- ACP (Agent Client Protocol)
- JSON-RPC over stdio
- TUI gateway
- hermes-gateway-v1
- WebSocket
- OpenAI-compatible HTTP API
- Server-Sent Events
- AIAgent core
- gateway-client

## Files
- `~/.hermes/hermes-agent/apps/docs/content/en/developer-guide/programmatic-integration.md`
- `acp_adapter/`
- `tui_gateway/server.py`
- `tui_gateway/entry.py`
- `tui_gateway/ws.py`
- `gateway/platforms/api_server.py`

_Importance: 5 · Confidence: 1_
