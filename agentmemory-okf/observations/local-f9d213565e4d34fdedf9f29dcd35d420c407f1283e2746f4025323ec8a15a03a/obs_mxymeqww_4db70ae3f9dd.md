---
type: CommandRun
title: Investigated Hermes CLI 'set' command implementation in config.py
description: Searched command definitions and inspected _cmd_config_set around lines 3010-3140
resource: agentmemory://observation/obs_mxymeqww_4db70ae3f9dd
tags: ["Hermes CLI config set command", "Python CLI configuration management", "config_section_guard", "config_route_guard", "commandrun"]
timestamp: 2026-12-22T11:28:36.800377+00:00
source: agentmemory
session_id: local-f9d213565e4d34fdedf9f29dcd35d420c407f1283e2746f4025323ec8a15a03a
importance: 2
confidence: 1
---
# Summary

The agent executed terminal commands to locate and inspect the Hermes CLI config set command implementation. It confirmed "set" routes to _cmd_config_set in config.py and reviewed the surrounding logic including environment variable syncing, model shorthand coercion, section guards, route guard notices, and secret value handling.

## Facts
- Tool execute_code ran via hermes_tools.terminal for 6769ms with status ok
- Command "set" maps to _cmd_config_set at line 3344 in ~/.hermes/hermes-agent/hermes_cli/config.py
- Lines 3010-3140 show _cmd_config_set body: env sync via save_env_value, model shorthand coercion, config_section_guard, config_route_guard stale_route_notice, secret refs, MCP legacy drop notes
- grep found "set" references at lines 2369 (_env_write_blocked) and 2965 (_exit_if_key_managed)

## Concepts
- Hermes CLI config set command
- Python CLI configuration management
- config_section_guard
- config_route_guard

## Files
- `~/.hermes/hermes-agent/hermes_cli/config.py`

_Importance: 2 · Confidence: 1_
