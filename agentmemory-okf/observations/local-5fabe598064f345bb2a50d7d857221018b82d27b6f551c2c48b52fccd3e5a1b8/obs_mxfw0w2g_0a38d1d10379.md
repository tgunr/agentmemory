---
type: discovery
title: System investigation of agentmemory service
description: Inspecting /tmp and launchctl for service status
resource: agentmemory://observation/obs_mxfw0w2g_0a38d1d10379
tags: ["LaunchAgent", "launchctl", "environment variables", "process monitoring", "discovery"]
timestamp: 2026-12-09T08:50:09.112654+00:00
source: agentmemory
session_id: local-5fabe598064f345bb2a50d7d857221018b82d27b6f551c2c48b52fccd3e5a1b8
importance: 5
confidence: 1
---
# Summary

The agent performed a system inspection to verify the operational state of the agentmemory service. It identified the service's running status via launchctl, its configuration, and the locations of its stdout and stderr logs in /tmp.

## Facts
- Agentmemory service is running as a LaunchAgent (gui/501/com.github.agentmemory)
- Service executable: /Users/davec/.agentmemory/launchd-wrapper.sh
- Working directory: /Users/davec/data/agentmemory
- Log files located at /tmp/agentmemory.stdout.log and /tmp/agentmemory.stderr.log
- Environment variables include AGENTMEMORY_DATA_DIR, REDIS_URL, and AGENTMEMORY_SECRET
- HF_HOME is set to /Volumes/AI/cache/huggingface

## Concepts
- LaunchAgent
- launchctl
- environment variables
- process monitoring

## Files
- `/tmp/agentmemory.stdout.log`
- `/tmp/agentmemory.stderr.log`
- `/Users/davec/data/agentmemory`

_Importance: 5 · Confidence: 1_
