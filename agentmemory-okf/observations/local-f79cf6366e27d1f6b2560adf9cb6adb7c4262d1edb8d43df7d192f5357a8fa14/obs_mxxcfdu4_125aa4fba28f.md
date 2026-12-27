---
type: CommandRun
title: manage_connections status returns connected state
description: Hosted connection status check via cron task
resource: agentmemory://observation/obs_mxxcfdu4_125aa4fba28f
tags: ["connection management", "hosted connectors", "CONNECTION_REQUIRED", "commandrun"]
timestamp: 2026-12-21T14:01:24.172878+00:00
source: agentmemory
session_id: local-f79cf6366e27d1f6b2560adf9cb6adb7c4262d1edb8d43df7d192f5357a8fa14
importance: 4
confidence: 1
---
# Summary

The manage_connections tool was invoked to check hosted connection status. It completed successfully in about 6 seconds, returning an empty connectors list and a hint describing how connection states work, including CONNECTION_REQUIRED, the connect action, account aliases, and retired account records.

## Facts
- Tool: manage_connections with action=status, kind=hosted, state=connected
- Duration: 6091 ms, status: ok, no error
- Task ID: cron:a9b330e497a5:47af670df0da40da89c88de894dcf79f
- Tool output: empty connectors array; hint explains CONNECTION_REQUIRED, action 'connect', accounts listing, and retired account handling

## Concepts
- connection management
- hosted connectors
- CONNECTION_REQUIRED

_Importance: 4 · Confidence: 1_
