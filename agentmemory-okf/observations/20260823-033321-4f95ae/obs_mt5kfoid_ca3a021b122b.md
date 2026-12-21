---
type: CommandRun
title: Ollama launchd config and Hermes llama-server process inspection
description: macOS terminal check of ollama jobs, plists, and running model servers
resource: agentmemory://observation/obs_mt5kfoid_ca3a021b122b
tags: ["launchd", "ollama", "llama-server", "Hermes", "macOS LaunchAgents", "commandrun"]
timestamp: 2026-08-23T08:49:12.657060+00:00
source: agentmemory
session_id: 20260823_033321_4f95ae
importance: 5
confidence: 1
---
# Summary

Inspected ollama launchd configuration and running processes to verify how Hermes connects to local models. Found multiple ollama launchd jobs and plist agents configured to auto-start, plus a dedicated Hermes llama-server process running a specific model offline on port 58953, separate from the standard ollama serve instances. Hermes and Finder are both active applications.

## Facts
- launchctl shows com.ollama.ollama (unloaded, dash) and net.polymicro.ollama running at PID 25114
- Three LaunchAgent plists exist with KeepAlive=true and RunAtLoad=true: ai.hermes.gateway-ollama.plist, com.davec.ollama-lan.plist, net.polymicro.ollama.plist
- llama-server PID 83915 runs model blob sha256-504ced... on port 58953 from /Volumes/AI/ollama/.ollama/models with flags --no-webui --offline -c 32768 -np 1 --flash-attn auto -b 1024 -ub 1024 --context-shift --keep 4 --chat-template chatml
- ollama serve processes run at PIDs 25114 (/usr/local/bin/ollama) and 25079 (/Applications/Ollama.app)
- Finder and Hermes applications are confirmed running via System Events

## Concepts
- launchd
- ollama
- llama-server
- Hermes
- macOS LaunchAgents

## Files
- `/Users/davec/Library/LaunchAgents/ai.hermes.gateway-ollama.plist`
- `/Users/davec/Library/LaunchAgents/com.davec.ollama-lan.plist`
- `/Users/davec/Library/LaunchAgents/net.polymicro.ollama.plist`

_Importance: 5 · Confidence: 1_
