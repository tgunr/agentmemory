---
type: CommandRun
title: Audit macOS LaunchAgents
description: Inspecting ~/Library/LaunchAgents for duplicate labels and configuration files
resource: agentmemory://observation/obs_mxokrzvv_f35518fdaff4
tags: ["macOS LaunchAgents", "plist auditing", "background services", "persistence mechanisms", "commandrun"]
timestamp: 2026-12-15T10:45:13.963849+00:00
source: agentmemory
session_id: local-328e762c48df1d0ce2ac04386e859741220d6d0c30597f134c8193957ca89b42
importance: 3
confidence: 1
---
# Summary

A Python script was executed via terminal to audit the macOS LaunchAgents directory. This was done to identify duplicate service labels and list all active background agents, providing visibility into the system's persistence layer.

## Facts
- Found 34 live .plist files in ~/Library/LaunchAgents/
- Identified duplicate Labels: ['(none)']
- Identified hidden files: ['.DS_Store']
- Key services detected include: ai.hermes, com.davec, com.google, com.setapp, and net.polymicro

## Concepts
- macOS LaunchAgents
- plist auditing
- background services
- persistence mechanisms

## Files
- `~/Library/LaunchAgents/`

_Importance: 3 · Confidence: 1_
