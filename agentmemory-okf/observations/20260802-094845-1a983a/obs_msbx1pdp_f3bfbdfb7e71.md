---
type: FileRead
title: Read llama.cpp launch agent configuration
description: Inspecting com.davec.llamacpp.plist
resource: agentmemory://observation/obs_msbx1pdp_f3bfbdfb7e71
tags: ["macOS launchd", "llama.cpp", "plist configuration", "local LLM server", "fileread"]
timestamp: 2026-08-02T14:49:10.330122+00:00
source: agentmemory
session_id: 20260802_094845_1a983a
importance: 3
confidence: 1
---
# Summary

The user read the macOS launch agent plist file to understand how the local llama.cpp server is configured and started. This identifies the model being used, the network port, and the logging locations.

## Facts
- Service runs /opt/homebrew/bin/llama-server
- Model path: /Users/davec/.cache/llama/llama3.2-3b.gguf
- Server listens on 127.0.0.1:8081
- Configured with -ngl 99 and context size -c 65536
- Logs are directed to /tmp/llamacpp.out.log and /tmp/llamacpp.err.log

## Concepts
- macOS launchd
- llama.cpp
- plist configuration
- local LLM server

## Files
- `/Users/davec/Library/LaunchAgents/com.davec.llamacpp.plist`

_Importance: 3 · Confidence: 1_
