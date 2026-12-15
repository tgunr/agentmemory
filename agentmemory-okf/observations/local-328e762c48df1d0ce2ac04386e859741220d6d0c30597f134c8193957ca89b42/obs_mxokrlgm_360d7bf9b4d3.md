---
type: CommandRun
title: Inspect LaunchAgents plists
description: Reviewing macOS LaunchAgent configuration files
resource: agentmemory://observation/obs_mxokrlgm_360d7bf9b4d3
tags: ["macOS LaunchAgents", "plist", "Ollama", "background services", "commandrun"]
timestamp: 2026-12-15T10:44:55.270641+00:00
source: agentmemory
session_id: local-328e762c48df1d0ce2ac04386e859741220d6d0c30597f134c8193957ca89b42
importance: 3
confidence: 1
---
# Summary

The user executed a loop to cat multiple plist files in `~/Library/LaunchAgents`. This was done to audit current background services and compare different versions of Ollama and Turboquant launch configurations.

## Facts
- Active agent `com.davec.ollama-lan.plist` runs `/Users/davec/.ollama/start-ollama.sh` via bash.
- Logs for ollama-lan are located at `/Users/davec/Library/Logs/ollama-lan.out.log` and `ollama-lan.err.log`.
- A disabled version `com.davec.ollama-lan.plist.disabled` uses direct `/usr/local/bin/ollama serve` commands.
- Multiple backup and disabled plists exist for `turboquant.serve` and `llamacpp`.

## Concepts
- macOS LaunchAgents
- plist
- Ollama
- background services

## Files
- `~/Library/LaunchAgents/com.davec.ollama-lan.plist`
- `~/Library/LaunchAgents/com.davec.ollama-lan.plist.bak-20261109-222834`
- `~/Library/LaunchAgents/com.davec.ollama-lan.plist.disabled`
- `~/Library/LaunchAgents/com.turboquant.serve.plist.disabled-20260827`
- `~/Library/LaunchAgents/com.turboquant.serve.plist.disabled-20261001`
- `~/Library/LaunchAgents/com.davec.llamacpp.plist.disabled`
- `~/Library/LaunchAgents/homebrew.mxcl.selenium-server.plist.disabled`

_Importance: 3 · Confidence: 1_
