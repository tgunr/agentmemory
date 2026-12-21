---
type: CommandRun
title: Inspected hermes serve processes and profile configuration
description: Diagnostic shell command checking serve PIDs, profile flags, HERMES_HOME, config.yaml, and runtime markers
resource: agentmemory://observation/obs_mtf9rxhb_cbadc333f453
tags: ["hermes serve process", "profile configuration", "HERMES_HOME", "HERMES_PROFILE", "active_profile", "commandrun"]
timestamp: 2026-08-30T03:48:30.128746+00:00
source: agentmemory
session_id: 20260829_222726_fc5140
importance: 5
confidence: 1
---
# Summary

A diagnostic command was run to determine how hermes serve processes are configured regarding profiles. It revealed that some serve processes use --profile and HERMES_HOME, one has HERMES_PROFILE set in its environment, but the root config.yaml has no active_profile key and no runtime JSON markers indicate an active profile. This matters for understanding which profile is active and how profile selection is being applied at runtime.

## Facts
- Multiple hermes serve processes found: PIDs 8341, 8675, 10656, 17618, 44069, 54177, 70385, 70394, 70426-70430
- PID 44069 runs with both --profile and HERMES_HOME=/Users/davec/.hermes
- PID 54177 has the HERMES_PROFILE environment variable set
- PID 8675 uses --profile flag; PID 17618 sets HERMES_HOME=/Users/davec/.hermes
- /Users/davec/.hermes/config.yaml contains no active_profile, profile, or profiles keys
- Runtime JSON state files exist under /Users/davec/.hermes/ (auth.json, gateway_state.json, sessions, webui/sessions, etc.)
- No JSON files under /Users/davec/.hermes matched active_profile/currentProfile/activeProfile patterns

## Concepts
- hermes serve process
- profile configuration
- HERMES_HOME
- HERMES_PROFILE
- active_profile

## Files
- `/Users/davec/.hermes/config.yaml`
- `/Users/davec/.hermes/auth.json`
- `/Users/davec/.hermes/gateway_state.json`

_Importance: 5 · Confidence: 1_
