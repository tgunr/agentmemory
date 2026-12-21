---
type: CommandRun
title: Kilo AI WebSocket gateway probe returns HTTP 405
description: Diagnostic script run in /Users/davec/Work/freefall
resource: agentmemory://observation/obs_mxw49z4v_b7c8b798d794
tags: ["WebSocket connection testing", "HTTP 405 Method Not Allowed", "Kilo AI API", "Python asyncio websockets", "commandrun"]
timestamp: 2026-12-20T17:25:28.735285+00:00
source: agentmemory
session_id: local-825348b6fe7cdf62be36da7acdc1a1dc748afa4617f1f1e623206acf50584eab
importance: 5
confidence: 1
---
# Summary

A diagnostic Python script attempted to open WebSocket connections to two Kilo AI gateway endpoints. Both were rejected with HTTP 405 Method Not Allowed, indicating the WebSocket service is unavailable at those paths or expects a different connection method. This matters for debugging realtime API connectivity in the freefall project.

## Facts
- Python asyncio script probed wss://api.kilo.ai/api/gateway/realtime and wss://api.kilo.ai/api/gateway/v1/realtime using websockets.asyncio.client
- Both connections failed with InvalidStatus: server rejected WebSocket connection: HTTP 405
- Command ran via heredoc with PYTHONPATH=.venv/bin/python, duration 1204ms, exit code 0
- Command was auto-approved by a saved 'always' approval for script execution via heredoc
- KILO_API_KEY was read from environment and sent as Bearer token in Authorization header

## Concepts
- WebSocket connection testing
- HTTP 405 Method Not Allowed
- Kilo AI API
- Python asyncio websockets

## Files
- `/Users/davec/Work/freefall`

_Importance: 5 · Confidence: 1_
