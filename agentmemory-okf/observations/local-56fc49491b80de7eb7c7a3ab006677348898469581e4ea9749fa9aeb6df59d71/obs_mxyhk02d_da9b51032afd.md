---
type: CommandRun
title: Search for HERMES_API_KEY references in hermes-agent
description: Post-tool call observation via execute_code hook
resource: agentmemory://observation/obs_mxyhk02d_da9b51032afd
tags: ["environment variable", "HERMES_API_KEY", "secrets management", "configuration search", "commandrun"]
timestamp: 2026-12-22T09:12:43.861636+00:00
source: agentmemory
session_id: local-56fc49491b80de7eb7c7a3ab006677348898469581e4ea9749fa9aeb6df59d71
importance: 5
confidence: 1
---
# Summary

The agent searched for HERMES_API_KEY across configuration files and source code. No key was present in local config files (.env, config.yaml, auth.json), but three files in the hermes-agent project reference the key, indicating it is used in code/tests but not stored locally in configuration.

## Facts
- No HERMES_API_KEY found in ~/.hermes/.env, ~/.hermes/config.yaml, or ~/.hermes/auth.json
- HERMES_API_KEY referenced in /home/davec/.hermes/hermes-agent/tests/hermes_cli/test_gateway_runtime_service_detail.py
- HERMES_API_KEY referenced in /home/davec/.hermes/hermes-agent/tests/tui_gateway/test_multi_profile_hosting_fail_closed.py
- HERMES_API_KEY referenced in /home/davec/.hermes/hermes-agent/tui_gateway/methods_tools.py
- Command ran via terminal() with 3 sub-commands, exit code 0, duration 9511ms

## Concepts
- environment variable
- HERMES_API_KEY
- secrets management
- configuration search

## Files
- `/home/davec/.hermes/hermes-agent/tests/hermes_cli/test_gateway_runtime_service_detail.py`
- `/home/davec/.hermes/hermes-agent/tests/tui_gateway/test_multi_profile_hosting_fail_closed.py`
- `/home/davec/.hermes/hermes-agent/tui_gateway/methods_tools.py`

_Importance: 5 · Confidence: 1_
