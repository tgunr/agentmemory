---
type: discovery
title: Investigated Hermes active profile resolution mechanism
description: Checked CLI behavior, state files, and desktop JS for active profile logic
resource: agentmemory://observation/obs_mtf9tzf1_a69b1dc12d63
tags: ["active profile resolution", "hermes profile state", "desktop frontend profile store", "discovery"]
timestamp: 2026-08-30T03:50:05.962101+00:00
source: agentmemory
session_id: 20260829_222726_fc5140
importance: 5
confidence: 1
---
# Summary

Ran a diagnostic command to understand how Hermes determines the active profile. The CLI `profile show` subcommand requires an explicit profile name, no dedicated active-profile state file was found, and a grep of the desktop app's compiled JS assets surfaced `.active=` as the likely mechanism for tracking the active profile.

## Facts
- `hermes profile show` requires a `profile_name` argument; running without it produces a usage error
- No active-profile state file exists at `/Users/davec/.hermes/.active_profile` or `/Users/davec/.hermes/active_profile`
- Desktop app JS bundle at `/Users/davec/.hermes/hermes-agent/apps/desktop/dist/assets/*.js` contains `.active=` pattern relevant to active profile determination

## Concepts
- active profile resolution
- hermes profile state
- desktop frontend profile store

## Files
- `/Users/davec/.hermes/hermes-agent/apps/desktop/dist/assets/*.js`
- `/Users/davec/.hermes/.active_profile`
- `/Users/davec/.hermes/active_profile`

_Importance: 5 · Confidence: 1_
