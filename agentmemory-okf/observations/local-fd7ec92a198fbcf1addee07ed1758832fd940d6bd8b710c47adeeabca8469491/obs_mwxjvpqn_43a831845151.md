---
type: Error
title: Failed Gateway Restart Attempt
description: Command execution blocked by safety mechanism
resource: agentmemory://observation/obs_mwxjvpqn_43a831845151
tags: ["process lifecycle management", "SIGTERM propagation", "hermes gateway", "launchctl", "error"]
timestamp: 2026-11-26T12:50:21.071586+00:00
source: agentmemory
session_id: local-fd7ec92a198fbcf1addee07ed1758832fd940d6bd8b710c47adeeabca8469491
importance: 5
confidence: 1
---
# Summary

An attempt to restart the Hermes gateway using a scheduled `launchctl` command failed because the command was triggered from inside the gateway's own process. This is prevented to avoid the command being killed by the resulting SIGTERM during the gateway shutdown. The operation must be performed from an external shell.

## Facts
- The user attempted to schedule a gateway restart using `launchctl kickstart` via the `at` command.
- The system blocked the command because it was executed from within the gateway process itself.
- Restarting the gateway from within its own process causes a SIGTERM to propagate to child processes, killing the command before completion.
- The required procedure is to run `hermes gateway restart` from a separate shell outside the running gateway.

## Concepts
- process lifecycle management
- SIGTERM propagation
- hermes gateway
- launchctl

_Importance: 5 · Confidence: 1_
