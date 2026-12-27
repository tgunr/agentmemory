---
type: Error
title: Memory write failed: unknown action 'None'
description: post_tool_call memory save of Hermes gateway and launchctl notes
resource: agentmemory://observation/obs_mta7n5bd_1f835f070d40
tags: ["Hermes gateway", "launchctl kickstart", "launchd user domain", "config.yaml profile resolution", "SSH service restart", "error"]
timestamp: 2026-08-26T14:49:56.902749+00:00
source: agentmemory
session_id: 20260826_091205_22c9a1
importance: 6
confidence: 1
---
# Summary

An attempt to save two operational notes about the Hermes gateway into memory failed because the tool did not recognize the supplied action, returning "Unknown action 'None'". The notes themselves are valid and cover gateway config resolution and SSH-safe launchctl restarts, but they need to be re-added using a supported action.

## Facts
- Hermes gateway (ai.hermes.gateway plist, run with NO --profile flag) resolves its model/provider from the GLOBAL ~/.hermes/config.yaml `model:` block — NOT from profiles/<name>/config.yaml; editing a profile sub-config's model: has no effect on the live gateway. Discovered 2026-08-26 while fixing /tq14 to also switch the model.
- launchctl kickstart for the Hermes gateway over SSH must use the `user/<uid>/` domain, NOT `gui/<uid>/` — gui/ fails silently over SSH. `launchctl kickstart -k "user/$(id -u)/ai.hermes.gateway"` cleanly restarts the gateway (KeepAlive makes it self-healing, ~2s outage) so it re-reads config.yaml without a manual /reset.
- The memory tool returned error "Unknown action 'None'. Use: add, replace, remove"; the actions array was not recognized, so the two intended facts were not persisted.

## Concepts
- Hermes gateway
- launchctl kickstart
- launchd user domain
- config.yaml profile resolution
- SSH service restart

## Files
- `~/.hermes/config.yaml`
- `profiles/<name>/config.yaml`

_Importance: 6 · Confidence: 1_
