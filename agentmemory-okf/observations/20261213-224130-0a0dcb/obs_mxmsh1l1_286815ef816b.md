---
type: FileRead
title: Read agentmemory LaunchAgent plist config
description: launchd plist for com.github.agentmemory service on macOS
resource: agentmemory://observation/obs_mxmsh1l1_286815ef816b
tags: ["launchd LaunchAgent", "macOS plist configuration", "agentmemory service", "Redis connection", "daemon auto-restart KeepAlive", "environment variables", "fileread"]
timestamp: 2026-12-14T04:45:07.525000+00:00
source: agentmemory
session_id: 20261213_224130_0a0dcb
importance: 4
confidence: 1
---
# Summary

The agent read the macOS LaunchAgent plist that defines how the agentmemory service is started and kept alive on the machine. The configuration runs a launchd-wrapper.sh script at load, points it at /Users/davec/data/agentmemory, connects to a local Redis instance, and restarts unconditionally with a 30-second throttle, logging to /tmp/agentmemory.*.log. A secret (AGENTMEMORY_SECRET, hex token) is embedded in the plist and was redacted here.

## Facts
- Read /Users/davec/Library/LaunchAgents/com.github.agentmemory.plist (40 lines, 1244 bytes, not truncated, 12ms, no error)
- Plist is XML 1.0 Apple DTD, version 1.0 dictionary
- Label: com.github.agentmemory
- ProgramArguments: single entry /Users/davec/.agentmemory/launchd-wrapper.sh
- RunAtLoad is true; KeepAlive uses SuccessfulExit false (restarts on any exit including success)
- ThrottleInterval: 30 seconds
- WorkingDirectory: /Users/davec/data/agentmemory
- StandardOutPath: /tmp/agentmemory.stdout.log; StandardErrorPath: /tmp/agentmemory.stderr.log
- EnvironmentVariables: AGENTMEMORY_DATA_DIR=/Users/davec/data/agentmemory, HOME=/Users/davec, PATH=/Users/davec/.hermes/node/bin:/opt/homebrew/bin:/opt/homebrew/sbin:/usr/local/bin:/usr/bin:/bin, REDIS_URL=redis://localhost:6379
- EnvironmentVariables also defines AGENTMEMORY_SECRET as a 64-char hex string (value redacted)

## Concepts
- launchd LaunchAgent
- macOS plist configuration
- agentmemory service
- Redis connection
- daemon auto-restart KeepAlive
- environment variables

## Files
- `/Users/davec/Library/LaunchAgents/com.github.agentmemory.plist`
- `/Users/davec/.agentmemory/launchd-wrapper.sh`
- `/Users/davec/data/agentmemory`
- `/tmp/agentmemory.stdout.log`
- `/tmp/agentmemory.stderr.log`

_Importance: 4 · Confidence: 1_
