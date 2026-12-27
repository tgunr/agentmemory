---
type: FileRead
title: Viewed llamacpp launchd plist template
description: Skill: local-model-providers
resource: agentmemory://observation/obs_msaxx4sc_a5a1d6e87149
tags: ["launchd plist", "llama-server", "local model provider", "macOS service configuration", "fileread"]
timestamp: 2026-08-01T22:25:50.454758+00:00
source: agentmemory
session_id: 20260801_110155_a90f10
importance: 4
confidence: 1
---
# Summary

The local-model-providers skill read a macOS launchd plist template that defines llama-server as a persistent background service. The configuration specifies model path, server arguments, environment variables, and log files for running a local LLM inference endpoint on port 8081.

## Facts
- Skill "local-model-providers" viewed templates/llamacpp-launchd.plist
- Plist configures launchd service com.davec.llamacpp running /opt/homebrew/bin/llama-server
- Model: /Users/davec/.cache/llama/MODEL.gguf with alias MODEL, host 127.0.0.1, port 8081, -ngl 99, -c 65536
- RunAtLoad and KeepAlive enabled; logs to /tmp/llamacpp.out.log and /tmp/llamacpp.err.log
- Environment PATH: /opt/homebrew/bin:/usr/local/bin:/usr/bin:/bin; HOME: /Users/davec

## Concepts
- launchd plist
- llama-server
- local model provider
- macOS service configuration

## Files
- `templates/llamacpp-launchd.plist`

_Importance: 4 · Confidence: 1_
