---
type: CommandRun
title: Listed Hermes log directory contents and sizes
description: Terminal command inspected ~/.hermes/logs/ to assess active and rotated log files
resource: agentmemory://observation/obs_mxm9krxx_679b0cd936ae
tags: ["Hermes agent logs", "log rotation", "terminal diagnostics", "commandrun"]
timestamp: 2026-12-13T19:56:08.949120+00:00
source: agentmemory
session_id: local-3b6be42298d0bc4bc12206b293fef43f92a43a66ef16eb8a081974e3b9b6b3c5
importance: 1
confidence: 1
---
# Summary

The agent inspected the Hermes logs directory to understand log sizes, rotation history, and recent activity. The presence of large rotated agent.log and desktop.log archives plus active errors.log indicates a long-running session with periodic log rotation. This context helps diagnose whether current issues relate to recent logs or older archived data.

## Facts
- Command was `ls -la ~/.hermes/logs/ | head -30; echo ====; ls -la ~/.hermes/logs/*.log | sort -k6,7 | tail` with a 60s timeout; completed successfully in 117ms with no error.
- Logs directory is owned by davec and ~551360 bytes in the listing; directory mtime Dec 13 13:47, parent modified Dec 13 13:55.
- agent.log is 903820 bytes (Dec 13 13:56, active), with rotated archives agent.log.1 5242873 bytes (Dec 13 13:25), agent.log.2 5144349 bytes (Dec 11 06:41), and agent.log.3 5239641 bytes (Dec 9 00:09).
- errors.log is 1201596 bytes (Dec 13 13:56) and errors.log.1 is 2093249 bytes (Dec 11 19:14).
- Other logs include desktop.log 84701 bytes (Dec 13 13:49), desktop.log.1 10487652 bytes (Dec 12 12:49), desktop.log.2 10487365 bytes (Oct 30 00:46), and default-plugins.log 94183 bytes (Dec 13 13:47).
- Watchdog files: gateway-shutdown-watchdog.log 2167968 bytes (Nov 25 03:26), gateway_faulthandler.log 0 bytes (Oct 10 12:14), dashboard-restart.log 104 bytes (Oct 23 07:31), and empty webui-watchdog-stdout/stderr logs (Oct 10 09:40).
- Multiple action-skills-install-*.log files exist for installed skills, including ClawHub swiftui-macos, apple-docs, jpeng-voip-manager, text-to-image-free, voipms-sms, and official research scrapling.
- Output was truncated after the second listing, so some files may not have been shown.

## Concepts
- Hermes agent logs
- log rotation
- terminal diagnostics

## Files
- `/Users/davec/.hermes/logs/agent.log`
- `/Users/davec/.hermes/logs/errors.log`
- `/Users/davec/.hermes/logs/desktop.log`
- `/Users/davec/.hermes/logs/gateway-shutdown-watchdog.log`

_Importance: 1 · Confidence: 1_
