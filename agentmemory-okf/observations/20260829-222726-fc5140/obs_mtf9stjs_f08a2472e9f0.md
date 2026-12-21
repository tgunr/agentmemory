---
type: Search
title: Investigating desktop active profile selection logic
description: Grep of desktop JS bundles and config for profile switching mechanism
resource: agentmemory://observation/obs_mtf9stjs_f08a2472e9f0
tags: ["profile resolution", "desktop app JS bundle inspection", "Hermes agent configuration", "orchestrator_profile", "search"]
timestamp: 2026-08-30T03:49:11.697886+00:00
source: agentmemory
session_id: 20260829_222726_fc5140
importance: 5
confidence: 1
---
# Summary

The agent was investigating how the Hermes desktop app determines the active profile. Search of the bundled JS found only the identifier "activeProfile" without supporting files or config defaults, suggesting profile selection happens elsewhere or via an unset default. This matters for tracing how the gateway launcher picks a profile.

## Facts
- Grep of /Users/davec/.hermes/hermes-agent/apps/desktop/dist/assets/*.js returned only the token "activeProfile" as a match (no profiles/*/config.yaml or active_profile/HERMES_PROFILE/readActiveProfile hits).
- No ActiveProfile.json or similar active-profile files exist under /Users/davec/.hermes (maxdepth 3) or /Users/davec/.hermes/hermes-agent.
- /Users/davec/.hermes/config.yaml line 783 contains "orchestrator_profile: ''" (empty string), indicating no profile override set at the orchestrator level.

## Concepts
- profile resolution
- desktop app JS bundle inspection
- Hermes agent configuration
- orchestrator_profile

## Files
- `/Users/davec/.hermes/config.yaml`
- `/Users/davec/.hermes/hermes-agent/apps/desktop/dist/assets`

_Importance: 5 · Confidence: 1_
