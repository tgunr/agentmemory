---
type: Search
title: Search for config path definition
description: Searching for get_config_path pattern in config.py
resource: agentmemory://observation/obs_mta0is4t_5463eee4d28c
tags: ["path resolution", "configuration management", "Python Pathlib", "hermes_constants", "search"]
timestamp: 2026-08-26T11:30:35.883385+00:00
source: agentmemory
session_id: 20260826_061434_4f74c0
importance: 5
confidence: 1
---
# Summary

The search located the definition of get_config_path within config.py. It reveals that the primary configuration path is derived from a home directory managed by hermes_constants.

## Facts
- get_config_path() returns get_hermes_home() / "config.yaml"
- get_env_path() returns get_hermes_home() / ".env"
- get_project_root() resolves to two levels up from current file
- Config paths are re-exported from hermes_constants

## Concepts
- path resolution
- configuration management
- Python Pathlib
- hermes_constants

## Files
- `/Users/davec/.hermes/hermes-agent/hermes_cli/config.py`

_Importance: 5 · Confidence: 1_
