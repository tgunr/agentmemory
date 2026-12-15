---
type: CommandRun
title: Search for Kilo-related applications and processes
description: Scanning ~/Applications, /Applications, and running processes
resource: agentmemory://observation/obs_mxnn3t5r_d36e39f056d8
tags: ["process monitoring", "macOS application discovery", "KiloUsageBar", "commandrun"]
timestamp: 2026-12-14T19:02:38.175196+00:00
source: agentmemory
session_id: local-1f4efe0e4f90e49b5fe873f52bd1ddc51576e0244ecdef903732942a5950077d
importance: 3
confidence: 1
---
# Summary

The user executed a compound command to locate any application or process related to "Kilo" or "usage". The search confirmed the existence of Kilo.app and an active KiloUsageBar script running from a hidden directory.

## Facts
- Kilo.app is located in /Applications
- A process named KiloUsageBar is running at /Users/davec/.hermes/scripts/KiloUsageBar (PID 5168)
- UsageTrackingAgent is running via System/Library/PrivateFrameworks/UsageTracking.framework (PID 25592)

## Concepts
- process monitoring
- macOS application discovery
- KiloUsageBar

## Files
- `/Applications/Kilo.app`
- `/Users/davec/.hermes/scripts/KiloUsageBar`

_Importance: 3 · Confidence: 1_
