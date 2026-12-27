---
type: FileRead
title: Read web_server_chat.py WebSocket/PTY plumbing module
description: /Users/davec/.hermes/hermes-agent/hermes_cli/web_server_chat.py (lines 1-88, truncated)
resource: agentmemory://observation/obs_mufd0mqv_6bf3217abef8
tags: ["WebSocket PTY bridge", "FastAPI WebSocket", "PtySessionRegistry", "platform-specific imports", "fileread"]
timestamp: 2026-09-24T09:58:57.315033+00:00
source: agentmemory
session_id: 10aafa537e2b
importance: 4
confidence: 1
---
# Summary

Read the first ~88 lines of web_server_chat.py, which implements WebSocket-to-PTY bridging for a terminal chat interface. The module selects a platform-specific PTY bridge (pywinpty/ConPTY on Windows, fcntl/termios on POSIX), configures a shared PtySessionRegistry with TTL and buffer limits, and defines pump coroutines for streaming PTY output to WebSocket clients with half-open-socket protection. Content was truncated, so later lines (auth gates, argv resolution, URL building) were not observed.

## Facts
- File path: /Users/davec/.hermes/hermes-agent/hermes_cli/web_server_chat.py
- Module provides chat/terminal WebSocket plumbing: PTY bridge selection and registry, WS client/origin/auth gates, chat argv resolution, gateway/sidecar URL building
- Imports FastAPI (FastAPI, WebSocket, WebSocketDisconnect), asyncio, hmac, os, re, sys, tempfile, threading, urllib.request, pathlib.Path, typing.Optional
- Imports PtySessionRegistry from hermes_cli.pty_session
- Platform-specific PTY bridge: Windows uses hermes_cli.win_pty_bridge.WinPtyBridge, POSIX uses hermes_cli.pty_bridge.PtyBridge; both expose same surface
- _PTY_BRIDGE_AVAILABLE flag set True on successful import, False with PtyUnavailableError stub on ImportError
- PTY_REGISTRY = PtySessionRegistry(ttl=30*60, max_sessions=16, buffer_cap=1*1024*1024, read_timeout=_PTY_READ_CHUNK_TIMEOUT)
- Constants: _RESIZE_RE = re.compile(rb"\\x1b\\[RESIZE:(\\d+);(\\d+)\\]"), _PTY_READ_CHUNK_TIMEOUT = 0.2, _PTY_IDLE_BACKOFF = 0.05
- Functions seen: _close_stalled_pty_input(ws, path), _legacy_pump(ws, bridge) with inner pump_pty_to_ws() coroutine
- Logger name: hermes_cli.web_server

## Concepts
- WebSocket PTY bridge
- FastAPI WebSocket
- PtySessionRegistry
- platform-specific imports

## Files
- `/Users/davec/.hermes/hermes-agent/hermes_cli/web_server_chat.py`

_Importance: 4 · Confidence: 1_
