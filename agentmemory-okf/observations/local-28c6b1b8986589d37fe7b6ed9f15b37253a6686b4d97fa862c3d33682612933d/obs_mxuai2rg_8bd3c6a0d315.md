---
type: CommandRun
title: Inspect tui_gateway transport abstraction and socket config
description: Read first 80 lines of transport.py and grepped for socket/tcp patterns across tui_gateway modules
resource: agentmemory://observation/obs_mxuai2rg_8bd3c6a0d315
tags: ["JSON-RPC transport abstraction", "ContextVar context binding", "stdio transport with lazy stdout resolution", "peer-gone error handling", "tui_gateway", "commandrun"]
timestamp: 2026-12-19T10:44:12.028848+00:00
source: agentmemory
session_id: local-28c6b1b8986589d37fe7b6ed9f15b37253a6686b4d97fa862c3d33682612933d
importance: 4
confidence: 1
---
# Summary

A terminal command inspected the tui_gateway transport layer to understand how JSON-RPC messages are dispatched over stdio or WebSocket, and searched for socket configuration across transport, entry, and server modules. The transport uses a ContextVar to track the active peer per context and gracefully handles broken pipe scenarios through peer-gone errno detection.

## Facts
- Command ran in ~/.hermes/hermes-agent: sed -n '1,80p' tui_gateway/transport.py plus grep for AF_UNIX|unix_socket|socket_path|tcp|port in transport.py, entry.py, server.py
- Transport Protocol defines write(obj: dict) -> bool and close() methods
- Active transport tracked via ContextVar _current_transport named "hermes_gateway_transport"; bind_transport/reset_transport manage context lifecycle
- StdioTransport fallback resolves _real_stdout lazily so tests monkey-patching stdout keep working
- _PEER_GONE_ERRNOS frozenset includes EPIPE, ECONNRESET, EBADF, ESHUTDOWN and Windows WSAECONNRESET/WSAESHUTDOWN
- HERMES_TUI_GATEWAY_NO_FLUSH env var (1/true/yes/on) disables stream.flush to avoid blocking on half-closed pipes
- Grep output was truncated, so socket/tcp matches in entry.py and server.py are not visible

## Concepts
- JSON-RPC transport abstraction
- ContextVar context binding
- stdio transport with lazy stdout resolution
- peer-gone error handling
- tui_gateway

## Files
- `~/.hermes/hermes-agent/tui_gateway/transport.py`

_Importance: 4 · Confidence: 1_
