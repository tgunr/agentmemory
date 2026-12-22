---
type: CommandRun
title: Inspected set_config_value function in config.py
description: Terminal grep of hermes_cli/config.py around line 2950
resource: agentmemory://observation/obs_mxuybivw_6442da42fc0d
tags: ["configuration management", "env credential lifecycle", "dotted key config", "commandrun"]
timestamp: 2026-12-19T21:50:57.116557+00:00
source: agentmemory
session_id: local-9d73e9295fef7183660e453316dfc5568f785672cdb2115136067930a0afc792
importance: 3
confidence: 1
---
# Summary

The agent inspected the set_config_value implementation in hermes_cli/config.py to understand how configuration values are written. The function validates keys, checks managed status, and routes environment-related keys to dedicated credential/env writers instead of config.yaml.

## Facts
- Function set_config_value defined at line 2950 in ~/.hermes/hermes-agent/hermes_cli/config.py
- Function sets configuration value at dotted key with auto-coercion to bool/int/float
- Refuses writes if is_managed() returns true via managed_error
- Routes env config keys via save_provider_env_credential and env setting keys via save_env_setting
- Command completed with exit code 0 and no error

## Concepts
- configuration management
- env credential lifecycle
- dotted key config

## Files
- `~/.hermes/hermes-agent/hermes_cli/config.py`

_Importance: 3 · Confidence: 1_
