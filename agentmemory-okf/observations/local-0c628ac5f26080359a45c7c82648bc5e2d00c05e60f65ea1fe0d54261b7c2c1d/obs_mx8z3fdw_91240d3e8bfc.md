---
type: Error
title: Gateway Process Self-Termination Blocked
description: Attempted to send signals to the gateway from within its own process
resource: agentmemory://observation/obs_mx8z3fdw_91240d3e8bfc
tags: ["process management", "SIGUSR1", "SIGTERM propagation", "hermes gateway", "error"]
timestamp: 2026-12-04T12:41:43.076565+00:00
source: agentmemory
session_id: local-0c628ac5f26080359a45c7c82648bc5e2d00c05e60f65ea1fe0d54261b7c2c1d
importance: 5
confidence: 1
---
# Summary

The agent attempted to manage the gateway process using terminal commands executed from within the gateway's environment. The operation was blocked by a safety mechanism designed to prevent self-termination and process instability.

## Facts
- Command attempted to inspect PID 16806 and send SIGUSR1 to PID 25990
- System blocked the command to prevent the gateway from killing its own child processes via SIGTERM propagation
- The error message explicitly suggests running `hermes gateway restart` from a separate shell

## Concepts
- process management
- SIGUSR1
- SIGTERM propagation
- hermes gateway

_Importance: 5 · Confidence: 1_
