---
type: CommandRun
title: Check Atuin daemon status
description: Verifying the health and socket location of the Atuin shell history daemon
resource: agentmemory://observation/obs_mxolnejx_e859537c047d
tags: ["Atuin", "shell history", "daemon status", "UNIX socket", "commandrun"]
timestamp: 2026-12-15T11:09:39.309353+00:00
source: agentmemory
session_id: local-328e762c48df1d0ce2ac04386e859741220d6d0c30597f134c8193957ca89b42
importance: 2
confidence: 1
---
# Summary

The user executed a command to check the status of the Atuin daemon. The output confirms the daemon is active, healthy, and provides the path to its UNIX socket.

## Facts
- Atuin daemon is running with PID 41543
- Version: 18.22.0
- Socket location: /tmp/atuin-501/atuin.sock
- Status: Healthy

## Concepts
- Atuin
- shell history
- daemon status
- UNIX socket

_Importance: 2 · Confidence: 1_
