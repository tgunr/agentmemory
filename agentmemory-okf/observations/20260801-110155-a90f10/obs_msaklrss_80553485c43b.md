---
type: file_write
title: Created LaunchAgent plist for llama-server
description: macOS LaunchAgent config for local llama.cpp API server
resource: agentmemory://observation/obs_msaklrss_80553485c43b
tags: ["macOS LaunchAgent", "llama.cpp server", "property list (plist)", "local LLM API", "file_write"]
timestamp: 2026-08-01T16:13:05.370485+00:00
source: agentmemory
session_id: 20260801_110155_a90f10
importance: 5
confidence: 1
---
# Summary

The agent wrote a macOS LaunchAgent property list that runs llama-server as a persistent background service. It serves the llama3.2-3b GGUF model via a local API on 127.0.0.1:8080 with 99 GPU layers and an 8192 token context window, configured to start at load and remain alive. Standard output and error are logged to /tmp files.

## Facts
- Path: /Users/davec/Library/LaunchAgents/com.davec.llamacpp.plist
- Label: com.davec.llamacpp
- Binary: /opt/homebrew/bin/llama-server with model /Users/davec/.cache/llama/llama3.2-3b.gguf
- Alias: llama3.2:3b, host 127.0.0.1, port 8080, -ngl 99, -c 8192
- RunAtLoad and KeepAlive enabled; logs to /tmp/llamacpp.out.log and /tmp/llamacpp.err.log
- Bytes written: 1277

## Concepts
- macOS LaunchAgent
- llama.cpp server
- property list (plist)
- local LLM API

## Files
- `/Users/davec/Library/LaunchAgents/com.davec.llamacpp.plist`

_Importance: 5 · Confidence: 1_
