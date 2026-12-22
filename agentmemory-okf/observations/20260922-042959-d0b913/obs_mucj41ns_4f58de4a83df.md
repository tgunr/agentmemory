---
type: CommandRun
title: OpenWarp process and provider configuration status check
description: Verifying running warp-oss processes and settings.toml provider blocks
resource: agentmemory://observation/obs_mucj41ns_4f58de4a83df
tags: ["process inspection", "TOML configuration", "OpenWarp providers", "commandrun"]
timestamp: 2026-09-22T10:26:15.780204+00:00
source: agentmemory
session_id: 20260922_042959_d0b913
importance: 5
confidence: 1
---
# Summary

Ran a diagnostic command to confirm OpenWarp application processes are active and to inspect provider block boundaries in the settings.toml configuration. The app is running with two processes, the settings file is present, and three provider blocks were identified with their base URLs, IDs, and names. This establishes the current runtime state and provider configuration layout.

## Facts
- OpenWarp is running: PID 28369 (warp-oss terminal-server, parent PID 28363) and PID 28363 (warp-oss main app)
- Settings file exists at /Users/davec/.openwarp/settings.toml, 137153 bytes, modified Sep 22 04:56
- Provider block at lines 69-4619: base_url = https://api.kilo.ai/api/gateway, id = empty, name = "Kilo"
- Provider block at lines 4620-4716: base_url = http://localhost:11434/v1/, id = 7d81511e-0ab9-4bfc-aad2-e2d9154e9581, name = OLLAMA
- Provider block at lines 4717-5203: base_url = https://ollama.com/v1, id = 18db618c-f0b9-4467-84af-9559ab2ae586, name = Ollama Cloud
- Command completed with exit code 0, no errors

## Concepts
- process inspection
- TOML configuration
- OpenWarp providers

## Files
- `/Users/davec/.openwarp/settings.toml`

_Importance: 5 · Confidence: 1_
