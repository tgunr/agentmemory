---
type: FileRead
title: View llama.cpp launchd plist template
description: Inspecting local model provider configuration
resource: agentmemory://observation/obs_msbx1pb6_9b1f5ed29d54
tags: ["launchd plist", "llama.cpp", "macOS service configuration", "llama-server", "fileread"]
timestamp: 2026-08-02T14:49:10.238367+00:00
source: agentmemory
session_id: 20260802_094845_1a983a
importance: 3
confidence: 1
---
# Summary

The agent read the content of the llama.cpp launchd plist template to understand how the local model provider service is configured for automatic execution on macOS.

## Facts
- The template configures a macOS launchd service for llama-server.
- Service Label: com.davec.llamacpp
- llama-server arguments include model path, alias, host 127.0.0.1, port 8081, -ngl 99, and context size 65536.
- Logs are directed to /tmp/llamacpp.out.log and /tmp/llamacpp.err.log.
- The service is set to RunAtLoad and KeepAlive.

## Concepts
- launchd plist
- llama.cpp
- macOS service configuration
- llama-server

## Files
- `templates/llamacpp-launchd.plist`

_Importance: 3 · Confidence: 1_
