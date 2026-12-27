---
type: CommandRun
title: Inspect launchd plist and log locations for agentmemory service
description: Found configured service with large stdout/stderr logs
resource: agentmemory://observation/obs_mt5jw2ww_a93b80be430f
tags: ["launchd", "LaunchAgent", "service logs", "commandrun"]
timestamp: 2026-08-23T08:33:58.204696+00:00
source: agentmemory
session_id: 20260823_032413_ed8968
importance: 4
confidence: 1
---
# Summary

Inspected the agentmemory LaunchAgent configuration and its log files. The service is configured to run at load via a wrapper script with Redis and data directory environment variables, and its stdout log has grown to nearly 38 MB, suggesting verbose or accumulated output worth investigating.

## Facts
- LaunchAgent plist exists at ~/Library/LaunchAgents/com.github.agentmemory.plist
- Label is com.github.agentmemory; RunAtLoad true; KeepAlive on non-successful exit
- ProgramArguments invokes /Users/davec/.agentmemory/launchd-wrapper.sh
- Environment sets AGENTMEMORY_DATA_DIR=/Users/davec/data/agentmemory, REDIS_URL=redis://localhost:6379, HOME=/Users/davec
- Stdout path /tmp/agentmemory.stdout.log is 37.9 MB; stderr path /tmp/agentmemory.stderr.log is 535 KB
- Bridge log present at /tmp/agentmemory-bridge.log (2.2 KB)
- WorkingDirectory is /Users/davec/data/agentmemory; ThrottleInterval 30s

## Concepts
- launchd
- LaunchAgent
- service logs

## Files
- `~/Library/LaunchAgents/com.github.agentmemory.plist`
- `/tmp/agentmemory.stdout.log`
- `/tmp/agentmemory.stderr.log`
- `/tmp/agentmemory-bridge.log`

_Importance: 4 · Confidence: 1_
