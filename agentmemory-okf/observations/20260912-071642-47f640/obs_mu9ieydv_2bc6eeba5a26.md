---
type: CommandRun
title: get_hermes_home usage and imports in tui_gateway/server.py
description: grep output showing Hermes home resolution patterns and module imports
resource: agentmemory://observation/obs_mu9ieydv_2bc6eeba5a26
tags: ["get_hermes_home", "Hermes home directory", "Python imports", "commandrun"]
timestamp: 2026-09-20T07:43:26.608278+00:00
source: agentmemory
session_id: 20260912_071642_47f640
importance: 5
confidence: 1
---
# Summary

A terminal command searched tui_gateway/server.py for get_hermes_home usage patterns and import statements. The output reveals that Hermes home directory resolution is centralized via get_hermes_home() called at import time (line 49), with override support and usage in bin, cache, and spawn-trees path construction.

## Facts
- get_hermes_home is referenced at lines 26, 49, 219, 1188, 2923, and 3007 in tui_gateway/server.py
- Line 49 sets _hermes_home = _HERMES_HOME_AT_IMPORT = get_hermes_home()
- get_hermes_home is imported alongside get_hermes_home_override, get_process_hermes_home, profile_name_for_home at line 26
- get_hermes_home_override() is called at line 1188
- Key usages: bin path (line 219), cache/pet-gen (line 2923), spawn-trees (line 3007)
- Imports include agent.secret_scope, hermes_constants, hermes_cli.env_loader, utils, hermes_state_ids, plus standard library modules

## Concepts
- get_hermes_home
- Hermes home directory
- Python imports

## Files
- `~/.hermes/hermes-agent/tui_gateway/server.py`

_Importance: 5 · Confidence: 1_
