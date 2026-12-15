---
type: Error
title: Gateway restart command blocked
description: Attempted to restart hermes-gateway via terminal from within the gateway process
resource: agentmemory://observation/obs_mwxjvcf5_a6009470e4cd
tags: ["process lifecycle management", "SIGTERM propagation", "launchctl", "hermes-gateway", "error"]
timestamp: 2026-11-26T12:50:03.809906+00:00
source: agentmemory
session_id: local-fd7ec92a198fbcf1addee07ed1758832fd940d6bd8b710c47adeeabca8469491
importance: 5
confidence: 1
---
# Summary

The agent attempted to restart the hermes-gateway using launchctl, but the operation was blocked because the command was executed from within the gateway's own process context. This would lead to a self-termination of the command before completion. The gateway requires a restart command issued from an external shell.

## Facts
- Command used: launchctl kickstart -k gui/501/com.davec.hermes-gateway
- Error: SIGTERM propagation prevents the gateway from killing its own process to restart
- Required action: Run `hermes gateway restart` from a separate shell outside the running gateway

## Concepts
- process lifecycle management
- SIGTERM propagation
- launchctl
- hermes-gateway

_Importance: 5 · Confidence: 1_
