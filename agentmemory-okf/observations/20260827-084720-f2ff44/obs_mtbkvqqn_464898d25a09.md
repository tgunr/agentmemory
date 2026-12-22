---
type: FileRead
title: Read macOS LaunchAgent plist for Hermes Ollama Gateway
description: /Users/davec/Library/LaunchAgents/ai.hermes.gateway-ollama.plist
resource: agentmemory://observation/obs_mtbkvqqn_464898d25a09
tags: ["macOS LaunchAgent", "plist configuration", "Hermes gateway service", "fileread"]
timestamp: 2026-08-27T13:48:19.099959+00:00
source: agentmemory
session_id: 20260827_084720_f2ff44
importance: 5
confidence: 1
---
# Summary

Read the LaunchAgent plist config that manages the Hermes Gateway Ollama service on macOS. The service runs hermes_cli.main with ollama profile in gateway mode, is set to run at load and stay alive, but is currently disabled.

## Facts
- Label: ai.hermes.gateway-ollama
- Program: /Users/davec/.hermes/hermes-agent/.venv/bin/python -m hermes_cli.main --profile ollama gateway run --replace
- WorkingDirectory: /Users/davec
- RunAtLoad: true, KeepAlive: true
- Disabled: true (agent is currently disabled)
- Log paths: /Users/davec/Library/Logs/hermes-gateway-ollama.out.log and .err.log
- Environment PATH: /usr/local/bin:/usr/bin:/bin:/opt/homebrew/bin

## Concepts
- macOS LaunchAgent
- plist configuration
- Hermes gateway service

## Files
- `/Users/davec/Library/LaunchAgents/ai.hermes.gateway-ollama.plist`

_Importance: 5 · Confidence: 1_
