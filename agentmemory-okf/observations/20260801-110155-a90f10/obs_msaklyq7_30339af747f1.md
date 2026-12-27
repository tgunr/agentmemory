---
type: CommandRun
title: llama.cpp LaunchAgent started and /v1/models queried
description: macOS terminal command restarted the local llama.cpp HTTP server and verified it is up
resource: agentmemory://observation/obs_msaklyq7_30339af747f1
tags: ["llama.cpp", "macOS LaunchAgent", "launchd service management", "HTTP API health check", "commandrun"]
timestamp: 2026-08-01T16:13:14.282952+00:00
source: agentmemory
session_id: 20260801_110155_a90f10
importance: 5
confidence: 1
---
# Summary

The user restarted the llama.cpp LaunchAgent service via launchctl and polled the local /v1/models endpoint until it returned HTTP 200. The server came up after 1 second, but the model list is empty, meaning no model is currently loaded in the running instance.

## Facts
- Ran launchctl bootout then launchctl load for ~/Library/LaunchAgents/com.davec.llamacpp.plist
- Server at http://127.0.0.1:8080 responded HTTP 200 after 1 second
- GET /v1/models returned {"data":[],"object":"list"} — no models currently loaded
- Command exited with code 0 and no errors

## Concepts
- llama.cpp
- macOS LaunchAgent
- launchd service management
- HTTP API health check

## Files
- `~/Library/LaunchAgents/com.davec.llamacpp.plist`

_Importance: 5 · Confidence: 1_
