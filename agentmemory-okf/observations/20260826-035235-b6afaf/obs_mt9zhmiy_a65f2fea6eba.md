---
type: CommandRun
title: Hermes config subcommands and gateway status inspected
description: Terminal command run in /Users/davec
resource: agentmemory://observation/obs_mt9zhmiy_a65f2fea6eba
tags: ["CLI configuration management", "launchd service supervision", "Hermes gateway", "commandrun"]
timestamp: 2026-08-26T11:01:42.342491+00:00
source: agentmemory
session_id: 20260826_035235_b6afaf
importance: 5
confidence: 1
---
# Summary

A terminal command was executed to inspect the Hermes CLI configuration subcommands and gateway status. The output shows hermes config manages agent configuration through nine subcommands, and the gateway is running under launchd supervision (PID 99067) with auto-start and auto-restart enabled.

## Facts
- hermes config supports subcommands: show, edit, get, set, unset, path, env-path, check, migrate
- Launchd plist location: /Users/davec/Library/LaunchAgents/ai.hermes.gateway.plist
- Gateway service definition matches the current Hermes install
- Gateway is supervised by launchd with PID 99067
- Auto-start at login and auto-restart on crash are available
- Command exit code was 0

## Concepts
- CLI configuration management
- launchd service supervision
- Hermes gateway

## Files
- `/Users/davec/Library/LaunchAgents/ai.hermes.gateway.plist`

_Importance: 5 · Confidence: 1_
