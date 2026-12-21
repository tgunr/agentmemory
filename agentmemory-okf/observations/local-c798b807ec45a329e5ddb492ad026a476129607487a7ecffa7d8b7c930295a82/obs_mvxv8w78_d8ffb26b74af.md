---
type: CommandRun
title: Hermes gateway launchd status check
description: Verified Hermes gateway is supervised by launchd on macOS
resource: agentmemory://observation/obs_mvxv8w78_d8ffb26b74af
tags: ["launchd", "macOS service management", "Hermes gateway", "service supervision", "auto-restart", "commandrun"]
timestamp: 2026-11-01T13:28:49.407456+00:00
source: agentmemory
session_id: local-c798b807ec45a329e5ddb492ad026a476129607487a7ecffa7d8b7c930295a82
importance: 2
confidence: 1
---
# Summary

The agent ran a read-only status check on the Hermes gateway service using the hermes CLI. The output confirmed the launchd plist is present, matches the installed Hermes version, and that the gateway process (PID 24499) is actively supervised with auto-start and auto-restart capabilities. This verifies the gateway service is healthy and properly configured on macOS.

## Facts
- Command run: cd ~ && hermes gateway status 2>&1 | head -20
- Launchd plist path: /Users/davec/Library/LaunchAgents/ai.hermes.gateway.plist
- Service definition matches the current Hermes install
- Gateway is supervised by launchd with PID 24499
- Auto-start at login and auto-restart on crash are available
- Exit code 0, working directory /Users/davec

## Concepts
- launchd
- macOS service management
- Hermes gateway
- service supervision
- auto-restart

## Files
- `/Users/davec/Library/LaunchAgents/ai.hermes.gateway.plist`

_Importance: 2 · Confidence: 1_
