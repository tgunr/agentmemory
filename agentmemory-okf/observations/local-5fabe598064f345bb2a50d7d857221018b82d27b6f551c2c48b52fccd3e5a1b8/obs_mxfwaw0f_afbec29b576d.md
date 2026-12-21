---
type: CommandRun
title: Installed agentmemory log rotation LaunchAgent
description: macOS LaunchAgent that rotates /tmp agentmemory stdout/stderr logs every 15 minutes
resource: agentmemory://observation/obs_mxfwaw0f_afbec29b576d
tags: ["launchd LaunchAgent", "log rotation", "copy-then-truncate", "macOS launchctl", "shell script automation", "commandrun"]
timestamp: 2026-12-09T08:57:55.599030+00:00
source: agentmemory
session_id: local-5fabe598064f345bb2a50d7d857221018b82d27b6f551c2c48b52fccd3e5a1b8
importance: 5
confidence: 1
---
# Summary

A log rotation mechanism was installed for the agentmemory LaunchAgent logs on macOS. The bash script copy-then-truncates /tmp/agentmemory.stdout.log and /tmp/agentmemory.stderr.log once they exceed 50 MB, gzips the rotated copies into /Users/davec/.agentmemory/logs, and retains the newest 7 archives per stream. A LaunchAgent plist runs the script every 900 seconds and was loaded via launchctl, reporting active state with one run and exit code 1.

## Facts
- Created rotation script at /Users/davec/.agentmemory/rotate-agentmemory-logs.sh
- Created LaunchAgent plist at /Users/davec/Library/LaunchAgents/com.davec.agentmemory-logrotate.plist
- Label: com.davec.agentmemory-logrotate; StartInterval: 900 seconds; RunAtLoad: true
- Script rotates /tmp/agentmemory.stdout.log and /tmp/agentmemory.stderr.log when exceeding 50 MB (52428800 bytes)
- Uses copy-then-truncate to preserve the inode launchd/iii opened and reclaim disk immediately
- Rotated logs are gzipped and kept to a maximum of 7 archives per log stream
- launchctl printed state = active, runs = 1, last exit code = 1 after bootstrap/kickstart

## Concepts
- launchd LaunchAgent
- log rotation
- copy-then-truncate
- macOS launchctl
- shell script automation

## Files
- `/Users/davec/.agentmemory/rotate-agentmemory-logs.sh`
- `/Users/davec/Library/LaunchAgents/com.davec.agentmemory-logrotate.plist`

_Importance: 5 · Confidence: 1_
