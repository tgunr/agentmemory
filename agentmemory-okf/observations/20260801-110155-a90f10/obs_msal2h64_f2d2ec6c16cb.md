---
type: CommandRun
title: Re-launched llama.cpp server on port 8081 via launchd
description: Health-checked com.davec.llamacpp LaunchAgent until it responded OK
resource: agentmemory://observation/obs_msal2h64_f2d2ec6c16cb
tags: ["llama.cpp server", "launchd LaunchAgent", "LLM inference API health check", "commandrun"]
timestamp: 2026-08-01T16:26:04.776119+00:00
source: agentmemory
session_id: 20260801_110155_a90f10
importance: 5
confidence: 1
---
# Summary

Re-launched the local llama.cpp inference service using a macOS LaunchAgent. The server became healthy on port 8081 right away, responding to a chat completions test request with "OK", and launchctl confirms the job is active under PID 18064.

## Facts
- Command loaded ~/Library/LaunchAgents/com.davec.llamacpp.plist with launchctl
- llama-server listens on 127.0.0.1:8081, model llama3.2:3b
- curl health check to /v1/chat/completions returned OK immediately
- launchctl list shows com.davec.llamacpp running with PID 18064
- Exit code 0, no errors

## Concepts
- llama.cpp server
- launchd LaunchAgent
- LLM inference API health check

## Files
- `~/Library/LaunchAgents/com.davec.llamacpp.plist`

_Importance: 5 · Confidence: 1_
