---
type: CommandRun
title: launchd Hermes service status check
description: Inspecting running Hermes launchd agents and plist files
resource: agentmemory://observation/obs_mta6kqvc_739d5580a80b
tags: ["launchd", "Hermes services", "commandrun"]
timestamp: 2026-08-26T14:20:05.253897+00:00
source: agentmemory
session_id: 20260826_091205_22c9a1
importance: 3
confidence: 1
---
# Summary

Checked launchd for Hermes-related agents. The webui and gateway are currently running, while the watchdog and gitautocommit agents are not loaded. The gateway's last exit code 143 indicates it previously terminated via SIGTERM.

## Facts
- ai.hermes.webui is running with PID 1292, exit status 0
- ai.hermes.gateway is running with PID 81635, last exit status 143 (SIGTERM)
- ai.hermes.webui-watchdog is not loaded (status "-"), exit status 0
- com.davec.hermes.gitautocommit is not loaded (status "-"), exit status 0
- Five plists present: ai.hermes.gateway-ollama.plist, ai.hermes.gateway.plist, ai.hermes.webui-watchdog.plist, ai.hermes.webui.plist, com.davec.hermes.gitautocommit.plist

## Concepts
- launchd
- Hermes services

## Files
- `~/Library/LaunchAgents/ai.hermes.gateway.plist`
- `~/Library/LaunchAgents/ai.hermes.webui.plist`

_Importance: 3 · Confidence: 1_
