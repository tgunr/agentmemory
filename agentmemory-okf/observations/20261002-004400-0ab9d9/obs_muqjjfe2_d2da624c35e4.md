---
type: CommandRun
title: Hermes kanban dispatch and gateway launchd config check
description: hostname, kanban dispatch settings, gateway plist paths on Mini.local
resource: agentmemory://observation/obs_muqjjfe2_d2da624c35e4
tags: ["launchd LaunchAgent", "kanban dispatch", "hermes gateway", "macOS configuration", "commandrun"]
timestamp: 2026-10-02T05:46:59.880604+00:00
source: agentmemory
session_id: 20261002_004400_0ab9d9
importance: 4
confidence: 1
---
# Summary

An inspection command ran on Mini.local to verify the Hermes kanban dispatch configuration and gateway launchd agent setup. The config shows kanban auto-decomposition is enabled with gateway dispatch active, and the launchd agent runs osascript with logs under /Users/davec/.hermes/logs/. This confirms the background dispatch infrastructure is configured.

## Facts
- Hostname: Mini.local, LocalHostName: Mini
- Kanban dispatch config: auto_decompose=true, auto_decompose_per_tick=3, dispatch_in_gateway=true, dispatch_interval_seconds=60, dispatch_stale_timeout_seconds=14400
- Gateway launchd plist: /Users/davec/Library/LaunchAgents/ai.hermes.gateway.plist
- Gateway program: /usr/bin/osascript, stdout: /Users/davec/.hermes/logs/gateway.log, stderr: /Users/davec/.hermes/logs/gateway.error.log
- Command exited with code 0, no errors

## Concepts
- launchd LaunchAgent
- kanban dispatch
- hermes gateway
- macOS configuration

## Files
- `~/.hermes/config.yaml`
- `/Users/davec/Library/LaunchAgents/ai.hermes.gateway.plist`
- `/Users/davec/.hermes/logs/gateway.log`
- `/Users/davec/.hermes/logs/gateway.error.log`

_Importance: 4 · Confidence: 1_
