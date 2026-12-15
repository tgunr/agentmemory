---
type: Search
title: Search for config.yaml loading locations
description: Investigating how and where the configuration file is parsed in the codebase
resource: agentmemory://observation/obs_mtfzxqxi_48e4038325d6
tags: ["configuration management", "file I/O", "environment variables", "profile-based configuration", "search"]
timestamp: 2026-08-30T16:00:51.601755+00:00
source: agentmemory
session_id: 20260830_105235_9cc2d6
importance: 5
confidence: 1
---
# Summary

Ran a grep search across the hermes_cli directory to identify all code paths that interact with `config.yaml`. This reveals several distinct loading mechanisms, including a global config loader and profile-specific model readers.

## Facts
- Multiple loading patterns exist: `load_config()` in `hermes_cli/config.py` and `runtime_provider.py`
- `HERMES_HOME / 'config.yaml'` is a common path pattern used in `doctor.py`
- `_read_config_model` is used in `main.py`, `profile_describer.py`, and `web_server.py` to read profile-specific configs
- `config.yaml` is considered the authoritative source of truth across most modules

## Concepts
- configuration management
- file I/O
- environment variables
- profile-based configuration

## Files
- `hermes_cli/config.py`
- `hermes_cli/main.py`
- `hermes_cli/doctor.py`
- `hermes_cli/runtime_provider.py`
- `hermes_cli/web_server.py`

_Importance: 5 · Confidence: 1_
