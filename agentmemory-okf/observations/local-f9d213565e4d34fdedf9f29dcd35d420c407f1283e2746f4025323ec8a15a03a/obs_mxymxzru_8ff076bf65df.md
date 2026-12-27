---
type: CommandRun
title: Explored env_passthrough and _scrubbed_env in hermes-agent terminal backends
description: grep searches across local.py, local_secret_handoff.py, keys-settings.tsx, config_env.py
resource: agentmemory://observation/obs_mxymxzru_8ff076bf65df
tags: ["env_passthrough", "environment variable scrubbing", "terminal backend", "secret handoff", "commandrun"]
timestamp: 2026-12-22T11:43:34.746668+00:00
source: agentmemory
session_id: local-f9d213565e4d34fdedf9f29dcd35d420c407f1283e2746f4025323ec8a15a03a
importance: 5
confidence: 1
---
# Summary

Ran grep commands to investigate how env_passthrough and _scrubbed_env work in the hermes-agent terminal backend. Found that env_passthrough allows blocklisted env var names to survive via registration, and _scrubbed_env filters environment items, rewrites PATH, applies guards, and merges scoped passthrough additions. This matters for understanding secret handling and environment inheritance in terminal child processes.

## Facts
- env_passthrough referenced at local.py lines 334, 338, 340, 343, 357, 360, 395, 1500
- _scrubbed_env defined at local.py line 383, filters (items, unwrap_force) into one env and rewrites PATH via fix_path
- _scrubbed_env imports scoped_passthrough_additions from terminal_backends.env_passthrough at line 395
- Comment references issue #114209 about not silently dropping declared secrets again
- No 'custom' results shown in keys-settings.tsx grep; no 'category' results shown in config_env.py grep
- Search executed via hermes_tools.terminal with 60s timeout, command duration 5307ms

## Concepts
- env_passthrough
- environment variable scrubbing
- terminal backend
- secret handoff

## Files
- `~/.hermes/hermes-agent/terminal_backends/local.py`
- `~/.hermes/hermes-agent/terminal_backends/local_secret_handoff.py`
- `~/.hermes/hermes-agent/apps/desktop/src/app/settings/keys-settings.tsx`
- `~/.hermes/hermes-agent/hermes_cli/web_routers/config_env.py`

_Importance: 5 · Confidence: 1_
