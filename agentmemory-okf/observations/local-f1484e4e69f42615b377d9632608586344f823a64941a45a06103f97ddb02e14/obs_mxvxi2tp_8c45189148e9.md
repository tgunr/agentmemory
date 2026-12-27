---
type: discovery
title: iii daemon process and LaunchAgent state inspected
description: Agentmemory service managed manually, not via launchd
resource: agentmemory://observation/obs_mxvxi2tp_8c45189148e9
tags: ["iii daemon", "agentmemory service", "launchd LaunchAgent disabled", "process inspection", "discovery"]
timestamp: 2026-12-20T14:15:49.452769+00:00
source: agentmemory
session_id: local-f1484e4e69f42615b377d9632608586344f823a64941a45a06103f97ddb02e14
importance: 4
confidence: 1
---
# Summary

The iii daemon is a child of the hermes agent process and runs from /Volumes/AI/agentmemory/iii-config.yaml. Agentmemory is not managed by launchd; its plist was disabled on 2026-12-19, so the service must be started manually.

## Facts
- iii daemon running as PID 15343, started Sun Dec 20 03:30:06 2026, parent PID 29161 (hermes agent python)
- Daemon command: /Users/davec/.local/bin/iii --config /Volumes/AI/agentmemory/iii-config.yaml
- LaunchAgent com.github.agentmemory.plist is disabled, renamed to .disabled-20261219T013907
- No launchd entries matching iii or agentmemory in launchctl list
- Ports 3111/3112/3113 LISTEN check and pgrep 'dist/index.mjs' returned no visible results

## Concepts
- iii daemon
- agentmemory service
- launchd LaunchAgent disabled
- process inspection

## Files
- `/Volumes/AI/agentmemory/iii-config.yaml`
- `~/Library/LaunchAgents/com.github.agentmemory.plist.disabled-20261219T013907`

_Importance: 4 · Confidence: 1_
