---
type: CommandRun
title: CDP WebSocket connection rejected with 403 Forbidden
description: Python script attempted Chrome DevTools Protocol connection on port 9333
resource: agentmemory://observation/obs_mtd8wu2o_b80a0ccab41c
tags: ["Chrome DevTools Protocol", "WebSocket handshake", "--remote-allow-origins", "CDP remote origin blocking", "commandrun"]
timestamp: 2026-08-28T17:48:47.037853+00:00
source: agentmemory
session_id: 20260828_120911_c41db6
importance: 5
confidence: 1
---
# Summary

A Python script tried to attach to Chrome via the Chrome DevTools Protocol over WebSocket on localhost:9333. The handshake was rejected with 403 Forbidden because Chrome blocks remote origins by default; the error message explicitly recommends launching Chrome with --remote-allow-origins to permit the connection. This blocks any DOM inspection or automation relying on CDP until the browser flag is adjusted.

## Facts
- Script queried http://127.0.0.1:9333/json to find a page-type debug target
- WebSocket handshake to the page's webSocketDebuggerUrl returned HTTP 403 Forbidden
- Chrome rejected the connection due to origin policy; suggested fix is --remote-allow-origins=http://127.0.0.1:9333 or --remote-allow-origins=*
- Script intended to evaluate JavaScript in the page to locate DOM elements matching GW-MOUNT-HERE, TEST-SWITCHER-BUTTON, NESTED-PLACEHOLDER, connection-switcher, or "This device"
- Execution failed at websocket.create_connection; exit code 0, duration 15.66s

## Concepts
- Chrome DevTools Protocol
- WebSocket handshake
- --remote-allow-origins
- CDP remote origin blocking

## Files
- `/private/tmp/hermes_exec_ccb1582a928c/script.py`

_Importance: 5 · Confidence: 1_
