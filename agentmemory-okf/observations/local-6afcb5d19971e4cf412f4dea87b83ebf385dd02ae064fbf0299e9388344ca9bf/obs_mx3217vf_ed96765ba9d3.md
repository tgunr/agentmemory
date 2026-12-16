---
type: CommandRun
title: Verify agentmemory launch agent
description: Checking presence of com.github.agentmemory in launchctl
resource: agentmemory://observation/obs_mx3217vf_ed96765ba9d3
tags: ["launchctl", "macOS services", "agentmemory", "commandrun"]
timestamp: 2026-11-30T09:17:21.819899+00:00
source: agentmemory
session_id: local-6afcb5d19971e4cf412f4dea87b83ebf385dd02ae064fbf0299e9388344ca9bf
importance: 3
confidence: 1
---
# Summary

The system checked if the agentmemory service is running as a launch agent. The grep command successfully located the service entry in the launchctl list.

## Facts
- Command executed: launchctl list | grep agentmemory
- Result: 712	0	com.github.agentmemory
- The agent is currently registered and running with PID 712

## Concepts
- launchctl
- macOS services
- agentmemory

_Importance: 3 · Confidence: 1_
