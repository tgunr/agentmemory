---
type: CommandRun
title: Searched Hermes agent codebase for configuration keys
description: Ran in ~/.hermes/hermes-agent; located voice defaults module and six config keys across Python files
resource: agentmemory://observation/obs_mxhr87as_8a1f38d8bf45
tags: ["configuration key discovery", "Python codebase grep search", "config_defaults", "commandrun"]
timestamp: 2026-12-10T16:11:24.532228+00:00
source: agentmemory
session_id: local-2c2935580908fc542103c5d2b0854b3ebcb3fe101032bb7d2a08cb168d934729
importance: 4
confidence: 1
---
# Summary

A terminal command searched the Hermes agent tree for six configuration keys and confirmed the location of the voice defaults module. hermes_cli/config_defaults.py is the central definition site for all six keys, with secondary definitions scattered across resource_limits.py, codex_headers.py, stream modules, provider setup, router, cli_init_mixin, and prompt_caching.py. This mapping helps understand where configuration is declared versus consumed.

## Facts
- hermes_cli/config_defaults_voice.py exists
- malloc_arena_max found in hermes_cli/resource_limits.py and hermes_cli/config_defaults.py
- codex_request_compression found in hermes_cli/config_defaults.py and agent/codex_headers.py
- stream_max_lifetime found in hermes_cli/config_defaults.py, agent/chat_completion_stream_monitor.py, agent/stream_max_lifetime.py
- group_router found in hermes_cli/config_defaults.py, hermes_cli/main_provider_setup.py, tui_gateway/hosted_room_router_call.py
- program_status found in hermes_cli/cli_init_mixin.py and hermes_cli/config_defaults.py
- route_ttl_ceilings found in hermes_cli/config_defaults.py and agent/prompt_caching.py
- Command completed successfully with exit code 0 after 4369 ms

## Concepts
- configuration key discovery
- Python codebase grep search
- config_defaults

## Files
- `hermes_cli/config_defaults_voice.py`
- `hermes_cli/resource_limits.py`
- `hermes_cli/config_defaults.py`
- `agent/codex_headers.py`
- `agent/chat_completion_stream_monitor.py`
- `agent/stream_max_lifetime.py`
- `hermes_cli/main_provider_setup.py`
- `tui_gateway/hosted_room_router_call.py`
- `hermes_cli/cli_init_mixin.py`
- `agent/prompt_caching.py`

_Importance: 4 · Confidence: 1_
