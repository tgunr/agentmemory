---
type: CommandRun
title: List macOS LaunchAgents
description: Inspecting ~/Library/LaunchAgents/ directory
resource: agentmemory://observation/obs_mxokr9md_6c8a0fda027a
tags: ["macOS LaunchAgents", "plist", "background services", "commandrun"]
timestamp: 2026-12-15T10:44:39.925930+00:00
source: agentmemory
session_id: local-328e762c48df1d0ce2ac04386e859741220d6d0c30597f134c8193957ca89b42
importance: 3
confidence: 1
---
# Summary

The user executed an ls command to inspect the macOS LaunchAgents directory. This provides visibility into background processes and scheduled tasks currently configured for the user, specifically highlighting Hermes and AgentMemory services.

## Facts
- Directory contains multiple .plist files for various services
- Identified several ai.hermes related agents: basic-memory-obsidian-backfill, gateway, webui-watchdog, and webui
- Other significant agents include com.mcp.memory-server.plist, com.github.agentmemory.plist, and net.polymicro.ollama.plist
- Some agents are disabled via .disabled or .disabled-YYYYMMDD suffixes

## Concepts
- macOS LaunchAgents
- plist
- background services

## Files
- `~/Library/LaunchAgents/`

_Importance: 3 · Confidence: 1_
