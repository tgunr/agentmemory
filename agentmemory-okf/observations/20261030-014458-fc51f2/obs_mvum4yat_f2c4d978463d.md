---
type: CommandRun
title: Inspect launchctl services
description: Checking status of hermes restart and relaunch services
resource: agentmemory://observation/obs_mvum4yat_f2c4d978463d
tags: ["launchd", "launchctl", "macOS service management", "process lifecycle", "commandrun"]
timestamp: 2026-10-30T06:50:30.434067+00:00
source: agentmemory
session_id: 20261030_014458_fc51f2
importance: 4
confidence: 1
---
# Summary

The user inspected the status of two launchd services related to the Hermes gateway. These services appear to be automation scripts designed to restart the gateway and relaunch the application with specific delays.

## Facts
- Service 'hermes-deferred-gw-restart' is running under PID 5138
- 'hermes-deferred-gw-restart' executes a 25s sleep followed by a kickstart of 'ai.hermes.gateway'
- Service 'hermes.oneshot.relaunch' is running under PID 5042
- 'hermes.oneshot.relaunch' executes a 60s sleep, kickstarts 'ai.hermes.gateway', sleeps 20s, then opens '/Applications/Hermes.app'
- Both services are restricted to 'Aqua' session type

## Concepts
- launchd
- launchctl
- macOS service management
- process lifecycle

## Files
- `/Applications/Hermes.app`

_Importance: 4 · Confidence: 1_
