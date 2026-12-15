---
type: CommandRun
title: Remove Google Keystone launch agents and daemons
description: Cleaning up Google and Chromium update services
resource: agentmemory://observation/obs_mxole6o2_f1cd7eb5eb6e
tags: ["macOS LaunchAgents", "macOS LaunchDaemons", "Google Keystone", "system cleanup", "commandrun"]
timestamp: 2026-12-15T11:02:29.186659+00:00
source: agentmemory
session_id: local-328e762c48df1d0ce2ac04386e859741220d6d0c30597f134c8193957ca89b42
importance: 5
confidence: 1
---
# Summary

The user executed a sequence of commands to delete Google and Chromium Keystone update agents and daemons. A verification step using 'find' confirmed the cleanup was successful without affecting the primary GoogleUpdater service.

## Facts
- Removed several Keystone-related plists from ~/Library/LaunchAgents and /Library/LaunchAgents/Daemons
- Verified that no files matching '*keystone*' remain in standard launch directories
- Confirmed that GoogleUpdater.wake.plist remains untouched

## Concepts
- macOS LaunchAgents
- macOS LaunchDaemons
- Google Keystone
- system cleanup

## Files
- `~/Library/LaunchAgents/com.google.keystone.agent.plist`
- `~/Library/LaunchAgents/com.google.keystone.xpcservice.plist`
- `/Library/LaunchAgents/com.google.keystone.agent.plist`
- `/Library/LaunchAgents/com.google.keystone.xpcservice.plist`
- `/Library/LaunchAgents/org.chromium.keystone.agent.plist`
- `/Library/LaunchAgents/org.chromium.keystone.xpcservice.plist`
- `/Library/LaunchDaemons/com.google.keystone.daemon.plist`
- `~/Library/LaunchAgents/com.google.GoogleUpdater.wake.plist`

_Importance: 5 · Confidence: 1_
