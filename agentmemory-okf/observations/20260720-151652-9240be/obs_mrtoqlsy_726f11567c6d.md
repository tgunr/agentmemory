---
type: FileRead
title: Read launchd plist for agentmemory agent
description: /Users/davec/Library/LaunchAgents/com.github.agentmemory.plist
resource: agentmemory://observation/obs_mrtoqlsy_726f11567c6d
tags: ["macOS launchd plist", "LaunchAgent", "environment variables", "secret redaction", "fileread"]
timestamp: 2026-07-20T20:36:44.382211+00:00
source: agentmemory
session_id: 20260720_151652_9240be
importance: 3
confidence: 1
---
# Summary

Read the launchd agent plist that configures the agentmemory background service on macOS. It defines environment variables including a secret, data directory, and Redis URL, and launches a wrapper script at load with 30-second throttling. The secret was redacted from the output.

## Facts
- File is a macOS launchd plist (Label: com.github.agentmemory) that runs /Users/davec/.agentmemory/launchd-wrapper.sh
- RunAtLoad is true, ThrottleInterval is 30 seconds, KeepAlive SuccessfulExit is false
- Environment variables configured: AGENTMEMORY_DATA_DIR=/Users/davec/data/agentmemory, AGENTMEMORY_SECRET (value stripped), HOME=/Users/davec, PATH, REDIS_URL=redis://localhost:6379
- WorkingDirectory is /Users/davec/data/agentmemory; stdout/stderr logged to /tmp/agentmemory.stdout.log and /tmp/agentmemory.stderr.log
- The AGENTMEMORY_SECRET value was present in the source file but redacted from this observation per secret handling rules

## Concepts
- macOS launchd plist
- LaunchAgent
- environment variables
- secret redaction

## Files
- `/Users/davec/Library/LaunchAgents/com.github.agentmemory.plist`
- `/Users/davec/.agentmemory/launchd-wrapper.sh`
- `/Users/davec/data/agentmemory`

_Importance: 3 · Confidence: 1_
