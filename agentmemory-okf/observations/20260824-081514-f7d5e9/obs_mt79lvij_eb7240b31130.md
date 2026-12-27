---
type: discovery
title: Listed macOS LaunchAgents directory
description: /Users/davec/Library/LaunchAgents
resource: agentmemory://observation/obs_mt79lvij_eb7240b31130
tags: ["macOS LaunchAgents", "plist configuration files", "launchd background services", "discovery"]
timestamp: 2026-08-24T13:21:38.248925+00:00
source: agentmemory
session_id: 20260824_081514_f7d5e9
importance: 3
confidence: 1
---
# Summary

Listed the user's LaunchAgents directory, revealing installed macOS background services including Hermes gateway, MCP memory server, Git autocommit, Homebrew Redis/Selenium, Dropbox and Google updaters, and Setapp agents. Two plist files are disabled and one backup copy exists, indicating prior configuration changes.

## Facts
- Directory contains 36 plist files plus .DS_Store
- Notable agents: ai.hermes.gateway.plist, com.mcp.memory-server.plist, com.davec.hermes.gitautocommit.plist
- Homebrew services present: homebrew.mxcl.redis.plist, homebrew.mxcl.selenium-server.plist
- Disabled agents: com.davec.llamacpp.plist.disabled, com.davec.ollama-lan.plist.disabled
- Backup file present: com.github.agentmemory.plist.bak

## Concepts
- macOS LaunchAgents
- plist configuration files
- launchd background services

## Files
- `/Users/davec/Library/LaunchAgents`

_Importance: 3 · Confidence: 1_
