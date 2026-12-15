---
type: Error
title: Gateway restart blocked within gateway process
description: Terminal command execution failed due to process safety constraints
resource: agentmemory://observation/obs_mwxjvf9l_198e3d5c7e45
tags: ["process lifecycle management", "SIGTERM propagation", "Hermes gateway", "error"]
timestamp: 2026-11-26T12:50:07.497024+00:00
source: agentmemory
session_id: local-fd7ec92a198fbcf1addee07ed1758832fd940d6bd8b710c47adeeabca8469491
importance: 5
confidence: 1
---
# Summary

The attempt to restart the Hermes gateway failed because the command was issued from within the gateway's own process context. This is a safety mechanism to prevent the command from being terminated by its own shutdown signal. A separate shell environment is required for gateway lifecycle management.

## Facts
- Attempted to run `hermes gateway restart` via terminal tool
- Execution blocked because the command was run from inside the gateway process
- SIGTERM propagation would kill the command before completion
- Correct procedure requires running the command from a separate shell outside the running gateway

## Concepts
- process lifecycle management
- SIGTERM propagation
- Hermes gateway

_Importance: 5 · Confidence: 1_
