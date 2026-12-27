---
type: CommandRun
title: Located set_config_value function definition in config.py
description: Searched for pattern "def set_config_value" in hermes_cli/config.py
resource: agentmemory://observation/obs_muo2ge25_b349bd1b471d
tags: ["set_config_value function", "configuration management", "config validation", "env config keys", "credential lifecycle", "commandrun"]
timestamp: 2026-09-30T12:13:12.362129+00:00
source: agentmemory
session_id: 20260930_062027_920d61
importance: 5
confidence: 1
---
# Summary

A code search located the set_config_value function definition at line 3611 of config.py. The function handles configuration writes with key validation, managed config checks, environment variable routing, and credential lifecycle integration, with distinct notice/refusal behavior for known versus unknown keys.

## Facts
- Search pattern: "def set_config_value", file_glob: config.py, path: /Users/davec/.hermes/hermes-agent/hermes_cli
- Found match at line 3611 in /Users/davec/.hermes/hermes-agent/hermes_cli/config.py
- Function signature: def set_config_value(key: str, value: str, force: bool = False):
- Function checks is_managed() and calls managed_error("set configuration values") for managed configs
- Validates keys for empty segments and whitespace; calls _exit_if_key_managed(key, "set")
- Routes env config keys via save_provider_env_credential(key.upper(), value) and prints confirmation to get_env_path()
- Unknown top-level keys produce a warning notice; unknown subkeys produce a refusal message with did-you-mean suggestions

## Concepts
- set_config_value function
- configuration management
- config validation
- env config keys
- credential lifecycle

## Files
- `/Users/davec/.hermes/hermes-agent/hermes_cli/config.py`

_Importance: 5 · Confidence: 1_
