---
type: Error
title: Chrome DevTools WebSocket connection rejected with 403 Forbidden
description: Python CDP client blocked by Chrome remote origin policy
resource: agentmemory://observation/obs_mtd8w3nm_1d610cdf3e09
tags: ["Chrome DevTools Protocol", "WebSocket origin policy", "--remote-allow-origins", "CDP remote debugging", "error"]
timestamp: 2026-08-28T17:48:12.800069+00:00
source: agentmemory
session_id: 20260828_120911_c41db6
importance: 5
confidence: 1
---
# Summary

A Python script attempted to connect to Chrome's DevTools Protocol via WebSocket to inspect page DOM elements, but the connection was rejected with HTTP 403 Forbidden because Chrome's origin policy blocked the http://127.0.0.1:9333 origin. The error indicates Chrome was launched without the --remote-allow-origins flag, which is required for programmatic CDP access from local origins. The script needed to match specific UI markers (GW-MOUNT-HERE, TEST-SWITCHER-BUTTON, etc.) but never established the WebSocket connection.

## Facts
- Script queried http://127.0.0.1:9333/json to discover Chrome DevTools Protocol targets and locate a page-type target
- WebSocket handshake to page["webSocketDebuggerUrl"] failed with HTTP 403 Forbidden
- Error message: Rejected an incoming WebSocket connection from the http://127.0.0.1:9333 origin
- Required fix: launch Chrome with --remote-allow-origins=http://127.0.0.1:9333 or --remote-allow-origins=*
- Python websocket-client library used for CDP connection
- Script intended to extract DOM elements matching GW-MOUNT-HERE, TEST-SWITCHER-BUTTON, NESTED-PLACEHOLDER, connection-switcher, This device, SESSIONS
- Exit code reported as 0 despite the traceback being printed to stdout
- Script path: /private/tmp/hermes_exec_4c3554d391bf/script.py

## Concepts
- Chrome DevTools Protocol
- WebSocket origin policy
- --remote-allow-origins
- CDP remote debugging

## Files
- `/private/tmp/hermes_exec_4c3554d391bf/script.py`

_Importance: 5 · Confidence: 1_
