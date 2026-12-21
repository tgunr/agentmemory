---
type: CommandRun
title: Restarted ollama-lan service and verified it listens on port 11434
description: macOS launchctl kickstart for com.davec.ollama-lan
resource: agentmemory://observation/obs_mtoa82mt_75bff1edb15a
tags: ["launchctl", "ollama", "macOS service management", "port 11434", "commandrun"]
timestamp: 2026-09-05T11:10:58.899287+00:00
source: agentmemory
session_id: 20260905_055824_590819
importance: 5
confidence: 1
---
# Summary

Restarted the ollama-lan launchd service on macOS and verified via ps, lsof, and launchctl print that ollama serve (PID 97051) is running and listening on port 11434.

## Facts
- Ran launchctl kickstart -k gui/$(id -u)/com.davec.ollama-lan to restart the service
- ollama serve process PID 97051 running as user davec at /usr/local/bin/ollama serve
- Process is listening on TCP *:11434 (IPv6) per lsof output
- launchctl print confirms pid = 97051

## Concepts
- launchctl
- ollama
- macOS service management
- port 11434

## Files
- `/usr/local/bin/ollama`

_Importance: 5 · Confidence: 1_
