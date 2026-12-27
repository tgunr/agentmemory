---
type: CommandRun
title: Unloaded KiloUsageBar launchd agent, one survivor remains
description: Stopped KeepAlive respawns via launchctl unload on com.davec.kilousagebar
resource: agentmemory://observation/obs_mu9nq4qs_1f06d5b48f0c
tags: ["launchd", "launchctl", "macOS launch agents", "service lifecycle management", "commandrun"]
timestamp: 2026-09-20T10:12:06.144625+00:00
source: agentmemory
session_id: 20260912_071642_47f640
importance: 5
confidence: 1
---
# Summary

The agent unloaded successfully and is no longer registered with launchctl, but one process (PID 90567) survived the unload step and still matches the KiloUsageBar process name. The operation was explicitly approved by the user as it involved stopping a launchd service.

## Facts
- Command unloaded ~/Library/LaunchAgents/com.davec.kilousagebar.plist via launchctl
- launchctl list confirms service no longer found: "Could not find service \"com.davec.kilousagebar\" in domain for port"
- Survivor process found: PID 90567 matching KiloUsageBar/hermes/scripts/KiloUsageBar pattern
- Full command output written to /tmp/kilo_kill4.txt
- Operation required and received user approval for stopping/restarting hermes launchd service

## Concepts
- launchd
- launchctl
- macOS launch agents
- service lifecycle management

## Files
- `/tmp/kilo_kill4.txt`
- `~/Library/LaunchAgents/com.davec.kilousagebar.plist`

_Importance: 5 · Confidence: 1_
