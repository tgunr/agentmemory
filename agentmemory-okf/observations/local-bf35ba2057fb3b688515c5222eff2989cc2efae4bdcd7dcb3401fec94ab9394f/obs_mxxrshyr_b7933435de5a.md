---
type: CommandRun
title: Freefall.app location and process check
description: Terminal command to find Freefall app installations and running instances
resource: agentmemory://observation/obs_mxxrshyr_b7933435de5a
tags: ["macOS app bundle", "process inspection", "Freefall CLI server", "commandrun"]
timestamp: 2026-12-21T21:11:30.291993+00:00
source: agentmemory
session_id: local-bf35ba2057fb3b688515c5222eff2989cc2efae4bdcd7dcb3401fec94ab9394f
importance: 4
confidence: 1
---
# Summary

A terminal command was executed to locate Freefall.app installations and check for running processes. The command found the app installed at /Applications/Freefall.app and a development build in the workspace, with the application currently running as both a macOS app process and a Python CLI server on port 8765.

## Facts
- /Applications/Freefall.app exists on the system
- Built Freefall.app located at ~/Work/freefall/app/build/Freefall.app
- FixtureApp.app also built at ~/Work/freefall/app/build/FixtureApp.app
- Freefall process running (PID 25251) from /Applications/Freefall.app/Contents/MacOS/Freefall
- Python CLI server running on 127.0.0.1:8765 using kilo:kilo-auto/efficient app provider
- Working directory /Users/davec/Work/freefall no longer exists or is not accessible

## Concepts
- macOS app bundle
- process inspection
- Freefall CLI server

## Files
- `/Applications/Freefall.app`
- `~/Work/freefall/app/build/Freefall.app`

_Importance: 4 · Confidence: 1_
