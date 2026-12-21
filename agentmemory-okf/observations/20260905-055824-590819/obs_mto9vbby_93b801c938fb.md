---
type: CommandRun
title: Found Ollama-related LaunchAgent plist files
description: Searched ~/Library/LaunchAgents for ollama plists
resource: agentmemory://observation/obs_mto9vbby_93b801c938fb
tags: ["LaunchAgents", "launchd plist", "ollama", "commandrun"]
timestamp: 2026-09-05T11:01:03.642670+00:00
source: agentmemory
session_id: 20260905_055824_590819
importance: 3
confidence: 1
---
# Summary

A terminal search for Ollama-related LaunchAgent plist files returned four matches in the user's LaunchAgents directory, including one disabled variant and entries from multiple bundle identifiers.

## Facts
- Command: find ~/Library/LaunchAgents -name '*ollama*' 2>/dev/null
- Found: /Users/davec/Library/LaunchAgents/com.davec.ollama-lan.plist
- Found: /Users/davec/Library/LaunchAgents/ai.hermes.gateway-ollama.plist
- Found: /Users/davec/Library/LaunchAgents/com.davec.ollama-lan.plist.disabled
- Found: /Users/davec/Library/LaunchAgents/net.polymicro.ollama.plist

## Concepts
- LaunchAgents
- launchd plist
- ollama

## Files
- `/Users/davec/Library/LaunchAgents/com.davec.ollama-lan.plist`
- `/Users/davec/Library/LaunchAgents/ai.hermes.gateway-ollama.plist`
- `/Users/davec/Library/LaunchAgents/com.davec.ollama-lan.plist.disabled`
- `/Users/davec/Library/LaunchAgents/net.polymicro.ollama.plist`

_Importance: 3 · Confidence: 1_
