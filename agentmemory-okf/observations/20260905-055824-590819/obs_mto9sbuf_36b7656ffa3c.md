---
type: CommandRun
title: List ollama launchctl services
description: Terminal command executed to check running ollama services
resource: agentmemory://observation/obs_mto9sbuf_36b7656ffa3c
tags: ["launchctl", "ollama", "macOS launch agents", "commandrun"]
timestamp: 2026-09-05T10:58:44.339898+00:00
source: agentmemory
session_id: 20260905_055824_590819
importance: 3
confidence: 1
---
# Summary

A terminal command was run to list launchctl services matching ollama. Three ollama-related services were found: com.davec.ollama-lan and com.ollama.ollama are not running, while net.polymicro.ollama is active with process ID 22564. This confirms ollama is running on the macOS system through a launch agent.

## Facts
- Command: launchctl list | grep -i ollama 2>&1
- Service com.davec.ollama-lan is not running (status dash, exit 0)
- Service com.ollama.ollama is not running (status dash, exit 0)
- Service net.polymicro.ollama is running with PID 22564 (exit 1)
- Command exit code was 0 with no error

## Concepts
- launchctl
- ollama
- macOS launch agents

_Importance: 3 · Confidence: 1_
