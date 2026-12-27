---
type: CommandRun
title: Grep web_server_gateway.py for gateway environment handling
description: Inspected _profile_action_environment and related gateway env logic
resource: agentmemory://observation/obs_mxyfcsci_8fdb665cee78
tags: ["subprocess environment scrubbing", "named profiles", "dotenv key isolation", "deployment stamps", "restart-loop guard", "commandrun"]
timestamp: 2026-12-22T08:11:08.034153+00:00
source: agentmemory
session_id: local-b04bac732b44aa80d85598403a98d8d3023ea7fb38f0f3af30cdaf65f76145c0
importance: 5
confidence: 1
---
# Summary

The command revealed how detached Hermes profile actions construct their subprocess environment to avoid credential and port leakage between profiles. It distinguishes host-gateway, named-profile, and ordinary actions, while handling update preservation and env overrides.

## Facts
- _profile_action_environment() is defined at line 404 in /home/davec/.hermes/hermes-agent/hermes_cli/web_server_gateway.py.
- Named-profile actions start from a scrubbed subprocess environment, drop profile-managed and dotenv-declared keys, then pin HERMES_HOME to the target profile.
- Host-gateway spawns use host_gateway_child_env().
- Actions without a profile selector inherit os.environ and drop deployment stamps unless the action is update.
- The function removes _HERMES_GATEWAY to avoid triggering the child's in-process restart-loop guard.
- Any provided env_overrides are applied before returning action_env.

## Concepts
- subprocess environment scrubbing
- named profiles
- dotenv key isolation
- deployment stamps
- restart-loop guard

## Files
- `/home/davec/.hermes/hermes-agent/hermes_cli/web_server_gateway.py`

_Importance: 5 · Confidence: 1_
