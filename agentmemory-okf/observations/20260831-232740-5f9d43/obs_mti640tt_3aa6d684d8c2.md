---
type: discovery
title: Inspect Ollama launchd service state
description: Investigating Ollama service configuration and running status via launchctl
resource: agentmemory://observation/obs_mti640tt_3aa6d684d8c2
tags: ["launchd", "macOS LaunchAgent", "plist configuration", "service lifecycle", "ollama serve", "discovery"]
timestamp: 2026-09-01T04:29:14.413851+00:00
source: agentmemory
session_id: 20260831_232740_5f9d43
importance: 5
confidence: 1
---
# Summary

The user checked the status of Ollama services managed by launchd. While the service is recognized by launchctl, the configuration files indicate they are explicitly disabled, which likely prevents the service from running persistently despite being scheduled.

## Facts
- Service 'net.polymicro.ollama' is loaded in launchd (state: spawn scheduled) but has an active count of 0.
- The plist for 'net.polymicro.ollama' has <key>Disabled</key> set to <true/>.
- The binary being used is /usr/local/bin/ollama with the 'serve' argument.
- An additional disabled plist 'com.davec.ollama-lan.plist.disabled' exists for a LAN-based Ollama configuration.

## Concepts
- launchd
- macOS LaunchAgent
- plist configuration
- service lifecycle
- ollama serve

## Files
- `~/Library/LaunchAgents/net.polymicro.ollama.plist`
- `~/Library/LaunchAgents/com.davec.ollama-lan.plist.disabled`

_Importance: 5 · Confidence: 1_
