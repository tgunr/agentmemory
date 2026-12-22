---
type: CommandRun
title: Hermes gateway process and platform state check
description: Terminal command verified gateway PID and platform connectivity states
resource: agentmemory://observation/obs_mx8zrvbl_e44f25f9f888
tags: ["Hermes gateway", "platform state monitoring", "launchctl service management", "commandrun"]
timestamp: 2026-12-04T13:00:43.473886+00:00
source: agentmemory
session_id: local-0c628ac5f26080359a45c7c82648bc5e2d00c05e60f65ea1fe0d54261b7c2c1d
importance: 4
confidence: 1
---
# Summary

A diagnostic terminal command checked the Hermes gateway process and platform state. It confirmed the gateway service (ai.hermes.gateway) is running under launchctl with PID 21521, while the state file shows telegram and email platforms connected but bluebubbles disconnected, with no writer_pid assigned.

## Facts
- Gateway process ai.hermes.gateway is running with PID 21521 via launchctl
- writer_pid is None in /Users/davec/.hermes/gateway_state.json
- telegram platform state: connected
- email platform state: connected
- bluebubbles platform state: disconnected
- Command completed in 148ms with exit code 0 and no error
- Script execution via python3 -c flag was auto-approved by a saved 'always' approval

## Concepts
- Hermes gateway
- platform state monitoring
- launchctl service management

## Files
- `/Users/davec/.hermes/gateway_state.json`

_Importance: 4 · Confidence: 1_
