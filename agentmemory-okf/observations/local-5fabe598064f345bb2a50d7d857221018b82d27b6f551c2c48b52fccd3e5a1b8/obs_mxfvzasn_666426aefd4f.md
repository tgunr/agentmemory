---
type: CommandRun
title: Investigate agentmemory log rotation and LaunchAgent setup
description: Terminal diagnostic on macOS checking logs, LaunchAgents, and newsyslog
resource: agentmemory://observation/obs_mxfvzasn_666426aefd4f
tags: ["LaunchAgent", "newsyslog", "log rotation", "macOS", "plist", "commandrun"]
timestamp: 2026-12-09T08:48:54.887128+00:00
source: agentmemory
session_id: local-5fabe598064f345bb2a50d7d857221018b82d27b6f551c2c48b52fccd3e5a1b8
importance: 5
confidence: 1
---
# Summary

A diagnostic terminal command was run to investigate agentmemory log rotation and launch configuration on macOS. It found the agentmemory LaunchAgent plist files but no active log file in /tmp, no agentmemory-specific newsyslog configuration, and only newsyslog (not logrotate) installed. The command exited with code 1, indicating part of the diagnostic failed.

## Facts
- No /tmp/agentmemory.log files were found
- ~/Library/LaunchAgents/ contains com.github.agentmemory.plist (1244 bytes) and com.github.agentmemory.plist.bak (1202 bytes)
- /etc/newsyslog.d exists with 5 config files, none specific to agentmemory
- /usr/sbin/newsyslog is available; logrotate was not found
- Root disk /dev/disk3s1s1 has 944Gi available (2% used)
- Command exited with code 1

## Concepts
- LaunchAgent
- newsyslog
- log rotation
- macOS
- plist

## Files
- `~/Library/LaunchAgents/com.github.agentmemory.plist`
- `~/Library/LaunchAgents/com.github.agentmemory.plist.bak`
- `/etc/newsyslog.d`
- `/usr/sbin/newsyslog`

_Importance: 5 · Confidence: 1_
