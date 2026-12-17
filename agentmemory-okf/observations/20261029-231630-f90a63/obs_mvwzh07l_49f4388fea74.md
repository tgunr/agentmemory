---
type: discovery
title: Skill Discovery: hermes-gateway-control
description: Documentation for managing the Hermes gateway lifecycle
resource: agentmemory://observation/obs_mvwzh07l_49f4388fea74
tags: ["lifecycle guard", "launchd KeepAlive", "process lifecycle management", "SIGTERM propagation", "launchctl environment leak", "hermes gateway", "discovery"]
timestamp: 2026-10-31T22:39:20.137660+00:00
source: agentmemory
session_id: 20261029_231630_f90a63
importance: 7
confidence: 1
---
# Summary

Discovered the 'hermes-gateway-control' skill documentation. It outlines how to bypass lifecycle guard restrictions when restarting the Hermes gateway by using numeric PID killing instead of blocked command strings, leveraging launchd's KeepAlive mechanism.

## Facts
- The 'hermes gateway restart' command is blocked by a lifecycle guard because the terminal tool runs as a child of the gateway process.
- The lifecycle guard blocks specific string shapes like 'hermes gateway restart' and 'launchctl kickstart'.
- The recommended restart method is to find the PID using pgrep and use 'kill [PID]' to trigger a launchd respawn via KeepAlive.
- A 'TERMINAL_CWD' launchd-domain variable leak can cause the terminal working directory to be incorrect.
- Killing the gateway will result in an exit code 255 or truncated output due to the terminal process being SIGTERMed.

## Concepts
- lifecycle guard
- launchd KeepAlive
- process lifecycle management
- SIGTERM propagation
- launchctl environment leak
- hermes gateway

## Files
- `tools/terminal_tool.py`
- `cron/lifecycle_guard.py`
- `~/Library/LaunchAgents/ai.hermes.gateway.plist`

_Importance: 7 · Confidence: 1_
