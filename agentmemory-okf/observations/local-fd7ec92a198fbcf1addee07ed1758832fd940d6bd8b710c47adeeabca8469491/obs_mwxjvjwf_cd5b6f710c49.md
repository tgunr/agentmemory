---
type: Error
title: Command Blocked: Self-Restart Attempted
description: Terminal command failed due to process safety restriction
resource: agentmemory://observation/obs_mwxjvjwf_cd5b6f710c49
tags: ["process management", "SIGTERM propagation", "launchctl", "hermes gateway", "error"]
timestamp: 2026-11-26T12:50:13.503751+00:00
source: agentmemory
session_id: local-fd7ec92a198fbcf1addee07ed1758832fd940d6bd8b710c47adeeabca8469491
importance: 5
confidence: 1
---
# Summary

An attempt to restart the hermes-gateway from within the gateway process was blocked to prevent process termination issues. The system enforces that gateway lifecycle commands must be executed from an external shell.

## Facts
- The user attempted to restart the hermes-gateway using `launchctl kickstart` via a backgrounded bash command.
- The command was blocked by a safety mechanism to prevent the gateway from killing its own child processes via SIGTERM.
- The error message explicitly requires running `hermes gateway restart` from a separate shell outside the gateway process.

## Concepts
- process management
- SIGTERM propagation
- launchctl
- hermes gateway

## Files
- `/tmp/gw-restart.log`

_Importance: 5 · Confidence: 1_
