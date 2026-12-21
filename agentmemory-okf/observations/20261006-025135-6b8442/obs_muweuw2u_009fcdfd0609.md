---
type: CommandRun
title: Investigated _load_cfg, config caching, and quick_command execution path
description: Searched tui_gateway and hermes_cli for config loading and quick command dispatch mechanics
resource: agentmemory://observation/obs_muweuw2u_009fcdfd0609
tags: ["config loading", "config caching", "quick command dispatch", "TUI gateway", "subprocess execution", "commandrun"]
timestamp: 2026-10-06T08:22:33.697095+00:00
source: agentmemory
session_id: 20261006_025135_6b8442
importance: 5
confidence: 1
---
# Summary

A terminal grep confirmed that _load_cfg in tui_gateway/server.py is the config loader used by quick command cataloging and dispatch in tui_gateway/methods_tools.py. Config caching with signature-based invalidation exists in hermes_cli/config.py. Exec-type quick commands execute subprocesses using a sanitized environment that holds API keys.

## Facts
- _load_cfg defined in tui_gateway/server.py:1276; _load_cfg_raw at line 1254
- Config caches _LOAD_CONFIG_CACHE and _RAW_CONFIG_CACHE exist in hermes_cli/config.py:179-181
- _catalog_quick_commands (tui_gateway/methods_tools.py:460) calls _load_cfg().get("quick_commands")
- _dispatch_quick (tui_gateway/methods_tools.py:572) calls _load_cfg().get("quick_commands", {}).get(name)
- Exec-type quick commands run via subprocess with env from tools.environments.local.build_subprocess_env()

## Concepts
- config loading
- config caching
- quick command dispatch
- TUI gateway
- subprocess execution

## Files
- `tui_gateway/server.py`
- `tui_gateway/methods_tools.py`
- `hermes_cli/config.py`

_Importance: 5 · Confidence: 1_
