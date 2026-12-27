---
type: CommandRun
title: Restarted llama.cpp launchd service on port 8081; model still loading
description: launchctl bootout/load of com.davec.llamacpp; completion test returned 503
resource: agentmemory://observation/obs_msakpcz6_ecc5e51d877b
tags: ["llama.cpp", "launchd service management", "model loading / warmup", "HTTP 503 service unavailable", "commandrun"]
timestamp: 2026-08-01T16:15:52.814800+00:00
source: agentmemory
session_id: 20260801_110155_a90f10
importance: 4
confidence: 1
---
# Summary

The llama.cpp launchd service was stopped and reloaded from its plist. The HTTP server came up quickly on port 8081 but is still loading the model, returning 503 "Loading model" on the chat completions endpoint. The model needs more time to finish loading before serving requests.

## Facts
- Service label: com.davec.llamacpp
- Plist path: ~/Library/LaunchAgents/com.davec.llamacpp.plist
- Endpoint: http://127.0.0.1:8081/v1/chat/completions
- Server began responding after 2 seconds with HTTP 503
- Completion test returned error: "Loading model", type unavailable_error, code 503
- Model identifier used in test: llama3.2:3b
- Exit code of the command: 0

## Concepts
- llama.cpp
- launchd service management
- model loading / warmup
- HTTP 503 service unavailable

## Files
- `~/Library/LaunchAgents/com.davec.llamacpp.plist`

_Importance: 4 · Confidence: 1_
