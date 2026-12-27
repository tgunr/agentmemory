---
type: CommandRun
title: Chrome DevTools WebSocket connection rejected with 403 Forbidden
description: Python script blocked by Chrome origin policy on port 9333
resource: agentmemory://observation/obs_mtd8zazd_20d766bf86a4
tags: ["Chrome DevTools Protocol", "WebSocket origin validation", "--remote-allow-origins", "CDP debugging", "commandrun"]
timestamp: 2026-08-28T17:50:42.262186+00:00
source: agentmemory
session_id: 20260828_120911_c41db6
importance: 5
confidence: 1
---
# Summary

A Python automation script attempted to connect to Chrome DevTools Protocol via WebSocket on localhost port 9333, but Chrome rejected the handshake with HTTP 403 Forbidden because the requesting origin was not in Chrome's allowed origins list. The error indicates Chrome was launched without the --remote-allow-origins flag, blocking programmatic CDP access. The script's goal was to inject JavaScript into the page to locate DOM elements containing specific test and mounting markers.

## Facts
- Script queried http://127.0.0.1:9333/json to enumerate Chrome debugging targets
- WebSocket handshake to page webSocketDebuggerUrl returned HTTP 403 Forbidden
- Chrome error: origin http://127.0.0.1:9333 not allowed; requires --remote-allow-origins flag
- Suggested flags: --remote-allow-origins=http://127.0.0.1:9333 or --remote-allow-origins=*
- Script uses websocket-client create_connection without custom Origin header
- Intended JS evaluation targets DOM elements with markers: GW-MOUNT-HERE, TEST-SWITCHER-BUTTON, NESTED-PLACEHOLDER, connection-switcher, This device
- Execution duration 19.41s, exit code 0, stdout 1436 bytes

## Concepts
- Chrome DevTools Protocol
- WebSocket origin validation
- --remote-allow-origins
- CDP debugging

## Files
- `/private/tmp/hermes_exec_09e3a17a42d3/script.py`

_Importance: 5 · Confidence: 1_
