---
type: CommandRun
title: Found ollama launchd plists in user LaunchAgents
description: Searched macOS LaunchAgents/LaunchDaemons for ollama references
resource: agentmemory://observation/obs_mta8m04y_c0f1a292323b
tags: ["macOS launchd plist", "LaunchAgents", "ollama serve", "commandrun"]
timestamp: 2026-08-26T15:17:03.145284+00:00
source: agentmemory
session_id: 20260826_095759_48b148
importance: 5
confidence: 1
---
# Summary

A shell command scanned standard macOS launchd directories for plists referencing ollama. It discovered three user-level LaunchAgent plists, two of which launch /usr/local/bin/ollama serve (one is disabled), and a third that launches a Hermes gateway Python module. No system daemons reference ollama.

## Facts
- Three plist files mention ollama: ai.hermes.gateway-ollama.plist, com.davec.ollama-lan.plist.disabled, net.polymicro.ollama.plist
- All three are in /Users/davec/Library/LaunchAgents/ (user agents, not system daemons)
- com.davec.ollama-lan.plist.disabled and net.polymicro.ollama.plist both run /usr/local/bin/ollama serve
- ai.hermes.gateway-ollama.plist runs a Python module from /Users/davec/.hermes/hermes-agent/.venv/bin/python instead of ollama directly
- No system launchd daemons (root) mention ollama

## Concepts
- macOS launchd plist
- LaunchAgents
- ollama serve

## Files
- `/Users/davec/Library/LaunchAgents/ai.hermes.gateway-ollama.plist`
- `/Users/davec/Library/LaunchAgents/com.davec.ollama-lan.plist.disabled`
- `/Users/davec/Library/LaunchAgents/net.polymicro.ollama.plist`

_Importance: 5 · Confidence: 1_
