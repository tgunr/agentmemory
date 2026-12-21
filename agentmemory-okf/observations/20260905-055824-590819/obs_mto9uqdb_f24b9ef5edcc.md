---
type: CommandRun
title: Ollama services and processes detected on macOS
description: launchctl and ps output shows multiple ollama entries
resource: agentmemory://observation/obs_mto9uqdb_f24b9ef5edcc
tags: ["ollama", "launchd services", "macOS process management", "commandrun"]
timestamp: 2026-09-05T11:00:36.474950+00:00
source: agentmemory
session_id: 20260905_055824_590819
importance: 3
confidence: 1
---
# Summary

A terminal command checked for ollama-related launchd services and running processes. The output reveals multiple ollama installations or service configurations on this macOS system, with one active ollama serve process running under user davec.

## Facts
- launchctl list shows three ollama services: com.davec.ollama-lan, com.ollama.ollama, net.polymicro.ollama
- ps aux shows ollama serve running as PID 22564 at path /usr/local/bin/ollama serve
- Command exit code was 0 with no errors

## Concepts
- ollama
- launchd services
- macOS process management

_Importance: 3 · Confidence: 1_
