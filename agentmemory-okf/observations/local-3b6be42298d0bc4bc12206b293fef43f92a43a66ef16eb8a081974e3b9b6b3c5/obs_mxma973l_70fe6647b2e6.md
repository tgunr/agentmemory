---
type: FileRead
title: Inspect config_loader.py YAML layer functions
description: gateway/config_loader.py
resource: agentmemory://observation/obs_mxma973l_70fe6647b2e6
tags: ["config loading", "YAML layering", "gateway config", "env bridging", "fileread"]
timestamp: 2026-12-13T20:15:08.337405+00:00
source: agentmemory
session_id: local-3b6be42298d0bc4bc12206b293fef43f92a43a66ef16eb8a081974e3b9b6b3c5
importance: 4
confidence: 1
---
# Summary

Read gateway/config_loader.py to understand how YAML config layers are loaded and bridged into gateway data and environment variables. The file exposes a family of helpers for top-level key bridging, platform section merging, and plugin YAML hooks, with config.yaml taking precedence over legacy gateway.json.

## Facts
- File gateway/config_loader.py implements multi-layer config loading: legacy gateway.json base layer plus config.yaml, with config.yaml top-level keys winning
- Defines _bridge_lookup(yaml_cfg, gateway_section, gw_data, key, mode) returning (found, value) for bridging top-level YAML keys
- Defines bridge_toplevel_keys(yaml_cfg, gateway_section, gw_data) iterating _TOPLEVEL_BRIDGE entries
- Defines merge_platform_sections(yaml_cfg, gateway_cfg, gw_data, also=...) and platform_section(yaml_cfg, name, gateway_platforms) for platform config merging
- Defines apply_plugin_yaml_hooks(yaml_cfg, gateway_platforms, platforms_data, registry, ...) invoking PlatformEntry.apply_yaml_config_fn with cancel_yaml_env_refresh on errors
- Defines bridge_core_env_settings(yaml_cfg, platforms_data) using yaml_env_setter(fallback=True) for env bridging
- References quick_commands validation, GATEWAY_ALLOW_ALL_USERS env bridge, and plugin-owned YAML→env config bridges (#24836)

## Concepts
- config loading
- YAML layering
- gateway config
- env bridging

## Files
- `gateway/config_loader.py`

_Importance: 4 · Confidence: 1_
