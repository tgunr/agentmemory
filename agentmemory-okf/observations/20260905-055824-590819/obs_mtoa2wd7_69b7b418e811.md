---
type: FileRead
title: Read Ollama Launch Agent plist configuration
description: macOS Launch Agent for ollama serve, currently disabled
resource: agentmemory://observation/obs_mtoa2wd7_69b7b418e811
tags: ["macOS Launch Agent", "plist configuration", "Ollama service", "launchd", "fileread"]
timestamp: 2026-09-05T11:06:57.496410+00:00
source: agentmemory
session_id: 20260905_055824_590819
importance: 3
confidence: 1
---
# Summary

Read the macOS Launch Agent plist that defines the Ollama service. It configures /usr/local/bin/ollama serve to run at load with keep-alive enabled, but the service is currently disabled via the Disabled key set to true.

## Facts
- File path: /Users/davec/Library/LaunchAgents/net.polymicro.ollama.plist
- Label: net.polymicro.ollama
- Program: /usr/local/bin/ollama serve
- Environment PATH: /usr/local/bin:/usr/bin:/bin
- RunAtLoad: true, KeepAlive: true, Disabled: true
- File size: 633 bytes, 24 lines

## Concepts
- macOS Launch Agent
- plist configuration
- Ollama service
- launchd

## Files
- `/Users/davec/Library/LaunchAgents/net.polymicro.ollama.plist`

_Importance: 3 · Confidence: 1_
