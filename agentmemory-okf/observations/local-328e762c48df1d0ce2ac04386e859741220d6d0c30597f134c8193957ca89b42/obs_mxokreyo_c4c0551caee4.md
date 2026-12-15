---
type: discovery
title: List macOS LaunchAgents
description: Enumerating user-level background services via plist inspection
resource: agentmemory://observation/obs_mxokreyo_c4c0551caee4
tags: ["macOS LaunchAgents", "plist parsing", "background services", "discovery"]
timestamp: 2026-12-15T10:44:46.848936+00:00
source: agentmemory
session_id: local-328e762c48df1d0ce2ac04386e859741220d6d0c30597f134c8193957ca89b42
importance: 3
confidence: 1
---
# Summary

The agent executed a Python command to audit all user-level LaunchAgents on the system. This provides visibility into background processes, automated tasks, and persistent services currently configured on the macOS host.

## Facts
- Used a Python script to iterate through ~/Library/LaunchAgents
- Parsed plist files to extract 'Label' keys
- Identified several relevant services: ai.hermes.*, com.mcp.memory-server, com.davec.hermes.gitautocommit, and com.github.agentmemory
- Detected disabled or backup plists (e.g., com.davec.llamacpp.plist.disabled)

## Concepts
- macOS LaunchAgents
- plist parsing
- background services

## Files
- `~/Library/LaunchAgents`

_Importance: 3 · Confidence: 1_
