---
type: CommandRun
title: Check agentmemory launchd service status
description: Verifying if the agentmemory background agent is running via launchctl
resource: agentmemory://observation/obs_mu847x56_dbc1e7ce67ce
tags: ["launchd", "macOS service management", "agentmemory", "commandrun"]
timestamp: 2026-09-19T08:18:17.607163+00:00
source: agentmemory
session_id: cron_df2ba22a5941_20260919_031756
importance: 3
confidence: 1
---
# Summary

The command was executed to verify if the agentmemory daemon is registered with launchd. The output confirms the service is running with PID 37424.

## Facts
- Service ID: com.github.agentmemory
- PID: 37424
- The service is currently active and listed in launchctl

## Concepts
- launchd
- macOS service management
- agentmemory

_Importance: 3 · Confidence: 1_
