---
type: Search
title: hermes_cli import patterns in gateway and tui_gateway
description: Survey of lazy imports from hermes_cli in gateway and tui_gateway modules
resource: agentmemory://observation/obs_mu6wx0s2_a712e9c9e602
tags: ["lazy imports", "hermes_cli dependency coupling", "gateway modules", "tui_gateway modules", "search"]
timestamp: 2026-09-18T12:06:05.615882+00:00
source: agentmemory
session_id: 20260918_062807_fd8fc1
importance: 3
confidence: 1
---
# Summary

Surveyed which gateway and tui_gateway modules lazily import from hermes_cli. Imports are deferred (inside functions) and spread across config, profiles, mem_trim, and personality helpers. tui_gateway/agent_callbacks.py is the heaviest consumer of hermes_cli.personality and config utilities.

## Facts
- gateway/agent_cache_pressure.py:181 imports collect_memory_snapshot from hermes_cli.mem_trim
- gateway/authz_mixin.py:315 imports get_profile_dir from hermes_cli.profiles
- gateway/bot_loop_guard.py:58 imports cfg_get from hermes_cli.config
- gateway/bot_loop_guard.py:75 imports load_config_readonly from hermes_cli.config
- gateway/browser_control_broker.py:55 imports load_config_readonly from hermes_cli.config
- tui_gateway/agent_callbacks.py:169 imports save_env_value_secure from hermes_cli.config
- tui_gateway/agent_callbacks.py:200 imports available_personalities from hermes_cli.personality
- tui_gateway/agent_callbacks.py:207 imports normalize_personality_name and render_personality_prompt from hermes_cli.personality
- tui_gateway/agent_callbacks.py:219 imports prompt_text from hermes_cli.personality
- tui_gateway/agent_callbacks.py:255 imports resolve_turn_limit as _resolve_turn_limit from hermes_cli.config

## Concepts
- lazy imports
- hermes_cli dependency coupling
- gateway modules
- tui_gateway modules

## Files
- `gateway/agent_cache_pressure.py`
- `gateway/authz_mixin.py`
- `gateway/bot_loop_guard.py`
- `gateway/browser_control_broker.py`
- `tui_gateway/agent_callbacks.py`

_Importance: 3 · Confidence: 1_
