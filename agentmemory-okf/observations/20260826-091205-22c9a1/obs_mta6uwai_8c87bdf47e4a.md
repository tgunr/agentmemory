---
type: decision
title: User confirms /tq14 & /tq27 implementation: edit model: block, auto-restart gateway
description: Decision on approach and edit mechanism for model-switching commands
resource: agentmemory://observation/obs_mta6uwai_8c87bdf47e4a
tags: ["model switching", "config file model block edit", "gateway plist auto-restart", "launchd plist restart", "default profile config", "slash command implementation", "decision"]
timestamp: 2026-08-26T14:27:58.840187+00:00
source: agentmemory
session_id: 20260826_091205_22c9a1
importance: 7
confidence: 1
---
# Summary

The user confirmed the design for the /tq14 and /tq27 model-switching commands: modify the model: block in config and automatically restart the gateway plist for a zero-manual-step ~2s bounce, rather than relying on the user to run /reset. They also chose to keep editing the default profile's config directly instead of introducing a reusable tq_switch_model.sh wrapper, trading reusability for simplicity.

## Facts
- Scope: /tq14 and /tq27 commands
- Approach chosen: edit the model: block, then auto-restart the gateway plist — zero manual step, ~2s bounce
- Rejected approach: edit model: block + have user run /reset manually (matches Hermes pattern)
- Implementation chosen: keep editing the default profile config directly
- Rejected implementation: create a reusable wrapper script tq_switch_model.sh to edit the active profile's model: block
- Gateway restart is via launchd plist restart, taking roughly 2 seconds

## Concepts
- model switching
- config file model block edit
- gateway plist auto-restart
- launchd plist restart
- default profile config
- slash command implementation

## Files
- `tq_switch_model.sh`

_Importance: 7 · Confidence: 1_
