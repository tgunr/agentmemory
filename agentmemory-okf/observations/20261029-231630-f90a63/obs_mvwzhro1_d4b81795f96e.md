---
type: Observation
title: Update hermes-gateway-control skill documentation
description: Patching technical instructions for gateway restarts
resource: agentmemory://observation/obs_mvwzhro1_d4b81795f96e
tags: ["launchd lifecycle management", "process signaling (USR1)", "gateway lifecycle management", "profile singleton", "observation"]
timestamp: 2026-10-31T22:39:55.724558+00:00
source: agentmemory
session_id: 20261029_231630_f90a63
importance: 5
confidence: 1
---
# Summary

The `hermes-gateway-control` skill was updated with detailed troubleshooting and operational procedures for managing the Hermes gateway. This includes handling restarts during active sessions and diagnosing false "not running" alarms.

## Facts
- Added instructions for restarting gateways via `launchctl kickstart -k gui/$(id -u)/ai.hermes.gateway`
- Documented `kill -USR1 <pid>` for drain-aware restarts during an active turn
- Documented deferred restart method using `launchctl submit` to avoid interrupting active replies
- Clarified that `launchctl list` showing non-zero exit codes (e.g., 75) does not necessarily mean the gateway is down
- Provided commands to find existing profile singleton processes: `pgrep -af "hermes_cli.main --profile"`

## Concepts
- launchd lifecycle management
- process signaling (USR1)
- gateway lifecycle management
- profile singleton

_Importance: 5 · Confidence: 1_
