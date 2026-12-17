---
type: discovery
title: Inspect Hermes worker profile configuration and usage
description: Analyzing config.yaml and local SQLite state for the worker profile
resource: agentmemory://observation/obs_muurxtsw_ca8b4ca5afaf
tags: ["YAML configuration", "SQLite state management", "worker profile", "context length", "discovery"]
timestamp: 2026-10-05T04:53:13.371156+00:00
source: agentmemory
session_id: 20261004_233515_2ac5e9
importance: 4
confidence: 1
---
# Summary

Investigated the 'worker' profile configuration in the Hermes directory. Confirmed existing model settings and verified that the profile is actively used via session history in its local SQLite database.

## Facts
- Worker config.yaml contains model definitions: kilo-auto/balanced, kilo-auto/efficient (1M context), and kilo-auto/free (256k context).
- No top-level 'plugins' key exists in profiles/worker/config.yaml.
- The worker profile has 4 recorded sessions in /Users/davec/.hermes/profiles/worker/state.db.
- Recent sessions involve "Fix XMP sidecar stem collision" tasks.

## Concepts
- YAML configuration
- SQLite state management
- worker profile
- context length

## Files
- `~/.hermes/profiles/worker/config.yaml`
- `~/.hermes/profiles/worker/state.db`

_Importance: 4 · Confidence: 1_
