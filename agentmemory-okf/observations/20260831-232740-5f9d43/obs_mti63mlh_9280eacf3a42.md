---
type: CommandRun
title: Checked existing Ollama launchd services
description: Ran brew services list, launchctl list, and LaunchAgents directory scan
resource: agentmemory://observation/obs_mti63mlh_9280eacf3a42
tags: ["launchd service", "launchctl", "macOS LaunchAgents", "Ollama", "commandrun"]
timestamp: 2026-09-01T04:28:55.971625+00:00
source: agentmemory
session_id: 20260831_232740_5f9d43
importance: 5
confidence: 1
---
# Summary

Investigated whether an Ollama service is already managed by launchd on macOS. Found that com.ollama.ollama is registered but not running (PID 0), while net.polymicro.ollama is active (PID 1). Multiple Ollama-related plist files exist in the user LaunchAgents directory, indicating several Ollama service configurations may be present.

## Facts
- launchctl shows com.ollama.ollama with PID 0 (not running)
- launchctl shows net.polymicro.ollama with PID 1 (running)
- ~/Library/LaunchAgents/ contains ai.hermes.gateway-ollama.plist, com.davec.ollama-lan.plist.disabled, and net.polymicro.ollama.plist
- Command exited with code 0 and no errors

## Concepts
- launchd service
- launchctl
- macOS LaunchAgents
- Ollama

## Files
- `~/Library/LaunchAgents/net.polymicro.ollama.plist`
- `~/Library/LaunchAgents/ai.hermes.gateway-ollama.plist`
- `~/Library/LaunchAgents/com.davec.ollama-lan.plist.disabled`

_Importance: 5 · Confidence: 1_
