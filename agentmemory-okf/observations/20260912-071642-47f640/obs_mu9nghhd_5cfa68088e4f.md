---
type: CommandRun
title: Inspect Kilousagebar LaunchAgent plist and status
description: Terminal command examined com.davec.kilousagebar agent configuration and launchd state
resource: agentmemory://observation/obs_mu9nghhd_5cfa68088e4f
tags: ["LaunchAgent", "launchctl", "macOS launchd", "plist configuration", "commandrun"]
timestamp: 2026-09-20T10:04:36.093170+00:00
source: agentmemory
session_id: 20260912_071642_47f640
importance: 3
confidence: 1
---
# Summary

A terminal command inspected the com.davec.kilousagebar LaunchAgent plist and its launchd status. The agent runs KiloUsageBar with RunAtLoad and KeepAlive enabled, logging stdout/stderr to /tmp/kilousagebar.log. launchctl reports the agent is running with PID 82181 and last exit status 15, with OnDemand disabled.

## Facts
- plist Label: com.davec.kilousagebar
- Program: /Users/davec/.hermes/scripts/KiloUsageBar
- RunAtLoad: true, KeepAlive: true
- StandardOutPath and StandardErrorPath: /tmp/kilousagebar.log
- launchctl status: PID 82181, LastExitStatus 15, OnDemand false
- LimitLoadToSessionType: Aqua
- Command output redirected to /tmp/kilo_kill3.txt

## Concepts
- LaunchAgent
- launchctl
- macOS launchd
- plist configuration

## Files
- `~/Library/LaunchAgents/com.davec.kilousagebar.plist`
- `/tmp/kilo_kill3.txt`
- `/Users/davec/.hermes/scripts/KiloUsageBar`
- `/tmp/kilousagebar.log`

_Importance: 3 · Confidence: 1_
