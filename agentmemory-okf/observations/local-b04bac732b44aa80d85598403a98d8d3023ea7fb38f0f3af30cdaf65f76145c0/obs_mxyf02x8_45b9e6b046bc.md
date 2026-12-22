---
type: Error
title: Gateway restart blocked when attempted from inside gateway process
description: terminal command attempted systemd-run to restart hermes-gateway.service
resource: agentmemory://observation/obs_mxyf02x8_45b9e6b046bc
tags: ["gateway restart", "systemd", "SIGTERM propagation", "hermes gateway", "error"]
timestamp: 2026-12-22T08:01:15.212782+00:00
source: agentmemory
session_id: local-b04bac732b44aa80d85598403a98d8d3023ea7fb38f0f3af30cdaf65f76145c0
importance: 5
confidence: 1
---
# Summary

A terminal command tried to restart the hermes-gateway service via systemd-run from within the gateway process itself. The operation was blocked with an error explaining that the gateway would terminate its own child processes via SIGTERM before the restart could complete. The user must instead run `hermes gateway restart` from a separate shell outside the running gateway.

## Facts
- Tool: terminal, duration: 30ms, exit_code: 1
- Command attempted: systemd-run --user --collect --description=hermes-gw-restart /bin/sh -c 'sleep 2; systemctl --user restart hermes-gateway.service'
- Blocked because restarting/stopping/uninstalling the gateway from inside the gateway process causes SIGTERM to propagate to child processes, killing the command before completion
- Required action: run `hermes gateway restart` from a separate shell outside the running gateway
- Task ID: local-b04bac732b44aa80d85598403a98d8d3023ea7fb38f0f3af30cdaf65f76145c0

## Concepts
- gateway restart
- systemd
- SIGTERM propagation
- hermes gateway

_Importance: 5 · Confidence: 1_
