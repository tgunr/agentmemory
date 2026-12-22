---
type: CommandRun
title: Check Ollama launchctl services on macOS
description: Ran launchctl list | grep -i ollama
resource: agentmemory://observation/obs_mto9vqjq_2ad4079ffa3f
tags: ["macOS launchctl", "launchd services", "Ollama service management", "commandrun"]
timestamp: 2026-09-05T11:01:23.362615+00:00
source: agentmemory
session_id: 20260905_055824_590819
importance: 3
confidence: 1
---
# Summary

Checked macOS launchd services for Ollama processes using launchctl. Found two Ollama-related services: com.ollama.ollama which is loaded but stopped, and net.polymicro.ollama which is actively running under PID 22564. This indicates Ollama is operational via the net.polymicro service variant.

## Facts
- com.ollama.ollama is loaded but not running (PID column shows "-", exit code 0)
- net.polymicro.ollama is running with PID 22564 (exit code 1)
- Command executed: launchctl list | grep -i ollama
- Both entries are Ollama-related launchd services on macOS

## Concepts
- macOS launchctl
- launchd services
- Ollama service management

_Importance: 3 · Confidence: 1_
