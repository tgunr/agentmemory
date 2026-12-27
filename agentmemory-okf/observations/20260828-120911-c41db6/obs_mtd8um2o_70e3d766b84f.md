---
type: CommandRun
title: Chrome DevTools WebSocket handshake rejected with 403 Forbidden
description: Python script using websocket-client to connect to CDP on port 9333
resource: agentmemory://observation/obs_mtd8um2o_70e3d766b84f
tags: ["Chrome DevTools Protocol", "WebSocket handshake", "--remote-allow-origins", "websocket-client", "CORS/origin restriction", "commandrun"]
timestamp: 2026-08-28T17:47:03.357973+00:00
source: agentmemory
session_id: 20260828_120911_c41db6
importance: 5
confidence: 1
---
# Summary

A Python script used urllib to query the Chrome DevTools Protocol endpoint at localhost:9333, retrieved the page target, and attempted to open a WebSocket debugger connection. The handshake was rejected with HTTP 403 because the browser blocks incoming WebSocket connections from that origin unless launched with --remote-allow-origins. The script did not reach the DOM evaluation step.

## Facts
- Script fetched targets from http://127.0.0.1:9333/json and located a page target successfully
- WebSocket connection to ws://127.0.0.1:9333/devtools/page/0B16CFA5159F1DB1E02A45DB8F30E8BC failed
- Error: websocket._exceptions.WebSocketBadStatusException: Handshake status 403 Forbidden
- Rejected origin: http://127.0.0.1:9333; fix requires --remote-allow-origins=http://127.0.0.1:9333 or --remote-allow-origins=*
- Script ran from /private/tmp/hermes_exec_f668673e4071/script.py, Python 3.13.2
- Intended DOM inspection: search for markers GW-MOUNT-HERE, TEST-SWITCHER-BUTTON, NESTED-PLACEHOLDER, connection-switcher, This device

## Concepts
- Chrome DevTools Protocol
- WebSocket handshake
- --remote-allow-origins
- websocket-client
- CORS/origin restriction

## Files
- `/private/tmp/hermes_exec_f668673e4071/script.py`

_Importance: 5 · Confidence: 1_
