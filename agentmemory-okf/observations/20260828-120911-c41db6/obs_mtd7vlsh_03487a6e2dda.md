---
type: CommandRun
title: Gateway error log tail and TUI/gateway process inspection
description: Diagnostic command checking gateway logs, TUI child processes, and launchd plist
resource: agentmemory://observation/obs_mtd7vlsh_03487a6e2dda
tags: ["launchd plist", "gateway supervision", "file_sync tar error", "process tree inspection", "commandrun"]
timestamp: 2026-08-28T17:19:50.030832+00:00
source: agentmemory
session_id: 20260828_120911_c41db6
importance: 5
confidence: 1
---
# Summary

Ran diagnostics to determine whether the TUI process supervises the gateway and to inspect gateway errors. The TUI node (PID 31752) has no child processes, so it does not supervise the gateway. The gateway error log shows several non-fatal warnings: browser tools unavailable, file_sync tar write failures, email IMAP non-bytes payloads, and a missing snowballstemmer module.

## Facts
- Gateway error log (last 30 lines) shows recurring warnings: email_platform adapter skipping non-bytes IMAP payloads (UIDs ~360235-360239), browser tool requirement checks all returning False, file_sync tar create failures (rc=1) Write error, and missing snowballstemmer module
- pgrep -P 31752 returned no child processes, indicating the TUI node (PID 31752) does not supervise the gateway
- ai.hermes.gateway.plist content was printed but output truncated before full display
- Multiple file_sync sync failures with tar Write error at 11:00, 11:30 timestamps

## Concepts
- launchd plist
- gateway supervision
- file_sync tar error
- process tree inspection

## Files
- `/Users/davec/.hermes/logs/gateway.error.log`
- `/Users/davec/Library/LaunchAgents/ai.hermes.gateway.plist`

_Importance: 5 · Confidence: 1_
