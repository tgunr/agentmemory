---
type: CommandRun
title: Check running services via launchctl
description: Verifying status of ai.hermes.webui processes
resource: agentmemory://observation/obs_mu1gmjn5_9667982ec4e6
tags: ["macOS launchctl", "background services", "process monitoring", "commandrun"]
timestamp: 2026-09-14T16:31:12.106700+00:00
source: agentmemory
session_id: 20260914_112945_75f89a
importance: 3
confidence: 0.9
---
# Summary

The command checked for active background services related to the Hermes WebUI. Both the watchdog and the main service are currently active in the system.

## Facts
- ai.hermes.webui-watchdog is running with PID/status -/0
- ai.hermes.webui is running with PID 13039

## Concepts
- macOS launchctl
- background services
- process monitoring

_Importance: 3 · Confidence: 0.9_
