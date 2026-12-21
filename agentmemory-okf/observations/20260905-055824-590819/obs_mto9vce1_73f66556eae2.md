---
type: CommandRun
title: Check ollama LaunchAgent status via launchctl
description: Terminal command to inspect ollama service state
resource: agentmemory://observation/obs_mto9vce1_73f66556eae2
tags: ["LaunchAgent", "launchd", "macOS services", "ollama serve", "commandrun"]
timestamp: 2026-09-05T11:01:05.013456+00:00
source: agentmemory
session_id: 20260905_055824_590819
importance: 5
confidence: 1
---
# Summary

A terminal command queried launchd to print the status of the ollama LaunchAgent. Output confirms ollama serve is running under user 501 with PID 22564, managed by a plist in the user's LaunchAgents directory. This indicates a local ollama LLM service is active on macOS.

## Facts
- ollama is running as LaunchAgent net.polymicro.ollama for user 501
- plist path: /Users/davec/Library/LaunchAgents/net.polymicro.ollama.plist
- program: /usr/local/bin/ollama with argument serve
- state = running, pid = 22564, domain = gui/501
- environment includes XPC_SERVICE_NAME => net.polymicro.ollama

## Concepts
- LaunchAgent
- launchd
- macOS services
- ollama serve

## Files
- `/Users/davec/Library/LaunchAgents/net.polymicro.ollama.plist`
- `/usr/local/bin/ollama`

_Importance: 5 · Confidence: 1_
