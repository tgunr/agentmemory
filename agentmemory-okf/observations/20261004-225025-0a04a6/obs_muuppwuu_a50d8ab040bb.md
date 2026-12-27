---
type: CommandRun
title: Diagnosed macOS web UI service on port 8787
description: Checked network interfaces, TCP listener, health endpoint, and launchd jobs
resource: agentmemory://observation/obs_muuppwuu_a50d8ab040bb
tags: ["macOS launchd", "TCP port 8787", "localhost health check", "LaunchAgent plist", "commandrun"]
timestamp: 2026-10-05T03:51:04.851669+00:00
source: agentmemory
session_id: 20261004_225025_0a04a6
importance: 4
confidence: 1
---
# Summary

The diagnostic found no listener on port 8787 and a failed localhost health check, despite launchd entries and LaunchAgent plists for the webui services. This suggests a possible service startup, binding, or launchd state issue rather than missing configuration entirely.

## Facts
- en0 has IPv4 address 10.1.2.7; en1 has IPv4 address 192.168.88.7.
- No process was listening on TCP port 8787.
- curl to http://127.0.0.1:8787/health failed with curl exit code 7 and HTTP code 000.
- launchctl list contained entries for ai.hermes.webui-watchdog and ai.hermes.webui.
- ~/Library/LaunchAgents/ai.hermes.webui-watchdog.plist exists, size 728 bytes, dated Jun 17 10:17.
- ~/Library/LaunchAgents/ai.hermes.webui.plist exists, size 1721 bytes, dated Jul 7 14:26.

## Concepts
- macOS launchd
- TCP port 8787
- localhost health check
- LaunchAgent plist

## Files
- `~/Library/LaunchAgents/ai.hermes.webui-watchdog.plist`
- `~/Library/LaunchAgents/ai.hermes.webui.plist`

_Importance: 4 · Confidence: 1_
