---
type: FileRead
title: Read agentmemory LaunchAgent plist configuration
description: macOS LaunchAgent com.github.agentmemory.plist at /Users/davec/Library/LaunchAgents/
resource: agentmemory://observation/obs_mxfw0s77_76c5e01c234c
tags: ["macOS LaunchAgent", "plist configuration", "launchd", "agentmemory", "fileread"]
timestamp: 2026-12-09T08:50:04.099279+00:00
source: agentmemory
session_id: local-5fabe598064f345bb2a50d7d857221018b82d27b6f551c2c48b52fccd3e5a1b8
importance: 3
confidence: 1
---
# Summary

Read the LaunchAgent property list that configures agentmemory to run on macOS via launchd. The plist sets environment variables, points to a wrapper shell script, and enables RunAtLoad with a 30-second throttle interval. A secret value was present in the file but is omitted here per security rules.

## Facts
- File path: /Users/davec/Library/LaunchAgents/com.github.agentmemory.plist
- Label: com.github.agentmemory, RunAtLoad: true, ThrottleInterval: 30 seconds
- ProgramArguments: /Users/davec/.agentmemory/launchd-wrapper.sh
- WorkingDirectory: /Users/davec/data/agentmemory
- EnvironmentVariables include AGENTMEMORY_DATA_DIR, HOME, PATH, REDIS_URL (redis://localhost:6379)
- Standard output/logs: /tmp/agentmemory.stdout.log and /tmp/agentmemory.stderr.log
- KeepAlive SuccessfulExit is false

## Concepts
- macOS LaunchAgent
- plist configuration
- launchd
- agentmemory

## Files
- `/Users/davec/Library/LaunchAgents/com.github.agentmemory.plist`

_Importance: 3 · Confidence: 1_
