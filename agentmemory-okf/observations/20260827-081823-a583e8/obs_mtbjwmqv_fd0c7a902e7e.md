---
type: CommandRun
title: Hermes gateway status checked via launchd
description: Terminal command to verify gateway supervision and plist status
resource: agentmemory://observation/obs_mtbjwmqv_fd0c7a902e7e
tags: ["launchd", "LaunchAgent", "gateway supervision", "Hermes gateway", "macOS launchd plist", "commandrun"]
timestamp: 2026-08-27T13:21:00.952500+00:00
source: agentmemory
session_id: 20260827_081823_a583e8
importance: 4
confidence: 1
---
# Summary

The agent ran hermes gateway status to check the Hermes gateway's supervision state. The output shows the gateway is running under launchd with PID 79941 and has auto-start/auto-restart enabled, but the plist service definition is stale and should be refreshed with hermes gateway start.

## Facts
- Launchd plist located at /Users/davec/Library/LaunchAgents/ai.hermes.gateway.plist
- Service definition is stale relative to current Hermes install; recommended fix: hermes gateway start
- Gateway is supervised by launchd with PID 79941
- Auto-start at login and auto-restart on crash are enabled
- Command executed from ~/.hermes/hermes-agent directory

## Concepts
- launchd
- LaunchAgent
- gateway supervision
- Hermes gateway
- macOS launchd plist

## Files
- `/Users/davec/Library/LaunchAgents/ai.hermes.gateway.plist`

_Importance: 4 · Confidence: 1_
