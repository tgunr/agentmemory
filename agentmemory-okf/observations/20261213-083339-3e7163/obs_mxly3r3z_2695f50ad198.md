---
type: CommandRun
title: Check Hermes gateway status
description: Diagnostic check of hermes gateway process and service status
resource: agentmemory://observation/obs_mxly3r3z_2695f50ad198
tags: ["process monitoring", "service management", "ungraceful shutdown", "hermes gateway", "commandrun"]
timestamp: 2026-12-13T14:34:58.943547+00:00
source: agentmemory
session_id: 20261213_083339_3e7163
importance: 5
confidence: 1
---
# Summary

The user ran a diagnostic command to check the status of the hermes gateway. The output confirms the gateway is offline and detects a discrepancy in the state file, suggesting the process crashed or was killed unexpectedly.

## Facts
- Gateway is currently not running
- gateway_state.json is stale, indicating an ungraceful shutdown
- No active processes found in ps or launchctl related to hermes

## Concepts
- process monitoring
- service management
- ungraceful shutdown
- hermes gateway

## Files
- `gateway_state.json`

_Importance: 5 · Confidence: 1_
