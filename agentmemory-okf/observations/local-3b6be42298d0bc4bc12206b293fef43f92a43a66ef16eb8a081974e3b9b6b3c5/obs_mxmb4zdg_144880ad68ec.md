---
type: CommandRun
title: Hermes gateway status check via terminal
description: Verified gateway process and app boot time on 2026-12-13
resource: agentmemory://observation/obs_mxmb4zdg_144880ad68ec
tags: ["Hermes gateway", "process status check", "system service vs manual mode", "commandrun"]
timestamp: 2026-12-13T20:39:51.316236+00:00
source: agentmemory
session_id: local-3b6be42298d0bc4bc12206b293fef43f92a43a66ef16eb8a081974e3b9b6b3c5
importance: 4
confidence: 1
---
# Summary

A terminal command checked the Hermes gateway status, listing matching processes, running hermes gateway status, and showing the boot time/uptime of PID 74409. The gateway is confirmed running manually (PID 27429) and the app has been up for about 31 seconds, indicating a recent start or restart.

## Facts
- Command ran with exit_code 0 and no error; duration 5044 ms
- Hermes gateway is running (PID: 27429), running manually not as a system service
- pgrep for hermes/gateway returned only unrelated ssh processes; no gateway process matched
- Service install hints: hermes gateway install, sudo hermes gateway install --system
- App boot time (PID 74409): Sun Dec 13 14:39:20 2026, etime 00:31
- Task ID: local-3b6be42298d0bc4bc12206b293fef43f92a43a66ef16eb8a081974e3b9b6b3c5

## Concepts
- Hermes gateway
- process status check
- system service vs manual mode

## Files
- `terminal`

_Importance: 4 · Confidence: 1_
