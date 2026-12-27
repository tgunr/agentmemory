---
type: Observation
title: Memory batch exceeded limit: Hermes gateway config facts not saved
description: Attempt to add two Hermes gateway/launchctl notes to memory failed (would reach 4,427/4,096 chars)
resource: agentmemory://observation/obs_mta7ngqc_1bdb5f5d9156
tags: ["Hermes gateway config resolution", "launchctl user domain restart", "memory limit overflow", "observation"]
timestamp: 2026-08-26T14:50:11.694424+00:00
source: agentmemory
session_id: 20260826_091205_22c9a1
importance: 7
confidence: 1
---
# Summary

Two memory entries were attempted to capture the Hermes gateway's global config resolution and the correct SSH launchctl restart domain. The batch exceeded the 4,096-character memory limit, so nothing was saved; existing entries must be trimmed before retrying.

## Facts
- Hermes gateway (ai.hermes.gateway plist, launched with NO --profile flag) resolves its model/provider from the global ~/.hermes/config.yaml `model:` block, not from profiles/<name>/config.yaml; editing a profile sub-config's model: has no effect on the live gateway (found 2026-08-26 while fixing /tq14).
- launchctl kickstart for the Hermes gateway over SSH must use the `user/<uid>/` domain, not `gui/<uid>/` (gui fails silently over SSH); `launchctl kickstart -k "user/$(id -u)/ai.hermes.gateway"` cleanly restarts the gateway (KeepAlive self-heals, ~2s outage) so it re-reads config.yaml without a manual /reset.
- Memory write failed: applying the 2 add operations would put memory at 4,427/4,096 chars, over the limit; must shorten or remove existing entries in the same batch, then retry.

## Concepts
- Hermes gateway config resolution
- launchctl user domain restart
- memory limit overflow

## Files
- `~/.hermes/config.yaml`
- `~/.hermes/profiles/<name>/config.yaml`

_Importance: 7 · Confidence: 1_
