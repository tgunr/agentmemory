---
type: CommandRun
title: Inspect Google Update LaunchAgents
description: Investigating background update processes and keystone services
resource: agentmemory://observation/obs_mxolbvas_fbbb8e505237
tags: ["macOS LaunchAgents", "Google Software Update", "Keystone service", "launchctl", "plist configuration", "commandrun"]
timestamp: 2026-12-15T11:00:41.140760+00:00
source: agentmemory
session_id: local-328e762c48df1d0ce2ac04386e859741220d6d0c30597f134c8193957ca89b42
importance: 3
confidence: 1
---
# Summary

The user executed a series of commands to audit Google's software update mechanisms on macOS. This involved reading specific plist configurations, listing relevant LaunchAgents, and checking active services via launchctl to understand background update behavior.

## Facts
- com.google.GoogleUpdater.wake.plist is configured to run every 3600 seconds
- The updater executable is located at /Users/davec/Library/Application Support/Google/GoogleUpdater/Current/GoogleUpdater.app/Contents/MacOS/GoogleUpdater
- Multiple Keystone/Google LaunchAgents found in /Library/LaunchAgents/, including com.google.keystone.agent.plist and org.chromium.keystone.agent.plist
- launchctl shows com.google.GoogleUpdater.wake is currently loaded

## Concepts
- macOS LaunchAgents
- Google Software Update
- Keystone service
- launchctl
- plist configuration

## Files
- `~/Library/LaunchAgents/com.google.GoogleUpdater.wake.plist`
- `/Library/LaunchAgents/com.google.keystone.agent.plist`
- `/Library/LaunchAgents/com.google.keystone.xpcservice.plist`
- `/Library/LaunchAgents/org.chromium.keystone.agent.plist`
- `/Library/LaunchAgents/org.chromium.keystone.xpcservice.plist`

_Importance: 3 · Confidence: 1_
