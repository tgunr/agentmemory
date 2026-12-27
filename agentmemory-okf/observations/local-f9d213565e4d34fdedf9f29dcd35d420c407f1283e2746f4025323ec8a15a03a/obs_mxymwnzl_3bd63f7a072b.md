---
type: CommandRun
title: Grep inspection of Hermes env routing config logic
description: execute_code ran grep searches on config_env_routing.py and related Hermes CLI files
resource: agentmemory://observation/obs_mxymwnzl_3bd63f7a072b
tags: ["environment variable routing", "config.yaml vs .env precedence", "Hermes CLI config system", "commandrun"]
timestamp: 2026-12-22T11:42:32.817041+00:00
source: agentmemory
session_id: local-f9d213565e4d34fdedf9f29dcd35d420c407f1283e2746f4025323ec8a15a03a
importance: 5
confidence: 1
---
# Summary

An execute_code call ran multiple grep commands against the Hermes CLI source to understand environment variable routing. The output reveals that config_env_routing.py manages .env settings with helper functions for save/remove/read, where .env values take precedence over stale config.yaml copies, which are dropped to prevent configuration disagreement between the gateway bridge and CLI readers.

## Facts
- is_env_setting_key at config_env_routing.py:59 returns True for bare UPPER_SNAKE keys or registered names in any case
- save_env_setting at config_env_routing.py:82 calls require_env_writable, save_env_value, then _drop_config_yaml_copies to remove stale config.yaml duplicates
- remove_env_setting at line 90 and read_env_setting at line 99 follow the same .env-first-then-stale-YAML-copy pattern
- ._drop_config_yaml_copies deletes same-named top-level config.yaml entries so .env remains the single source of truth
- Environment values are uppercased before being saved or checked (key.upper())

## Concepts
- environment variable routing
- config.yaml vs .env precedence
- Hermes CLI config system

## Files
- `~/.hermes/hermes-agent/hermes_cli/config_env_routing.py`
- `~/.hermes/hermes-agent/hermes_cli/config.py`
- `~/.hermes/hermes-agent/hermes_cli/subcommands/setup.py`
- `~/.hermes/hermes-agent/hermes_cli/web_routers/config_env.py`

_Importance: 5 · Confidence: 1_
