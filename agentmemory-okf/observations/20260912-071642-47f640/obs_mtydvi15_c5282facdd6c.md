---
type: CommandRun
title: Restart KiloUsageBar service
description: Stopping running processes and swapping binary in ~/.hermes/scripts
resource: agentmemory://observation/obs_mtydvi15_c5282facdd6c
tags: ["service restart", "binary swapping", "launchd", "process management", "commandrun"]
timestamp: 2026-09-12T12:50:52.549397+00:00
source: agentmemory
session_id: 20260912_071642_47f640
importance: 5
confidence: 1
---
# Summary

The command forcefully stopped the KiloUsageBar service via launchctl and process killing, then replaced the existing binary with a new version. This is part of a service restart/update procedure for the Hermes environment.

## Facts
- Detected running PID: 13049
- Successfully ran launchctl bootout for com.davec.kilousagebar
- Swapped KiloUsageBar.new to KiloUsageBar
- Current binary size is 88480 bytes
- The process is currently not running after the swap

## Concepts
- service restart
- binary swapping
- launchd
- process management

## Files
- `~/.hermes/scripts/KiloUsageBar`
- `~/.hermes/scripts/KiloUsageBar.new`

_Importance: 5 · Confidence: 1_
