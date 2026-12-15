---
type: Error
title: Command Blocked: Self-Restart Prevention
description: Attempted to run reload script from within the gateway process
resource: agentmemory://observation/obs_mxokuvb0_4f99edd2d64f
tags: ["process lifecycle management", "SIGTERM propagation", "hermes gateway", "error"]
timestamp: 2026-12-15T10:47:27.996602+00:00
source: agentmemory
session_id: local-328e762c48df1d0ce2ac04386e859741220d6d0c30597f134c8193957ca89b42
importance: 5
confidence: 1
---
# Summary

The agent attempted to reload launch agents using a script from within the active gateway process. The system blocked this to prevent the gateway from inadvertently killing the command execution during its own shutdown sequence.

## Facts
- Command `bash /tmp/reload-launchagents.sh` was blocked by the system.
- The error prevents the gateway from killing its own child processes via SIGTERM during a restart/stop operation.
- The correct procedure is to run `hermes gateway restart` from a separate shell outside the running gateway.

## Concepts
- process lifecycle management
- SIGTERM propagation
- hermes gateway

## Files
- `/tmp/reload-launchagents.sh`

_Importance: 5 · Confidence: 1_
