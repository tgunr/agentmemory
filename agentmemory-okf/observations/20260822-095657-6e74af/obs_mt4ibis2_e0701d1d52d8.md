---
type: CommandRun
title: Searched Hermes CLI config for quick_commands references
description: grep in ~/.hermes/hermes-agent/hermes_cli/config_defaults.py
resource: agentmemory://observation/obs_mt4ibis2_e0701d1d52d8
tags: ["Hermes CLI configuration", "quick_commands", "config_defaults.py", "commandrun"]
timestamp: 2026-08-22T15:02:13.199742+00:00
source: agentmemory
session_id: 20260822_095657_6e74af
importance: 3
confidence: 1
---
# Summary

Searched Hermes CLI configuration files for slash command and quick command related settings. Found that quick_commands is defined as an empty dictionary in config_defaults.py line 2395, with no active quick command entries configured. This indicates the quick commands feature exists in the schema but is currently unused.

## Facts
- Command ran in ~/.hermes/hermes-agent directory
- Initial grep for slash/quick/type/exec/alias in config files returned no matches
- quick_commands key exists at line 2395 of hermes_cli/config_defaults.py with value {} (empty dict)
- Surrounding config sections include platform_hints, hooks, hooks_auto_accept, personalities, and security settings

## Concepts
- Hermes CLI configuration
- quick_commands
- config_defaults.py

## Files
- `~/.hermes/hermes-agent/hermes_cli/config_defaults.py`

_Importance: 3 · Confidence: 1_
