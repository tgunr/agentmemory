---
type: CommandRun
title: Reloaded llama.cpp service on port 8081
description: Restarted com.davec.llamacpp LaunchAgent and verified health via chat completions endpoint
resource: agentmemory://observation/obs_msalr6m8_246a65d3e1c0
tags: ["launchd", "LaunchAgent", "llama.cpp", "LLM inference server", "health check polling", "commandrun"]
timestamp: 2026-08-01T16:45:17.474432+00:00
source: agentmemory
session_id: 20260801_110155_a90f10
importance: 5
confidence: 1
---
# Summary

The terminal command restarted the llama.cpp LaunchAgent service on macOS and verified it was healthy by repeatedly curling the local chat completions endpoint until it returned a non-loading response. The service came up on port 8081 serving the llama3.2:3b model with a 64K context window after approximately 2 seconds.

## Facts
- Ran launchctl bootout then launchctl load for ~/Library/LaunchAgents/com.davec.llamacpp.plist
- Polled http://127.0.0.1:8081/v1/chat/completions with model llama3.2:3b until service responded
- Service configured with 64K context window
- Service became ready after ~2 seconds, exit code 0

## Concepts
- launchd
- LaunchAgent
- llama.cpp
- LLM inference server
- health check polling

## Files
- `~/Library/LaunchAgents/com.davec.llamacpp.plist`

_Importance: 5 · Confidence: 1_
